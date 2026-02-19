# Lesson 15: Multiple Return Values — Why They Matter

## Concept Goal

By the end of this lesson, you should understand:
- Why Go chose multiple returns over exceptions
- Common multi-return patterns
- How multiple returns shape Go's API design
- Best practices for return values

---

## The Big Question: Why Multiple Returns?

Most languages use exceptions for errors:

```javascript
// JavaScript
try {
    const data = JSON.parse(input);
    process(data);
} catch (error) {
    console.error("Failed:", error);
}
```

Go uses multiple return values:

```go
// Go
data, err := parseJSON(input)
if err != nil {
    fmt.Println("Failed:", err)
    return
}
process(data)
```

---

## Why Go Rejected Exceptions

### Problem 1: Hidden Control Flow

```javascript
function process() {
    step1();  // Can throw?
    step2();  // Can throw?
    step3();  // Can throw?
}
```

You can't tell which lines might throw without reading implementations. Exceptions create invisible control flow paths.

### Problem 2: Try-Catch Overuse

```javascript
try {
    // 100 lines of code
    // Which line threw?
} catch (e) {
    // Handle... something?
}
```

### Problem 3: Performance Overhead

Exceptions typically involve stack unwinding, which is expensive.

### Go's Answer: Make Errors Visible

```go
func process() error {
    if err := step1(); err != nil {
        return fmt.Errorf("step1: %w", err)
    }
    if err := step2(); err != nil {
        return fmt.Errorf("step2: %w", err)
    }
    if err := step3(); err != nil {
        return fmt.Errorf("step3: %w", err)
    }
    return nil
}
```

Every error is **visible in the code**, right where it happens.

---

## The (Value, Error) Pattern

The most common multi-return pattern:

```go
func ReadFile(name string) ([]byte, error) {
    // ...
}

data, err := ReadFile("config.json")
if err != nil {
    return nil, err  // Propagate error
}
// Use data
```

### The Contract

| Returns | Meaning |
|---------|---------|
| `(value, nil)` | Success — use the value |
| `(zero, error)` | Failure — handle the error |

**On error, the value is usually the zero value and shouldn't be used.**

---

## The (Value, bool) Pattern

Used when absence is not an error:

```go
// Map access
value, ok := myMap[key]
if !ok {
    // Key not found — not an error, just absent
}

// Type assertion
str, ok := i.(string)
if !ok {
    // i is not a string
}

// Channel receive
value, ok := <-ch
if !ok {
    // Channel closed
}
```

---

## The (Value1, Value2, Error) Pattern

When you need to return multiple pieces of data:

```go
func ParseTime(s string) (hour, minute int, err error) {
    // ...
}

hour, minute, err := ParseTime("14:30")
if err != nil {
    return err
}
fmt.Printf("%d:%d", hour, minute)
```

---

## Named Returns for Documentation

Named returns serve as documentation:

```go
// Unclear
func Parse(s string) (int, int, error)

// Clear
func Parse(s string) (width int, height int, err error)
```

### When Named Returns Help

```go
func divideSafely(a, b float64) (result float64, err error) {
    if b == 0 {
        err = errors.New("division by zero")
        return  // result is 0 (zero value)
    }
    result = a / b
    return
}
```

---

## Ignoring Return Values

Use `_` to explicitly ignore:

```go
// Ignore error (intentionally!)
data, _ := ioutil.ReadFile("optional.txt")

// Ignore first value
_, err := io.Copy(dst, src)
```

**Warning:** Ignoring errors is usually a code smell. Do it intentionally and sparingly.

---

## Multi-Return Best Practices

### 1. Error Is Always Last

```go
// Convention: error is the last return value
func Read() ([]byte, error)  // ✓
func Read() (error, []byte)  // ✗ Non-idiomatic
```

### 2. Check Error Immediately

```go
// Good
result, err := doSomething()
if err != nil {
    return err
}
// Use result

// Bad — delayed check
result, err := doSomething()
otherResult, otherErr := doSomethingElse()  // Using result too early?
if err != nil {  // Checked too late!
    return err
}
```

### 3. Don't Use Result When Error Non-Nil

```go
// Wrong
data, err := ReadFile("x.txt")
if err != nil {
    log.Println(err)
}
process(data)  // data might be nil!

// Right
data, err := ReadFile("x.txt")
if err != nil {
    log.Println(err)
    return  // Don't continue
}
process(data)
```

### 4. Return Early on Error

```go
// Bad — deep nesting
func process() error {
    data, err := step1()
    if err == nil {
        result, err := step2(data)
        if err == nil {
            finalResult, err := step3(result)
            if err == nil {
                return save(finalResult)
            }
            return err
        }
        return err
    }
    return err
}

// Good — early returns
func process() error {
    data, err := step1()
    if err != nil {
        return err
    }
    
    result, err := step2(data)
    if err != nil {
        return err
    }
    
    finalResult, err := step3(result)
    if err != nil {
        return err
    }
    
    return save(finalResult)
}
```

---

## JavaScript Comparison

### Returning Multiple Values in JavaScript

```javascript
// Return object
function divide(a, b) {
    if (b === 0) {
        return { value: null, error: "division by zero" };
    }
    return { value: a / b, error: null };
}

const { value, error } = divide(10, 2);

// Or return array
function minMax(arr) {
    return [Math.min(...arr), Math.max(...arr)];
}

const [min, max] = minMax([1, 5, 3]);
```

### Go: Language-Level Support

```go
// Multiple returns are a fundamental feature
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

result, err := divide(10, 2)
```

Go's approach is:
- Simpler (no object/array overhead)
- Type-safe (each return has specific type)
- Idiomatic (everyone does it the same way)

---

## Advanced: Defer with Named Returns

Named returns can be modified by defer:

```go
func operation() (err error) {
    f, err := os.Open("file.txt")
    if err != nil {
        return err
    }
    defer func() {
        if closeErr := f.Close(); closeErr != nil && err == nil {
            err = closeErr  // Modify named return!
        }
    }()
    
    // Use file...
    return nil
}
```

The defer can check if there's already an error and avoid overwriting it.

---

## API Design with Multiple Returns

### Design Principle: Make Zero Value Useful

```go
// String searching
func Index(s, substr string) int {
    // Returns -1 if not found (not an error, just position)
}

// Prefer:
func Index(s, substr string) (int, bool) {
    // Returns (pos, true) if found
    // Returns (0, false) if not found
}
```

### Design Principle: Use Error for Failures, Bool for Absence

| Situation | Return Pattern |
|-----------|----------------|
| Operation can fail | `(value, error)` |
| Looking up something | `(value, bool)` |
| Either path is valid | `(value, bool)` |
| Failure should halt execution | `(value, error)` |

---

## Thinking Exercise

What does this print, and why is it problematic?

```go
func getData() (string, error) {
    return "partial data", errors.New("incomplete read")
}

func main() {
    data, err := getData()
    fmt.Println("Data:", data)
    if err != nil {
        fmt.Println("Error:", err)
    }
}
```

---

## Answer

```
Data: partial data
Error: incomplete read
```

**Problem:** The code uses `data` before checking the error!

In Go's convention, when error is non-nil, the value should not be used. This function returns data WITH an error, which is unusual and potentially confusing.

**Fix at call site:**
```go
data, err := getData()
if err != nil {
    fmt.Println("Error:", err)
    return
}
fmt.Println("Data:", data)
```

**Or fix the function to follow conventions:**
```go
func getData() (string, error) {
    // On error, return zero value
    return "", errors.New("incomplete read")
}
```

---

## Key Takeaways

1. **Multiple returns replace exceptions** — visible, local error handling
2. **`(value, error)` is the primary pattern** — error always last
3. **Check error immediately** — before using the value
4. **Return early on error** — avoid deep nesting
5. **Error non-nil → don't use the value** — standard convention
6. **`(value, bool)` for absence** — when missing is not an error
7. **Named returns document intent** — `(count int, found bool)`

---

## What's Next

In Lesson 16, we'll explore **Error Handling Philosophy** — diving deep into Go's approach to errors.

---

**When you're ready, say "continue" to proceed to Lesson 16.**
