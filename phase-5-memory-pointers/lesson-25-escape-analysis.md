# Lesson 25: Escape Analysis Explained

## Concept Goal

By the end of this lesson, you should understand:
- How Go's escape analysis works
- What causes values to escape
- How to read escape analysis output
- Practical optimization based on escape knowledge

---

## What Is Escape Analysis?

Escape analysis is a compiler technique that determines whether a variable can safely be allocated on the stack or must go on the heap.

**The key question:** Does this value "escape" from the scope where it was created?

---

## The Escape Analysis Algorithm

Go's compiler traces how values flow through your program:

```
┌────────────────────────────────────────────┐
│            For Each Allocation             │
└────────────────────────────────────────────┘
                     │
                     ▼
    ┌────────────────────────────────────┐
    │ Is this value returned by pointer? │
    └────────────────────────────────────┘
           │ Yes          │ No
           ▼              ▼
        ESCAPES    ┌───────────────────────────┐
                   │ Is it stored in escaped   │
                   │ memory (heap structure)?  │
                   └───────────────────────────┘
                          │ Yes      │ No
                          ▼          ▼
                       ESCAPES    Continue check...
```

---

## Running Escape Analysis

```bash
# Basic output
go build -gcflags="-m" ./...

# More verbose (shows reasoning)
go build -gcflags="-m -m" ./...

# Even more detail
go build -gcflags="-m -m -m" ./...
```

---

## Example Analysis

### Code

```go
package main

func stackValue() int {
    x := 42
    return x
}

func heapPointer() *int {
    x := 42
    return &x
}

func main() {
    _ = stackValue()
    _ = heapPointer()
}
```

### Analysis Output

```bash
$ go build -gcflags="-m" main.go
./main.go:9:2: moved to heap: x
```

### Explanation

- `stackValue()`: `x` stays on stack — returned by value
- `heapPointer()`: `x` moved to heap — returned by pointer

---

## Common Escape Scenarios

### 1. Returning Pointers

```go
// ESCAPES
func create() *User {
    u := User{Name: "Alice"}
    return &u  // &u escapes to heap
}

// STAYS ON STACK
func create() User {
    u := User{Name: "Alice"}
    return u  // Copied by value
}
```

### 2. Storing in Package-Level Variables

```go
var global *int

// ESCAPES
func escape() {
    x := 42
    global = &x  // x escapes — stored in global
}
```

### 3. Interface Boxing

```go
// ESCAPES (often)
func printValue(x int) {
    fmt.Println(x)  // x is boxed into interface{}
}
```

`fmt.Println` takes `interface{}`, which may cause boxing.

### 4. Closures Capturing Variables

```go
// ESCAPES
func createCounter() func() int {
    count := 0
    return func() int {
        count++  // count must outlive createCounter
        return count
    }
}
```

### 5. Slices with Unknown Size

```go
// ESCAPES (usually)
func dynamic(n int) []int {
    return make([]int, n)  // Size unknown at compile time
}

// MAY STAY ON STACK
func fixed() [10]int {
    var arr [10]int  // Fixed size, may stay on stack
    return arr
}
```

### 6. Large Allocations

```go
// ESCAPES (too big for stack)
func large() {
    data := make([]byte, 10<<20)  // 10MB
    _ = data
}
```

Stack frames have size limits. Very large allocations go to heap.

---

## Reading Escape Analysis Output

### Common Messages

| Message | Meaning |
|---------|---------|
| `moved to heap: x` | Variable `x` escapes to heap |
| `&x escapes to heap` | Pointer to `x` causes escape |
| `leaking param: p` | Parameter `p` escapes |
| `does not escape` | Stays on stack |
| `too large for stack` | Size forces heap |

### Example: Detailed Analysis

```go
func process(data []byte) *Result {
    result := &Result{
        Count: len(data),
    }
    return result
}
```

```
$ go build -gcflags="-m -m" example.go
./example.go:2:6: can inline process
./example.go:3:12: &Result{...} escapes to heap
./example.go:3:12:   from ~r1 (return) at ./example.go:6:2
./example.go:2:14: leaking param: data
./example.go:2:14:   from len(data) (len) at ./example.go:4:10
```

---

## Techniques to Avoid Escapes

### 1. Return Values Instead of Pointers

```go
// before: escapes
func create() *Config {
    return &Config{Port: 8080}
}

// after: may not escape
func create() Config {
    return Config{Port: 8080}
}
```

### 2. Pass Pointers In, Not Out

```go
// before: result escapes
func Load() *Config {
    cfg := &Config{}
    // fill cfg
    return cfg
}

// after: caller provides memory
func Load(cfg *Config) {
    // fill cfg
}

// caller
var cfg Config
Load(&cfg)
```

### 3. Use Fixed-Size Arrays

```go
// before: escapes (dynamic)
buf := make([]byte, 1024)

// after: may stay on stack
var buf [1024]byte
```

### 4. Avoid Interface Parameters in Hot Paths

```go
// before: x is boxed
func log(x interface{}) { ... }

// after: no boxing
func logInt(x int) { ... }
func logString(x string) { ... }
```

### 5. Reuse Allocations

```go
type Worker struct {
    buf []byte  // Reusable buffer
}

func (w *Worker) Process(data []byte) {
    if w.buf == nil {
        w.buf = make([]byte, 4096)  // One-time allocation
    }
    // Use w.buf
}
```

---

## Inlining and Escape

Inlining can affect escape analysis:

```go
// If this is inlined, x might not escape
func create() *int {
    x := 42
    return &x
}

func main() {
    p := create()  // If inlined, compiler sees full picture
    fmt.Println(*p)
}
```

The compiler may inline `create()` into `main()`, then optimize away the escape.

---

## When to Care About Escape

### Care About Escape When:

1. **Profiling shows GC is a bottleneck**
2. **Hot code paths with many allocations**
3. **Latency-sensitive applications**
4. **High-throughput systems**

### Don't Prematurely Optimize:

```go
// Don't do this "for performance"
func add(a, b int) int {
    // Avoid making this a pointer receiver just to "save allocations"
    return a + b
}
```

**Profile first!** Most code isn't performance-critical.

---

## sync.Pool for Object Reuse

When you must allocate but can reuse:

```go
var bufferPool = sync.Pool{
    New: func() interface{} {
        return make([]byte, 4096)
    },
}

func process() {
    buf := bufferPool.Get().([]byte)
    defer bufferPool.Put(buf)
    
    // Use buf — no new allocation if pool has buffers
}
```

---

## Thinking Exercise

Analyze this code — which allocations escape?

```go
func processRequest(data []byte) (*Response, error) {
    header := Header{Size: len(data)}        // 1
    
    body := make([]byte, len(data))          // 2
    copy(body, data)
    
    resp := &Response{                        // 3
        Header: header,
        Body:   body,
    }
    
    return resp, nil
}
```

---

## Answer

1. **`header`** — Does NOT escape (copied into `resp.Header` by value)
2. **`body`** — ESCAPES (stored in `resp.Body` which is returned)
3. **`resp`** — ESCAPES (returned as pointer)

To verify:

```bash
$ go build -gcflags="-m" example.go
./example.go:4:15: make([]byte, len(data)) escapes to heap
./example.go:7:10: &Response{...} escapes to heap
```

---

## Key Takeaways

1. **Escape analysis decides stack vs heap** — automatic but predictable
2. **Returning pointers usually escapes** — values don't
3. **Use `-gcflags="-m"` to see decisions** — add more `-m` for detail
4. **Interface boxing can cause escapes** — beware in hot paths
5. **Fixed sizes help** — compiler knows bounds
6. **Profile before optimizing** — don't guess where to optimize
7. **sync.Pool for reuse** — when you must allocate frequently

---

## What's Next

In Lesson 26, we'll explore **Mutability Patterns** — how Go handles mutable vs immutable data.

---

**When you're ready, say "continue" to proceed to Lesson 26.**
