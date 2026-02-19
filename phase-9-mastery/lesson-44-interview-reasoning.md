# Lesson 44: Interview-Level Reasoning

## Concept Goal

By the end of this lesson, you should be able to:
- Explain Go concepts clearly and concisely
- Reason about tradeoffs
- Demonstrate deep understanding

---

## How to Answer Go Questions

1. **State the concept clearly**
2. **Explain why it exists**
3. **Give a simple example**
4. **Mention tradeoffs or gotchas**

---

## Common Interview Topics

### "What's the difference between slices and arrays?"

**Good answer:**
> "Arrays have fixed size defined at compile time. Slices are dynamic views into arrays with a header containing pointer, length, and capacity. Arrays are passed by value (copied), slices share underlying data. In practice, we almost always use slices because they're flexible."

**Gotcha to mention:**
> "When you sub-slice, both slices share the same backing array. Modifying one can affect the other until a new allocation happens via append."

---

### "Explain Go's interface system"

**Good answer:**
> "Go interfaces are implicit — a type implements an interface by having the right methods, without declaring it. This enables decoupling: you can define interfaces where they're consumed, not where types are implemented. It allows third-party types to satisfy your interfaces."

**Gotcha to mention:**
> "Pointer receiver methods are not in the method set of value types, so `Dog` won't satisfy an interface if `Speak()` has a pointer receiver, but `*Dog` will."

---

### "How does Go handle errors?"

**Good answer:**
> "Go treats errors as values, not exceptions. Functions return errors as their last return value. The caller must check and handle them explicitly. This makes error handling visible in the code and avoids hidden control flow from exceptions."

**Key points:**
- `errors.Is` and `errors.As` for comparison (Go 1.13+)
- Error wrapping with `%w`
- Panic is for programmer bugs, not expected errors

---

### "What's the difference between goroutines and threads?"

**Good answer:**
> "Goroutines are lightweight concurrent functions managed by Go's runtime. They start with about 2KB stack (grows as needed) vs 1-2MB for OS threads. The Go scheduler multiplexes many goroutines onto fewer OS threads (M:N scheduling). You can have millions of goroutines but only hundreds of threads."

**Key points:**
- Created with `go func()`
- Cheaper to create and switch
- Communicating via channels follows CSP

---

### "How do channels work?"

**Good answer:**
> "Channels are typed conduits for communication between goroutines. Unbuffered channels synchronize sender and receiver — both block until the other is ready. Buffered channels have capacity and only block when full (send) or empty (receive). Closing a channel signals no more values will be sent."

**Gotcha to mention:**
> "A nil channel blocks forever. Sending on a closed channel panics. Receiving from a closed channel returns zero value immediately."

---

### "What is escape analysis?"

**Good answer:**
> "Escape analysis is how the Go compiler decides whether a variable can live on the stack or must be allocated on the heap. If a variable 'escapes' its function — like a returned pointer — it goes to the heap. Stack is faster (no GC), so understanding escape helps with optimization."

**Key points:**
- View with `go build -gcflags="-m"`
- Returning pointers usually causes escape
- Interface boxing can cause escape

---

### "Explain defer"

**Good answer:**
> "Defer schedules a function call to run just before the surrounding function returns. Multiple defers run in LIFO order. It's used for cleanup like closing files or unlocking mutexes. Arguments are evaluated when defer is called, not when it runs."

**Gotcha to mention:**
> "Defers run at function return, not block end. In a loop, they all stack up and run when the function exits — can cause resource leaks."

---

### "What's the zero value concept?"

**Good answer:**
> "Every variable in Go has a zero value — the default when no value is assigned. Numbers are 0, bools are false, strings are empty, pointers/slices/maps are nil. Good Go types make their zero value useful, like `bytes.Buffer` which works immediately without initialization."

**Example:**
```go
var buf bytes.Buffer
buf.WriteString("hello")  // Works!
```

---

### "How would you prevent a goroutine leak?"

**Good answer:**
> "Always provide an exit path. Use context cancellation, done channels, or ensure channels will eventually close. The goroutine should select on a done signal. For example:

```go
select {
case <-ctx.Done():
    return
case job := <-jobs:
    process(job)
}
```

---

### "Value receiver vs pointer receiver?"

**Good answer:**
> "Value receivers get a copy — modifications don't affect the original. Pointer receivers share the actual value — modifications persist. Use pointer when you need to modify, when the struct is large (avoid copying), or for consistency (if any method needs pointer, use pointer for all)."

---

### "What are the uses of the blank identifier?"

**Good answer:**
> "The blank identifier `_` discards values. Uses include: ignoring return values you don't need, importing packages for side effects (`import _ "pkg"`), and checking interface compliance at compile time (`var _ Interface = Type{}`)."

---

## Design Questions

### "How would you design a worker pool?"

**Key points:**
- Fixed number of workers reading from a shared job channel
- Results sent to a results channel
- Use WaitGroup to track completion
- Buffer the channels appropriately
- Context for cancellation

---

### "How would you make this concurrent-safe?"

**Options to discuss:**
1. **Mutex** — for simple shared state
2. **RWMutex** — for read-heavy access
3. **Channels** — for message passing
4. **Atomic operations** — for counters
5. **sync.Map** — for concurrent map access

---

## Whiteboard Patterns

### Interface + Implementation

```go
type Store interface {
    Get(id string) (*Item, error)
}

type memoryStore struct {
    items map[string]*Item
}

func NewMemoryStore() Store {
    return &memoryStore{items: make(map[string]*Item)}
}
```

### Functional Options

```go
type Option func(*Config)

func WithTimeout(d time.Duration) Option {
    return func(c *Config) { c.Timeout = d }
}

func New(opts ...Option) *Service {
    cfg := defaultConfig()
    for _, opt := range opts {
        opt(&cfg)
    }
    return &Service{cfg: cfg}
}
```

---

## Key Takeaways

1. **Explain the "why"** — not just the "what"
2. **Use concrete examples** — show code
3. **Mention tradeoffs** — shows depth
4. **Know the gotchas** — common pitfalls
5. **Practice verbally** — explaining out loud

---

## What's Next

In Lesson 45, we'll provide the **Final Mental Model Summary** — your complete Go thinking framework.

---

**When you're ready, say "continue" to proceed to the final lesson!**
