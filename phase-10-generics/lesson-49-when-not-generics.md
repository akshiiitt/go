# Lesson 49: When NOT to Use Generics — The Anti-Patterns

## Concept Goal

By the end of this lesson, you should understand:
- The Go team's philosophy on generics restraint
- Five concrete anti-patterns that signal misuse
- When interfaces are better than generics
- When concrete types are better than generics
- The decision flowchart for "should I use generics here?"

---

## The Go Team's Position

Rob Pike (Go co-creator) and Ian Lance Taylor (generics designer) have been clear:

> "If you're writing generic code, make sure it's **actually needed**. If you can write your function with a concrete type, do that. If you can write it with an interface, do that. Use generics only when neither works."

The Go community calls this the **generics ladder**:

```
1. Concrete types   ← Start here
2. Interfaces       ← Try this next  
3. Generics         ← Last resort
```

---

## Anti-Pattern 1: Generics for a Single Type

```go
// BAD — This only ever works with int
func SumInts[T int](nums []T) T {
    var total T
    for _, n := range nums {
        total += n
    }
    return total
}

// GOOD — Just use int
func SumInts(nums []int) int {
    var total int
    for _, n := range nums {
        total += n
    }
    return total
}
```

**Rule: If you can't name at least TWO concrete types that would use your generic function, don't make it generic.**

---

## Anti-Pattern 2: Generics Where Interfaces Work

```go
// BAD — Using generics for method-based behavior
func PrintAll[T fmt.Stringer](items []T) {
    for _, item := range items {
        fmt.Println(item.String())
    }
}

// GOOD — Interface is simpler
func PrintAll(items []fmt.Stringer) {
    for _, item := range items {
        fmt.Println(item.String())
    }
}
```

**The critical difference:**
- Generic version: ALL elements must be the **same type** (`[]Dog`, `[]Cat`, but not mixed)
- Interface version: elements can be **different types** (`[]fmt.Stringer` can hold both Dog and Cat)

**Use generics when:** you need type-level operations (`==`, `<`, `+`) that interfaces can't express.
**Use interfaces when:** you care about behavior (methods).

### The Exception

Sometimes the generic version IS better — when you need to return the same type:

```go
// Interface version loses type information
func Clone(s fmt.Stringer) fmt.Stringer { ... }  // Returns interface, not concrete type

// Generic version preserves it
func Clone[T fmt.Stringer](s T) T { ... }  // Returns the concrete type
```

---

## Anti-Pattern 3: Generic Wrappers Around Simple Operations

```go
// BAD — Unnecessary abstraction
func Ptr[T any](v T) *T {
    return &v
}

// Usage
name := Ptr("Alice")  // *string
```

This looks clever, but it's a one-liner that obscures intent. It's useful in exactly one scenario: taking the address of a literal in struct initialization where you can't use `&` directly:

```go
type Config struct {
    Timeout *time.Duration
}

// Can't do: Config{Timeout: &(5 * time.Second)}
// Can do:   Config{Timeout: Ptr(5 * time.Second)}
```

Even then, most Go developers prefer a local variable:

```go
timeout := 5 * time.Second
cfg := Config{Timeout: &timeout}
```

**Rule: Don't create generic helpers for operations that are already one line of non-generic code.**

---

## Anti-Pattern 4: Generics to Avoid Writing Two Functions

```go
// You have these two functions
func ProcessUser(u User) error { ... }
func ProcessOrder(o Order) error { ... }

// BAD — Forcing generics because the functions "look similar"
func Process[T User | Order](v T) error {
    // But what goes here? You can't access User or Order fields
    // because T is constrained to the union, not either specific type
    switch v := any(v).(type) {
    case User:
        // ... User-specific logic
    case Order:
        // ... Order-specific logic
    }
    return nil
}
```

If you end up type-switching inside a generic function, **you don't need generics**. You need two functions, or an interface:

```go
type Processable interface {
    Process() error
}
```

**Rule: If the implementation differs per type, generics are the wrong tool.**

---

## Anti-Pattern 5: Generic Everything (The "Java Instinct")

Developers coming from Java or TypeScript sometimes try to genericize every utility:

```go
// BAD — Over-engineered generic repository
type Repository[T any, ID comparable] interface {
    FindByID(id ID) (T, error)
    FindAll() ([]T, error)
    Create(entity T) error
    Update(entity T) error
    Delete(id ID) error
}

type UserRepository = Repository[User, int64]
type OrderRepository = Repository[Order, string]
```

This looks elegant but causes problems:
- Every repository has different query patterns (users need FindByEmail, orders need FindByStatus)
- The generic interface becomes the lowest common denominator
- You end up adding methods that only some repositories need
- Testing becomes harder because the interface is too abstract

**Better: Concrete interfaces per domain**

```go
type UserStore interface {
    GetUser(id int64) (User, error)
    GetUserByEmail(email string) (User, error)
    CreateUser(u User) error
}

type OrderStore interface {
    GetOrder(id string) (Order, error)
    GetOrdersByStatus(status Status) ([]Order, error)
    CreateOrder(o Order) error
}
```

Each interface is small, specific, and testable. This is idiomatic Go.

---

## The Decision Flowchart

```
┌─────────────────────────────────────────────────┐
│ Do I need to write the same logic for           │
│ multiple types?                                  │
├──────────────────┬──────────────────────────────┤
│ No               │ Yes                          │
│ → Use concrete   │                              │
│   types          │ Does the logic depend on     │
│                  │ METHOD behavior?              │
│                  ├──────────────┬───────────────┤
│                  │ Yes          │ No            │
│                  │ → Interface  │               │
│                  │              │ Do I need     │
│                  │              │ operators     │
│                  │              │ (==, <, +)?   │
│                  │              ├──────┬────────┤
│                  │              │ Yes  │ No     │
│                  │              │ →    │ →      │
│                  │              │ GEN  │ Inter- │
│                  │              │      │ face   │
└──────────────────┴──────────────┴──────┴────────┘
```

### Quick Rules

1. **Data structures** (Stack, Set, LinkedList, Tree) → Generics are usually right
2. **Utility functions on slices/maps** (Sort, Filter, Contains) → Generics work well
3. **Business logic** → Almost never generics
4. **API handlers / services** → Almost never generics
5. **Behavior-based polymorphism** → Interfaces

---

## What the Standard Library Teaches Us

Look at what Go's stdlib chose to make generic vs not:

| Generic (slices, maps, cmp) | NOT Generic |
|---|---|
| `slices.Sort` | `http.Handler` |
| `slices.Contains` | `io.Reader` |
| `maps.Clone` | `fmt.Stringer` |
| `cmp.Compare` | `sort.Interface` |
| `sync.Map` (pre-generics) | `context.Context` |

The pattern: **data-structure operations are generic. Behavior contracts are interfaces.** The standard library uses generics for ~5% of its surface area. That ratio is a strong signal.

---

## The Readability Test

Before committing to generics, read your function signature aloud:

```go
// Can you explain this in one sentence?
func ProcessItems[T Validator[T]](items []T, opts ...Option[T]) (Result[T], error)

// vs.
func ProcessUsers(users []User, opts ...UserOption) (UserResult, error)
```

If the generic version makes colleagues pause, use concrete types.

---

## Thinking Exercises

1. A colleague writes `func ToString[T any](v T) string { return fmt.Sprintf("%v", v) }`. What's wrong with this? What should they write instead?

2. You have `func SortUsers(users []User)` and `func SortProducts(products []Product)`. Should you create a generic `Sort[T any]`? What information do you need to decide?

3. A library exposes `type DB[T any] struct { ... }` with methods `Get(id string) (T, error)` and `Put(id string, v T) error`. Is this a good use of generics? Why or why not?

4. You're building an event system. Events can be `UserCreated`, `OrderPlaced`, `PaymentProcessed`. Should the event bus be generic? Design both versions and compare.

---

## Key Takeaways

| Signal | What to Use |
|--------|-------------|
| Same logic, different types, needs operators | Generics |
| Same behavior, different implementations | Interfaces |
| One specific type | Concrete type |
| Type-switching inside a generic function | You're doing it wrong |
| Business logic | Almost never generics |

> **Mantra: "Generics are for LIBRARIES, not APPLICATIONS. When in doubt, be concrete."**

---

Next: [Lesson 50: Strings, Bytes, and Runes — Go's Text Model](../phase-11-strings-io/lesson-50-strings-bytes-runes.md)
