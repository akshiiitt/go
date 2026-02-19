# Lesson 43: Idiomatic Go Checklist

## Concept Goal

A quick reference for writing Go the right way. Print this out, keep it nearby.

---

## Code Organization

- [ ] Package names are short, lowercase, singular (`user` not `users`)
- [ ] Exported names are capitalized
- [ ] Related code is in same package
- [ ] `internal/` used for private packages
- [ ] No circular imports

---

## Error Handling

- [ ] All errors are checked
- [ ] Errors are wrapped with context: `fmt.Errorf("context: %w", err)`
- [ ] Custom errors implement `error` interface
- [ ] Functions return `error` as last return value
- [ ] `errors.Is` and `errors.As` for error checking

```go
// Good
if err != nil {
    return fmt.Errorf("loadConfig: %w", err)
}
```

---

## Functions

- [ ] Short functions (ideally under 50 lines)
- [ ] Single responsibility
- [ ] Early returns for errors
- [ ] Named return values only when they add clarity
- [ ] Variadic for optional same-type args

```go
// Good: early return
func process(data []byte) error {
    if len(data) == 0 {
        return errors.New("empty data")
    }
    // main logic
    return nil
}
```

---

## Interfaces

- [ ] Small interfaces (1-3 methods ideal)
- [ ] Defined where used, not where implemented
- [ ] Accept interfaces, return concrete types
- [ ] Named as Method + "er" (`Reader`, `Writer`)

```go
// Good: small interface at consumer
type Fetcher interface {
    Fetch(url string) ([]byte, error)
}
```

---

## Structs

- [ ] Zero value is useful when possible
- [ ] Constructor functions for complex initialization
- [ ] Use consistent receiver types (all pointer or all value)
- [ ] Embed for composition, not inheritance

```go
// Good: useful zero value
type Buffer struct {
    data []byte
}

func (b *Buffer) Write(p []byte) {
    b.data = append(b.data, p...)  // Works even if b.data is nil
}
```

---

## Concurrency

- [ ] Goroutine leaks prevented (context cancellation, done channels)
- [ ] Shared state protected (mutex or channels)
- [ ] WaitGroup for waiting on goroutines
- [ ] Race detector used: `go test -race`

```go
// Good: prevents leak
func worker(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            return
        default:
            doWork()
        }
    }
}
```

---

## Variables

- [ ] `:=` for local variables with initialization
- [ ] `var` for zero values or package-level
- [ ] No unused variables
- [ ] Avoid shadowing

```go
// Good
name := "Alice"           // short declaration
var count int             // zero value explicit
var ErrNotFound = errors.New("not found")  // package level
```

---

## Naming

- [ ] Short names for short scope (`i`, `n`, `err`)
- [ ] Descriptive names for longer scope
- [ ] No stuttering (`user.User` → `user.Profile`)
- [ ] Acronyms consistently cased (`HTTP`, `ID`)
- [ ] MixedCaps, not underscores

```go
// Good
for i, v := range items { }     // short loop vars
func (s *Server) handleRequest  // descriptive
httpClient                      // consistent casing
```

---

## Comments

- [ ] Package comment above `package` keyword
- [ ] Exported types and functions documented
- [ ] Comments start with name being documented
- [ ] No obvious comments ("increment i by 1")

```go
// User represents a registered user.
type User struct { ... }

// New creates a new User with the given email.
func New(email string) *User { ... }
```

---

## Testing

- [ ] Test files end with `_test.go`
- [ ] Table-driven tests for multiple cases
- [ ] `t.Helper()` for test helpers
- [ ] Meaningful test names
- [ ] Test behavior, not implementation

```go
// Good: table-driven
func TestAdd(t *testing.T) {
    tests := []struct{
        a, b, want int
    }{
        {1, 2, 3},
        {0, 0, 0},
    }
    for _, tt := range tests {
        got := Add(tt.a, tt.b)
        if got != tt.want {
            t.Errorf("Add(%d,%d) = %d; want %d", tt.a, tt.b, got, tt.want)
        }
    }
}
```

---

## Performance

- [ ] Profile before optimizing
- [ ] Pre-allocate slices when size known
- [ ] Avoid allocations in hot paths
- [ ] Use sync.Pool for frequent allocations
- [ ] Pointer receivers for large structs

```go
// Good: pre-allocate
results := make([]Result, 0, len(items))
for _, item := range items {
    results = append(results, process(item))
}
```

---

## Dependencies

- [ ] Standard library preferred
- [ ] `go mod tidy` before commit
- [ ] Minimal external dependencies
- [ ] Pin versions in go.mod

---

## Quick Code Smells

❌ **Avoid:**
- `interface{}` when specific types work
- Deep nesting (flatten with early returns)
- Global mutable state
- Panic for expected errors
- Ignoring errors with `_`
- Init functions with side effects

---

## Go Proverbs to Remember

1. "Don't communicate by sharing memory; share memory by communicating."
2. "The bigger the interface, the weaker the abstraction."
3. "Make the zero value useful."
4. "A little copying is better than a little dependency."
5. "Clear is better than clever."
6. "Errors are values."
7. "Don't just check errors, handle them gracefully."

---

## What's Next

In Lesson 44, we'll cover **Interview-Level Reasoning** — how to explain Go concepts clearly.

---

**When you're ready, say "continue" to proceed to Lesson 44.**
