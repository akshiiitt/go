# Lesson 14: Functions as Value Transformers

## Concept Goal

By the end of this lesson, you should understand:
- How to define and call functions in Go
- Parameter and return value patterns
- Functions as first-class values
- Closures and their uses

---

## Basic Function Syntax

```go
func functionName(param1 type1, param2 type2) returnType {
    // body
    return value
}
```

### Examples

```go
// No parameters, no return
func sayHello() {
    fmt.Println("Hello!")
}

// Parameters, no return
func greet(name string) {
    fmt.Printf("Hello, %s!\n", name)
}

// Parameters and return
func add(a, b int) int {
    return a + b
}

// Multiple parameters of same type
func sum(a, b, c int) int {  // Shortened from (a int, b int, c int)
    return a + b + c
}
```

---

## Multiple Return Values

Go functions can return multiple values — a distinctive feature:

```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

result, err := divide(10, 2)
if err != nil {
    log.Fatal(err)
}
fmt.Println(result)  // 5
```

### Why Multiple Returns?

This enables Go's error handling pattern without exceptions:

```go
// Instead of try/catch:
file, err := os.Open("data.txt")
if err != nil {
    return err
}
defer file.Close()
```

---

## Named Return Values

```go
func divide(a, b float64) (result float64, err error) {
    if b == 0 {
        err = errors.New("division by zero")
        return  // Returns named values
    }
    result = a / b
    return  // Returns named values
}
```

### When to Use Named Returns

| Use Case | Recommendation |
|----------|----------------|
| Short functions | Avoid — unnamed is clearer |
| Long functions | Can improve readability |
| Documenting meaning | `(count int, found bool)` |
| defer needs access | Named returns work with defer |

**Warning:** "Naked returns" (`return` without values) can harm readability in long functions.

---

## Variadic Functions

Functions that accept variable number of arguments:

```go
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

sum(1, 2, 3)        // 6
sum(1, 2, 3, 4, 5)  // 15
sum()               // 0
```

### Passing a Slice to Variadic Function

```go
nums := []int{1, 2, 3, 4}
total := sum(nums...)  // Spread operator
```

---

## JavaScript Comparison

### JavaScript Function Styles

```javascript
// Function declaration
function add(a, b) { return a + b; }

// Function expression
const add = function(a, b) { return a + b; };

// Arrow function
const add = (a, b) => a + b;

// Method
const obj = {
    add(a, b) { return a + b; }
};
```

### Go: One Style

```go
func add(a, b int) int {
    return a + b
}
```

That's it. No arrow functions, no multiple styles. Consistency.

---

## Functions Are First-Class Values

Functions can be assigned to variables, passed as arguments, and returned:

```go
// Assign to variable
add := func(a, b int) int {
    return a + b
}

fmt.Println(add(2, 3))  // 5
```

### Function Type

```go
// Define a function type
type Operation func(int, int) int

// Use it as parameter type
func calculate(op Operation, a, b int) int {
    return op(a, b)
}

add := func(a, b int) int { return a + b }
multiply := func(a, b int) int { return a * b }

fmt.Println(calculate(add, 5, 3))       // 8
fmt.Println(calculate(multiply, 5, 3))  // 15
```

---

## Anonymous Functions

Functions without names, defined inline:

```go
// Immediately invoked
result := func(a, b int) int {
    return a + b
}(3, 4)

fmt.Println(result)  // 7

// Stored for later
handler := func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "Hello!")
}
```

---

## Closures

Functions that "close over" (capture) variables from their surrounding scope:

```go
func makeCounter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}

counter := makeCounter()
fmt.Println(counter())  // 1
fmt.Println(counter())  // 2
fmt.Println(counter())  // 3

counter2 := makeCounter()
fmt.Println(counter2())  // 1 — independent counter
```

### How Closures Work

The inner function captures a **reference** to `count`, not a copy.

```
makeCounter() creates:
┌─────────────────────────┐
│ count: 0                │
│                         │
│ func() int { count++ }  │──▶ returned function
└─────────────────────────┘
```

Each call to `makeCounter()` creates a new `count` variable.

---

## Closure Pitfall: Loop Variables

```go
funcs := []func(){}

for i := 0; i < 3; i++ {
    funcs = append(funcs, func() {
        fmt.Println(i)  // Captures reference to i
    })
}

for _, f := range funcs {
    f()
}
// Prints: 3, 3, 3 — NOT 0, 1, 2!
```

**Why?** All closures capture the **same** `i` variable, which is 3 after the loop.

### The Fix

```go
for i := 0; i < 3; i++ {
    i := i  // Shadow with new variable per iteration
    funcs = append(funcs, func() {
        fmt.Println(i)  // Captures this iteration's i
    })
}
// Prints: 0, 1, 2
```

Or pass as parameter:

```go
for i := 0; i < 3; i++ {
    funcs = append(funcs, func(n int) func() {
        return func() { fmt.Println(n) }
    }(i))
}
```

**Note:** Go 1.22+ fixed this by making loop variables per-iteration by default.

---

## Higher-Order Functions

Functions that take or return other functions:

```go
// Filter: takes a predicate function
func filter(nums []int, predicate func(int) bool) []int {
    result := []int{}
    for _, n := range nums {
        if predicate(n) {
            result = append(result, n)
        }
    }
    return result
}

// Usage
nums := []int{1, 2, 3, 4, 5, 6}

evens := filter(nums, func(n int) bool {
    return n%2 == 0
})
// evens = [2, 4, 6]

positive := filter(nums, func(n int) bool {
    return n > 3
})
// positive = [4, 5, 6]
```

---

## Common Function Patterns

### Middleware Pattern

```go
type Handler func(http.ResponseWriter, *http.Request)

func withLogging(h Handler) Handler {
    return func(w http.ResponseWriter, r *http.Request) {
        log.Printf("%s %s", r.Method, r.URL)
        h(w, r)  // Call original handler
    }
}

func withAuth(h Handler) Handler {
    return func(w http.ResponseWriter, r *http.Request) {
        if !isAuthenticated(r) {
            http.Error(w, "Unauthorized", 401)
            return
        }
        h(w, r)
    }
}

// Compose middleware
handler := withLogging(withAuth(myHandler))
```

### Retry Pattern

```go
func retry(attempts int, delay time.Duration, fn func() error) error {
    var err error
    for i := 0; i < attempts; i++ {
        if err = fn(); err == nil {
            return nil
        }
        time.Sleep(delay)
    }
    return err
}

// Usage
err := retry(3, time.Second, func() error {
    return makeAPIRequest()
})
```

---

## init() Functions

Special function that runs automatically at package initialization:

```go
package main

var config Config

func init() {
    // Runs before main()
    config = loadConfig()
}

func main() {
    // config is already loaded
}
```

### init() Rules

- Called automatically before `main()`
- Cannot be called manually
- Multiple `init()` functions allowed (run in order of declaration)
- Each package's `init()` runs after its imports' `init()`

---

## Thinking Exercise

What does this print?

```go
func main() {
    x := 10
    
    modify := func() {
        x = 20
    }
    
    double := func() int {
        return x * 2
    }
    
    fmt.Println(double())  // ?
    modify()
    fmt.Println(double())  // ?
}
```

---

## Answer

```
20
40
```

Both closures capture a reference to `x`. When `modify()` changes `x`, `double()` sees the change.

---

## Key Takeaways

1. **One function syntax** — no arrow functions or variations
2. **Multiple return values** — enables error handling pattern
3. **Functions are first-class** — assign, pass, return
4. **Closures capture references** — not copies
5. **Watch loop variable capture** — classic gotcha (fixed in Go 1.22+)
6. **Higher-order functions** — for reusable patterns
7. **`init()` runs automatically** — for package initialization

---

## What's Next

In Lesson 15, we'll explore **Multiple Return Values (Why They Matter)** — diving deeper into Go's distinctive multi-return pattern.

---

**When you're ready, say "continue" to proceed to Lesson 15.**
