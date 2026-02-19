# Lesson 29: Channels — Correct & Incorrect Use

## Concept Goal

By the end of this lesson, you should understand:
- Channel types and operations
- Buffered vs unbuffered channels
- Common patterns and pitfalls
- When channels are appropriate

---

## What Is a Channel?

A channel is a typed conduit for sending values between goroutines.

```go
ch := make(chan int)  // Channel of int

ch <- 42       // Send
value := <-ch  // Receive
```

---

## Creating Channels

### Unbuffered Channel

```go
ch := make(chan int)
```

- **Send blocks** until someone receives
- **Receive blocks** until someone sends
- Synchronization point

### Buffered Channel

```go
ch := make(chan int, 10)  // Buffer size 10
```

- **Send blocks** only when buffer is full
- **Receive blocks** only when buffer is empty
- Decouples sender and receiver

---

## Unbuffered Channels: Synchronization

```go
func main() {
    ch := make(chan string)
    
    go func() {
        ch <- "Hello"  // Blocks until main receives
    }()
    
    msg := <-ch  // Blocks until goroutine sends
    fmt.Println(msg)
}
```

Both goroutines must be ready:

```
Goroutine 1:    ch <- x     ─────┐
                                  ├─► Transfer happens
Goroutine 2:    y := <-ch   ─────┘
```

---

## Buffered Channels: Decoupling

```go
ch := make(chan int, 3)

ch <- 1  // Doesn't block
ch <- 2  // Doesn't block
ch <- 3  // Doesn't block
ch <- 4  // BLOCKS — buffer full!
```

```
Buffer: [1][2][3]
         ↑     ↑
       Head   Tail

Send when full: blocks
Receive when empty: blocks
```

---

## Channel Direction

### Bidirectional

```go
ch := make(chan int)  // Can send and receive
```

### Send-Only

```go
func producer(ch chan<- int) {
    ch <- 42
    // <-ch  // ERROR: cannot receive
}
```

### Receive-Only

```go
func consumer(ch <-chan int) {
    value := <-ch
    // ch <- 42  // ERROR: cannot send
}
```

### Why Direction Matters

```go
func worker(in <-chan Job, out chan<- Result) {
    for job := range in {
        out <- process(job)
    }
}
```

Compile-time enforcement of communication patterns.

---

## Closing Channels

```go
close(ch)  // No more values will be sent
```

### After Close

```go
ch <- 42      // PANIC: send on closed channel
<-ch          // Returns zero value (if empty)
val, ok := <-ch  // ok is false if closed and empty
```

### Why Close?

To signal "no more data" to receivers:

```go
func producer(ch chan<- int) {
    for i := 0; i < 5; i++ {
        ch <- i
    }
    close(ch)  // Signal: we're done
}

func consumer(ch <-chan int) {
    for val := range ch {  // Exits when ch is closed
        fmt.Println(val)
    }
}
```

---

## Range Over Channel

```go
for msg := range ch {
    process(msg)
}
// Loop exits when ch is closed
```

This is the idiomatic way to consume all values.

---

## Common Patterns

### Pattern 1: Done Channel

```go
func worker(done <-chan struct{}) {
    for {
        select {
        case <-done:
            return  // Exit when done is closed
        default:
            doWork()
        }
    }
}

func main() {
    done := make(chan struct{})
    go worker(done)
    
    time.Sleep(5 * time.Second)
    close(done)  // Signal worker to stop
}
```

### Pattern 2: Result Channel

```go
func fetch(url string) <-chan Result {
    ch := make(chan Result, 1)
    go func() {
        ch <- doFetch(url)
    }()
    return ch
}

result := <-fetch("https://example.com")
```

### Pattern 3: Timeout

```go
select {
case result := <-ch:
    process(result)
case <-time.After(5 * time.Second):
    fmt.Println("Timeout!")
}
```

---

## Incorrect Uses

### Mistake 1: Forgetting to Close

```go
func producer(ch chan<- int) {
    for i := 0; i < 5; i++ {
        ch <- i
    }
    // Forgot close(ch)!
}

func consumer(ch <-chan int) {
    for val := range ch {  // Blocks forever!
        fmt.Println(val)
    }
}
```

### Mistake 2: Closing Receive-Only Channel

```go
func consumer(ch <-chan int) {
    close(ch)  // ERROR: cannot close receive-only channel
}
```

Only the sender should close.

### Mistake 3: Sending on Closed Channel

```go
ch := make(chan int)
close(ch)
ch <- 42  // PANIC!
```

### Mistake 4: Closing nil Channel

```go
var ch chan int
close(ch)  // PANIC: close of nil channel
```

### Mistake 5: Double Close

```go
ch := make(chan int)
close(ch)
close(ch)  // PANIC: close of closed channel
```

---

## Channel Axioms

| Operation | nil channel | closed channel | open channel |
|-----------|-------------|----------------|--------------|
| Send | Block forever | PANIC | Succeeds or blocks |
| Receive | Block forever | Returns zero | Succeeds or blocks |
| Close | PANIC | PANIC | Succeeds |

---

## Buffered vs Unbuffered: When to Use

### Use Unbuffered When:

1. **Synchronization is needed:**
   ```go
   ch <- signal  // Must wait for receiver
   ```

2. **Handoff semantics:**
   ```go
   // Data changes ownership at the moment of transfer
   ```

### Use Buffered When:

1. **Known number of results:**
   ```go
   results := make(chan int, numJobs)
   ```

2. **Burst absorption:**
   ```go
   events := make(chan Event, 100)  // Handle temporary spikes
   ```

3. **Non-blocking sends (with care):**
   ```go
   select {
   case ch <- val:
       // Sent
   default:
       // Buffer full, would block
   }
   ```

---

## JavaScript Comparison

JavaScript doesn't have channels. The closest concepts:

```javascript
// Callback
fetchData(url, (result) => {
    process(result);
});

// Promise
const result = await fetchData(url);

// Event emitter
emitter.on('data', (result) => {
    process(result);
});
```

Go channels are more like typed, blocking queues between goroutines.

---

## Thinking Exercise

What's the output?

```go
ch := make(chan int, 2)
ch <- 1
ch <- 2
close(ch)

for i := 0; i < 4; i++ {
    val, ok := <-ch
    fmt.Printf("val=%d, ok=%t\n", val, ok)
}
```

---

## Answer

```
val=1, ok=true
val=2, ok=true
val=0, ok=false
val=0, ok=false
```

- First two receives get buffered values
- After that, channel is closed and empty, returns zero value with `ok=false`

---

## Key Takeaways

1. **Unbuffered = synchronization point** — both sides must be ready
2. **Buffered = decoupling** — async up to buffer size
3. **Only senders should close** — never receivers
4. **Range exits on close** — idiomatic consumption pattern
5. **Check ok value** — to detect closed channels
6. **nil channels block forever** — useful in select
7. **Sending on closed channel panics** — design carefully

---

## What's Next

In Lesson 30, we'll explore **Select, Deadlocks, Leaks** — advanced channel operations and pitfalls.

---

**When you're ready, say "continue" to proceed to Lesson 30.**
