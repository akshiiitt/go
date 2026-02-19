# Lesson 6: Variables — `var` vs `:=`

## Concept Goal

By the end of this lesson, you should understand:
- The two ways to declare variables in Go
- When to use `var` vs `:=`
- Go's type inference system
- Common declaration patterns

---

## Two Ways to Declare

### The `var` Keyword

```go
var name string = "Alice"
var age int = 30
var active bool = true
```

### Short Declaration (`:=`)

```go
name := "Alice"
age := 30
active := true
```

Both create the same variables. So what's the difference?

---

## Understanding Each Approach

### `var`: Explicit Declaration

```go
// Full form: var name type = value
var count int = 10

// Type inference: var name = value (type inferred from value)
var count = 10    // count is int

// Zero value initialization: var name type
var count int     // count is 0

// Grouped declarations
var (
    name   string
    age    int
    active bool
)
```

### `:=`: Short Declaration (Inside Functions Only)

```go
func main() {
    // Type is always inferred from the right side
    count := 10   // count is int
    name := "Go"  // name is string
    
    // Multiple declarations
    x, y := 10, 20
    
    // Mix new and existing (at least one must be new)
    x, z := 5, 30  // x is reassigned, z is new
}
```

---

## The Key Rule

> **`:=` can only be used inside functions.**

```go
package main

// Package level: must use var
var GlobalConfig = "default"  // ✓
// GlobalConfig := "default"  // ✗ ERROR

func main() {
    // Inside function: both work
    var x = 10   // ✓
    y := 20      // ✓ (preferred for brevity)
}
```

---

## When to Use Which

### Use `var` When:

**1. Declaring at package level:**
```go
var (
    Version   = "1.0.0"
    Debug     = false
    MaxRetries = 3
)
```

**2. Declaring with explicit type (when type matters):**
```go
var ratio float64 = 0.5  // Not float32, not int
var data []byte          // Empty slice, not nil
```

**3. Declaring with zero value:**
```go
var count int        // Explicitly starting at 0
var users []User     // nil slice
var err error        // nil error
```

**4. Grouped declarations for clarity:**
```go
var (
    input  string
    output string
    err    error
)
```

### Use `:=` When:

**1. Inside functions (the common case):**
```go
func process() {
    result := doSomething()    // Concise and clear
    name := "Alice"
    count := 42
}
```

**2. Receiving multiple return values:**
```go
file, err := os.Open("data.txt")
value, ok := myMap[key]
```

**3. Short-lived variables:**
```go
for i := 0; i < 10; i++ {
    temp := data[i] * 2
    // ...
}
```

---

## Type Inference Details

Go infers types from values:

```go
i := 42           // int (not int8, int16, etc.)
f := 3.14         // float64 (not float32)
c := 3 + 4i       // complex128
s := "hello"      // string
b := true         // bool
```

### When Inference Might Surprise You

```go
// You might expect int8, but you get int
small := 10  // int

// You might expect float32, but you get float64
ratio := 0.5  // float64

// You might expect a specific type
const maxSize = 100
size := maxSize   // int
```

### Be Explicit When It Matters

```go
var small int8 = 10      // Explicitly int8
var ratio float32 = 0.5  // Explicitly float32
```

---

## Multiple Variable Declaration

### With `:=`

```go
a, b, c := 1, 2, 3
name, age := "Alice", 30
```

### With `var`

```go
var a, b, c int                      // All same type, zero values
var a, b, c int = 1, 2, 3            // All same type, initialized
var a, b, c = 1, 2.0, "three"        // Different types, inferred
```

---

## Redeclaration Gotcha

`:=` creates new variables. What if one already exists?

```go
x := 10
y := 20

x, z := 5, 30  // ✓ x is REASSIGNED, z is NEW
// At least one variable must be new for := to work

x := 15  // ✗ ERROR: no new variables on left side
```

### Inside Different Scopes

```go
x := 10
{
    x := 20  // This is a NEW x, shadowing the outer one
    fmt.Println(x)  // 20
}
fmt.Println(x)  // 10 (outer x unchanged)
```

**This is a common source of bugs!**

---

## Shadowing: A Dangerous Trap

```go
var err error

result, err := doSomething()  // Uses existing err ✓

if true {
    result, err := doSomethingElse()  // NEW err shadows outer! ✗
    if err != nil {
        // handles inner error
    }
}

// Outer err is still nil here!
if err != nil {
    // This won't catch errors from doSomethingElse
}
```

### The Fix

```go
var err error

result, err := doSomething()

if true {
    var innerResult SomeType
    innerResult, err = doSomethingElse()  // = not := reuses err
    if err != nil {
        // handles error
    }
}

if err != nil {
    // Now catches errors from both
}
```

---

## JavaScript Comparison

### JavaScript: `const`, `let`, `var`

```javascript
const PI = 3.14159;      // Cannot reassign
let count = 0;           // Can reassign
var legacy = "old";      // Function-scoped (avoid)
```

### Go: `var`, `:=`, `const`

```go
const PI = 3.14159      // Compile-time constant
var count = 0           // Variable (can reassign)
name := "Alice"         // Short declaration (same as var)
```

| JavaScript | Go Equivalent | Notes |
|------------|---------------|-------|
| `const x = 1` | `const x = 1` | Similar (but Go const is compile-time) |
| `let x = 1` | `var x = 1` or `x := 1` | Go has no "cannot reassign" for non-constants |
| `var x = 1` | `var x = 1` | Both are variables |

---

## Constants

```go
const Pi = 3.14159
const MaxRetries = 3
const AppName = "MyApp"

// Group
const (
    StatusOK    = 200
    StatusError = 500
)

// iota for sequential constants
const (
    Sunday    = iota  // 0
    Monday           // 1
    Tuesday          // 2
    Wednesday        // 3
    Thursday         // 4
    Friday           // 5
    Saturday         // 6
)
```

Constants must be compile-time evaluable:

```go
const Good = 2 + 3           // ✓ Computed at compile time
const Bad = len(someSlice)   // ✗ Error: not a constant
```

---

## Typed vs Untyped Constants

This is one of the most important (and overlooked) concepts about constants in Go.

### Untyped Constants (The Default)

When you write `const x = 42`, you get an **untyped constant**. It has no fixed type — it's an "ideal number" with arbitrary precision. It takes on a type only when it's used:

```go
const x = 42  // untyped integer constant

var a int     = x  // x becomes int
var b int64   = x  // x becomes int64
var c float64 = x  // x becomes float64
var d byte    = x  // x becomes byte (uint8)
```

This is why you can write `const Pi = 3.14159...` and use it with both `float32` and `float64` without conversion.

```go
const Pi = 3.14159265358979323846  // Untyped — extreme precision

var a float32 = Pi  // OK — truncated to float32 precision
var b float64 = Pi  // OK — full float64 precision
```

### Typed Constants

When you explicitly declare a type, you get a **typed constant**:

```go
const TypedPi float64 = 3.14159  // Typed constant

var a float32 = TypedPi  // ✗ ERROR: cannot use TypedPi (float64) as float32
var b float64 = TypedPi  // ✓ Same type
```

Typed constants behave more like typed variables — they require explicit conversion.

### Summary

| | Untyped Constant | Typed Constant |
|--|--|--|
| Syntax | `const x = 42` | `const x int = 42` |
| Assignable to | Any compatible type | Only exact type |
| Precision | Arbitrary (ideal) | Limited by type |
| Use case | General-purpose values | Specific type enforcement |

---

## `iota` — Advanced Patterns

`iota` is a built-in counter available only in `const` blocks. It resets to `0` at the start of every new `const` block.

### Basic Sequential

```go
const (
    A = iota  // 0
    B         // 1
    C         // 2
)
```

### Typed Enum (The Right Way to Do Enums in Go)

```go
type Direction int

const (
    North Direction = iota  // 0
    East                    // 1
    South                   // 2
    West                    // 3
)

func move(d Direction) {
    switch d {
    case North:
        fmt.Println("Moving north")
    case East:
        fmt.Println("Moving east")
    }
}

move(North)   // ✓
move(1)       // ✓ untyped 1 is assignable
move(42)      // ✓ compiles, but logically wrong — a limitation of Go enums
```

### Reserve Zero Value for "Unknown/Invalid"

```go
type Status int

const (
    StatusUnknown Status = iota  // 0 — zero value = safe default
    StatusPending                 // 1
    StatusActive                  // 2
    StatusClosed                  // 3
)

var s Status  // zero value = StatusUnknown — safe!
```

This is a critical pattern: since Go's zero value for int is 0, make your zero enum value mean "unset" or "unknown".

### Skipping Values with `_`

```go
const (
    _  = iota  // 0 — skip it
    KB = 1 << (10 * iota)  // 1 << 10 = 1024
    MB                      // 1 << 20 = 1048576
    GB                      // 1 << 30
    TB                      // 1 << 40
)

fmt.Println(KB)  // 1024
fmt.Println(MB)  // 1048576
fmt.Println(GB)  // 1073741824
```

### Bitmask / Permission Flags

```go
type Permission int

const (
    Read    Permission = 1 << iota  // 1 (001)
    Write                           // 2 (010)
    Execute                         // 4 (100)
)

// Combining permissions with bitwise OR
userPerm := Read | Write  // 3 (011)

// Checking a permission with bitwise AND
if userPerm & Read != 0 {
    fmt.Println("Has read access")
}
if userPerm & Execute != 0 {
    fmt.Println("Has execute access")  // Won't print
}
```

### `iota` Resets Per Block

```go
const (
    A = iota  // 0
    B         // 1
)

const (
    X = iota  // 0 — iota resets!
    Y         // 1
)
```

### `iota` with Expressions

```go
const (
    _  = iota              // 0 — skip
    One = iota * 2         // 2 (1 * 2)
    Two                    // 4 (2 * 2) — expression repeats
    Three                  // 6 (3 * 2)
)
```

---

## Constants Cannot Have Addresses

Unlike variables, constants have no memory address. You cannot take a pointer to a constant:

```go
const MaxSize = 100

// p := &MaxSize  // ✗ ERROR: cannot take the address of MaxSize

// If you need a pointer to a constant value, use a variable:
max := MaxSize
p := &max  // ✓
```

---

## Blank Identifier: `_`

When you don't need a value:

```go
// Ignore the second return value
result, _ := doSomething()

// Ignore index in range
for _, value := range items {
    fmt.Println(value)
}

// Import for side effects only
import _ "net/http/pprof"
```

**This is required because Go doesn't allow unused variables.**

---

## Common Mistake: Forgetting Declaration

```go
func main() {
    x = 10  // ✗ ERROR: undefined: x
    
    x := 10  // ✓ Correct
}
```

Unlike JavaScript, you can't assign to a non-existent variable.

---

## Common Mistake: Wrong Operator for Reassignment

```go
x := 10
x := 20  // ✗ ERROR: no new variables on left side

x = 20  // ✓ Correct: use = for reassignment
```

---

## Common Mistake: Using `:=` at Package Level

```go
package main

name := "Alice"  // ✗ ERROR: syntax error

var name = "Alice"  // ✓ Correct
```

---

## Thinking Exercise

What does this code print?

```go
func main() {
    x := 1
    fmt.Println(x)  // ?
    
    {
        x := 2
        fmt.Println(x)  // ?
    }
    
    fmt.Println(x)  // ?
    
    x = 3
    fmt.Println(x)  // ?
}
```

---

## Answer

```
1
2
1
3
```

- First inner block creates a new `x`, shadowing the outer one
- After the block, outer `x` is still 1
- `x = 3` reassigns the outer `x`

---

## Style Guide Summary

| Situation | Use | Example |
|-----------|-----|---------|
| Package-level variable | `var` | `var Config = loadConfig()` |
| Function-local variable | `:=` | `result := process()` |
| Need specific type | `var` | `var x float32 = 1.5` |
| Zero value + type info | `var` | `var count int` |
| Multiple return values | `:=` | `value, err := fetch()` |
| Constants | `const` | `const MaxSize = 100` |

---

## Key Takeaways

1. **`:=` is short for `var x = value`** with type inference
2. **`:=` only works inside functions**
3. **Use `var` at package level** and when you need explicit types
4. **Watch for shadowing** — inner `:=` creates new variables
5. **`_` ignores unwanted values**
6. **Go doesn't allow unused variables** — compiler enforced

---

## What's Next

In Lesson 7, we'll explore **Zero Values** — one of Go's most important concepts and a major difference from JavaScript.

---

**When you're ready, say "continue" to proceed to Lesson 7.**
