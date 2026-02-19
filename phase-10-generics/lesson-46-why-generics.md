# Lesson 46: Why Generics Exist — The Problem of Code Duplication

## Concept Goal

By the end of this lesson, you should understand:
- What problem generics solve (and why Go survived 13 years without them)
- The cost of `interface{}` / `any` before generics
- How type parameters give you **type safety + code reuse** simultaneously
- The basic syntax of generic functions and types

---

## The Problem: Before Generics

Imagine you need a function that finds the minimum of two values.

### Without generics — the duplication trap:

```go
func MinInt(a, b int) int {
    if a < b {
        return a
    }
    return b
}

func MinFloat64(a, b float64) float64 {
    if a < b {
        return a
    }
    return b
}

func MinString(a, b string) string {
    if a < b {
        return a
    }
    return b
}
```

**Three identical functions** that differ only in their type signature. This violates DRY, but before Go 1.18 you had no choice.

### The `interface{}` escape hatch (bad):

```go
func Min(a, b interface{}) interface{} {
    // Problem 1: How do you compare interface{} values?
    // Problem 2: Caller must type-assert the result
    // Problem 3: No compile-time type safety
    // This doesn't actually work for comparison!
    panic("can't compare interface{} with <")
}
```

Using `interface{}` (now called `any`) throws away everything the compiler knows about your types. You lose:
- **Compile-time type checking** — bugs become runtime panics
- **IDE autocompletion** — the editor can't help you
- **Performance** — values get boxed into interface wrappers (heap allocation)
- **Readability** — the function signature tells you nothing

### JS Comparison

JavaScript never had this problem because it has no types:
```javascript
function min(a, b) { return a < b ? a : b; } // Works for anything
```

But that's also JavaScript's weakness — there's no way to say "this function only works with comparable things." Go wants BOTH flexibility AND safety.

---

## Go's Solution: Type Parameters

Generics let you write **one function** that works for **many types**, checked at **compile time**.

```go
func Min[T cmp.Ordered](a, b T) T {
    if a < b {
        return a
    }
    return b
}
```

Let's break down every piece:

### The Anatomy

```
func Min[T cmp.Ordered](a, b T) T {
         │  │            │      │
         │  │            │      └── Return type is also T
         │  │            └── Both parameters must be the SAME type T
         │  └── T must satisfy the cmp.Ordered constraint
         └── T is a type parameter (like a variable, but for types)
```

### How to read it

> "Min is a function that takes a type T (which must be orderable), accepts two values of that type, and returns one value of that type."

### Using it:

```go
import "cmp"

fmt.Println(Min[int](3, 5))         // 3
fmt.Println(Min[float64](2.7, 1.3)) // 1.3
fmt.Println(Min[string]("b", "a"))  // "a"

// Type inference — Go figures out T from the arguments:
fmt.Println(Min(3, 5))              // 3 — Go infers T = int
fmt.Println(Min(2.7, 1.3))         // 1.3 — Go infers T = float64
```

### What you CAN'T do:

```go
Min(3, 2.5)  // COMPILE ERROR: int and float64 are different types
             // T can only be ONE type at a time
```

This is the key insight: **T is a single concrete type per call site**. When you call `Min(3, 5)`, T becomes `int`. When you call `Min(2.7, 1.3)`, T becomes `float64`. But T can't be both.

---

## Type Inference — Go Figures It Out

You rarely need to write `[int]` explicitly. Go infers type parameters from arguments:

```go
// These are identical:
result := Min[int](3, 5)
result := Min(3, 5)       // Go infers T = int from the arguments
```

**When inference fails** (rare):

```go
// When there's no argument to infer from:
func Zero[T any]() T {
    var zero T
    return zero
}

// Must specify explicitly:
z := Zero[int]()      // 0
s := Zero[string]()   // ""
```

---

## Constraints — What T Can Do

A **constraint** defines what operations are allowed on T. Without constraints, T could be anything, and you couldn't do anything useful with it.

### The `any` constraint (= no constraint):

```go
func Print[T any](v T) {
    fmt.Println(v)  // Works — fmt.Println accepts any
}
```

`any` is an alias for `interface{}`. It means "T can be any type," but you can only do things that work for ALL types (like pass it to `fmt.Println`).

### The `comparable` constraint:

```go
func Contains[T comparable](slice []T, target T) bool {
    for _, v := range slice {
        if v == target {  // OK — comparable types support == and !=
            return true
        }
    }
    return false
}

Contains([]int{1, 2, 3}, 2)           // true
Contains([]string{"a", "b"}, "c")     // false
// Contains([][]int{{1}}, []int{1})   // COMPILE ERROR: slices aren't comparable
```

`comparable` means the type supports `==` and `!=`. This includes:
- All numeric types, strings, booleans
- Pointers, channels, interfaces
- Structs and arrays (if all fields/elements are comparable)
- NOT: slices, maps, functions

### The `cmp.Ordered` constraint:

```go
import "cmp"

// cmp.Ordered means the type supports <, <=, >, >=
// This includes all numeric types and strings
func Max[T cmp.Ordered](a, b T) T {
    if a > b {
        return a
    }
    return b
}
```

---

## Generic Types (Not Just Functions)

You can parameterize types too:

```go
// A stack that works with any type
type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(v T) {
    s.items = append(s.items, v)
}

func (s *Stack[T]) Pop() (T, bool) {
    if len(s.items) == 0 {
        var zero T
        return zero, false
    }
    v := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return v, true
}
```

Using it:

```go
intStack := Stack[int]{}
intStack.Push(1)
intStack.Push(2)
v, ok := intStack.Pop() // v = 2, ok = true

strStack := Stack[string]{}
strStack.Push("hello")
```

Note: **methods on generic types repeat the type parameter** but do NOT add new ones:

```go
func (s *Stack[T]) Push(v T) { ... }  // T comes from the type definition
// NOT:
// func (s *Stack[T]) Push[U any](v U) { ... }  // Can't add new type params to methods
```

---

## The Zero Value Pattern

Getting the zero value of a generic type:

```go
func Zero[T any]() T {
    var zero T  // Whatever the zero value of T is
    return zero
}

// Zero[int]()    → 0
// Zero[string]() → ""
// Zero[*int]()   → nil
// Zero[bool]()   → false
```

This is how you return a "nothing" value from a generic function when you need to signal failure alongside a `bool` or `error`.

---

## Mental Model: How Generics Work Internally

Go uses **monomorphization at compile time** (in most cases):

```
Source Code:           Compiled Code:
Min[int](3, 5)    →   Min_int(3, 5)
Min[string]("a")  →   Min_string("a")
```

The compiler generates specialized versions for each type you actually use. This means:
- **No runtime overhead** — it's as fast as hand-written type-specific functions
- **Binary size increases** — each specialization adds code
- **Compile time increases** — more code to generate

This is different from Java (type erasure, runtime overhead) and closer to C++ templates or Rust generics.

---

## Common Mistakes

### Mistake 1: Over-genericizing

```go
// BAD: This doesn't need generics
func Add[T int](a, b T) T { return a + b }

// GOOD: Just use int
func Add(a, b int) int { return a + b }
```

**Rule: Don't use generics if only one type makes sense.**

### Mistake 2: Using `any` when you need a constraint

```go
// BAD: Can't compare with <
func Min[T any](a, b T) T {
    if a < b { ... }  // COMPILE ERROR: any doesn't support <
}

// GOOD: Use the right constraint
func Min[T cmp.Ordered](a, b T) T { ... }
```

### Mistake 3: Thinking generics replace interfaces

```go
// Interfaces define BEHAVIOR (methods)
type Stringer interface {
    String() string
}

// Generics define TYPE FAMILIES (which types are allowed)
func Min[T cmp.Ordered](a, b T) T { ... }
```

Generics and interfaces are complementary, not competing. Use interfaces when you care about **what a type can do**. Use generics when you care about **which types are allowed**.

---

## When to Use Generics — The Decision Framework

```
Do I need to write the same logic for multiple types?
├── No → Don't use generics
└── Yes → Can I use an interface?
    ├── Yes, the types share METHOD behavior → Use an interface
    └── No, I need type-level operations (==, <, +) → Use generics

Am I writing a data structure (stack, queue, tree)?
├── Yes → Generics are usually the right choice
└── No → Think twice before reaching for generics
```

---

## Thinking Exercises

1. You have `func Reverse(s []int) []int` and `func Reverse(s []string) []string`. Write a single generic version. What constraint does T need?

2. Why can't you write `func Sum[T any](nums []T) T`? What constraint would T need?

3. You have a cache that stores string keys and values of any one type. Design the type signature using generics.

4. **Predict the output:**
```go
func Identity[T any](v T) T { return v }

var x interface{} = 42
result := Identity(x)
fmt.Printf("Type: %T, Value: %v\n", result, result)
```

---

## Key Takeaways

| Concept | What It Means |
|---------|---------------|
| `[T any]` | T can be any type |
| `[T comparable]` | T supports == and != |
| `[T cmp.Ordered]` | T supports <, <=, >, >= |
| Type inference | Go figures out T from arguments |
| Monomorphization | Compiler generates type-specific code |
| Zero value `var zero T` | Gets the zero value of any generic type |

> **Mantra: "Generics are for when the LOGIC is the same but the TYPES differ."**

---

Next: [Lesson 47: Type Constraints Deep Dive](./lesson-47-type-constraints.md)
