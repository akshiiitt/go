# Lesson 48: Generic Patterns in Practice — Data Structures & Functional Helpers

## Concept Goal

By the end of this lesson, you should understand:
- How to build real generic data structures (Set, OrderedMap, Linked List)
- Functional helpers: Map, Filter, Reduce, GroupBy
- The iterator pattern with generics (Go 1.23+ range-over-func)
- Generic constructors and option patterns

---

## Generic Data Structures

### Pattern 1: Generic Set

A Set is the most common missing data structure in Go. Before generics, you wrote `map[string]struct{}` everywhere.

```go
type Set[T comparable] struct {
    items map[T]struct{}
}

func NewSet[T comparable](values ...T) Set[T] {
    s := Set[T]{items: make(map[T]struct{}, len(values))}
    for _, v := range values {
        s.items[v] = struct{}{}
    }
    return s
}

func (s Set[T]) Add(v T) {
    s.items[v] = struct{}{}
}

func (s Set[T]) Contains(v T) bool {
    _, ok := s.items[v]
    return ok
}

func (s Set[T]) Remove(v T) {
    delete(s.items, v)
}

func (s Set[T]) Len() int {
    return len(s.items)
}

func (s Set[T]) Values() []T {
    result := make([]T, 0, len(s.items))
    for k := range s.items {
        result = append(result, k)
    }
    return result
}
```

Usage:
```go
ids := NewSet(1, 2, 3, 4, 5)
ids.Add(6)
ids.Contains(3) // true
ids.Remove(2)
ids.Len()       // 5

tags := NewSet("go", "rust", "python")
tags.Contains("go") // true
```

**Why `comparable`?** Map keys must support `==`. If you used `any`, you couldn't use T as a map key.

**Why `struct{}`?** A `struct{}` takes zero bytes of memory. Using `map[T]bool` works too but wastes 1 byte per entry.

### Wait — Value Receiver on a Map?

Notice `Add`, `Remove`, and `Contains` use value receivers `(s Set[T])`, not pointer receivers. This works because `Set[T]` contains a map, and maps are reference types — the value receiver holds a copy of the map header, which still points to the same underlying hash table. This is the same pattern as the standard library's `http.Header` type.

If `Set` used a slice internally, you'd need pointer receivers.

---

### Pattern 2: Generic Pair / Tuple

Go has no tuples. Generics let you build them:

```go
type Pair[A, B any] struct {
    First  A
    Second B
}

func MakePair[A, B any](a A, b B) Pair[A, B] {
    return Pair[A, B]{First: a, Second: b}
}

// Usage
p := MakePair("name", 42)
fmt.Println(p.First)  // "name"
fmt.Println(p.Second) // 42
```

Useful for returning two related values from generic utility functions.

---

### Pattern 3: Generic Linked List

```go
type Node[T any] struct {
    Value T
    Next  *Node[T]
}

type LinkedList[T any] struct {
    Head *Node[T]
    size int
}

func (ll *LinkedList[T]) Prepend(v T) {
    ll.Head = &Node[T]{Value: v, Next: ll.Head}
    ll.size++
}

func (ll *LinkedList[T]) Len() int {
    return ll.size
}

func (ll *LinkedList[T]) ToSlice() []T {
    result := make([]T, 0, ll.size)
    for n := ll.Head; n != nil; n = n.Next {
        result = append(result, n.Value)
    }
    return result
}
```

Note: pointer receivers are required here because `Prepend` modifies the struct itself (`ll.Head`).

---

## Functional Helpers

These are the functions JavaScript developers reach for instinctively. Go's standard library now has some (`slices.SortFunc`, etc.), but Map/Filter/Reduce are still not in stdlib.

### Map — Transform Each Element

```go
func Map[T, U any](s []T, f func(T) U) []U {
    result := make([]U, len(s))
    for i, v := range s {
        result[i] = f(v)
    }
    return result
}

// Usage
names := Map([]int{1, 2, 3}, strconv.Itoa)         // ["1", "2", "3"]
lengths := Map([]string{"go", "rust"}, func(s string) int {
    return len(s)
})  // [2, 4]
```

### Filter — Keep Matching Elements

```go
func Filter[T any](s []T, pred func(T) bool) []T {
    var result []T
    for _, v := range s {
        if pred(v) {
            result = append(result, v)
        }
    }
    return result
}

// Usage
evens := Filter([]int{1, 2, 3, 4, 5}, func(n int) bool {
    return n%2 == 0
})  // [2, 4]
```

### Reduce — Accumulate to a Single Value

```go
func Reduce[T, U any](s []T, init U, f func(U, T) U) U {
    acc := init
    for _, v := range s {
        acc = f(acc, v)
    }
    return acc
}

// Usage
sum := Reduce([]int{1, 2, 3, 4}, 0, func(acc, n int) int {
    return acc + n
})  // 10

csv := Reduce([]string{"a", "b", "c"}, "", func(acc, s string) string {
    if acc == "" {
        return s
    }
    return acc + "," + s
})  // "a,b,c"
```

### GroupBy — Group Elements by Key

```go
func GroupBy[T any, K comparable](s []T, key func(T) K) map[K][]T {
    result := make(map[K][]T)
    for _, v := range s {
        k := key(v)
        result[k] = append(result[k], v)
    }
    return result
}

// Usage
type Person struct {
    Name string
    City string
}

people := []Person{
    {"Alice", "NYC"}, {"Bob", "SF"}, {"Carol", "NYC"},
}

byCity := GroupBy(people, func(p Person) string { return p.City })
// map["NYC":[{Alice NYC} {Carol NYC}] "SF":[{Bob SF}]]
```

---

## JS Comparison

```javascript
// JavaScript — built into Array.prototype
[1,2,3].map(n => n * 2)
[1,2,3].filter(n => n > 1)
[1,2,3].reduce((acc, n) => acc + n, 0)
```

```go
// Go — standalone generic functions
Map([]int{1,2,3}, func(n int) int { return n * 2 })
Filter([]int{1,2,3}, func(n int) bool { return n > 1 })
Reduce([]int{1,2,3}, 0, func(acc, n int) int { return acc + n })
```

The Go versions are more verbose but type-safe. The compiler catches mismatched types that JavaScript would silently coerce.

**Should you use these?** The Go community is divided. Many prefer explicit `for` loops because they're clearer and avoid the allocation overhead of creating new slices. Use these when the functional style genuinely improves readability — don't force it.

---

## Range-Over-Func Iterators (Go 1.23+)

Go 1.23 introduced a powerful pattern: functions that work with `range`. This lets you iterate over custom data structures like built-in types.

### The Iterator Function Signatures

```go
// Yields values (like range over a slice yields indices)
func(yield func(V) bool)

// Yields key-value pairs (like range over a map)
func(yield func(K, V) bool)
```

### Example: Iterate Over a Set

```go
func (s Set[T]) All() iter.Seq[T] {
    return func(yield func(T) bool) {
        for k := range s.items {
            if !yield(k) {
                return
            }
        }
    }
}

// Usage — works with range!
ids := NewSet(1, 2, 3)
for id := range ids.All() {
    fmt.Println(id)
}
```

### Example: Generate a Range of Numbers

```go
func Range[T cmp.Ordered](start, end T) iter.Seq[T] {
    return func(yield func(T) bool) {
        for v := start; v < end; v++ {
            if !yield(v) {
                return
            }
        }
    }
}

for n := range Range(0, 5) {
    fmt.Println(n) // 0, 1, 2, 3, 4
}
```

### Why Check `yield`'s Return?

When the caller `break`s out of the loop, `yield` returns `false`. If you don't check it, the iterator keeps running wastefully. Always check.

---

## Generic Constructor Pattern

Avoid requiring users to know the internal structure:

```go
type Cache[K comparable, V any] struct {
    data   map[K]V
    maxAge time.Duration
}

// The constructor handles initialization
func NewCache[K comparable, V any](maxAge time.Duration) *Cache[K, V] {
    return &Cache[K, V]{
        data:   make(map[K]V),
        maxAge: maxAge,
    }
}

func (c *Cache[K, V]) Set(key K, val V) {
    c.data[key] = val
}

func (c *Cache[K, V]) Get(key K) (V, bool) {
    v, ok := c.data[key]
    return v, ok
}

// Usage
cache := NewCache[string, int](5 * time.Minute)
cache.Set("hits", 42)
```

**Why a pointer receiver here?** `Cache` uses a map AND has state (`maxAge`) that logically belongs together. Returning a pointer from the constructor makes it clear that the caller gets a shared reference, and pointer receivers keep the API consistent.

---

## Generic Functional Options

```go
type Option[T any] func(*T)

func WithField[T any, V any](setter func(*T, V), val V) Option[T] {
    return func(t *T) {
        setter(t, val)
    }
}
```

But in practice, this gets unwieldy. The community convention is still **non-generic functional options** for configuration:

```go
type ServerOption func(*Server)

func WithPort(port int) ServerOption {
    return func(s *Server) { s.port = port }
}
```

**Lesson: Don't genericize for the sake of it.** When concrete types are clearer, use them.

---

## Thinking Exercises

1. Add a `Union(other Set[T]) Set[T]` method and an `Intersection(other Set[T]) Set[T]` method to the Set type. What makes this possible?

2. Write a generic `Unique[T comparable](s []T) []T` that returns a slice with duplicates removed, preserving order.

3. The `Map` function allocates a new slice. Write a `MapInPlace[T any](s []T, f func(T) T)` that transforms elements without allocation. Why does this require `T → T` instead of `T → U`?

4. Why doesn't Go's standard library include `Map`, `Filter`, and `Reduce`? Research the Go team's reasoning.

---

## Key Takeaways

| Pattern | When to Use |
|---------|-------------|
| Generic Set | Need uniqueness with any comparable type |
| Map/Filter/Reduce | Functional transforms, but prefer `for` loops when simpler |
| Iterator (range-over-func) | Custom data structures that should feel built-in |
| Generic constructor | Hide internal initialization complexity |

> **Mantra: "Write generic code when you have THREE concrete use cases, not before."**

---

Next: [Lesson 49: When NOT to Use Generics](./lesson-49-when-not-generics.md)
