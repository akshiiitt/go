# Lesson 8: Control Flow — if, for, switch (Go Style)

## Concept Goal

By the end of this lesson, you should understand:
- Go's no-parentheses, yes-braces style
- Why Go only has `for` (no while, do-while)
- The powerful `switch` statement
- Go-specific control flow idioms

---

## The Go Style: No Parentheses, Yes Braces

In JavaScript:

```javascript
if (x > 0) {
    console.log("positive");
}
```

In Go:

```go
if x > 0 {
    fmt.Println("positive")
}
```

**Rule:** No parentheses around the condition, but braces are **mandatory**.

```go
if x > 0            // ✗ ERROR: missing braces
    fmt.Println("x")

if (x > 0) {        // Works, but unidiomatic
    fmt.Println("x")
}

if x > 0 {          // ✓ Correct Go style
    fmt.Println("x")
}
```

---

## The `if` Statement

### Basic Form

```go
if condition {
    // code
}
```

### With `else`

```go
if condition {
    // if branch
} else {
    // else branch
}
```

### With `else if`

```go
if x < 0 {
    fmt.Println("negative")
} else if x == 0 {
    fmt.Println("zero")
} else {
    fmt.Println("positive")
}
```

### Go-Specific: Initialization Statement

Go allows an initialization statement before the condition:

```go
if err := doSomething(); err != nil {
    return err
}
// Note: err is not accessible here!
```

This is a powerful idiom for error handling. The variable is scoped to the if-else block.

**JavaScript equivalent (doesn't exist):**

```javascript
// No equivalent syntax in JavaScript
// You'd have to write:
const err = doSomething();
if (err !== null) {
    return err;
}
// err is still accessible here
```

### Scoping with Initialization

```go
if val, ok := myMap[key]; ok {
    fmt.Println("Found:", val)
} else {
    fmt.Println("Not found")
}
// val and ok are NOT accessible here
```

This keeps variables tightly scoped to where they're used.

---

## No Truthy/Falsy Values

JavaScript has truthy and falsy:

```javascript
if ("hello") { }  // truthy, runs
if (0) { }        // falsy, doesn't run
if ([]) { }       // truthy (empty array is truthy!)
if (null) { }     // falsy
```

Go requires explicit booleans:

```go
if "hello" { }    // ✗ ERROR: string is not bool
if 0 { }          // ✗ ERROR: int is not bool
if slice != nil { } // ✓ Must be explicit
```

Conversion from other types to bool:

```go
// Check string is not empty
if s != "" {
    fmt.Println("Has value")
}

// Check slice is not empty
if len(slice) > 0 {
    fmt.Println("Has elements")
}

// Check error exists
if err != nil {
    return err
}
```

---

## The `for` Loop: Go's Only Loop

Go has only `for`. No `while`, no `do-while`.

### Classic C-Style for

```go
for i := 0; i < 10; i++ {
    fmt.Println(i)
}
```

### While-Style (condition only)

```go
for condition {
    // runs while condition is true
}

// Example:
count := 0
for count < 5 {
    fmt.Println(count)
    count++
}
```

### Infinite Loop

```go
for {
    // runs forever until break or return
}

// Common pattern:
for {
    data, err := readData()
    if err == io.EOF {
        break
    }
    process(data)
}
```

### Iterating with `range`

```go
// Slice
nums := []int{1, 2, 3}
for index, value := range nums {
    fmt.Printf("Index %d: Value %d\n", index, value)
}

// Map
m := map[string]int{"a": 1, "b": 2}
for key, value := range m {
    fmt.Printf("Key %s: Value %d\n", key, value)
}

// String (iterates over runes, not bytes!)
for index, char := range "Hello" {
    fmt.Printf("Index %d: Char %c\n", index, char)
}

// Channel
for msg := range ch {
    fmt.Println(msg)
}
```

### Range over Integers (Go 1.22+)

Since Go 1.22, you can range over an integer to repeat N times:

```go
// Repeat 5 times
for i := range 5 {
    fmt.Println(i)  // 0, 1, 2, 3, 4
}

// Before Go 1.22, you had to write:
for i := 0; i < 5; i++ {
    fmt.Println(i)
}
```

### Range over Functions / Iterators (Go 1.23+)

This is the **biggest language change since generics**. Since Go 1.23, `range` can iterate over a function that follows the iterator pattern. This lets you write custom iterators for your own types.

A range-able function has the signature:
- `func(yield func() bool)` — just iteration, no values
- `func(yield func(V) bool)` — one value per iteration (like `iter.Seq[V]`)
- `func(yield func(K, V) bool)` — key + value per iteration (like `iter.Seq2[K, V]`)

The `yield` function is what your code calls for each item. If the consumer does a `break`, `yield` returns `false`, and you stop.

```go
import "iter"

// Custom iterator: yields numbers from start to end
func Range(start, end int) iter.Seq[int] {
    return func(yield func(int) bool) {
        for i := start; i < end; i++ {
            if !yield(i) {
                return  // Consumer broke out of loop
            }
        }
    }
}

// Use it exactly like any other range
for v := range Range(1, 6) {
    fmt.Println(v)  // 1 2 3 4 5
}
```

The standard library now uses this pattern everywhere. The `slices`, `maps`, and `strings` packages all have functions that return iterators:

```go
import (
    "slices"
    "maps"
)

nums := []int{1, 2, 3, 4, 5}

// slices.Values returns iter.Seq[V]
for v := range slices.Values(nums) {
    fmt.Println(v)
}

// slices.All returns iter.Seq2[int, V] (index, value)
for i, v := range slices.All(nums) {
    fmt.Printf("[%d]=%d\n", i, v)
}

m := map[string]int{"a": 1, "b": 2}

// maps.Keys returns iter.Seq[K]
for k := range maps.Keys(m) {
    fmt.Println(k)
}

// Collect an iterator back into a slice
doubled := slices.Collect(func(yield func(int) bool) {
    for _, v := range nums {
        if !yield(v * 2) {
            return
        }
    }
})
fmt.Println(doubled)  // [2 4 6 8 10]
```

**Why this matters:** Before 1.23, if you had a custom data structure (like a tree or linked list), you couldn't use `for range` on it. You had to call a method, or accept a callback, or copy everything to a slice. Now you can make any type range-able with a standard pattern.

### Ignoring Index or Value

```go
// Ignore index
for _, value := range slice {
    fmt.Println(value)
}

// Ignore value (just need to count iterations)
for index := range slice {
    fmt.Println("Index:", index)
}

// Ignore both (just iterate n times)
for range slice {
    doSomething()
}
```

---

## Loop Control: `break` and `continue`

### `break`: Exit the Loop

```go
for i := 0; i < 10; i++ {
    if i == 5 {
        break  // Exit immediately
    }
    fmt.Println(i)
}
// Prints: 0 1 2 3 4
```

### `continue`: Skip to Next Iteration

```go
for i := 0; i < 10; i++ {
    if i%2 == 0 {
        continue  // Skip even numbers
    }
    fmt.Println(i)
}
// Prints: 1 3 5 7 9
```

### Labels for Nested Loops

```go
outer:
for i := 0; i < 3; i++ {
    for j := 0; j < 3; j++ {
        if i == 1 && j == 1 {
            break outer  // Breaks OUT of both loops
        }
        fmt.Printf("(%d, %d) ", i, j)
    }
}
// Output: (0, 0) (0, 1) (0, 2) (1, 0)
```

---

## The `switch` Statement

### Basic Switch

```go
switch day {
case "Monday":
    fmt.Println("Start of week")
case "Friday":
    fmt.Println("Almost weekend")
case "Saturday", "Sunday":  // Multiple values
    fmt.Println("Weekend!")
default:
    fmt.Println("Midweek")
}
```

### No `break` Needed!

In JavaScript/C, you need `break` to prevent fall-through:

```javascript
switch (day) {
    case "Monday":
        console.log("Start of week");
        break;  // Required!
    case "Friday":
        console.log("Almost weekend");
        break;  // Required!
}
```

In Go, cases don't fall through by default:

```go
switch day {
case "Monday":
    fmt.Println("Start of week")
    // No break needed — stops here automatically
case "Friday":
    fmt.Println("Almost weekend")
}
```

### Explicit Fall-Through with `fallthrough`

```go
switch num {
case 1:
    fmt.Println("One")
    fallthrough  // Continues to next case
case 2:
    fmt.Println("Two")
    // This prints for both 1 and 2
}
```

`fallthrough` is rare in idiomatic Go.

### Switch with No Expression (Like if-else chain)

```go
switch {
case hour < 12:
    fmt.Println("Morning")
case hour < 17:
    fmt.Println("Afternoon")
case hour < 21:
    fmt.Println("Evening")
default:
    fmt.Println("Night")
}
```

This is often cleaner than a chain of `if/else if/else`.

### Switch with Initialization

```go
switch day := time.Now().Weekday(); day {
case time.Saturday, time.Sunday:
    fmt.Println("Weekend!")
default:
    fmt.Println("Weekday:", day)
}
// day is not accessible here
```

### Type Switch

For interfaces, you can switch on the underlying type:

```go
func describe(i interface{}) {
    switch v := i.(type) {
    case int:
        fmt.Printf("Integer: %d\n", v)
    case string:
        fmt.Printf("String: %s\n", v)
    case bool:
        fmt.Printf("Boolean: %t\n", v)
    default:
        fmt.Printf("Unknown type: %T\n", v)
    }
}

describe(42)       // Integer: 42
describe("hello")  // String: hello
describe(true)     // Boolean: true
```

---

## JavaScript Comparison Summary

| Concept | JavaScript | Go |
|---------|------------|-----|
| Parentheses | Required | Not used |
| Braces | Optional for single statement | Always required |
| Truthy/Falsy | Yes | No — explicit bool only |
| `while` loop | Yes | No — use `for` |
| `do-while` loop | Yes | No — use `for` |
| Switch fall-through | Default behavior | Explicit with `fallthrough` |
| Switch expressions | Limited | Can switch on anything comparable |

---

## Idiomatic Patterns

### Early Return

Instead of deep nesting:

```go
// Bad
func process(data []byte) error {
    if data != nil {
        if len(data) > 0 {
            if isValid(data) {
                // do work
                return nil
            } else {
                return errors.New("invalid")
            }
        } else {
            return errors.New("empty")
        }
    } else {
        return errors.New("nil")
    }
}

// Good — guard clauses with early returns
func process(data []byte) error {
    if data == nil {
        return errors.New("nil")
    }
    if len(data) == 0 {
        return errors.New("empty")
    }
    if !isValid(data) {
        return errors.New("invalid")
    }
    
    // do work
    return nil
}
```

### Comma-OK Idiom

```go
// Map access
if value, ok := myMap[key]; ok {
    fmt.Println("Found:", value)
}

// Type assertion
if str, ok := i.(string); ok {
    fmt.Println("It's a string:", str)
}

// Channel receive
if value, ok := <-ch; ok {
    fmt.Println("Received:", value)
} else {
    fmt.Println("Channel closed")
}
```

### Error Handling (The Go Way)

```go
result, err := doSomething()
if err != nil {
    return err
}
// continue with result
```

This pattern will repeat hundreds of times in Go code. Accept it.

---

## Common Mistake: Assignment vs Comparison

```go
if x = 5 {  // ✗ ERROR: assignment, not comparison
    // ...
}

if x == 5 {  // ✓ Correct
    // ...
}
```

Go's compiler catches this because `x = 5` doesn't produce a bool.

---

## Common Mistake: Expecting Ternary Operator

```go
// JavaScript
const status = age >= 18 ? "adult" : "minor";

// Go — no ternary!
var status string
if age >= 18 {
    status = "adult"
} else {
    status = "minor"
}
```

---

## Common Mistake: Range Gives Copies

```go
items := []Item{{Name: "A"}, {Name: "B"}}

for _, item := range items {
    item.Name = "X"  // Modifies the COPY, not the original!
}

fmt.Println(items[0].Name)  // Still "A"

// Fix: Use index
for i := range items {
    items[i].Name = "X"  // Modifies original
}
```

---

## The Loop Variable Capture Bug (Pre Go 1.22 — Critical Historical Knowledge)

This was one of the most famous Go bugs for a decade. You **will** encounter this in older code and older tutorials.

### The Old Behavior (Go < 1.22)

Before Go 1.22, all iterations of a `for` loop **shared the same loop variable**. This caused a nasty bug with closures:

```go
// GO BEFORE 1.22 — BUG
funcs := make([]func(), 3)
for i := 0; i < 3; i++ {
    funcs[i] = func() {
        fmt.Println(i)  // All closures capture the SAME variable i
    }
}
for _, f := range funcs {
    f()  // Prints: 3 3 3  (not 0 1 2!)
}
```

Why? Because the closures capture the *variable* `i` (a reference), not its value at the time of creation. By the time the closures run, `i` has already been incremented to 3 and the loop ended.

The old fix was to explicitly copy:

```go
// Old fix — create a new variable per iteration
for i := 0; i < 3; i++ {
    i := i  // Shadow the loop variable with a per-iteration copy
    funcs[i] = func() {
        fmt.Println(i)  // Now captures per-iteration copy
    }
}
// OR pass as parameter:
for i := 0; i < 3; i++ {
    funcs[i] = func(n int) func() {
        return func() { fmt.Println(n) }
    }(i)
}
```

### The New Behavior (Go 1.22+)

Since Go 1.22, **each iteration creates a new loop variable**. The closure capture bug is fixed automatically:

```go
// GO 1.22+ — FIXED
funcs := make([]func(), 3)
for i := 0; i < 3; i++ {
    funcs[i] = func() {
        fmt.Println(i)  // Each closure captures its own copy of i
    }
}
for _, f := range funcs {
    f()  // Prints: 0 1 2  (correct!)
}
```

**What you need to know:**
- If you see the `i := i` trick in code, it was written for Go < 1.22
- If you're on Go 1.22+, you don't need that trick — but it doesn't hurt either
- Your `go.mod` file's `go` directive controls which behavior you get

```
module myapp
go 1.22    // Gets per-iteration variable semantics
```

---

## The `goto` Statement

Go has `goto`, but it's very rarely used. You'll mainly see it in generated code or highly performance-critical code.

```go
func main() {
    i := 0
loop:
    if i < 5 {
        fmt.Println(i)
        i++
        goto loop  // Jump to the label
    }
}
```

**Rules for `goto`:**
- Cannot jump over variable declarations
- Cannot jump into a block from outside it
- Only jumps within the same function

**When to use it:** Almost never. Use `for` loops instead. The main legitimate use is breaking out of deeply nested error-handling code when performance matters (rare).

---

## Thinking Exercise

What does this print?

```go
func main() {
    nums := []int{1, 2, 3}
    
    for i, v := range nums {
        nums[i] = v * 2
    }
    
    for _, v := range nums {
        fmt.Print(v, " ")
    }
}
```

---

## Answer

```
2 4 6
```

Using the index to modify works. The loop variable `v` is a copy, but accessing `nums[i]` directly modifies the original slice.

---

## Key Takeaways

1. **No parentheses, mandatory braces**
2. **`for` is the only loop** — use it for all iteration patterns
3. **`range` iterates over collections** — returns index and value
4. **Switch doesn't fall through** — use `fallthrough` if needed
5. **Expression-less switch** replaces if-else chains
6. **Use early returns** to avoid deep nesting
7. **Explicit booleans only** — no truthy/falsy

---

## Phase 1 Complete!

You've finished **Core Language Foundations**.

You now understand:
- ✅ Program structure and compilation
- ✅ Values, types, and memory model
- ✅ Variable declarations
- ✅ Zero values
- ✅ Control flow

**Phase 2: Data Modeling the Go Way** begins with:
- Lesson 9: Arrays vs Slices (Deep Dive)

---

**When you're ready, say "continue" to begin Phase 2 — Lesson 9.**
