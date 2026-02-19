# Lesson 17: Defer — Execution Stack Thinking

## Concept Goal

By the end of this lesson, you should understand:
- What defer does and why it exists
- Execution order (LIFO)
- Common patterns and use cases
- Gotchas with defer

---

## What Is Defer?

`defer` schedules a function call to be executed **just before the current function returns**.

```go
func main() {
    defer fmt.Println("World")
    fmt.Println("Hello")
}
```

Output:
```
Hello
World
```

The deferred call runs **after** the main function body, **before** it returns to the caller.

---

## Why Defer Exists

### Problem: Resource Cleanup

Without defer, you must remember to clean up at every exit point:

```go
func readFile(name string) (string, error) {
    file, err := os.Open(name)
    if err != nil {
        return "", err
    }
    
    data, err := io.ReadAll(file)
    if err != nil {
        file.Close()  // Don't forget!
        return "", err
    }
    
    file.Close()  // Don't forget here too!
    return string(data), nil
}
```

### Solution: Defer

```go
func readFile(name string) (string, error) {
    file, err := os.Open(name)
    if err != nil {
        return "", err
    }
    defer file.Close()  // Always runs, no matter how we return

    data, err := io.ReadAll(file)
    if err != nil {
        return "", err
    }
    
    return string(data), nil
}
```

Defer guarantees cleanup happens, regardless of:
- Normal return
- Early return
- Panic

---

## LIFO Order: Last In, First Out

Multiple defers are stacked and executed in reverse order:

```go
func main() {
    defer fmt.Println("First")
    defer fmt.Println("Second")
    defer fmt.Println("Third")
}
```

Output:
```
Third
Second
First
```

Think of it as a stack:

```
┌─────────┐
│  Third  │  ← Last defer, executed first
├─────────┤
│ Second  │
├─────────┤
│  First  │  ← First defer, executed last
└─────────┘
```

---

## When Defer Runs

Defer runs:
1. When the surrounding function returns
2. When the surrounding function panics (before the panic propagates)

**NOT** when:
- A block ends
- A loop iteration ends

```go
func main() {
    for i := 0; i < 3; i++ {
        defer fmt.Println(i)  // ALL 3 defers run when main() exits
    }
    fmt.Println("Loop done")
}
```

Output:
```
Loop done
2
1
0
```

---

## Arguments Are Evaluated Immediately

The arguments to the deferred function are evaluated **at the defer statement**, not when it runs:

```go
func main() {
    x := 10
    defer fmt.Println(x)  // x=10 is captured NOW
    x = 20
    fmt.Println(x)
}
```

Output:
```
20
10
```

### The Fix If You Need Late Binding

Use a closure:

```go
func main() {
    x := 10
    defer func() {
        fmt.Println(x)  // Captures reference to x
    }()
    x = 20
    fmt.Println(x)
}
```

Output:
```
20
20
```

---

## Common Patterns

### Pattern 1: Closing Resources

```go
file, err := os.Open("data.txt")
if err != nil {
    return err
}
defer file.Close()

resp, err := http.Get("https://example.com")
if err != nil {
    return err
}
defer resp.Body.Close()

rows, err := db.Query("SELECT ...")
if err != nil {
    return err
}
defer rows.Close()
```

### Pattern 2: Unlocking Mutexes

```go
mu.Lock()
defer mu.Unlock()

// Critical section
// ...
```

### Pattern 3: Recovering from Panics

```go
func safeHandler(w http.ResponseWriter, r *http.Request) {
    defer func() {
        if err := recover(); err != nil {
            log.Printf("Panic: %v", err)
            http.Error(w, "Internal error", 500)
        }
    }()
    
    handleRequest(w, r)  // May panic
}
```

### Pattern 4: Timing

```go
func timeTrack(start time.Time, name string) {
    elapsed := time.Since(start)
    log.Printf("%s took %s", name, elapsed)
}

func slowOperation() {
    defer timeTrack(time.Now(), "slowOperation")  // time.Now() evaluated immediately
    
    // ... slow stuff ...
}
```

### Pattern 5: Modifying Return Values (Named Returns)

```go
func doSomething() (err error) {
    defer func() {
        if err != nil {
            err = fmt.Errorf("doSomething: %w", err)  // Wraps error
        }
    }()
    
    return riskyOperation()
}
```

---

## Loop Defer Gotcha

### Problem

```go
func processFiles(paths []string) error {
    for _, path := range paths {
        f, err := os.Open(path)
        if err != nil {
            return err
        }
        defer f.Close()  // Leaks! All files stay open until function returns
        
        process(f)
    }
    return nil
}
```

All files stay open until the function ends, potentially exhausting file descriptors.

### Solution: Extract to Function

```go
func processFiles(paths []string) error {
    for _, path := range paths {
        if err := processFile(path); err != nil {
            return err
        }
    }
    return nil
}

func processFile(path string) error {
    f, err := os.Open(path)
    if err != nil {
        return err
    }
    defer f.Close()  // Closes when THIS function returns
    
    return process(f)
}
```

### Solution: Use Anonymous Function

```go
func processFiles(paths []string) error {
    for _, path := range paths {
        err := func() error {
            f, err := os.Open(path)
            if err != nil {
                return err
            }
            defer f.Close()
            return process(f)
        }()
        if err != nil {
            return err
        }
    }
    return nil
}
```

---

## Error Handling in Defer

### Ignoring Close Errors (Usually Bad)

```go
file, _ := os.Create("data.txt")
defer file.Close()  // Close() returns error, but we ignore it!
```

### Handling Close Errors

```go
func writeFile(data []byte) (err error) {
    file, err := os.Create("data.txt")
    if err != nil {
        return err
    }
    
    defer func() {
        closeErr := file.Close()
        if err == nil {  // Only set err if no previous error
            err = closeErr
        }
    }()
    
    _, err = file.Write(data)
    return err
}
```

---

## JavaScript Comparison

### JavaScript: try/finally

```javascript
async function readFile(path) {
    let file;
    try {
        file = await openFile(path);
        return await file.read();
    } finally {
        if (file) file.close();
    }
}
```

### Go: defer

```go
func readFile(path string) ([]byte, error) {
    file, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    defer file.Close()
    
    return io.ReadAll(file)
}
```

**Key differences:**

| JavaScript finally | Go defer |
|-------------------|----------|
| One finally block | Multiple defers |
| Always at end of try | Anywhere in function |
| Runs even on throw | Runs even on panic |

---

## Performance Consideration

Defer has a small overhead (allocating a defer record). In hot paths, you might avoid it:

```go
// In hot loops, direct call might be better
func processHot() {
    mu.Lock()
    // ... very short critical section ...
    mu.Unlock()  // Direct call, no defer
}

// For normal code, prefer clarity
func processNormal() {
    mu.Lock()
    defer mu.Unlock()
    
    // ... code ...
}
```

In modern Go, defer overhead is minimal. **Prefer defer for clarity** unless profiling shows it's a problem.

---

## Thinking Exercise

What does this print?

```go
func main() {
    for i := 0; i < 3; i++ {
        defer func(n int) {
            fmt.Print(n)
        }(i)
    }
}
```

And what about this?

```go
func main() {
    for i := 0; i < 3; i++ {
        defer func() {
            fmt.Print(i)
        }()
    }
}
```

---

## Answer

**First version:** `210`
- Argument `i` is evaluated at each defer, capturing 0, 1, 2
- LIFO order prints 2, 1, 0

**Second version:** `333`
- Closure captures reference to `i`
- By the time defers run, `i` is 3 (loop termination value)
- All three closures see `i = 3`

---

## Key Takeaways

1. **Defer schedules cleanup** — runs before function returns
2. **LIFO order** — last defer runs first
3. **Arguments evaluated immediately** — not when defer runs
4. **Use closures for late binding** — capture references
5. **Runs on panic too** — good for cleanup and recover
6. **Watch for loop defers** — extract to separate function
7. **Handle errors in defer** — especially for Close()

---

## What's Next

In Lesson 18, we'll explore **Methods & Receivers** — how Go attaches behavior to types.

---

**When you're ready, say "continue" to proceed to Lesson 18.**
