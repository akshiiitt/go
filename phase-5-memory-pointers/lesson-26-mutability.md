# Lesson 26: Mutability Patterns

## Concept Goal

By the end of this lesson, you should understand:
- Go's approach to mutability
- Value semantics for immutability
- Pointer semantics for mutability
- Common patterns for safe mutation

---

## Go's Philosophy on Mutability

Go doesn't have:
- `const` for variables (only for compile-time constants)
- `readonly` fields
- Immutable types
- `freeze()` or similar

Instead, Go uses **convention** and **design patterns** to manage mutability.

---

## The Two Semantics

### Value Semantics (Copy = Immutable from Original's Perspective)

```go
type Point struct {
    X, Y int
}

p1 := Point{X: 1, Y: 2}
p2 := p1      // Copy
p2.X = 100    // Doesn't affect p1

fmt.Println(p1.X)  // 1
fmt.Println(p2.X)  // 100
```

### Pointer Semantics (Share = Mutations Visible)

```go
p1 := &Point{X: 1, Y: 2}
p2 := p1      // Same pointer
p2.X = 100    // Affects what p1 points to

fmt.Println(p1.X)  // 100
```

---

## Strings: Immutable by Design

```go
s := "hello"
// s[0] = 'H'  // ERROR: cannot assign to s[0]

s = "Hello"  // OK — this is reassignment, not mutation
```

Strings are immutable. To "modify," you create a new string:

```go
s := "hello"
s = strings.ToUpper(s)  // Creates new string
```

---

## Pattern 1: Copy for Safety

When you want to ensure a function can't modify your data:

```go
type Config struct {
    values map[string]string
}

// Returns a copy
func (c Config) Values() map[string]string {
    copy := make(map[string]string)
    for k, v := range c.values {
        copy[k] = v
    }
    return copy
}
```

Caller gets a copy, original is safe.

---

## Pattern 2: Defensive Copy on Input

```go
func NewConfig(values map[string]string) *Config {
    // Copy the input
    copy := make(map[string]string)
    for k, v := range values {
        copy[k] = v
    }
    return &Config{values: copy}
}
```

Now the caller can't modify Config's internals through their original map.

---

## Pattern 3: Unexported Fields

```go
type Counter struct {
    count int  // unexported — only this package can modify
}

// Read-only access
func (c *Counter) Value() int {
    return c.count
}

// Controlled mutation
func (c *Counter) Increment() {
    c.count++
}
```

External packages can't do `counter.count = 100`.

---

## Pattern 4: Builder Pattern (Immutable After Build)

```go
type ServerConfig struct {
    host    string
    port    int
    timeout time.Duration
}

type ServerConfigBuilder struct {
    config ServerConfig
}

func (b *ServerConfigBuilder) Host(h string) *ServerConfigBuilder {
    b.config.host = h
    return b
}

func (b *ServerConfigBuilder) Port(p int) *ServerConfigBuilder {
    b.config.port = p
    return b
}

func (b *ServerConfigBuilder) Build() ServerConfig {
    return b.config  // Returns copy — immutable
}

// Usage
config := (&ServerConfigBuilder{}).
    Host("localhost").
    Port(8080).
    Build()
```

After `Build()`, the config is a value copy — safe from mutation.

---

## Pattern 5: Functional Options (Immutable Construction)

```go
type Server struct {
    host    string
    port    int
    timeout time.Duration
}

type Option func(*Server)

func WithHost(h string) Option {
    return func(s *Server) { s.host = h }
}

func WithPort(p int) Option {
    return func(s *Server) { s.port = p }
}

func NewServer(opts ...Option) *Server {
    s := &Server{
        host:    "localhost",
        port:    8080,
        timeout: 30 * time.Second,
    }
    for _, opt := range opts {
        opt(s)
    }
    return s
}

// After construction, convention says don't mutate
```

---

## When to Use Value vs Pointer Receivers

### Value Receiver: Immutable Behavior

```go
type Money struct {
    amount int
    currency string
}

// Returns new Money, doesn't modify original
func (m Money) Add(n Money) Money {
    return Money{
        amount:   m.amount + n.amount,
        currency: m.currency,
    }
}

m1 := Money{100, "USD"}
m2 := m1.Add(Money{50, "USD"})
// m1 is unchanged
```

### Pointer Receiver: Mutable Behavior

```go
type Account struct {
    balance int
}

func (a *Account) Deposit(amount int) {
    a.balance += amount
}

acc := &Account{balance: 100}
acc.Deposit(50)
// acc.balance is now 150
```

---

## JavaScript Comparison

### JavaScript: Object.freeze()

```javascript
const config = Object.freeze({
    port: 8080,
    host: "localhost"
});

config.port = 9000;  // Silently fails (or throws in strict mode)
```

### Go: Value Copies

```go
type Config struct {
    Port int
    Host string
}

config := Config{Port: 8080, Host: "localhost"}

func process(c Config) {
    c.Port = 9000  // Only changes local copy
}

process(config)
// config.Port is still 8080
```

---

## Concurrent Mutation: The Real Danger

Mutation becomes truly dangerous with concurrency:

```go
// UNSAFE
type Counter struct {
    value int
}

func (c *Counter) Increment() {
    c.value++  // Race condition!
}

// Multiple goroutines calling Increment()
```

### Safe Version with Mutex

```go
type Counter struct {
    mu    sync.Mutex
    value int
}

func (c *Counter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.value++
}

func (c *Counter) Value() int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.value
}
```

### Safe Version with Atomic

```go
type Counter struct {
    value int64
}

func (c *Counter) Increment() {
    atomic.AddInt64(&c.value, 1)
}

func (c *Counter) Value() int64 {
    return atomic.LoadInt64(&c.value)
}
```

---

## Rule of Thumb: Consistency

Pick a semantic for each type and stick with it:

| Type Purpose | Semantic | Receiver |
|--------------|----------|----------|
| Small, value-like (Point, Money) | Value | Value |
| Large struct | Pointer | Pointer |
| Mutable state (Counter, Cache) | Pointer | Pointer |
| Thread-safe wrapper | Pointer | Pointer |

Don't mix value and pointer receivers inconsistently.

---

## Thinking Exercise

What's the output?

```go
type Data struct {
    values []int
}

func (d Data) Append(v int) {
    d.values = append(d.values, v)
}

func main() {
    data := Data{values: []int{1, 2, 3}}
    data.Append(4)
    fmt.Println(data.values)
}
```

---

## Answer

```
[1 2 3]
```

The `Append` method has a value receiver. It receives a copy of `Data`. The `append` may or may not modify the underlying array depending on capacity, but the new slice header isn't saved back to the original.

**Fix:**

```go
func (d *Data) Append(v int) {
    d.values = append(d.values, v)
}
// Now prints [1 2 3 4]
```

---

## Key Takeaways

1. **Go has no const/readonly for variables** — use patterns instead
2. **Value semantics = copy = isolation** — mutations don't propagate
3. **Pointer semantics = sharing** — mutations visible everywhere
4. **Strings are immutable** — create new strings to "modify"
5. **Defensive copies protect internals** — copy maps/slices on input/output
6. **Unexported fields control access** — encapsulation for safety
7. **For concurrent mutation, use sync.Mutex or atomic** — or channels

---

## Phase 5 Complete!

You've finished **Memory, Pointers, and Escape Analysis**.

You now understand:
- ✅ Pointers
- ✅ Stack vs Heap
- ✅ Escape Analysis
- ✅ Mutability Patterns

**Phase 6: Concurrency (Go's Superpower)** begins with:
- Lesson 27: Why Go Chose CSP

---

**When you're ready, say "continue" to begin Phase 6 — Lesson 27.**
