# Lesson 23: Pointers — Without Fear

## Concept Goal

By the end of this lesson, you should understand:
- What pointers are and why they exist
- How to use pointers in Go
- When to use pointers vs values
- Common pointer patterns

---

## What Is a Pointer?

A pointer is a variable that holds the **memory address** of another variable.

```go
x := 42        // x holds the value 42
p := &x        // p holds the ADDRESS of x

fmt.Println(x)   // 42 — the value
fmt.Println(p)   // 0xc000014088 — the address
fmt.Println(*p)  // 42 — the value at the address (dereferencing)
```

### Visualization

```
Memory:
┌───────────────┬───────────────┐
│ Address       │ Value         │
├───────────────┼───────────────┤
│ 0xc000014088  │ 42            │ ← x lives here
├───────────────┼───────────────┤
│ 0xc000014090  │ 0xc000014088  │ ← p holds x's address
└───────────────┴───────────────┘
```

---

## The Key Operators

### `&` — Address-Of

Get the memory address of a variable:

```go
x := 42
ptr := &x  // ptr is *int, holds address of x
```

### `*` — Dereference

Access the value at an address:

```go
fmt.Println(*ptr)  // 42
*ptr = 100         // Changes x through the pointer
fmt.Println(x)     // 100
```

---

## Pointer Types

The type `*T` is a pointer to a value of type `T`.

```go
var p *int       // Pointer to int
var s *string    // Pointer to string
var u *User      // Pointer to User struct

fmt.Println(p)   // <nil> — zero value of pointer is nil
```

### Creating Pointers

```go
// Method 1: Address of existing variable
x := 42
p := &x

// Method 2: new() — allocates and returns pointer
p := new(int)    // *int pointing to 0
*p = 42

// Method 3: Address of composite literal
p := &User{Name: "Alice"}  // *User
```

---

## Why Pointers Exist

### Problem 1: Modifying Variables in Functions

Without pointers:

```go
func double(n int) {
    n = n * 2  // Modifies local copy
}

x := 10
double(x)
fmt.Println(x)  // 10 — unchanged!
```

With pointers:

```go
func double(n *int) {
    *n = *n * 2  // Modifies original
}

x := 10
double(&x)
fmt.Println(x)  // 20 — changed!
```

### Problem 2: Avoiding Large Copies

```go
type BigStruct struct {
    data [1000000]byte
}

// Bad: Copies 1MB every call
func processBad(b BigStruct) { ... }

// Good: Only copies 8 bytes (pointer size)
func processGood(b *BigStruct) { ... }
```

### Problem 3: Sharing Data Across Many Functions

```go
type Config struct {
    Debug bool
    Port  int
}

config := &Config{Debug: true, Port: 8080}

// All these functions work with the SAME config
startServer(config)
initLogging(config)
connectDatabase(config)
```

---

## Pointers with Structs

Go makes struct pointers convenient:

```go
type Person struct {
    Name string
    Age  int
}

p := &Person{Name: "Alice", Age: 30}

// These are equivalent:
fmt.Println((*p).Name)  // Explicit dereference
fmt.Println(p.Name)      // Automatic dereference — Go's convenience
```

Go automatically dereferences struct pointers for field access.

---

## nil Pointers

A pointer that doesn't point to anything:

```go
var p *int        // nil
fmt.Println(p)    // <nil>

// Dereferencing nil = PANIC
// fmt.Println(*p)  // panic: runtime error: invalid memory address

// Always check for nil
if p != nil {
    fmt.Println(*p)
}
```

---

## JavaScript Comparison

JavaScript doesn't have explicit pointers, but objects work like references:

```javascript
// JavaScript
const user = { name: "Alice" };
const ref = user;  // ref points to same object
ref.name = "Bob";
console.log(user.name);  // "Bob" — same object
```

```go
// Go — explicit with &
user := User{Name: "Alice"}
ref := user           // COPY!
ref.Name = "Bob"
fmt.Println(user.Name) // "Alice" — different struct

// Use pointer for reference behavior
user := &User{Name: "Alice"}
ref := user            // Same pointer
ref.Name = "Bob"
fmt.Println(user.Name) // "Bob" — same struct
```

---

## When to Use Pointers

### Use Pointers When:

1. **You need to modify the original:**
   ```go
   func increment(n *int) { *n++ }
   ```

2. **The struct is large:**
   ```go
   func process(data *LargeData) { ... }
   ```

3. **You need to indicate "no value" (nil):**
   ```go
   func findUser(id int) *User {
       if notFound {
           return nil
       }
       return &User{...}
   }
   ```

4. **The type has methods with pointer receivers:**
   ```go
   type Counter struct { value int }
   func (c *Counter) Increment() { c.value++ }
   ```

### Use Values When:

1. **The type is small** (primitives, small structs):
   ```go
   type Point struct { X, Y int }
   ```

2. **You want immutability:**
   ```go
   func processReadOnly(p Point) Point {
       // Can't modify original
   }
   ```

3. **Safety from nil is important:**
   ```go
   // Value is always valid
   var p Point  // {0, 0}, not nil
   ```

---

## Pointer to Pointer

Pointers can point to pointers:

```go
x := 42
p := &x     // *int
pp := &p    // **int

fmt.Println(**pp)  // 42
```

This is rarely needed in Go (unlike C).

---

## Pointers and Slices/Maps

Slices and maps already contain pointers internally:

```go
// Slice header contains pointer to backing array
// Map is inherently a pointer to runtime structure

// So these already share data:
slice1 := []int{1, 2, 3}
slice2 := slice1
slice2[0] = 100
fmt.Println(slice1[0])  // 100

// No need for *[]int or *map[...]
```

---

## Common Pattern: Constructor Functions

```go
type Server struct {
    host string
    port int
}

// Return pointer — caller gets reference to new Server
func NewServer(host string, port int) *Server {
    return &Server{
        host: host,
        port: port,
    }
}

s := NewServer("localhost", 8080)
```

---

## Common Pattern: Optional Values

```go
type SearchOptions struct {
    Query    string
    Limit    *int    // nil means "use default"
    Offset   *int    // nil means "use default"
    SortBy   *string // nil means "no sorting"
}

func Search(opts SearchOptions) {
    limit := 10
    if opts.Limit != nil {
        limit = *opts.Limit
    }
    // ...
}

// Usage
customLimit := 50
Search(SearchOptions{
    Query: "golang",
    Limit: &customLimit,
})
```

---

## Thinking Exercise

What does this print?

```go
func main() {
    nums := [3]int{1, 2, 3}
    p := &nums[1]
    *p = 20
    
    fmt.Println(nums)
}
```

---

## Answer

```
[1 20 3]
```

`p` points to the second element of the array. Modifying `*p` changes `nums[1]`.

---

## Key Takeaways

1. **`&` gets address, `*` dereferences** — the two core operators
2. **nil is the zero value for pointers** — check before dereferencing
3. **Use pointers for mutations** — when functions need to modify
4. **Use pointers for large types** — avoid copying megabytes
5. **Go auto-dereferences struct pointers** — `p.Field` works
6. **Slices and maps already share** — no need for pointer-to-slice
7. **Return pointers from constructors** — conventional pattern

---

## What's Next

In Lesson 24, we'll explore **Stack vs Heap (Go Model)** — understanding where data lives in memory.

---

**When you're ready, say "continue" to proceed to Lesson 24.**
