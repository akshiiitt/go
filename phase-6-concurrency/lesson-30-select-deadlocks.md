# Lesson 30: Select, Deadlocks, Leaks

## Concept Goal

By the end of this lesson, you should understand:
- How select works with multiple channels
- Common deadlock scenarios
- Goroutine leak patterns
- Prevention and debugging techniques

---

## The Select Statement

`select` lets you wait on multiple channel operations:

```go
select {
case msg := <-ch1:
    fmt.Println("From ch1:", msg)
case msg := <-ch2:
    fmt.Println("From ch2:", msg)
case ch3 <- value:
    fmt.Println("Sent to ch3")
}
```

### Key Behaviors

1. **Blocks until one case is ready**
2. **If multiple ready, picks one randomly**
3. **executes that case, then continues**

---

## Select with Default

Makes select non-blocking:

```go
select {
case msg := <-ch:
    process(msg)
default:
    // ch is empty, do something else
}
```

### Non-Blocking Send

```go
select {
case ch <- value:
    // Sent successfully
default:
    // Buffer full, dropped
}
```

---

## Select with Timeout

```go
select {
case result := <-ch:
    process(result)
case <-time.After(5 * time.Second):
    fmt.Println("Timeout!")
}
```

### Cancellation with Context

```go
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

select {
case result := <-ch:
    return result, nil
case <-ctx.Done():
    return nil, ctx.Err()
}
```

---

## Empty Select: Block Forever

```go
select {}  // Blocks forever
```

Useful for keeping main() alive when other goroutines do the work.

---

## Deadlocks

A deadlock occurs when goroutines are waiting for each other forever.

### Classic Deadlock: Unbuffered Channel in Same Goroutine

```go
func main() {
    ch := make(chan int)
    ch <- 42     // DEADLOCK: No one to receive!
    fmt.Println(<-ch)
}
```

Output:
```
fatal error: all goroutines are asleep - deadlock!
```

### Circular Wait Deadlock

```go
func main() {
    ch1 := make(chan int)
    ch2 := make(chan int)
    
    go func() {
        <-ch1      // Wait for ch1
        ch2 <- 42  // Then send to ch2
    }()
    
    <-ch2      // Wait for ch2 — but goroutine waits for ch1!
    ch1 <- 42  // Never reached
}
```

### Lock Order Deadlock

```go
var mu1, mu2 sync.Mutex

go func() {
    mu1.Lock()
    mu2.Lock()  // Waits for mu2
    // ...
}()

go func() {
    mu2.Lock()
    mu1.Lock()  // Waits for mu1 — Deadlock!
    // ...
}()
```

---

## Detecting Deadlocks

### Go Runtime Detection

Go detects simple deadlocks:

```
fatal error: all goroutines are asleep - deadlock!
```

This only works if ALL goroutines are blocked.

### Race Detector

```bash
go run -race main.go
```

Detects data races (not deadlocks, but related).

---

## Goroutine Leaks

A goroutine leak is a goroutine that runs forever, never exiting.

### Leak Pattern 1: Blocking on Never-Sent Channel

```go
func leak() {
    ch := make(chan int)
    go func() {
        val := <-ch  // Blocks forever — no one sends
        fmt.Println(val)
    }()
    // Function returns, goroutine stuck
}
```

### Leak Pattern 2: Blocked Send

```go
func leak() {
    ch := make(chan int)
    go func() {
        ch <- 42  // Blocks forever — no one receives
    }()
    // Never receive from ch
}
```

### Leak Pattern 3: Infinite Loop Without Exit

```go
func leak() {
    go func() {
        for {
            doWork()  // No way to stop!
        }
    }()
}
```

---

## Preventing Leaks

### Pattern 1: Done Channel

```go
func worker(done <-chan struct{}) {
    for {
        select {
        case <-done:
            return  // Clean exit
        default:
            doWork()
        }
    }
}

done := make(chan struct{})
go worker(done)
// Later:
close(done)  // Signal all workers to exit
```

### Pattern 2: Context Cancellation

```go
func worker(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            return
        default:
            doWork()
        }
    }
}

ctx, cancel := context.WithCancel(context.Background())
go worker(ctx)
// Later:
cancel()
```

### Pattern 3: Buffered Channel

```go
func noLeak() {
    ch := make(chan int, 1)  // Buffered
    go func() {
        ch <- 42  // Doesn't block even if no receiver
    }()
    // Even if we don't receive, goroutine completes
}
```

---

## Detecting Leaks

### Using runtime.NumGoroutine

```go
before := runtime.NumGoroutine()
operation()
after := runtime.NumGoroutine()

if after > before {
    fmt.Printf("Leak! Started with %d, now have %d\n", before, after)
}
```

### Using pprof

```go
import _ "net/http/pprof"

go func() {
    http.ListenAndServe(":6060", nil)
}()
```

Then: `go tool pprof http://localhost:6060/debug/pprof/goroutine`

---

## Advanced Select Patterns

### Disable a Case with nil

```go
var ch1, ch2 chan int

// Disable ch1 case
ch1 = nil  // Operations on nil channel block forever

select {
case <-ch1:
    // Never selected when ch1 is nil
case <-ch2:
    // This is the only active case
}
```

### Priority Select

```go
// Prefer ch1 over ch2
select {
case msg := <-ch1:
    process(msg)
default:
    select {
    case msg := <-ch1:
        process(msg)
    case msg := <-ch2:
        process(msg)
    }
}
```

---

## Common Mistakes with Select

### Mistake: Resource Leak in Loop

```go
for {
    select {
    case <-time.After(time.Second):  // Creates new timer each iteration!
        doWork()
    }
}
```

Fix:

```go
ticker := time.NewTicker(time.Second)
defer ticker.Stop()

for {
    select {
    case <-ticker.C:
        doWork()
    }
}
```

---

## Thinking Exercise

What's wrong with this code?

```go
func fetchAll(urls []string) []string {
    results := make([]string, len(urls))
    
    for i, url := range urls {
        go func(i int, url string) {
            results[i] = fetch(url)
        }(i, url)
    }
    
    return results
}
```

---

## Answer

**Race condition and no synchronization!**

1. Goroutines may still be writing when we return
2. Multiple goroutines write to slice (though different indices, which is safe)
3. Reader may see incomplete results

Fix:

```go
func fetchAll(urls []string) []string {
    results := make([]string, len(urls))
    var wg sync.WaitGroup
    
    for i, url := range urls {
        wg.Add(1)
        go func(i int, url string) {
            defer wg.Done()
            results[i] = fetch(url)
        }(i, url)
    }
    
    wg.Wait()  // Wait for all to complete
    return results
}
```

---

## Key Takeaways

1. **select waits on multiple channels** — first ready wins
2. **default makes select non-blocking** — use carefully
3. **Deadlocks occur with circular waits** — Go detects simple cases
4. **Goroutine leaks are blocked goroutines** — always provide exit
5. **Use done channels or context** — for cancellation
6. **nil channels disable select cases** — useful technique
7. **time.After in loops leaks timers** — use Ticker instead

---

## What's Next

In Lesson 31, we'll explore **Worker Pools & Pipelines** — practical concurrency patterns.

---

**When you're ready, say "continue" to proceed to Lesson 31.**
