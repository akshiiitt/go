# Lesson 3: How Go Thinks About Programs

## Concept Goal

By the end of this lesson, you should understand:
- Go's execution model vs JavaScript's event loop
- Why Go doesn't need `async/await`
- The fundamental difference in how Go programs run

---

## The Mental Model Shift

This lesson is crucial because JavaScript and Go think about program execution in **completely opposite ways**.

| Aspect | JavaScript | Go |
|--------|-----------|-----|
| Execution | Single-threaded, event loop | Multi-threaded, concurrent |
| Async model | Callbacks, Promises, async/await | Goroutines and channels |
| Blocking | Never block the main thread | Blocking is fine |
| I/O | Non-blocking by default | Blocking by default (but cheap) |

---

## JavaScript's Mental Model: The Event Loop

JavaScript runs in a single thread with an event loop:

```
┌─────────────────────────────────────────────────────────┐
│                    JAVASCRIPT ENGINE                    │
│                                                         │
│  ┌─────────────┐     ┌─────────────────────────────┐   │
│  │   Call      │     │      Callback Queue          │   │
│  │   Stack     │     │                              │   │
│  │             │     │  [callback1] [callback2] ... │   │
│  │  [main()]   │     │                              │   │
│  └─────────────┘     └─────────────────────────────┘   │
│         ▲                        │                      │
│         │    EVENT LOOP          │                      │
│         └────────────────────────┘                      │
│              "Is stack empty? Run next callback"        │
└─────────────────────────────────────────────────────────┘
```

**The Rules:**
1. Only one thing runs at a time
2. Long operations are sent elsewhere (browser APIs, Node async operations)
3. When done, callbacks go to the queue
4. Event loop picks callbacks when the stack is empty

### Why JavaScript Is This Way

JavaScript was born in the browser:
- One thread (the UI thread)
- Can't block or the page freezes
- Everything must be async

```javascript
// Can't do this in JavaScript — it would freeze the browser
const result = syncHttpRequest('/api/data');  // blocks everything!

// Must do this instead
fetch('/api/data')
  .then(response => response.json())
  .then(data => console.log(data));
```

---

## Go's Mental Model: OS Threads Managed by Runtime

Go runs a runtime scheduler that multiplexes **goroutines** onto real **OS threads**:

```
┌─────────────────────────────────────────────────────────┐
│                    GO RUNTIME                           │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │           Go Scheduler (manages goroutines)      │   │
│  └─────────────────────────────────────────────────┘   │
│           │              │              │               │
│           ▼              ▼              ▼               │
│     ┌─────────┐    ┌─────────┐    ┌─────────┐          │
│     │ Thread 1│    │ Thread 2│    │ Thread 3│ ...      │
│     └─────────┘    └─────────┘    └─────────┘          │
│     goroutine A    goroutine C    goroutine E          │
│     goroutine B    goroutine D    goroutine F          │
│     ...            ...            ...                   │
└─────────────────────────────────────────────────────────┘
```

**The Rules:**
1. Many things can run at the same time (true parallelism)
2. Goroutines are lightweight (2KB each vs MB for threads)
3. Blocking is fine — the scheduler switches to another goroutine
4. No callback hell needed

---

## The Blocking Difference

### JavaScript: Can't Block

```javascript
// WRONG — blocks entire program
function sleep(ms) {
  const end = Date.now() + ms;
  while (Date.now() < end) {}  // Freezes everything!
}

// RIGHT — non-blocking
function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

await sleep(1000);  // Other code can run during this
```

### Go: Blocking Is Cheap

```go
import "time"

func main() {
    // This is perfectly fine in Go
    time.Sleep(1 * time.Second)
    
    // Other goroutines keep running!
    fmt.Println("Done sleeping")
}
```

When one goroutine sleeps or waits for I/O, the Go scheduler runs other goroutines.

---

## Practical Comparison: HTTP Requests

### JavaScript: Async Required

```javascript
async function fetchUsers() {
    const response = await fetch('/api/users');
    const users = await response.json();
    return users;
}

async function fetchPosts() {
    const response = await fetch('/api/posts');
    const posts = await response.json();
    return posts;
}

// Parallel execution requires Promise.all
async function fetchAll() {
    const [users, posts] = await Promise.all([
        fetchUsers(),
        fetchPosts()
    ]);
    return { users, posts };
}
```

### Go: Synchronous Code, Parallel Execution

```go
func fetchUsers() ([]User, error) {
    // Looks synchronous, but goroutine is suspended during I/O
    resp, err := http.Get("https://api.example.com/users")
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()
    
    var users []User
    if err := json.NewDecoder(resp.Body).Decode(&users); err != nil {
        return nil, err
    }
    return users, nil
}

func fetchPosts() ([]Post, error) {
    resp, err := http.Get("https://api.example.com/posts")
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()
    
    var posts []Post
    if err := json.NewDecoder(resp.Body).Decode(&posts); err != nil {
        return nil, err
    }
    return posts, nil
}

// Parallel execution with goroutines
func fetchAll() ([]User, []Post, error) {
    var users []User
    var posts []Post
    var userErr, postErr error
    
    var wg sync.WaitGroup
    wg.Add(2)
    
    go func() {
        defer wg.Done()
        users, userErr = fetchUsers()
    }()
    
    go func() {
        defer wg.Done()
        posts, postErr = fetchPosts()
    }()
    
    wg.Wait()
    
    if userErr != nil {
        return nil, nil, userErr
    }
    if postErr != nil {
        return nil, nil, postErr
    }
    
    return users, posts, nil
}
```

---

## Why Go Doesn't Need async/await

| Problem | JavaScript Solution | Go Solution |
|---------|---------------------|-------------|
| Don't block the thread | async/await everywhere | Scheduler switches goroutines |
| Run things in parallel | Promise.all | Launch multiple goroutines |
| Wait for completion | await | Channels or WaitGroup |

In Go, **every function is synchronous** in how you write it, but the **runtime handles concurrency** automatically.

---

## The `main` Function and Program Execution

### JavaScript

```javascript
// No strict entry point
console.log("This runs immediately");

// Or with modules, execution starts at import time
```

### Go

```go
package main

import "fmt"

func main() {
    // Program starts HERE
    // When main() returns, program exits
    fmt.Println("Hello, Go!")
}
```

**Critical Point:** When `main()` returns, the program ends — even if goroutines are still running.

```go
func main() {
    go func() {
        time.Sleep(5 * time.Second)
        fmt.Println("This will NEVER print")
    }()
    
    fmt.Println("Main exits immediately")
    // Program ends here, goroutine is killed
}
```

---

## Packages: The Organization Unit

In JavaScript, every file can export anything:

```javascript
// utils.js
export function add(a, b) { return a + b; }
export const PI = 3.14159;
export default class Calculator {}
```

In Go, files belong to **packages**:

```go
// math/add.go
package math

func Add(a, b int) int {
    return a + b
}

const PI = 3.14159
```

Every Go file starts with `package name`.

All files in the same directory must have the same package name.

---

## Import Model

### JavaScript

```javascript
// Relative imports
import { add } from './utils.js';

// Node modules
import express from 'express';

// Can import individual items or whole modules
```

### Go

```go
// Standard library
import "fmt"

// Multiple imports
import (
    "fmt"
    "strings"
    "net/http"
)

// External packages (full path)
import "github.com/gin-gonic/gin"

// Must use everything you import — unused imports are compile errors!
```

### The Blank Identifier: `_`

Sometimes you import a package for its side effects (like registering a database driver) but don't call it directly. Go provides the **blank identifier** `_`:

```go
import (
    "fmt"
    "database/sql"
    _ "github.com/lib/pq"  // Imported for side effect (registers PostgreSQL driver)
)
```

The `_` tells Go: "I know I'm not using this directly — it's intentional." Without it, the compiler would reject the import.

You'll also see `_` used to discard values you don't need:

```go
// You only care about the value, not the index
for _, name := range names {
    fmt.Println(name)
}

// You only care about the error, not the count
_, err := fmt.Fprintf(w, "hello")
```

### Exported vs Unexported: The Capital Letter Rule

Go has no `public` or `private` keywords. Instead, it uses **capitalization**:

```go
package user

// Exported (public) — starts with CAPITAL letter
// Can be used by other packages
type User struct {
    Name string    // Exported field
    age  int       // unexported field — only this package can access it
}

func NewUser(name string) User {   // Exported function
    return User{Name: name, age: 0}
}

func validate(u User) bool {      // unexported function — internal only
    return u.Name != ""
}
```

This is unusual but elegant:
- **Capital letter = exported (public)** — accessible from other packages
- **Lowercase letter = unexported (private)** — only accessible within the same package

No keywords to type, no annotations to add. The name itself carries the visibility. You'll use this in every single Go file you write.

---

## The Compilation Model

### JavaScript: Interpreted/JIT

```
┌──────────────┐     ┌─────────────────┐     ┌──────────────┐
│  Source Code │ ──▶ │   V8 / SpiderMonkey  │ ──▶ │   Execution  │
│  (.js)       │     │   (interprets/JITs)   │     │   (runtime)  │
└──────────────┘     └─────────────────┘     └──────────────┘
```

JavaScript is interpreted. The engine reads source code and executes it.

### Go: Compiled

```
┌──────────────┐     ┌───────────────┐     ┌──────────────┐
│  Source Code │ ──▶ │   Compiler    │ ──▶ │  Binary      │
│  (.go)       │     │   (go build)  │     │  (executable)│
└──────────────┘     └───────────────┘     └──────────────┘
                                                   │
                                                   ▼
                                           ┌──────────────┐
                                           │   Execution  │
                                           │   (direct)   │
                                           └──────────────┘
```

Go compiles to a single binary. No runtime needed. Ship the binary, run anywhere.

---

## The Go Toolchain: Commands You'll Use Every Day

Go comes with a built-in toolchain. Unlike JavaScript where you install separate tools (npm, webpack, prettier, jest, eslint), Go has everything built in:

```bash
# Run a Go file directly (compiles and executes in one step)
go run main.go

# Compile to a binary
go build -o myapp

# Run all tests in the current package
go test ./...

# Format your code (the standard formatter)
gofmt -w .
# or equivalently:
go fmt ./...

# Catch common bugs the compiler misses
go vet ./...

# View documentation for any package or function
go doc fmt.Println
go doc net/http

# Initialize a new module
go mod init github.com/yourname/myapp

# Clean up and download dependencies
go mod tidy

# Automatically modernize code to use newer Go features (Go 1.26+)
go fix ./...

# Run a tool tracked in go.mod (Go 1.24+)
go tool stringer
```

| Command | What It Does | JS Equivalent |
|---------|-------------|---------------|
| `go run` | Compile + execute | `node script.js` |
| `go build` | Compile to binary | (no direct equivalent) |
| `go test` | Run tests | `npm test` (jest/vitest) |
| `go fmt` | Format code | `npx prettier --write .` |
| `go vet` | Static analysis | `npx eslint .` |
| `go doc` | View docs | (open browser to MDN) |
| `go mod init` | Create project | `npm init` |
| `go mod tidy` | Clean dependencies | `npm install` (roughly) |
| `go fix` | Auto-modernize code | (no equivalent) |
| `go tool` | Run tracked dev tools | `npx <tool>` |

The key insight: **you never need to install any of these separately.** When you install Go, you get the entire toolchain. No configuration files, no plugins, no setup.

---

## The `init()` Function: Code That Runs Before `main()`

Every Go package can have an `init()` function that runs automatically before `main()`:

```go
package main

import "fmt"

func init() {
    // This runs FIRST, before main()
    fmt.Println("Initializing...")
}

func main() {
    // This runs SECOND
    fmt.Println("Running!")
}

// Output:
// Initializing...
// Running!
```

**Rules of `init()`:**
- Takes no arguments, returns nothing
- Runs automatically — you never call it
- A file can have multiple `init()` functions (they run in order)
- Different packages' `init()` functions run in import dependency order

**When is `init()` used?**
- Setting up database connections
- Registering drivers (that `_ "github.com/lib/pq"` import triggers an `init()` that registers the PostgreSQL driver)
- Validating configuration at startup

**Warning:** Don't overuse `init()`. It runs implicitly (violating Go's explicitness philosophy), so use it only when truly necessary. You'll see this more in Phase 7 (Packages).

---

## Static vs Dynamic

### JavaScript: Dynamic Types

```javascript
let x = 5;         // x is a number
x = "hello";       // now x is a string ✓
x = [1, 2, 3];     // now x is an array ✓
x.foo();           // runtime error (maybe)
```

Types exist at runtime. Anything can change at any time.

### Go: Static Types

```go
var x int = 5
// x = "hello"    // COMPILE ERROR: cannot use "hello" (string) as int
// x = []int{}    // COMPILE ERROR: cannot use []int as int
```

Types are checked at compile time. The program won't compile if types don't match.

---

## Memory Management

### JavaScript: Garbage Collection (Hidden)

```javascript
function createData() {
    const huge = new Array(1000000);
    return huge[0];
}
// 'huge' is garbage collected... eventually... you can't control it
```

### Go: Garbage Collection (Visible)

```go
func createData() int {
    huge := make([]int, 1000000)
    return huge[0]
}
// 'huge' is garbage collected, but you can reason about when
// Stack vs heap escape is deterministic
```

Go's GC is more predictable and has lower latency than JavaScript's. In **Go 1.26**, the **Green Tea GC** is enabled by default — it reduces GC overhead by 10–40% by processing contiguous memory spans more efficiently. For backend servers, this means more consistent response times with fewer GC pauses.

---

## Thinking Exercise

Consider this JavaScript program:

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Timeout");
}, 0);

Promise.resolve().then(() => {
    console.log("Promise");
});

console.log("End");
```

1. **What order do these print?** (Answer: Start, End, Promise, Timeout)

2. **Why is this order surprising to some people?**

3. **How would you write equivalent behavior in Go?**

---

## The Go Equivalent

```go
func main() {
    fmt.Println("Start")
    
    done := make(chan bool, 2)
    
    go func() {
        // No setTimeout in Go — just do the thing
        fmt.Println("Goroutine 1")
        done <- true
    }()
    
    go func() {
        fmt.Println("Goroutine 2")
        done <- true
    }()
    
    fmt.Println("End")
    
    // Wait for goroutines (or main exits and kills them)
    <-done
    <-done
}
```

**Output order is NOT guaranteed for the goroutines.** They run concurrently.

This is a key difference:
- JavaScript's event loop has deterministic ordering
- Go's goroutines have non-deterministic interleaving

---

## Summary: Two Different Worlds

| Aspect | JavaScript | Go |
|--------|-----------|-----|
| Execution model | Event loop, single thread | Goroutines on multiple threads |
| Async style | Callbacks / Promises / async-await | Goroutines and channels |
| Blocking | Never okay | Perfectly fine |
| Types | Dynamic | Static |
| Compilation | Interpreted/JIT | Compiled to binary |
| Entry point | Loose | `func main()` exactly |
| Memory | GC, opaque | GC, more predictable |

---

## Key Takeaways

1. **Go programs compile to standalone binaries** — no runtime needed
2. **Go is statically typed** — errors caught at compile time
3. **Blocking is okay** because goroutines are cheap and scheduled efficiently
4. **No async/await** because you don't need it — goroutines handle concurrency
5. **Program ends when `main()` ends** — goroutines don't keep the program alive

---

## Phase 0 Complete

You've finished the **Grounding** phase.

You now understand:
- ✅ What Go is and what it refuses to be
- ✅ The three pillars: Simplicity, Explicitness, Stability
- ✅ How Go thinks about program execution

**These mental models are the foundation for everything else.**

---

## What's Next

**Phase 1: Core Language Foundations** begins with:

- Lesson 4: Program Structure & Compilation Model
- Lesson 5: Values, Types, and Memory (Core Mental Model)
- And so on...

We'll start writing real Go code and build the core mental models for data and execution.

---

**When you're ready, say "continue" to begin Phase 1 — Lesson 4.**
