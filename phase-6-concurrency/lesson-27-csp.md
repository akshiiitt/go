# Lesson 27: Why Go Chose CSP

## Concept Goal

By the end of this lesson, you should understand:
- What CSP is and why Go uses it
- The difference between shared memory and message passing
- Go's concurrency philosophy
- How this compares to JavaScript's model

---

## The Problem: Concurrent Programming Is Hard

Traditional concurrent programming with shared memory and locks:

```
Thread 1          Thread 2
---------         ---------
read x            read x
x = x + 1         x = x + 1
write x           write x

Result: x could be incremented by 1 or 2!
```

This is a **race condition**. Solutions involve locks:

```go
mutex.Lock()
x = x + 1
mutex.Unlock()
```

But locks lead to:
- Deadlocks
- Livelocks
- Difficult debugging
- Hard-to-reason-about code

---

## CSP: Communicating Sequential Processes

Go chose a different model: **CSP** (Communicating Sequential Processes).

### The Philosophy

> "Do not communicate by sharing memory; instead, share memory by communicating."
> — Go Proverb

### The Idea

Instead of many threads accessing shared data with locks:

```
┌─────────┐     shared     ┌─────────┐
│ Thread 1│◄───────────────►│ Thread 2│
│  🔒     │     memory     │  🔒     │
└─────────┘                └─────────┘
```

CSP uses independent processes that communicate via messages:

```
┌────────────────┐     message     ┌────────────────┐
│   Process A    │────────────────►│   Process B    │
│  (goroutine)   │    (channel)    │  (goroutine)   │
└────────────────┘                 └────────────────┘
```

---

## CSP Origins

CSP was described by Tony Hoare in 1978. The key insight:

> If processes don't share memory, they can't have race conditions on shared state.

Instead of:
- Multiple threads modifying shared data
- Locks to prevent corruption

We have:
- Independent processes with their own data
- Explicit communication through channels

---

## Go's Implementation

### Goroutines

Lightweight concurrent functions:

```go
go doSomething()  // Starts concurrent execution
```

### Channels

Typed conduits for communication:

```go
ch := make(chan int)  // Channel of integers
ch <- 42              // Send
x := <-ch             // Receive
```

### The Pattern

```go
func worker(id int, jobs <-chan int, results chan<- int) {
    for job := range jobs {
        results <- job * 2  // Process and send result
    }
}

func main() {
    jobs := make(chan int, 100)
    results := make(chan int, 100)

    // Start workers
    for i := 0; i < 3; i++ {
        go worker(i, jobs, results)
    }

    // Send jobs
    for i := 0; i < 5; i++ {
        jobs <- i
    }
    close(jobs)

    // Collect results
    for i := 0; i < 5; i++ {
        fmt.Println(<-results)
    }
}
```

---

## JavaScript's Model: Event Loop

JavaScript takes a completely different approach:

```javascript
// JavaScript is single-threaded with an event loop
setTimeout(() => console.log("A"), 0);
Promise.resolve().then(() => console.log("B"));
console.log("C");

// Output: C, B, A
```

### JavaScript Concurrency

- Single thread
- Non-blocking I/O
- Callbacks/Promises/async-await
- No true parallelism (except Web Workers)

### Go Concurrency

- Multiple OS threads
- Goroutines scheduled on threads
- Channels for communication
- True parallelism

---

## Why CSP for Go?

### 1. Simplicity

Channels are easier to reason about than locks:

```go
// CSP style
result := <-worker()

// vs. shared memory style
mutex.Lock()
result := sharedState
mutex.Unlock()
```

### 2. Composability

Channels can be connected like pipes:

```go
func pipeline(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for v := range in {
            out <- process(v)
        }
        close(out)
    }()
    return out
}

// Chain stages
stage1 := source()
stage2 := pipeline(stage1)
stage3 := pipeline(stage2)
```

### 3. Deadlock Detection

Go can detect deadlocks at runtime:

```
fatal error: all goroutines are asleep - deadlock!
```

### 4. Scalability

Goroutines are cheap (2KB stack). You can have millions.

```go
// This is practical in Go
for i := 0; i < 1000000; i++ {
    go smallTask(i)
}
```

---

## CSP Mental Model

Think of goroutines as independent workers in a factory:

```
┌────────────────────────────────────────────────────┐
│                    Factory                          │
│                                                     │
│  ┌─────────┐      ┌─────────┐      ┌─────────┐    │
│  │Worker A │ ───► │Conveyor │ ───► │Worker B │    │
│  └─────────┘      │ (chan)  │      └─────────┘    │
│                   └─────────┘                      │
│                       │                            │
│                       ▼                            │
│                   ┌─────────┐                      │
│                   │Worker C │                      │
│                   └─────────┘                      │
└────────────────────────────────────────────────────┘
```

- Workers don't share workbenches (memory)
- They pass items on conveyors (channels)
- Each worker focuses on its own task

---

## When to Use Channels vs Mutexes

### Use Channels When:

1. **Transferring ownership of data:**
   ```go
   ch <- data  // Now receiver owns data
   ```

2. **Coordinating multiple goroutines:**
   ```go
   done := make(chan struct{})
   // Signal completion
   ```

3. **Building pipelines:**
   ```go
   stage2 := transform(stage1)
   ```

### Use Mutexes When:

1. **Protecting a cache:**
   ```go
   mu.Lock()
   cache[key] = value
   mu.Unlock()
   ```

2. **Simple counters:**
   ```go
   atomic.AddInt64(&counter, 1)
   ```

3. **When channels add unnecessary complexity**

---

## The Go Proverb Explained

> "Don't communicate by sharing memory; share memory by communicating."

**Sharing memory** (traditional):
- Multiple goroutines access same variable
- Need locks to prevent corruption
- Complex coordination

**Communicating to share** (CSP):
- One goroutine "owns" data
- Passes data through channel to another
- Receiver now "owns" it
- No locks needed

---

## Thinking Exercise

Consider a bank account that can receive deposits and withdrawals from multiple sources.

**Shared Memory Approach:**
```go
type Account struct {
    mu      sync.Mutex
    balance int
}

func (a *Account) Deposit(amount int) {
    a.mu.Lock()
    a.balance += amount
    a.mu.Unlock()
}
```

**How would you design this with CSP principles?**

---

## Answer: CSP Approach

```go
type Account struct {
    deposits    chan int
    withdrawals chan int
    balance     chan int
}

func NewAccount() *Account {
    a := &Account{
        deposits:    make(chan int),
        withdrawals: make(chan int),
        balance:     make(chan int),
    }
    go a.run()
    return a
}

func (a *Account) run() {
    var balance int
    for {
        select {
        case amount := <-a.deposits:
            balance += amount
        case amount := <-a.withdrawals:
            balance -= amount
        case a.balance <- balance:
            // Someone reading balance
        }
    }
}

func (a *Account) Deposit(amount int) {
    a.deposits <- amount
}

func (a *Account) Balance() int {
    return <-a.balance
}
```

One goroutine owns the balance. Others communicate via channels.

---

## Key Takeaways

1. **CSP = processes communicating via messages** — not shared memory
2. **Goroutines are lightweight** — can have millions
3. **Channels are typed communication** — safe data transfer
4. **"Share by communicating"** — pass data, don't share it
5. **JavaScript uses event loop** — single thread, callbacks
6. **Go uses CSP** — multiple threads, channels
7. **Both approaches have their place** — channels for coordination, mutexes for simple shared state

---

## What's Next

In Lesson 28, we'll explore **Goroutines (Mental Model)** — understanding these lightweight processes in depth.

---

**When you're ready, say "continue" to proceed to Lesson 28.**
