# Lesson 19: Interfaces as Behavior Contracts

## Concept Goal

By the end of this lesson, you should understand:
- What interfaces are in Go
- How they differ from other languages
- The implicit satisfaction model
- Why interfaces are central to Go's design

---

## What Is an Interface?

An interface is a **set of method signatures**:

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}
```

A type **implements** an interface by having all the required methods.

That's it. No keywords. No declarations.

---

## Implicit Implementation

In Java/C#/TypeScript:

```java
// Java — explicit implementation
class MyReader implements Reader {
    public int read(byte[] b) { ... }
}
```

In Go:

```go
// Go — implicit implementation
type MyReader struct{}

func (r MyReader) Read(p []byte) (n int, err error) {
    // ...
}

// MyReader now implements Reader
// No "implements" keyword needed!
```

**If the methods match, the type implements the interface. Period.**

---

## Why Implicit Implementation Matters

### 1. Decoupling

You can define interfaces **after** types exist:

```go
// In your code
type Shape interface {
    Area() float64
}

// In a library you don't control
type Rectangle struct {
    Width, Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

// Rectangle implements Shape, even though the library
// never heard of your Shape interface!
```

### 2. No Dependency on Interface Package

Types don't need to import interface packages:

```go
// mylib/reader.go
package mylib

type FileReader struct{}

func (f FileReader) Read(p []byte) (int, error) {
    return 0, nil
}
// FileReader implements io.Reader without importing "io"
```

### 3. Retroactive Interfaces

You can create interfaces that unify existing types:

```go
// Unify any type that can give you a string
type Stringer interface {
    String() string
}

// Works with existing types that have String()
```

---

## Interface Anatomy

```go
type Writer interface {
    Write(p []byte) (n int, err error)
}
```

- Interface name: `Writer`
- Method signature: name, parameters, return types
- No method body — just the contract

### Multiple Methods

```go
type ReadWriter interface {
    Read(p []byte) (n int, err error)
    Write(p []byte) (n int, err error)
}
```

---

## Interface Values

An interface value has two components:

```
┌─────────────────────────────┐
│      Interface Value        │
├─────────────────────────────┤
│  Type:  *os.File            │  ← Concrete type
│  Value: <pointer to file>   │  ← Actual value
└─────────────────────────────┘
```

### Example

```go
var w io.Writer

f, _ := os.Create("test.txt")
w = f  // w holds (*os.File, pointer to f)

fmt.Printf("Type: %T\n", w)  // *os.File
```

---

## The Empty Interface: interface{}

`interface{}` (or `any` in Go 1.18+) has zero methods:

```go
var anything interface{}

anything = 42
anything = "hello"
anything = []int{1, 2, 3}

// Every type implements interface{} — it has no requirements
```

### Use Cases

```go
func PrintAnything(v interface{}) {
    fmt.Println(v)
}

// JSON unmarshaling
var data interface{}
json.Unmarshal(jsonBytes, &data)
```

### Caution

`interface{}` loses type safety. Prefer specific interfaces when possible.

---

## Type Assertions

Extract the concrete type from an interface:

```go
var w io.Writer = os.Stdout

// Type assertion
f := w.(*os.File)  // f is *os.File
f.Sync()           // Can call *os.File methods

// Safe form (won't panic)
f, ok := w.(*os.File)
if ok {
    f.Sync()
}
```

### Type Switch

```go
func describe(v interface{}) {
    switch x := v.(type) {
    case int:
        fmt.Printf("Integer: %d\n", x)
    case string:
        fmt.Printf("String: %s\n", x)
    case io.Writer:
        fmt.Println("It's a Writer")
    default:
        fmt.Printf("Unknown: %T\n", x)
    }
}
```

---

## JavaScript Comparison

### JavaScript: Duck Typing

```javascript
function processReader(reader) {
    // Hope reader has a read() method
    const data = reader.read();
}

// No compile-time check
processReader({ read: () => "data" });  // Works
processReader({ write: () => {} });     // Runtime error
```

### Go: Interfaces

```go
func processReader(reader io.Reader) {
    buf := make([]byte, 1024)
    reader.Read(buf)  // Guaranteed to have Read()
}

// Compile-time check
processReader(os.Stdin)              // Works
processReader(&bytes.Buffer{})       // Works  
processReader("string")              // Compile error!
```

Go has duck typing's flexibility with compile-time safety.

---

## Common Standard Library Interfaces

### io.Reader

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}
```

Implemented by: `os.File`, `bytes.Buffer`, `strings.Reader`, `net.Conn`, ...

### io.Writer

```go
type Writer interface {
    Write(p []byte) (n int, err error)
}
```

Implemented by: `os.File`, `bytes.Buffer`, `net.Conn`, `http.ResponseWriter`, ...

### fmt.Stringer

```go
type Stringer interface {
    String() string
}
```

If your type has `String()`, fmt will use it for printing.

### error

```go
type error interface {
    Error() string
}
```

The error interface itself!

---

## Interface Composition

Combine interfaces by embedding:

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type ReadWriter interface {
    Reader  // Embed Reader
    Writer  // Embed Writer
}
```

A type must implement both `Read` and `Write` to satisfy `ReadWriter`.

---

## nil Interface vs nil Concrete Value

### nil Interface

```go
var w io.Writer
fmt.Println(w == nil)  // true
```

### nil Concrete Value

```go
var f *os.File = nil
var w io.Writer = f
fmt.Println(w == nil)  // false!
```

Why? The interface holds `(type: *os.File, value: nil)`. It's not a nil interface.

```
w after assignment:
┌─────────────────────────────┐
│  Type:  *os.File            │  ← Has a type
│  Value: nil                 │  ← Value is nil
└─────────────────────────────┘
```

This is a common source of bugs. We'll cover it more in Lesson 22.

---

## Thinking Exercise

Given:

```go
type Animal interface {
    Speak() string
}

type Dog struct {
    Name string
}

func (d Dog) Speak() string {
    return "Woof!"
}

type Cat struct {
    Name string
}

func (c *Cat) Speak() string {
    return "Meow!"
}
```

Which of these compile?

```go
var a Animal

a = Dog{Name: "Rex"}      // 1
a = &Dog{Name: "Rex"}     // 2
a = Cat{Name: "Whiskers"} // 3
a = &Cat{Name: "Whiskers"}// 4
```

---

## Answer

1. ✓ — `Dog` has `Speak()` with value receiver
2. ✓ — `*Dog` also has `Speak()` (value receiver methods are promoted)
3. ✗ — `Cat` doesn't have `Speak()`, only `*Cat` does
4. ✓ — `*Cat` has `Speak()` with pointer receiver

**Remember:** Pointer receiver methods are NOT in the method set of the value type.

---

## Key Takeaways

1. **Interfaces are behavior contracts** — sets of method signatures
2. **Implementation is implicit** — no "implements" keyword
3. **Interface values hold (type, value)** — two components
4. **Empty interface `interface{}` accepts anything** — use sparingly
5. **Type assertions extract concrete types** — with `ok` check
6. **Interface composition via embedding** — build from small interfaces
7. **nil concrete value ≠ nil interface** — subtle but important

---

## What's Next

In Lesson 20, we'll explore **Implicit Implementation (Why This Is Huge)** — diving deeper into the power of Go's interface model.

---

**When you're ready, say "continue" to proceed to Lesson 20.**
