# Lesson 28: Goroutines — Mental Model

## Concept Goal

By the end of this lesson, you should understand:
- What goroutines are
- How they differ from threads
- How to start and manage goroutines
- Common goroutine patterns

---

## What Is a Goroutine?

A goroutine is a **lightweight concurrent function execution**.

```go
go doSomething()  // Starts goroutine
```

That's it. The `go` keyword launches the function concurrently.

---

## Goroutines vs Threads

| Aspect | OS Threads | Goroutines |
|--------|------------|------------|
| Memory | ~1-2 MB stack | ~2 KB stack (grows as needed) |
| Creation | Expensive (OS call) | Cheap (Go runtime) |
| Switching | OS scheduler | Go scheduler |
| Quantity | Hundreds | Millions |
| Management | Manual | Automatic |

### The Go Scheduler

```
┌─────────────────────────────────────────────────────┐
│                   Go Runtime                         │
│  ┌─────────────────────────────────────────────┐    │
│  │          Go Scheduler (M:N mapping)         │    │
│  └─────────────────────────────────────────────┘    │
│         │              │              │              │
│         ▼              ▼              ▼              │
│    ┌────────┐    ┌────────┐    ┌────────┐          │
│    │Thread 1│    │Thread 2│    │Thread 3│          │
│    └────────┘    └────────┘    └────────┘          │
│     G1  G2        G3  G4        G5  G6             │
│     G7  G8        G9  G10       G11 G12            │
│     ...           ...           ...                 │
└─────────────────────────────────────────────────────┘
```

Many goroutines (G) are multiplexed onto few OS threads.

---

## Starting a Goroutine

### Basic Syntax

```go
func main() {
    go sayHello()  // Starts concurrent execution
    time.Sleep(time.Second)  // Wait (crude way)
}

func sayHello() {
    fmt.Println("Hello!")
}
```

### Anonymous Function

```go
go func() {
    fmt.Println("Hello from goroutine!")
}()
```

### With Arguments

```go
go func(msg string) {
    fmt.Println(msg)
}("Hello!")
```

**Important:** Arguments are evaluated at the `go` statement.

---

## The Main Goroutine

`main()` is itself a goroutine:

```go
func main() {
    go worker()
    // If main() returns, all goroutines are killed!
}
```

When `main()` ends, the program ends — even if goroutines are still running.

---

## Waiting for Goroutines

### Using sync.WaitGroup

```go
func main() {
    var wg sync.WaitGroup
    
    wg.Add(3)  // We'll wait for 3 goroutines
    
    go func() {
        defer wg.Done()  // Signal completion
        task1()
    }()
    
    go func() {
        defer wg.Done()
        task2()
    }()
    
    go func() {
        defer wg.Done()
        task3()
    }()
    
    wg.Wait()  // Block until all Done() called
    fmt.Println("All tasks complete")
}
```

### Using Channels

```go
func main() {
    done := make(chan bool)
    
    go func() {
        doWork()
        done <- true
    }()
    
    <-done  // Wait for signal
    fmt.Println("Work complete")
}
```

---

## Goroutine Lifecycle

```
                  ┌──────────┐
                  │ Created  │
                  └────┬─────┘
         go func()     │
                       ▼
                  ┌──────────┐
        ┌────────│ Runnable │◄────────┐
        │        └────┬─────┘         │
        │             │               │
        │             ▼               │
        │        ┌──────────┐         │
 I/O or │        │ Running  │         │ Scheduled
 chan   │        └────┬─────┘         │
 wait   │             │               │
        │             ▼               │
        │        ┌──────────┐         │
        └───────►│ Waiting  │─────────┘
                 └────┬─────┘
                      │ return or panic
                      ▼
                 ┌──────────┐
                 │   Dead   │
                 └──────────┘
```

---

## Closure Capture Gotcha

Classic mistake:

```go
for i := 0; i < 3; i++ {
    go func() {
        fmt.Println(i)  // Captures reference to i
    }()
}
// Output: 3, 3, 3 (or similar)
```

All goroutines share the same `i`, which is 3 when they run.

### Fix 1: Local Copy

```go
for i := 0; i < 3; i++ {
    i := i  // Shadow with local copy
    go func() {
        fmt.Println(i)
    }()
}
```

### Fix 2: Pass as Argument

```go
for i := 0; i < 3; i++ {
    go func(n int) {
        fmt.Println(n)
    }(i)
}
```

**Note:** Go 1.22+ changed loop variable semantics to avoid this issue.

---

## Goroutine Leaks

Goroutines that never terminate are "leaks":

```go
// LEAK: This goroutine runs forever
func leak() {
    ch := make(chan int)
    go func() {
        for {
            <-ch  // Nothing ever sends, blocks forever
        }
    }()
    // Function returns, but goroutine is stuck
}
```

### Prevention

1. **Always have a way to stop:**
   ```go
   done := make(chan struct{})
   go func() {
       for {
           select {
           case <-done:
               return
           case v := <-ch:
               process(v)
           }
       }
   }()
   ```

2. **Use context for cancellation:**
   ```go
   ctx, cancel := context.WithCancel(context.Background())
   go func() {
       for {
           select {
           case <-ctx.Done():
               return
           default:
               doWork()
           }
       }
   }()
   cancel()  // Stop the goroutine
   ```

---

## Common Patterns

### Fire and Forget

```go
go sendAnalytics(event)  // Don't care about result
```

### Worker Goroutine

```go
func worker(jobs <-chan Job, results chan<- Result) {
    for job := range jobs {
        results <- process(job)
    }
}
```

### Background Loop

```go
go func() {
    ticker := time.NewTicker(time.Minute)
    defer ticker.Stop()
    for range ticker.C {
        cleanup()
    }
}()
```

### Parallel Processing

```go
func processAll(items []Item) []Result {
    results := make([]Result, len(items))
    var wg sync.WaitGroup
    
    for i, item := range items {
        wg.Add(1)
        go func(i int, item Item) {
            defer wg.Done()
            results[i] = process(item)
        }(i, item)
    }
    
    wg.Wait()
    return results
}
```

---

## JavaScript Comparison

### JavaScript: One "Thread" with Async

```javascript
async function fetchAll() {
    const results = await Promise.all([
        fetch('/api/1'),
        fetch('/api/2'),
        fetch('/api/3')
    ]);
    return results;
}
```

### Go: True Parallelism

```go
func fetchAll() []Response {
    var wg sync.WaitGroup
    results := make([]Response, 3)
    
    for i := 0; i < 3; i++ {
        wg.Add(1)
        go func(i int) {
            defer wg.Done()
            results[i] = fetch(urls[i])
        }(i)
    }
    
    wg.Wait()  // Actually runs in parallel on multiple CPUs
    return results
}
```

---

## How Many Goroutines?

### Small Tasks: Many Goroutines

```go
// Fine for I/O-bound work
for _, url := range thousandUrls {
    go fetch(url)
}
```

### CPU-Bound: Match CPU Cores

```go
import "runtime"

workers := runtime.NumCPU()
for i := 0; i < workers; i++ {
    go cpuIntensiveWorker(jobs)
}
```

---

## Thinking Exercise

What's wrong with this code?

```go
func processItems(items []string) {
    for _, item := range items {
        go func() {
            fmt.Println(item)
        }()
    }
}

func main() {
    processItems([]string{"a", "b", "c"})
}
```

---

## Answer

Two problems:

1. **Closure captures `item` by reference** — all print the last item
2. **main() exits immediately** — goroutines may not run at all

Fix:

```go
func processItems(items []string) {
    var wg sync.WaitGroup
    for _, item := range items {
        wg.Add(1)
        item := item  // Local copy
        go func() {
            defer wg.Done()
            fmt.Println(item)
        }()
    }
    wg.Wait()
}
```

---

## Key Takeaways

1. **`go` keyword launches goroutine** — simple syntax
2. **Goroutines are cheap** — use them freely
3. **main() exiting kills all goroutines** — use WaitGroup or channels
4. **Watch for closure capture** — use local copies or arguments
5. **Prevent goroutine leaks** — always have exit path
6. **Use context for cancellation** — standard pattern
7. **For CPU-bound work, match core count**

---

## What's Next

In Lesson 29, we'll explore **Channels (Correct & Incorrect Use)** — the communication mechanism between goroutines.

---

**When you're ready, say "continue" to proceed to Lesson 29.**
