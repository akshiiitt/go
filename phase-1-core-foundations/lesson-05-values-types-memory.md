# Lesson 5: Values, Types, and Memory — The Core Mental Model

## Concept Goal

By the end of this lesson, you should understand:
- How Go represents values in memory
- The difference between value types and reference types
- Why this matters for correctness and performance

---

## The Fundamental Insight

In Go, there are two kinds of types:

| Category | Types | Behavior |
|----------|-------|----------|
| **Value types** | numbers, bools, strings, arrays, structs | Copied when assigned |
| **Reference types** | slices, maps, channels, pointers, functions | Share underlying data |

This distinction is **critical** and will inform every decision you make.

---

## Value Types: Copy on Assignment

When you assign a value type, you get a **completely independent copy**.

```go
a := 5
b := a      // b is a COPY of a
b = 10      // changing b does NOT change a

fmt.Println(a)  // 5
fmt.Println(b)  // 10
```

Visualization:

```
Before b = 10:
┌─────┐    ┌─────┐
│  a  │    │  b  │
│  5  │    │  5  │
└─────┘    └─────┘

After b = 10:
┌─────┐    ┌─────┐
│  a  │    │  b  │
│  5  │    │ 10  │
└─────┘    └─────┘
```

### Structs Are Value Types

```go
type Point struct {
    X, Y int
}

p1 := Point{X: 1, Y: 2}
p2 := p1    // p2 is a COPY
p2.X = 100  // does NOT affect p1

fmt.Println(p1.X)  // 1
fmt.Println(p2.X)  // 100
```

### JavaScript Comparison

In JavaScript, objects behave differently:

```javascript
const p1 = { x: 1, y: 2 };
const p2 = p1;     // p2 POINTS to same object
p2.x = 100;        // CHANGES p1!

console.log(p1.x); // 100 — surprise!
```

This is a major source of bugs for JavaScript developers learning Go.

---

## Reference Types: Share Underlying Data

### Slices

```go
a := []int{1, 2, 3}
b := a       // b SHARES the underlying array
b[0] = 100   // DOES affect a!

fmt.Println(a[0])  // 100
fmt.Println(b[0])  // 100
```

Visualization:

```
┌─────┐          ┌─────────────────┐
│  a  │─────────▶│  [100] [2] [3]  │
└─────┘          └─────────────────┘
                         ▲
┌─────┐                  │
│  b  │──────────────────┘
└─────┘
```

Both `a` and `b` point to the same underlying array.

### Maps

```go
m1 := map[string]int{"age": 30}
m2 := m1         // m2 SHARES the same map
m2["age"] = 40   // DOES affect m1!

fmt.Println(m1["age"])  // 40
```

### Channels

```go
ch1 := make(chan int)
ch2 := ch1  // Same channel

// Sending on ch1 can be received on ch2
```

---

## Why This Matters: Function Calls

### Value Types Are Copied Into Functions

```go
func double(n int) {
    n = n * 2
    fmt.Println("Inside:", n)
}

func main() {
    x := 5
    double(x)
    fmt.Println("Outside:", x)
}
```

Output:
```
Inside: 10
Outside: 5
```

The function receives a **copy**. The original is unchanged.

### Reference Types Share Data

```go
func addElement(s []int) {
    s[0] = 100  // Modifies the original!
}

func main() {
    nums := []int{1, 2, 3}
    addElement(nums)
    fmt.Println(nums[0])  // 100
}
```

The function receives the slice header, which points to the same underlying array.

---

## The Memory Model

### Stack vs Heap (Conceptual)

```
┌──────────────────────────────────────────┐
│                STACK                      │
│  ┌─────────────────────────────────────┐ │
│  │ main()                              │ │
│  │   x := 5                   [Stack]  │ │
│  │   p := Point{1, 2}         [Stack]  │ │
│  │   nums := []int{1,2,3}     [Stack]  │──┼──┐
│  └─────────────────────────────────────┘ │  │
└──────────────────────────────────────────┘  │
                                              │
┌──────────────────────────────────────────┐  │
│                HEAP                       │  │
│                                           │  ▼
│   [1] [2] [3]  ← underlying array        │
│                                           │
└──────────────────────────────────────────┘
```

- **Value types** often live on the stack (fast allocation and cleanup)
- **The backing arrays of slices, maps** live on the heap
- Go figures out where to put things (escape analysis)

---

## Basic Types in Go

### Numeric Types

```go
// Integers
var i int       // Platform-dependent (32 or 64 bit)
var i8 int8     // -128 to 127
var i16 int16   // -32768 to 32767
var i32 int32   // ~-2 billion to ~2 billion
var i64 int64   // Very large range

// Unsigned (no negatives)
var u uint      // Platform-dependent
var u8 uint8    // 0 to 255 (alias: byte)
var u32 uint32  // 0 to ~4 billion
var u64 uint64  // Very large

// Floating point
var f32 float32 // ~7 decimal digits precision
var f64 float64 // ~15 decimal digits precision (default for literals)

// Complex numbers
var c64 complex64
var c128 complex128
```

### Boolean

```go
var b bool = true

// No truthy/falsy values!
// if "hello" { }  // ERROR: cannot use string as bool
```

### String

```go
var s string = "Hello, Go"

// Strings are IMMUTABLE
s[0] = 'h'  // ERROR: cannot assign to s[0]

// Create new strings instead
s = strings.ToLower(s)
```

### Rune

```go
var r rune = 'A'    // rune = int32, represents a Unicode code point
var r2 rune = '世'  // Works for any Unicode character
```

---

## JavaScript Types vs Go Types

| JavaScript | Go Equivalent | Key Difference |
|------------|---------------|----------------|
| `number` | `int`, `float64` | Go has separate int and float |
| `string` | `string` | Both immutable |
| `boolean` | `bool` | No truthy/falsy in Go |
| `null` | `nil` | Only for pointers, slices, maps, channels, interfaces |
| `undefined` | Zero value | Go always has a value |
| `Array` | Slice or Array | Slices are dynamic, arrays are fixed |
| `Object` | struct or map | Structs are typed, maps are generic |

---

## The Zero Value Concept (Preview)

In Go, uninitialized variables have a **zero value**:

```go
var i int      // 0
var f float64  // 0.0
var b bool     // false
var s string   // "" (empty string)
var p *int     // nil
```

This is fundamentally different from JavaScript's `undefined`.

We'll explore this deeply in Lesson 7.

---

## Type Safety: No Implicit Conversion

### JavaScript: Implicit Coercion

```javascript
let a = 5;
let b = "10";
console.log(a + b);  // "510" — number becomes string
console.log(a * b);  // 50 — string becomes number
```

### Go: Explicit Only

```go
a := 5
b := "10"
// c := a + b  // ERROR: mismatched types int and string

// You must be explicit:
num, _ := strconv.Atoi(b)
c := a + num  // 15
```

Even between number types:

```go
var i int = 5
var f float64 = 3.14
// var result = i + f  // ERROR: mismatched types

var result = float64(i) + f  // Must convert explicitly
```

---

## Type Conversion Rules

### Numeric Conversions

```go
var i int = 42
var f float64 = float64(i)   // int → float64
var u uint = uint(f)          // float64 → uint (truncates decimal)

// Lossy conversions compile fine — Go trusts you
var big int = 300
var small int8 = int8(big)    // 300 overflows int8 → result is 44 (wraps)
```

### String ↔ Byte Slice

```go
s := "hello"
b := []byte(s)    // string → []byte (copies the bytes)
s2 := string(b)   // []byte → string (copies the bytes)

// This is a COPY — modifying b doesn't change s
b[0] = 'H'
fmt.Println(s)   // still "hello"
fmt.Println(s2)  // still "hello"
```

### String ↔ Rune Slice

```go
s := "Hello, 世界"
r := []rune(s)      // string → []rune (one rune per Unicode character)
fmt.Println(len(s)) // 13 (bytes)
fmt.Println(len(r)) // 9 (characters)

// Safe for Unicode — use []rune when working with characters
```

### Integer → String (The Trap)

```go
// WRONG — converts the Unicode code point, not the number
s := string(65)
fmt.Println(s)  // "A" (65 is ASCII for 'A')

// CORRECT — convert the number to its string representation
s := strconv.Itoa(65)
fmt.Println(s)  // "65"

// OR use fmt.Sprintf
s := fmt.Sprintf("%d", 65)  // "65"
```

This is a classic Go beginner trap.

---

## Named Types vs Type Aliases

This is one of the most important concepts in Go's type system.

### Named Types (Defined Types)

A named type creates a **completely new type** that is distinct from its source:

```go
type UserID int    // New type — distinct from int
type Score float64 // New type — distinct from float64
type Name string   // New type — distinct from string

var id UserID = 42
var x int = id     // ✗ ERROR: cannot use id (UserID) as int

// Must convert explicitly
var x int = int(id)  // ✓
```

Why use named types? Because they make your code **type-safe at the domain level**:

```go
type UserID int
type ProductID int

func getUser(id UserID) User { ... }

var userID UserID = 1
var productID ProductID = 1

getUser(userID)     // ✓ Correct
getUser(productID)  // ✗ ERROR: cannot use productID (ProductID) as UserID
getUser(1)          // ✓ Untyped literal 1 is assignable to UserID
```

Named types can also have **methods attached** to them:

```go
type Celsius float64
type Fahrenheit float64

func (c Celsius) ToFahrenheit() Fahrenheit {
    return Fahrenheit(c*9/5 + 32)
}

temp := Celsius(100)
fmt.Println(temp.ToFahrenheit())  // 212
```

### Type Aliases

A type alias creates a **new name for the same type** — no new type is created:

```go
type MyInt = int  // Alias — MyInt IS int, not a new type

var a int = 10
var b MyInt = a   // ✓ No conversion needed — they're the same type
```

Type aliases are mainly used for:
1. Gradual refactoring (rename a type across a large codebase)
2. Giving a shorter name to a complex type in a specific package

```go
// Common alias in standard library
type byte = uint8   // byte is just another name for uint8
type rune = int32   // rune is just another name for int32
```

### The Critical Difference

| | Named Type (`type T S`) | Type Alias (`type T = S`) |
|--|--|--|
| Creates new type? | Yes — new identity | No — same identity |
| Needs conversion? | Yes, to convert to S | No, already is S |
| Can add methods? | Yes | Uses source's methods |
| Use case | Domain modeling | Refactoring, renaming |

---

## Underlying Types

Every type in Go has an **underlying type**. This is the concept behind why type conversions work.

```go
type UserID int    // Underlying type is int
type Score float64 // Underlying type is float64
```

**Rule:** You can convert between two types if they share the same underlying type:

```go
type Celsius float64
type Fahrenheit float64

c := Celsius(100)
// f := Fahrenheit(c)         // ✗ ERROR: different named types
f := Fahrenheit(float64(c))   // ✓ Convert to underlying type first, then to target
```

But there's a shortcut: you can directly convert between named types with the same underlying type:

```go
type Meters float64
type Feet float64

m := Meters(10)
f := Feet(m)  // ✓ Works — both have underlying type float64
```

This is because `Feet(m)` converts from `Meters` → `float64` → `Feet` implicitly.

---

## Numeric Overflow

### Compile-Time: Constants Are Safe

```go
const x = 127 + 1    // Fine — computed at compile time as 128
var a int8 = 128      // ✗ ERROR: 128 overflows int8 (max is 127)
var b int8 = 127 + 1  // ✗ ERROR: same — 128 overflows int8
```

### Runtime: Silent Wraparound

```go
var x int8 = 127
x = x + 1
fmt.Println(x)  // -128 — wraps around silently, no error!
```

**This is dangerous.** Go does not panic on integer overflow at runtime. The value wraps around (two's complement arithmetic). This is a real source of bugs.

```go
var smallSlice []int = make([]int, 5)
var idx int8 = 127
idx = idx + 1       // idx is now -128
_ = smallSlice[idx]  // Panic: index out of range
```

For security-critical code (like size calculations), always check bounds explicitly.

---

## Common Mistake: Expecting Object Behavior

```go
type Config struct {
    Debug bool
}

func enableDebug(c Config) {
    c.Debug = true  // This modifies a COPY
}

func main() {
    cfg := Config{Debug: false}
    enableDebug(cfg)
    fmt.Println(cfg.Debug)  // false! Original unchanged
}
```

**This is the #1 source of confusion for JavaScript developers.**

### The Fix: Use Pointers

```go
func enableDebug(c *Config) {
    c.Debug = true  // Now modifying the original
}

func main() {
    cfg := Config{Debug: false}
    enableDebug(&cfg)
    fmt.Println(cfg.Debug)  // true!
}
```

### Go 1.26: `new` with Initial Value

Before Go 1.26, initializing a pointer to a specific value required a helper or an intermediate variable:

```go
// Before Go 1.26 — common patterns
n := 42
p := &n  // Take address of variable

// Or a helper function (common in codebases)
func intPtr(v int) *int { return &v }
p := intPtr(42)
```

Since Go 1.26, `new` accepts an initial expression:

```go
// Go 1.26+
p := new(int(42))     // *int pointing to 42
q := new(float64(3.14))  // *float64 pointing to 3.14
```

This is useful in struct literals with pointer fields:

```go
type Person struct {
    Age *int
}

// Go 1.26+
p := Person{Age: new(int(25))}
```

We'll cover pointers in depth in Phase 5.

---

## Mental Model: Passing Data

Always ask yourself:

> "When I pass this to a function, am I passing a copy or a reference?"

| Type | What's Passed | Can Modify Original? |
|------|---------------|---------------------|
| int, float, bool | Copy of value | No |
| string | Copy (immutable anyway) | No |
| array | Copy of entire array | No |
| struct | Copy of struct | No |
| slice | Copy of header (points to same data) | Yes* |
| map | Copy of reference | Yes |
| channel | Copy of reference | Yes |
| pointer | Copy of pointer (points to same data) | Yes |

*Slice elements can be modified, but appending may not affect original.

---

## Thinking Exercise

Predict the output:

```go
type Person struct {
    Name string
    Age  int
}

func birthday(p Person) {
    p.Age++
}

func main() {
    alice := Person{Name: "Alice", Age: 30}
    birthday(alice)
    fmt.Println(alice.Age)  // ?
}
```

What if we change it to:

```go
func birthday(p *Person) {
    p.Age++
}

func main() {
    alice := Person{Name: "Alice", Age: 30}
    birthday(&alice)
    fmt.Println(alice.Age)  // ?
}
```

---

## Answers

1. **First version:** `30` — the function received a copy
2. **Second version:** `31` — the function received a pointer to the original

---

## Key Takeaways

1. **Go has value types and reference types** — know which is which
2. **Assignment creates copies for value types**
3. **Structs are value types** (unlike JavaScript objects)
4. **Slices, maps, and channels share underlying data**
5. **No implicit type conversion** — be explicit
6. **To modify value types in functions, use pointers**

---

## What's Next

In Lesson 6, we'll explore **Variables: `var` vs `:=`** — understanding when to use each declaration style.

---

**When you're ready, say "continue" to proceed to Lesson 6.**
