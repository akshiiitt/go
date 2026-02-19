# Lesson 38: Benchmarks & Profiling

## Concept Goal

By the end of this lesson, you should understand:
- Writing benchmarks
- Interpreting results
- CPU and memory profiling
- Optimization techniques

---

## Writing Benchmarks

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(1, 2)
    }
}
```

Run:
```bash
go test -bench=.
go test -bench=BenchmarkAdd
```

Output:
```
BenchmarkAdd-8    1000000000    0.25 ns/op
```
- `8` = GOMAXPROCS
- `1000000000` = iterations run
- `0.25 ns/op` = time per operation

---

## Benchmark Rules

1. Loop `b.N` times
2. Don't use `b.N` in your calculation (it varies)
3. Reset timer if setup needed

```go
func BenchmarkWithSetup(b *testing.B) {
    data := setupLargeData()  // Expensive setup
    b.ResetTimer()            // Don't count setup
    
    for i := 0; i < b.N; i++ {
        process(data)
    }
}
```

---

## Memory Benchmarks

```bash
go test -bench=. -benchmem
```

Output:
```
BenchmarkParse-8  1000000  1024 ns/op  256 B/op  4 allocs/op
```
- `256 B/op` = bytes allocated per operation
- `4 allocs/op` = allocations per operation

### Report Allocations in Code

```go
func BenchmarkAllocs(b *testing.B) {
    b.ReportAllocs()
    for i := 0; i < b.N; i++ {
        // ...
    }
}
```

---

## Sub-Benchmarks

```go
func BenchmarkSizes(b *testing.B) {
    sizes := []int{100, 1000, 10000}
    
    for _, size := range sizes {
        b.Run(fmt.Sprintf("size=%d", size), func(b *testing.B) {
            data := make([]int, size)
            b.ResetTimer()
            for i := 0; i < b.N; i++ {
                process(data)
            }
        })
    }
}
```

---

## Comparing Benchmarks

```bash
go test -bench=. -count=5 > old.txt
# Make changes
go test -bench=. -count=5 > new.txt

go install golang.org/x/perf/cmd/benchstat@latest
benchstat old.txt new.txt
```

Output:
```
name    old time/op  new time/op  delta
Parse   1.02ms ± 1%  0.95ms ± 2%  -6.86%  (p=0.008)
```

---

## CPU Profiling

```bash
go test -bench=. -cpuprofile=cpu.out
go tool pprof cpu.out
```

Common commands in pprof:
```
(pprof) top10       # Top 10 functions
(pprof) top -cum    # By cumulative time
(pprof) list func   # Show function source
(pprof) web         # Open graph in browser
```

### In Your Code

```go
import "runtime/pprof"

f, _ := os.Create("cpu.prof")
pprof.StartCPUProfile(f)
defer pprof.StopCPUProfile()

// Your code
```

---

## Memory Profiling

```bash
go test -bench=. -memprofile=mem.out
go tool pprof mem.out
```

### Find Allocations

```
(pprof) top10 -cum
(pprof) list FunctionName
```

---

## HTTP Profiling

Add to your server:

```go
import _ "net/http/pprof"

go func() {
    http.ListenAndServe(":6060", nil)
}()
```

Access:
```
http://localhost:6060/debug/pprof/
```

Download and analyze:
```bash
go tool pprof http://localhost:6060/debug/pprof/heap
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30
```

---

## Optimization Tips

### 1. Avoid Allocations in Loops

```go
// Bad
for i := 0; i < n; i++ {
    buf := make([]byte, 1024)
    // ...
}

// Good
buf := make([]byte, 1024)
for i := 0; i < n; i++ {
    // reuse buf
}
```

### 2. Pre-Allocate Slices

```go
// Bad
var result []int
for i := 0; i < 1000; i++ {
    result = append(result, i)
}

// Good
result := make([]int, 0, 1000)
for i := 0; i < 1000; i++ {
    result = append(result, i)
}
```

### 3. Use sync.Pool

```go
var bufPool = sync.Pool{
    New: func() interface{} {
        return make([]byte, 4096)
    },
}

func process() {
    buf := bufPool.Get().([]byte)
    defer bufPool.Put(buf)
    // use buf
}
```

### 4. Avoid Interface Boxing in Hot Paths

```go
// Creates allocation
fmt.Println(value)  

// No allocation
buf := strconv.AppendInt(nil, value, 10)
os.Stdout.Write(buf)
```

---

## Key Takeaways

1. **`func BenchmarkXxx(b *testing.B)`** — benchmark signature
2. **Loop `b.N` times** — Go determines iterations
3. **`-benchmem`** — show allocations
4. **`b.ResetTimer()`** — exclude setup time
5. **`go tool pprof`** — analyze profiles
6. **`net/http/pprof`** — HTTP profiling endpoint
7. **Optimize after profiling** — don't guess

---

## What's Next

In Lesson 39, we'll explore **Common Standard Library Patterns** — using Go's rich standard library effectively.

---

**When you're ready, say "continue" to proceed to Lesson 39.**
