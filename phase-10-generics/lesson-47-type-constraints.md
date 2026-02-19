# Lesson 47: Type Constraints Deep Dive — Building Your Own

## Concept Goal

By the end of this lesson, you should understand:
- How constraints are just interfaces (with a twist)
- Type sets — the foundation of constraints
- The `~` (tilde) operator for underlying types
- Union types in constraints
- Building custom constraints from scratch
- The standard library constraints (`cmp`, `slices`, `maps`)

---

## The Key Insight: Constraints ARE Interfaces

In Go, every constraint is an interface. But constraints can contain something regular interfaces can't: **type elements**.

### Regular interface (behavior-based):
```go
type Stringer interface {
    String() string  // Method element — defines required behavior
}
```

### Constraint interface (type-based):
```go
type Signed interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64  // Type element — defines allowed types
}
```

### Both combined:
```go
type SignedStringer interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64
    String() string  // Must ALSO have this method
}
```

---

## Type Sets — The Mental Model

Every interface defines a **set of types** that satisfy it:

```
any         → {every type in the universe}
comparable  → {int, string, bool, float64, structs-with-comparable-fields, ...}
Stringer    → {any type with a String() string method}
int | string → {int, string} — exactly two types
~int        → {int, MyInt, YourInt, ...} — int and all types with int as underlying type
```

A type parameter `T` can only be instantiated with types that are **in the constraint's type set**.

---

## The `~` Tilde Operator — Underlying Types

This is where Go generics get powerful. Consider:

```go
type Celsius float64
type Fahrenheit float64
type Meters float64
```

All three have `float64` as their **underlying type**. The `~` operator matches the underlying type:

```go
// Without tilde — ONLY accepts float64 literal
type ExactFloat interface {
    float64
}

// With tilde — accepts float64 AND any type whose underlying type is float64
type ApproxFloat interface {
    ~float64
}
```

```go
type Celsius float64

func Double[T ~float64](v T) T {
    return v * 2
}

var temp Celsius = 100
result := Double(temp)  // Works! Celsius has underlying type float64
// result is Celsius(200), NOT float64(200) — the type is preserved!
```

Without `~`, you'd get:
```go
func Double[T float64](v T) T { return v * 2 }
Double(temp)  // COMPILE ERROR: Celsius is not float64
```

**Rule: Almost always use `~` in type constraints.** Without it, named types (which are extremely common in Go) won't match.

---

## Union Types — The `|` Operator

Combine multiple types with `|`:

```go
type Number interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
    ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 |
    ~float32 | ~float64
}

func Sum[T Number](nums []T) T {
    var total T
    for _, n := range nums {
        total += n  // + is valid because all types in Number support it
    }
    return total
}
```

The union `A | B | C` means: "T can be any type whose underlying type is A, B, or C."

### What operations are allowed?

Only operations that ALL types in the union support:

```go
type IntOrString interface {
    ~int | ~string
}

func Broken[T IntOrString](a, b T) T {
    return a + b  // OK — both int and string support +
}

func AlsoBroken[T IntOrString](a, b T) T {
    return a - b  // COMPILE ERROR — string doesn't support -
}
```

---

## Building Custom Constraints

### Example 1: A numeric constraint

```go
type Numeric interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
    ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 |
    ~float32 | ~float64
}

func Abs[T Numeric](v T) T {
    if v < 0 {
        return -v
    }
    return v
}
```

Wait — this fails for unsigned types (they can't be negative). Go catches this? Actually no — it compiles because the `<` and unary `-` operations are valid for all listed types syntactically. But unsigned types will never trigger the `< 0` branch, which is fine.

### Example 2: Constraint with methods

```go
type Validator interface {
    comparable
    Validate() error
}

func ValidateAll[T Validator](items []T) error {
    seen := make(map[T]bool)  // OK — T is comparable, so usable as map key
    for _, item := range items {
        if seen[item] {
            continue
        }
        seen[item] = true
        if err := item.Validate(); err != nil {
            return err
        }
    }
    return nil
}
```

### Example 3: Composing constraints

```go
type Ordered interface {
    ~int | ~float64 | ~string
}

type OrderedAndStringable interface {
    Ordered
    fmt.Stringer  // Must also have String() string
}
```

---

## The Standard Library Constraints

### `cmp` package (Go 1.21+)

```go
import "cmp"

// cmp.Ordered — all types that support < > <= >=
// Equivalent to: ~int | ~int8 | ... | ~float32 | ~float64 | ~string
func cmp.Compare[T cmp.Ordered](x, y T) int  // Returns -1, 0, or +1
func cmp.Less[T cmp.Ordered](x, y T) bool
func cmp.Or[T comparable](vals ...T) T        // Returns first non-zero value
```

### `slices` package (Go 1.21+)

```go
import "slices"

slices.Sort([]int{3, 1, 2})                    // [1, 2, 3]
slices.SortFunc(people, func(a, b Person) int { // Custom sort
    return cmp.Compare(a.Age, b.Age)
})
slices.Contains([]string{"a", "b"}, "a")        // true
slices.Index([]int{10, 20, 30}, 20)             // 1
slices.Reverse([]int{1, 2, 3})                  // [3, 2, 1]
slices.Compact([]int{1, 1, 2, 2, 3})           // [1, 2, 3]
idx, found := slices.BinarySearch(sorted, 42)   // Binary search
slices.Max([]int{3, 1, 2})                      // 3
slices.Min([]int{3, 1, 2})                      // 1
```

### `maps` package (Go 1.21+)

```go
import "maps"

keys := maps.Keys(m)       // Returns iterator over keys
vals := maps.Values(m)     // Returns iterator over values
maps.Clone(m)               // Shallow copy
maps.Copy(dst, src)         // Copy all entries from src to dst
maps.DeleteFunc(m, func(k string, v int) bool {
    return v < 0            // Delete entries where value is negative
})
maps.Equal(m1, m2)          // Deep equality check
```

These packages **replaced dozens of hand-written utility functions** that every Go project used to have. They're generic under the hood.

---

## Constraint Limitations — What You Can't Do

### 1. No type elements in regular function parameters

```go
// This is a CONSTRAINT — only usable with type parameters:
type MyConstraint interface {
    ~int | ~string
}

// You CANNOT use it as a regular type:
func Broken(v MyConstraint) { }  // COMPILE ERROR if MyConstraint has type elements

// You CAN use it as a constraint:
func Works[T MyConstraint](v T) { }  // OK
```

Interfaces with type elements (`|`, `~`) can ONLY be used as constraints, not as regular variable types.

### 2. No method type parameters

```go
type Container[T any] struct { items []T }

// Can't add NEW type parameters to methods:
func (c *Container[T]) Convert[U any](f func(T) U) []U { }  // COMPILE ERROR

// Workaround: use a top-level function
func Convert[T, U any](c *Container[T], f func(T) U) []U {
    result := make([]U, len(c.items))
    for i, item := range c.items {
        result[i] = f(item)
    }
    return result
}
```

### 3. No type assertions on type parameters

```go
func Bad[T any](v T) {
    s, ok := v.(string)  // COMPILE ERROR: can't type-assert on T
    // Workaround: convert to any first
    s, ok := any(v).(string)  // OK
}
```

---

## Multiple Type Parameters

Functions and types can have multiple type parameters:

```go
// Map a slice of T to a slice of U
func Map[T, U any](slice []T, f func(T) U) []U {
    result := make([]U, len(slice))
    for i, v := range slice {
        result[i] = f(v)
    }
    return result
}

names := Map([]int{1, 2, 3}, strconv.Itoa)  // ["1", "2", "3"]

// Generic key-value pair
type Pair[K comparable, V any] struct {
    Key   K
    Value V
}

p := Pair[string, int]{Key: "age", Value: 30}
```

---

## Real-World Pattern: Generic Result Type

```go
type Result[T any] struct {
    Value T
    Err   error
}

func NewResult[T any](v T, err error) Result[T] {
    return Result[T]{Value: v, Err: err}
}

func (r Result[T]) Unwrap() (T, error) {
    return r.Value, r.Err
}

// Usage
result := NewResult(strconv.Atoi("42"))
if result.Err != nil {
    log.Fatal(result.Err)
}
fmt.Println(result.Value) // 42
```

---

## Common Mistakes

### Mistake 1: Forgetting `~` in constraints

```go
type UserID int64

// BAD — UserID won't match
type IDConstraint interface { int64 }

// GOOD — UserID matches because its underlying type is int64
type IDConstraint interface { ~int64 }
```

### Mistake 2: Constraint too broad

```go
// BAD — any allows types you can't actually use
func SortSlice[T any](s []T) { sort.Slice(...) }

// GOOD — require what you need
func SortSlice[T cmp.Ordered](s []T) { slices.Sort(s) }
```

### Mistake 3: Generics where a simple interface works

```go
// BAD — unnecessary generics
func PrintAll[T fmt.Stringer](items []T) {
    for _, item := range items {
        fmt.Println(item.String())
    }
}

// GOOD — interface is simpler and more flexible
func PrintAll(items []fmt.Stringer) {
    for _, item := range items {
        fmt.Println(item.String())
    }
}
```

The interface version accepts a mixed slice of different types. The generic version requires all elements to be the same type. Choose based on what you actually need.

---

## Thinking Exercises

1. Write a constraint `Stringish` that accepts `string`, `[]byte`, and any named type with underlying type `string`.

2. Why does this fail? `type Addable interface { ~int | ~string | ~[]byte }` used in `func Add[T Addable](a, b T) T { return a + b }`

3. Design a generic `Set[T]` type. What constraint does T need? Implement `Add`, `Contains`, `Remove`.

4. When would you use `Map[T, U any]([]T, func(T) U) []U` vs `Map([]any, func(any) any) []any`?

---

## Key Takeaways

| Concept | Meaning |
|---------|---------|
| `~int` | int and all named types with underlying type int |
| `A \| B` | Union — T can be A or B |
| Interface + type elements | Can only be used as constraints |
| `slices`, `maps`, `cmp` | Standard library generic packages |
| Multiple type params `[T, U]` | Functions/types can have several type parameters |

> **Mantra: "Constraints define the CONTRACT. The tilde (`~`) keeps your doors open for named types."**

---

Next: [Lesson 48: Generic Data Structures](./lesson-48-generic-data-structures.md)
