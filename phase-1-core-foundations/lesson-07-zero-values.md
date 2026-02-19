# Lesson 7: Zero Values — A Critical Go Concept

## Concept Goal

By the end of this lesson, you should understand:
- What zero values are and why they exist
- Zero values for every Go type
- How to leverage zero values in your designs
- The difference from JavaScript's `undefined`/`null`

---

## The Core Idea

> **In Go, every variable has a value. There is no "uninitialized" state.**

When you declare a variable without assigning a value, Go automatically assigns the **zero value** for that type.

```go
var count int     // count is 0, not "undefined"
var name string   // name is "", not null
var active bool   // active is false, not undefined
```

This is fundamentally different from JavaScript.

---

## JavaScript vs Go: The Uninitialized Problem

### JavaScript: Danger Lurks

```javascript
let user;
console.log(user);        // undefined
console.log(user.name);   // TypeError: Cannot read property 'name' of undefined

let config = {};
console.log(config.timeout);  // undefined
config.timeout = config.timeout + 1;  // NaN!
```

JavaScript's `undefined` leads to runtime errors that are hard to predict.

### Go: Always a Value

```go
var user User          // User with all fields zero-valued
fmt.Println(user.Name) // "" (empty string, not a crash)

var count int
count = count + 1      // Works! count was 0, now 1
```

No surprises. No crashes from uninitialized values.

---

## Zero Values by Type

| Type | Zero Value | Example |
|------|------------|---------|
| `int`, `int8`, ..., `int64` | `0` | `var x int // 0` |
| `uint`, `uint8`, ..., `uint64` | `0` | `var x uint // 0` |
| `float32`, `float64` | `0.0` | `var x float64 // 0.0` |
| `bool` | `false` | `var x bool // false` |
| `string` | `""` (empty string) | `var x string // ""` |
| `pointer` | `nil` | `var x *int // nil` |
| `slice` | `nil` | `var x []int // nil` |
| `map` | `nil` | `var x map[string]int // nil` |
| `channel` | `nil` | `var x chan int // nil` |
| `interface` | `nil` | `var x error // nil` |
| `function` | `nil` | `var x func() // nil` |
| `struct` | All fields zero-valued | `var x Point // {0, 0}` |
| `array` | All elements zero-valued | `var x [3]int // [0, 0, 0]` |

---

## Zero Value Examples in Practice

### Structs

```go
type Config struct {
    Host     string
    Port     int
    Debug    bool
    Timeout  time.Duration
}

var cfg Config
fmt.Printf("%+v\n", cfg)
// Output: {Host: Port:0 Debug:false Timeout:0s}
```

All fields get their type's zero value.

### Nested Structs

```go
type Address struct {
    Street string
    City   string
}

type Person struct {
    Name    string
    Age     int
    Address Address
}

var p Person
fmt.Printf("%+v\n", p)
// Output: {Name: Age:0 Address:{Street: City:}}
```

Nested structs are also zero-valued — no nil panic possible!

### Slices and Maps (Special Case)

```go
var s []int       // nil slice
fmt.Println(s)     // []
fmt.Println(len(s)) // 0
s = append(s, 1)  // ✓ Works! append handles nil slices

var m map[string]int  // nil map
fmt.Println(m)         // map[]
val := m["key"]        // ✓ Returns 0 (zero value for int)
m["key"] = 1           // ✗ PANIC: assignment to nil map
```

**Critical distinction:**
- Nil slices: Safe to use with `append`, `len`, `cap`
- Nil maps: Safe to read, but **panic on write**

---

## The Usable Zero Value Pattern

A powerful Go idiom is designing types where the zero value is immediately usable.

### Example: `bytes.Buffer`

```go
var buf bytes.Buffer       // Zero value, ready to use
buf.WriteString("Hello")   // Works immediately!
buf.WriteString(" World")
fmt.Println(buf.String())  // "Hello World"
```

No constructor needed. No initialization. Just use it.

### Example: `sync.Mutex`

```go
var mu sync.Mutex  // Zero value, ready to use
mu.Lock()          // Works!
mu.Unlock()        // Works!
```

### Example: `sync.WaitGroup`

```go
var wg sync.WaitGroup  // Zero value, ready to use
wg.Add(1)
go func() {
    defer wg.Done()
    // do work
}()
wg.Wait()
```

### Designing Your Own Types

```go
// Good: Zero value is usable
type Counter struct {
    value int
}

func (c *Counter) Increment() {
    c.value++
}

func (c *Counter) Value() int {
    return c.value
}

var c Counter
c.Increment()  // Works! value was 0, now 1
```

```go
// Bad: Requires initialization
type BadCounter struct {
    value     int
    isInitialized bool
}

func NewBadCounter() *BadCounter {
    return &BadCounter{isInitialized: true}
}

func (c *BadCounter) Increment() {
    if !c.isInitialized {
        panic("not initialized")  // JavaScript vibes!
    }
    c.value++
}
```

---

## nil: The Zero Value for Reference Types

`nil` is similar to JavaScript's `null`, but with key differences.

### When is nil Used?

```go
var p *int              // nil pointer
var s []int             // nil slice
var m map[string]int    // nil map
var c chan int          // nil channel
var f func()            // nil function
var i error             // nil interface
```

### nil Behavior

```go
// Pointers: Dereferencing nil panics
var p *int
fmt.Println(*p)  // PANIC: invalid memory address

// Slices: nil is a valid empty slice
var s []int
fmt.Println(len(s))  // 0
s = append(s, 1)     // Works!

// Maps: nil allows reads, panics on writes
var m map[string]int
val := m["key"]      // val is 0 (zero value)
m["key"] = 1         // PANIC!

// Channels: operations on nil block forever
var c chan int
// c <- 1            // Blocks forever
// <-c               // Blocks forever

// Functions: calling nil panics
var f func()
// f()               // PANIC!

// Interfaces: nil interface is valid (common for error)
var err error
if err == nil {
    fmt.Println("No error")
}
```

### Why nil Channel Operations Block Forever

A nil channel is not closed — it's uninitialized. In Go, sending to or receiving from a channel blocks until the other side is ready. A nil channel has no "other side" — ever. So any operation on it blocks the goroutine permanently, eventually causing a deadlock if it's the main goroutine.

```go
var ch chan int  // nil channel

// This would block the program permanently:
// ch <- 1   // waiting for a receiver that never comes
// <-ch      // waiting for a sender that never comes

// But reading from a nil channel in a select won't block — it's just never selected:
select {
case v := <-ch:  // Never fires (nil channel case is always skipped in select)
    fmt.Println(v)
default:
    fmt.Println("No data")
}
```

This nil-channel-in-select trick is actually useful — you can "disable" a case by setting the channel to nil.

---

## The Interface nil Trap (Critical)

This is the most dangerous nil behavior in Go. It catches even experienced developers.

**The rule:** An interface has two parts — a type and a value. An interface is only `nil` when **both** are nil. If it has a type but a nil value, it is **NOT nil**.

```go
type MyError struct {
    msg string
}

func (e *MyError) Error() string {
    return e.msg
}

func getError(fail bool) error {
    var err *MyError  // nil pointer of type *MyError

    if fail {
        err = &MyError{"something failed"}
    }

    return err  // ← THE TRAP: returning a typed nil
}

func main() {
    err := getError(false)
    
    if err != nil {
        fmt.Println("There is an error!")  // This PRINTS even though err is "nil"!
    }
}
```

**What happened?** `getError` returned a `*MyError` nil pointer, but wrapped in an `error` interface. The interface itself is not nil — it has a type (`*MyError`) and a value (`nil`). So `err != nil` is `true`.

**The fix:** Return `nil` explicitly when there's no error:

```go
func getError(fail bool) error {
    if fail {
        return &MyError{"something failed"}
    }
    return nil  // ✓ Returns a true nil interface — both type and value are nil
}
```

**Visualization:**

```
// Typed nil (NOT a nil interface):
┌──────────┬───────────┐
│ type     │ *MyError  │  ← type is set
│ value    │ nil       │  ← value is nil
└──────────┴───────────┘
err != nil → TRUE

// True nil interface:
┌──────────┬───────────┐
│ type     │ nil       │  ← no type
│ value    │ nil       │  ← no value
└──────────┴───────────┘
err == nil → TRUE
```

**Golden Rule:** Never return a typed nil pointer when the return type is an interface. Always return the untyped `nil` literal.

---

## Checking for Zero Values

### For Basic Types

```go
var count int
if count == 0 {
    // Handle zero case
}

var name string
if name == "" {
    name = "Anonymous"
}

var active bool
if !active {
    // active is false
}
```

### For Reference Types

```go
var slice []int
if slice == nil {
    slice = make([]int, 0)
}

var m map[string]int
if m == nil {
    m = make(map[string]int)
}

var p *Person
if p == nil {
    p = &Person{Name: "Default"}
}
```

### For Interfaces

```go
var err error
if err != nil {
    fmt.Println("Error:", err)
}
```

---

## Common Mistake: nil Map Write

```go
var m map[string]int
m["key"] = 1  // PANIC!

// Fix: Initialize with make
m := make(map[string]int)
m["key"] = 1  // ✓ Works
```

This is the most common nil-related bug for Go beginners.

---

## Common Mistake: Assuming nil Slice vs Empty Slice Matter

```go
var nilSlice []int           // nil
emptySlice := []int{}        // empty, not nil
madeSlice := make([]int, 0)  // empty, not nil

fmt.Println(nilSlice == nil)    // true
fmt.Println(emptySlice == nil)  // false
fmt.Println(madeSlice == nil)   // false

// But for most purposes, they behave the same:
fmt.Println(len(nilSlice))    // 0
fmt.Println(len(emptySlice))  // 0

for _, v := range nilSlice {   // Works, iterates 0 times
    fmt.Println(v)
}
```

When encoding to JSON, there's a difference:

```go
type Response struct {
    Items []string `json:"items"`
}

r1 := Response{Items: nil}
r2 := Response{Items: []string{}}

json1, _ := json.Marshal(r1)  // {"items":null}
json2, _ := json.Marshal(r2)  // {"items":[]}
```

---

## JavaScript Comparison: Optional Chaining Not Needed

### JavaScript Approach

```javascript
const user = data?.profile?.name ?? "Unknown";
```

### Go Approach

Because structs have zero values, you can often just access directly:

```go
type Data struct {
    Profile Profile
}

type Profile struct {
    Name string
}

var data Data
name := data.Profile.Name  // "", not a crash!
if name == "" {
    name = "Unknown"
}
```

For pointer fields, you do need checks:

```go
type Data struct {
    Profile *Profile
}

var data Data
var name string
if data.Profile != nil && data.Profile.Name != "" {
    name = data.Profile.Name
} else {
    name = "Unknown"
}
```

---

## Thinking Exercise

What prints in each case?

```go
type Server struct {
    Host string
    Port int
}

func main() {
    var s1 Server
    s2 := Server{}
    s3 := Server{Port: 8080}
    
    fmt.Println(s1.Port)  // ?
    fmt.Println(s2.Host)  // ?
    fmt.Println(s3.Host)  // ?
}
```

---

## Answer

```go
fmt.Println(s1.Port)  // 0 (zero value for int)
fmt.Println(s2.Host)  // "" (zero value for string)
fmt.Println(s3.Host)  // "" (only Port was specified, Host is zero)
```

---

## Design Principle: "Make Zero Values Useful"

Rob Pike (Go creator) said:

> "Make the zero value useful."

This is a design principle, not just a language feature.

### Good Design

```go
type Logger struct {
    output io.Writer
}

func (l *Logger) Log(msg string) {
    out := l.output
    if out == nil {
        out = os.Stdout  // Default to stdout
    }
    fmt.Fprintln(out, msg)
}

var log Logger
log.Log("Hello")  // Works! Uses os.Stdout
```

### Bad Design

```go
type Logger struct {
    output     io.Writer
    configured bool
}

func (l *Logger) Log(msg string) {
    if !l.configured {
        panic("must call Configure first")
    }
    fmt.Fprintln(l.output, msg)
}
```

---

## Key Takeaways

1. **Every Go variable has a value** — no "undefined" state
2. **Zero values are type-specific**: `0`, `false`, `""`, `nil`
3. **nil slice is safe to use** with `append`, `len`, `cap`, `range`
4. **nil map panics on write** — always initialize before writing
5. **Design types with useful zero values** — reduce need for constructors
6. **Check for nil before dereferencing pointers**

---

## What's Next

In Lesson 8, we'll explore **Control Flow (if, for, switch — Go Style)** — how Go's approach to control structures differs from JavaScript.

---

**When you're ready, say "continue" to proceed to Lesson 8.**
