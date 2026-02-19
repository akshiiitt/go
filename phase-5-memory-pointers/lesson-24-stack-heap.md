# Lesson 24: Stack vs Heap — The Go Model

## Concept Goal

By the end of this lesson, you should understand:
- The difference between stack and heap memory
- How Go decides where to allocate
- Why this matters for performance
- How to reason about memory allocation

---

## Two Memory Regions

Programs use two main memory regions:

```
┌─────────────────────────────────────────┐
│                 STACK                    │
│  ┌────────────────────────────────────┐ │
│  │ Function local variables           │ │
│  │ Fixed size, very fast              │ │
│  │ Automatically cleaned up           │ │
│  └────────────────────────────────────┘ │
├─────────────────────────────────────────┤
│                 HEAP                     │
│  ┌────────────────────────────────────┐ │
│  │ Dynamically allocated data         │ │
│  │ More flexible, slower              │ │
│  │ Needs garbage collection           │ │
│  └────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

---

## Stack Memory

### Characteristics

- **Extremely fast** — just move a pointer
- **Fixed size** per function (usually)
- **LIFO** — last in, first out
- **Automatic cleanup** — when function returns, stack frame is gone

### What Lives on the Stack

```go
func calculate() int {
    x := 42          // Stack
    y := 3.14        // Stack
    z := x + int(y)  // Stack
    return z
}
```

When `calculate()` returns, all its stack space is instantly freed.

### Visualization

```
Function calls build stack frames:

┌─────────────────┐
│ main()          │
│   x = 10        │
│                 │
├─────────────────┤
│ calculate()     │
│   a = 42        │
│   b = 3.14      │
├─────────────────┤
│ helper()        │ ← Current frame
│   temp = 0      │
└─────────────────┘
```

When `helper()` returns, its frame is popped off.

---

## Heap Memory

### Characteristics

- **Flexible** — any size, any lifetime
- **Slower** — needs allocation and garbage collection
- **Long-lived** — survives function returns
- **Shared** — accessible from anywhere with a pointer

### What Lives on the Heap

```go
func createUser() *User {
    u := &User{Name: "Alice"}  // Often on heap
    return u                    // Pointer escapes
}
```

The `User` struct must live beyond `createUser()`, so it can't be on the stack.

---

## JavaScript vs Go Memory

### JavaScript

Everything is on the heap. The engine manages all memory.

```javascript
function createObject() {
    return { name: "Alice" };  // Heap allocation, GC handles it
}
```

You never think about stack vs heap.

### Go

Go decides automatically, but you can reason about it:

```go
func createValue() User {
    return User{Name: "Alice"}  // Can be stack
}

func createPointer() *User {
    return &User{Name: "Alice"}  // Usually heap
}
```

---

## Why Does This Matter?

### Performance Impact

| Memory | Allocation | Access | Cleanup |
|--------|------------|--------|---------|
| Stack | ~1 CPU instruction | Fastest | Instant |
| Heap | Many instructions + GC overhead | Fast | GC pause |

Stack is typically 10-100x faster to allocate.

### Example: Hot Path Optimization

```go
// Allocates on heap — GC pressure
func slow() *Point {
    return &Point{X: 1, Y: 2}
}

// May stay on stack — no GC pressure
func fast() Point {
    return Point{X: 1, Y: 2}
}
```

In hot loops, avoiding heap allocations can significantly improve performance.

---

## Escape Analysis

Go's compiler analyzes whether a value "escapes" to the heap.

### Values That Escape to Heap

1. **Returned pointers:**
   ```go
   func escape() *int {
       x := 42
       return &x  // x escapes — needs heap
   }
   ```

2. **Stored in heap-allocated structures:**
   ```go
   func escape() {
       x := 42
       slice := []int{x}  // x copied; slice on heap
   }
   ```

3. **Captured by closures that escape:**
   ```go
   func escape() func() int {
       x := 42
       return func() int { return x }  // x escapes
   }
   ```

4. **Sent to channels:**
   ```go
   func escape() {
       x := &Data{}
       ch <- x  // x escapes
   }
   ```

5. **Interface parameters (sometimes):**
   ```go
   func escape(x int) {
       fmt.Println(x)  // x gets boxed into interface{}
   }
   ```

### Values That Stay on Stack

1. **Local variables not referenced externally:**
   ```go
   func noEscape() int {
       x := 42
       return x  // Value copied, x stays on stack
   }
   ```

2. **Pointers that don't leave the function:**
   ```go
   func noEscape() int {
       x := 42
       p := &x
       return *p  // p never escapes
   }
   ```

---

## Viewing Escape Analysis

```bash
go build -gcflags="-m" main.go
```

Output:

```
./main.go:5:2: moved to heap: x
./main.go:10:9: &Point{} escapes to heap
```

More verbose:

```bash
go build -gcflags="-m -m" main.go
```

---

## Practical Guidelines

### Prefer Values for Small Types

```go
// Good — small struct, returned by value
func NewPoint(x, y int) Point {
    return Point{X: x, Y: y}
}

// Unnecessary pointer for small struct
func NewPoint(x, y int) *Point {
    return &Point{X: x, Y: y}  // Heap allocation
}
```

### Use Pointers for Large Types

```go
type BigData struct {
    buffer [1000000]byte
}

// Good — avoid copying 1MB
func Process(d *BigData) { ... }

// Bad — copies 1MB
func Process(d BigData) { ... }
```

### Reuse Buffers in Hot Paths

```go
// Bad — allocates every call
func process() {
    buf := make([]byte, 1024)
    // use buf
}

// Good — reuse buffer
type Processor struct {
    buf []byte
}

func (p *Processor) Process() {
    if p.buf == nil {
        p.buf = make([]byte, 1024)
    }
    // reuse p.buf
}
```

### Use sync.Pool for Temporary Objects

```go
var bufPool = sync.Pool{
    New: func() interface{} {
        return make([]byte, 1024)
    },
}

func process() {
    buf := bufPool.Get().([]byte)
    defer bufPool.Put(buf)
    
    // use buf
}
```

---

## Common Misconceptions

### "new() always allocates on heap"

Not true! Go's escape analysis may keep it on stack:

```go
func noEscape() int {
    p := new(int)
    *p = 42
    return *p  // p doesn't escape — may be stack
}
```

### "Pointers always mean heap"

Not true! Pointers to stack variables are fine if they don't escape:

```go
func noEscape() int {
    x := 42
    p := &x
    *p = 100
    return *p  // Both x and p on stack
}
```

### "I should manually optimize memory"

Usually not! Go's compiler is smart. Optimize only after profiling shows a problem.

---

## Thinking Exercise

Which variables are likely on the heap?

```go
func example() *Config {
    name := "server"           // 1
    port := 8080               // 2
    config := Config{          // 3
        Name: name,
        Port: port,
    }
    return &config             // 4 (the return)
}
```

---

## Answer

- `name` — Stack (string header) or static memory (string content)
- `port` — Stack
- `config` — **Heap** (because we return a pointer to it)

The return statement `&config` causes `config` to escape to heap.

---

## Key Takeaways

1. **Stack is fast, heap needs GC** — understand the difference
2. **Go decides automatically** — escape analysis handles it
3. **Returning pointers often causes escape** — value stays on heap
4. **Small types are cheap to copy** — don't over-use pointers
5. **Large types benefit from pointers** — avoid megabyte copies
6. **Use `-gcflags="-m"` to see decisions** — when optimizing
7. **Profile before optimizing** — don't guess

---

## What's Next

In Lesson 25, we'll dive deeper into **Escape Analysis Explained** — seeing exactly how Go decides.

---

**When you're ready, say "continue" to proceed to Lesson 25.**
