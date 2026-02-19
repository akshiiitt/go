# Lesson 16: Error Handling Philosophy

## Concept Goal

By the end of this lesson, you should understand:
- Go's philosophy on errors
- Creating and wrapping errors
- The difference between errors and panics
- Best practices for error handling

---

## The Core Philosophy

> **"Errors are values."** — Rob Pike

In Go, an error is not a special control flow mechanism. It's just a value that implements an interface:

```go
type error interface {
    Error() string
}
```

Any type with an `Error() string` method is an error.

---

## Creating Errors

### Simple Error with `errors.New`

```go
import "errors"

func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}
```

### Formatted Error with `fmt.Errorf`

```go
func openFile(name string) ([]byte, error) {
    if name == "" {
        return nil, fmt.Errorf("openFile: empty filename")
    }
    // ...
}
```

### With Values

```go
userID := 42
return fmt.Errorf("user %d not found", userID)
```

---

## Custom Error Types

When you need to carry additional information:

```go
type ValidationError struct {
    Field   string
    Message string
}

func (e ValidationError) Error() string {
    return fmt.Sprintf("validation error on %s: %s", e.Field, e.Message)
}

func validateUser(u User) error {
    if u.Name == "" {
        return ValidationError{Field: "name", Message: "cannot be empty"}
    }
    if u.Age < 0 {
        return ValidationError{Field: "age", Message: "must be positive"}
    }
    return nil
}
```

### Type Assertion on Custom Errors

```go
err := validateUser(user)
if err != nil {
    if ve, ok := err.(ValidationError); ok {
        fmt.Printf("Field %s: %s\n", ve.Field, ve.Message)
    }
}
```

---

## Error Wrapping (Go 1.13+)

### Wrapping with Context

```go
func loadConfig() error {
    data, err := os.ReadFile("config.json")
    if err != nil {
        return fmt.Errorf("loadConfig: %w", err)  // %w wraps the error
    }
    // ...
}
```

The `%w` verb creates a wrapped error that preserves the original.

### Unwrapping Errors

```go
err := loadConfig()

// Get the wrapped error
unwrapped := errors.Unwrap(err)

// Check if the wrapped error matches a type
if errors.Is(err, os.ErrNotExist) {
    fmt.Println("Config file not found")
}

// Extract a specific error type
var pathErr *os.PathError
if errors.As(err, &pathErr) {
    fmt.Printf("Path: %s\n", pathErr.Path)
}
```

### errors.Is vs errors.As

| Function | Purpose |
|----------|---------|
| `errors.Is(err, target)` | Does err match this specific error value? |
| `errors.As(err, &target)` | Does err contain this error type? Extract it. |

```go
// errors.Is — comparing values
if errors.Is(err, io.EOF) {
    // Handle end of file
}

// errors.As — extracting types
var netErr net.Error
if errors.As(err, &netErr) && netErr.Timeout() {
    // Handle timeout
}
```

---

## Sentinel Errors

Predefined error values for comparison:

```go
// Standard library examples
var ErrNotExist = errors.New("file does not exist")  // os package
var EOF = errors.New("EOF")                          // io package

// Create your own
var (
    ErrUserNotFound = errors.New("user not found")
    ErrUnauthorized = errors.New("unauthorized")
)

// Usage
if errors.Is(err, ErrUserNotFound) {
    http.Error(w, "User not found", 404)
}
```

### Sentinel Error Naming

By convention: `Err` prefix + description

---

## Error Handling Patterns

### Pattern 1: Return Early

```go
func process() error {
    data, err := getData()
    if err != nil {
        return err
    }

    result, err := transform(data)
    if err != nil {
        return err
    }

    return save(result)
}
```

### Pattern 2: Add Context

```go
func process() error {
    data, err := getData()
    if err != nil {
        return fmt.Errorf("process: getting data: %w", err)
    }

    result, err := transform(data)
    if err != nil {
        return fmt.Errorf("process: transforming: %w", err)
    }

    if err := save(result); err != nil {
        return fmt.Errorf("process: saving: %w", err)
    }

    return nil
}
```

### Pattern 3: Collect Multiple Errors

```go
func validateForm(form Form) error {
    var errs []error

    if form.Name == "" {
        errs = append(errs, errors.New("name is required"))
    }
    if form.Email == "" {
        errs = append(errs, errors.New("email is required"))
    }
    if form.Age < 0 {
        errs = append(errs, errors.New("age must be positive"))
    }

    if len(errs) > 0 {
        return errors.Join(errs...)  // Go 1.20+
    }
    return nil
}
```

---

## Errors vs Panics

### Errors: Expected Problems

Use errors for things that can reasonably go wrong:
- File not found
- Network timeout
- Invalid input
- Permission denied

```go
func ReadConfig(path string) (*Config, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, err  // File might not exist — handle gracefully
    }
    // ...
}
```

### Panics: Programmer Bugs

Use panics for things that should never happen:
- Index out of bounds
- Nil pointer dereference
- Violated invariants
- Impossible conditions

```go
func mustParse(s string) *Config {
    cfg, err := parse(s)
    if err != nil {
        panic("mustParse: " + err.Error())  // Only for programmer errors
    }
    return cfg
}
```

### When to Panic

| Panic | Handle as Error |
|-------|-----------------|
| Violated preconditions | Missing file |
| Unrecoverable state | Invalid user input |
| Bug in your code | Network failure |
| `Must*` functions | Database error |

---

## Recover from Panics

```go
func safeOperation() (err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("panic recovered: %v", r)
        }
    }()

    riskyOperation()  // Might panic
    return nil
}
```

**Use sparingly.** Recover is for:
- HTTP handlers (prevent one request from crashing server)
- Library boundaries (don't panic across API boundaries)
- Must-not-crash services

---

## JavaScript Comparison

### JavaScript

```javascript
// Throwing
function divide(a, b) {
    if (b === 0) throw new Error("division by zero");
    return a / b;
}

// Catching
try {
    const result = divide(10, 0);
} catch (error) {
    console.error(error.message);
}
```

### Go

```go
// Returning error
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

// Checking
result, err := divide(10, 0)
if err != nil {
    fmt.Println(err)
    return
}
```

### Key Differences

| JavaScript | Go |
|------------|-----|
| Exceptions unwind the stack | Errors are just values |
| Hidden control flow | Explicit control flow |
| try/catch blocks | if/return statements |
| Any value can be thrown | Implement error interface |

---

## Best Practices

### 1. Handle Every Error

```go
// Bad
result, _ := doSomething()

// Good
result, err := doSomething()
if err != nil {
    // Handle it
}
```

### 2. Add Context When Propagating

```go
// Bad — loses context
if err != nil {
    return err
}

// Good — adds context
if err != nil {
    return fmt.Errorf("loading user %d: %w", id, err)
}
```

### 3. Use Sentinel Errors Sparingly

Only export sentinel errors when callers need to distinguish error types.

### 4. Don't Panic in Libraries

Return errors. Let the caller decide how to handle them.

### 5. Error Messages Should Be Lowercase

```go
// Bad
errors.New("User not found")

// Good
errors.New("user not found")
```

Error messages are often composed: `fmt.Errorf("loading config: %w", err)`

---

## Thinking Exercise

What's wrong with this code?

```go
func saveData(data []byte) error {
    file, err := os.Create("data.txt")
    if err != nil {
        return err
    }

    _, err = file.Write(data)
    if err != nil {
        return err
    }

    return nil
}
```

---

## Answer

**The file is never closed!**

If `Write` fails, the file remains open. Even on success, we don't close it.

**Fix:**

```go
func saveData(data []byte) error {
    file, err := os.Create("data.txt")
    if err != nil {
        return err
    }
    defer file.Close()  // Always closes!

    _, err = file.Write(data)
    if err != nil {
        return err
    }

    return nil
}
```

---

## Key Takeaways

1. **Errors are values** — just an interface with `Error() string`
2. **Handle errors explicitly** — no hidden exceptions
3. **Wrap errors with context** — `fmt.Errorf("...: %w", err)`
4. **Use `errors.Is` and `errors.As`** — for checking wrapped errors
5. **Panics are for bugs** — not for expected failures
6. **Return errors from libraries** — don't panic across boundaries
7. **Add context when propagating** — helps debugging

---

## What's Next

In Lesson 17, we'll explore **Defer (Execution Stack Thinking)** — understanding how defer works and when to use it.

---

**When you're ready, say "continue" to proceed to Lesson 17.**
