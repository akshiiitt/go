# Lesson 31: Worker Pools & Pipelines

## Concept Goal

By the end of this lesson, you should understand:
- The worker pool pattern
- Pipeline patterns
- Fan-out and fan-in
- Practical concurrent design

---

## The Worker Pool Pattern

A fixed number of workers processing jobs from a shared queue:

```
             ┌─────────┐
             │  Jobs   │
             │ Channel │
             └────┬────┘
                  │
      ┌───────────┼───────────┐
      ▼           ▼           ▼
  ┌────────┐ ┌────────┐ ┌────────┐
  │Worker 1│ │Worker 2│ │Worker 3│
  └────┬───┘ └────┬───┘ └────┬───┘
       │          │          │
       └──────────┼──────────┘
                  ▼
             ┌─────────┐
             │ Results │
             │ Channel │
             └─────────┘
```

### Implementation

```go
func worker(id int, jobs <-chan Job, results chan<- Result) {
    for job := range jobs {
        result := process(job)
        results <- result
    }
}

func main() {
    jobs := make(chan Job, 100)
    results := make(chan Result, 100)

    // Start workers
    numWorkers := runtime.NumCPU()
    for i := 0; i < numWorkers; i++ {
        go worker(i, jobs, results)
    }

    // Send jobs
    go func() {
        for _, job := range allJobs {
            jobs <- job
        }
        close(jobs)  // Signal no more jobs
    }()

    // Collect results
    for i := 0; i < len(allJobs); i++ {
        result := <-results
        handleResult(result)
    }
}
```

---

## Why Worker Pools?

### Problem: Unlimited Goroutines

```go
// Dangerous for large datasets
for _, item := range millionItems {
    go process(item)  // Million goroutines!
}
```

Issues:
- Memory exhaustion
- Resource contention
- No backpressure

### Solution: Bounded Workers

```go
// Controlled parallelism
jobs := make(chan Item)
for i := 0; i < 10; i++ {
    go worker(jobs)
}
for _, item := range millionItems {
    jobs <- item  // Blocks if all workers busy
}
```

---

## Semaphore Pattern

Limit concurrency without channels:

```go
type Semaphore chan struct{}

func NewSemaphore(n int) Semaphore {
    return make(chan struct{}, n)
}

func (s Semaphore) Acquire() {
    s <- struct{}{}
}

func (s Semaphore) Release() {
    <-s
}

// Usage
sem := NewSemaphore(10)  // Max 10 concurrent

for _, item := range items {
    sem.Acquire()
    go func(item Item) {
        defer sem.Release()
        process(item)
    }(item)
}
```

---

## Pipeline Pattern

Chain of stages, each running concurrently:

```
  Source ──► Stage 1 ──► Stage 2 ──► Stage 3 ──► Sink
    │            │           │           │         │
  gen()      square()    double()    filter()  consume()
```

### Implementation

```go
// Generator
func generate(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        for _, n := range nums {
            out <- n
        }
        close(out)
    }()
    return out
}

// Square stage
func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in {
            out <- n * n
        }
        close(out)
    }()
    return out
}

// Double stage
func double(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in {
            out <- n * 2
        }
        close(out)
    }()
    return out
}

// Pipeline
func main() {
    ch := generate(1, 2, 3, 4)
    ch = square(ch)
    ch = double(ch)
    
    for result := range ch {
        fmt.Println(result)  // 2, 8, 18, 32
    }
}
```

---

## Fan-Out Pattern

Multiple goroutines reading from the same channel:

```go
func fanOut(in <-chan int, workers int) []<-chan int {
    outputs := make([]<-chan int, workers)
    
    for i := 0; i < workers; i++ {
        outputs[i] = worker(in)  // Each worker reads from same input
    }
    
    return outputs
}

func worker(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in {
            out <- process(n)
        }
        close(out)
    }()
    return out
}
```

---

## Fan-In Pattern

Multiple channels merged into one:

```go
func fanIn(channels ...<-chan int) <-chan int {
    var wg sync.WaitGroup
    out := make(chan int)

    // Start a goroutine for each input channel
    for _, ch := range channels {
        wg.Add(1)
        go func(c <-chan int) {
            defer wg.Done()
            for n := range c {
                out <- n
            }
        }(ch)
    }

    // Close out when all inputs are done
    go func() {
        wg.Wait()
        close(out)
    }()

    return out
}
```

### Complete Fan-Out/Fan-In Example

```go
func main() {
    input := generate(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
    
    // Fan-out to 3 workers
    c1 := worker(input)
    c2 := worker(input)
    c3 := worker(input)
    
    // Fan-in results
    for result := range fanIn(c1, c2, c3) {
        fmt.Println(result)
    }
}
```

---

## Cancellation with Context

Graceful shutdown of pipelines:

```go
func generate(ctx context.Context, nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for _, n := range nums {
            select {
            case <-ctx.Done():
                return  // Cancelled
            case out <- n:
            }
        }
    }()
    return out
}

func main() {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()  // Cleanup
    
    ch := generate(ctx, 1, 2, 3, 4, 5)
    
    for n := range ch {
        if n == 3 {
            cancel()  // Stop the pipeline
            break
        }
        fmt.Println(n)
    }
}
```

---

## Real-World Example: Image Processing

```go
func processImages(paths []string) error {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()

    // Pipeline stages
    files := readFiles(ctx, paths)
    images := decode(ctx, files)
    resized := resize(ctx, images)
    encoded := encode(ctx, resized)

    // Collect results
    for result := range encoded {
        if result.Err != nil {
            cancel()  // Stop on first error
            return result.Err
        }
        save(result)
    }
    
    return nil
}
```

---

## Bounded Worker Pool with Errors

```go
func process(items []Item) error {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()

    var wg sync.WaitGroup
    jobs := make(chan Item)
    errs := make(chan error, 1)  // First error wins

    // Start workers
    for i := 0; i < runtime.NumCPU(); i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for item := range jobs {
                if err := processItem(ctx, item); err != nil {
                    select {
                    case errs <- err:
                        cancel()  // Stop others
                    default:
                    }
                    return
                }
            }
        }()
    }

    // Send jobs
    go func() {
        for _, item := range items {
            select {
            case <-ctx.Done():
                break
            case jobs <- item:
            }
        }
        close(jobs)
    }()

    // Wait and check for errors
    wg.Wait()
    close(errs)
    return <-errs  // nil if no errors
}
```

---

## Thinking Exercise

Design a pipeline that:
1. Reads URLs from a slice
2. Fetches each URL (with concurrency limit of 5)
3. Parses the HTML
4. Extracts all links
5. Collects unique links

What channels and goroutines would you need?

---

## Answer Sketch

```go
func scrapeLinks(urls []string) []string {
    // Channels
    urlChan := make(chan string)
    bodyChan := make(chan string)
    linksChan := make(chan []string)
    
    // Stage 1: Feed URLs
    go func() {
        for _, url := range urls {
            urlChan <- url
        }
        close(urlChan)
    }()
    
    // Stage 2: Fetch (fan-out with semaphore)
    var fetchWg sync.WaitGroup
    sem := make(chan struct{}, 5)  // Max 5 concurrent
    for url := range urlChan {
        fetchWg.Add(1)
        sem <- struct{}{}
        go func(u string) {
            defer fetchWg.Done()
            defer func() { <-sem }()
            body := fetch(u)
            bodyChan <- body
        }(url)
    }
    go func() {
        fetchWg.Wait()
        close(bodyChan)
    }()
    
    // Stage 3: Parse links
    go func() {
        for body := range bodyChan {
            links := parseLinks(body)
            linksChan <- links
        }
        close(linksChan)
    }()
    
    // Collect unique
    seen := make(map[string]bool)
    for links := range linksChan {
        for _, link := range links {
            seen[link] = true
        }
    }
    
    result := make([]string, 0, len(seen))
    for link := range seen {
        result = append(result, link)
    }
    return result
}
```

---

## Key Takeaways

1. **Worker pools limit concurrency** — prevent resource exhaustion
2. **Pipelines chain stages** — each runs concurrently
3. **Fan-out distributes work** — multiple consumers
4. **Fan-in collects results** — multiple producers
5. **Context enables cancellation** — graceful shutdown
6. **Close channels to signal completion** — range exits
7. **Buffered channels provide backpressure** — control flow

---

## Phase 6 Complete!

You've finished **Concurrency (Go's Superpower)**.

You now understand:
- ✅ CSP philosophy
- ✅ Goroutines
- ✅ Channels
- ✅ Select, deadlocks, leaks
- ✅ Worker pools and pipelines

**Phase 7: Packages & Architecture** begins with:
- Lesson 32: Package Design Principles

---

**When you're ready, say "continue" to begin Phase 7 — Lesson 32.**
