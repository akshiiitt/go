# Lesson 42: Refactoring JS Thinking into Go Thinking

## Concept Goal

By the end of this lesson, you should understand:
- Key mental shifts from JavaScript to Go
- Common mistakes from JS background
- How to "think in Go"

---

## The Core Shift

| JavaScript Thinking | Go Thinking |
|---------------------|-------------|
| Everything is dynamic | Everything is explicit |
| Objects are flexible | Structs are fixed |
| Inheritance hierarchy | Composition of behaviors |
| Exceptions for errors | Values for errors |
| Single-threaded async | Multi-threaded concurrent |
| npm install everything | Standard library first |

---

## Shift 1: Types Are Not Optional

### JavaScript

```javascript
function process(data) {
    // data could be anything
    return data.value * 2;
}
```

### Go

```go
func process(data Data) int {
    // data is exactly Data type
    return data.Value * 2
}
```

**Go mindset:** Types are your documentation and safety net.

---

## Shift 2: Errors Are Values, Not Exceptions

### JavaScript

```javascript
try {
    const data = await fetchData();
    process(data);
} catch (error) {
    console.error(error);
}
```

### Go

```go
data, err := fetchData()
if err != nil {
    return fmt.Errorf("fetch failed: %w", err)
}
process(data)
```

**Go mindset:** Handle errors where they happen, not in catch-all blocks.

---

## Shift 3: No Classes, No Inheritance

### JavaScript

```javascript
class Animal {
    speak() { return "..."; }
}

class Dog extends Animal {
    speak() { return "Woof!"; }
}
```

### Go

```go
type Speaker interface {
    Speak() string
}

type Dog struct{}

func (d Dog) Speak() string {
    return "Woof!"
}
```

**Go mindset:** Define behaviors (interfaces), not hierarchies.

---

## Shift 4: Explicit Over Implicit

### JavaScript

```javascript
// 'this' is implicit
class Counter {
    count = 0;
    increment() {
        this.count++;
    }
}

// Imports are explicit but dependencies aren't
import something from './module';
```

### Go

```go
// Receiver is explicit
type Counter struct {
    count int
}

func (c *Counter) Increment() {
    c.count++
}

// Dependencies are explicit
import "fmt"
```

**Go mindset:** If you don't see it in the code, it's not happening.

---

## Shift 5: Concurrency Model

### JavaScript

```javascript
// Single thread, event loop
async function fetchAll() {
    const results = await Promise.all([
        fetch('/api/1'),
        fetch('/api/2'),
    ]);
    return results;
}
```

### Go

```go
// Multiple goroutines, true parallelism
func fetchAll() ([]Result, error) {
    var wg sync.WaitGroup
    results := make([]Result, 2)
    
    wg.Add(2)
    go func() {
        defer wg.Done()
        results[0] = fetch("/api/1")
    }()
    go func() {
        defer wg.Done()
        results[1] = fetch("/api/2")
    }()
    
    wg.Wait()
    return results, nil
}
```

**Go mindset:** Goroutines are cheap, channels coordinate.

---

## Shift 6: No null, There's nil

### JavaScript

```javascript
const user = null;
const name = undefined;
// Both are falsy, often used interchangeably
```

### Go

```go
var user *User = nil  // nil pointer
var name string       // "" (zero value), not nil

// Only reference types can be nil
// Value types have zero values
```

**Go mindset:** Zero values are usable, nil is for reference types.

---

## Common Mistakes from JS Background

### Mistake 1: Ignoring Errors

```go
// JS habit
data, _ := fetchData()  // DON'T ignore errors!

// Go way
data, err := fetchData()
if err != nil {
    return err
}
```

### Mistake 2: Expecting Object Mutation

```go
// JS habit: objects mutate
func updateUser(u User) {
    u.Name = "New"  // This doesn't modify original!
}

// Go way: use pointer
func updateUser(u *User) {
    u.Name = "New"  // Now it does
}
```

### Mistake 3: Looking for this

```go
// There is no 'this' - receiver is explicit
func (c *Counter) Increment() {
    c.count++  // 'c' is the receiver, like 'this'
}
```

### Mistake 4: Async/Await Thinking

```go
// No async/await - use goroutines and channels
go processAsync()  // Fire and forget

// Or with channels
result := <-processWithResult()  // Wait for result
```

### Mistake 5: Dynamic Object Properties

```go
// Can't add properties dynamically
user.newField = "value"  // ERROR!

// Use maps for dynamic data
data := map[string]interface{}{
    "extra": "dynamic value",
}
```

---

## The Go Way Checklist

When writing Go, ask yourself:

1. ✓ **Am I handling the error?**
2. ✓ **Is my type explicit?**
3. ✓ **Do I need a pointer or value?**
4. ✓ **Should this be an interface?**
5. ✓ **Is this concurrent-safe?**
6. ✓ **Can the standard library do this?**

---

## Mental Model Translation

| When you think... | In Go, think... |
|-------------------|-----------------|
| "I'll use a class" | "I'll use a struct with methods" |
| "I'll extend this class" | "I'll embed this struct" |
| "I'll throw an error" | "I'll return an error" |
| "I'll use async/await" | "I'll use goroutines/channels" |
| "I'll install a package" | "Does stdlib have this?" |
| "I'll use null" | "I'll use zero value or *T" |

---

## Key Takeaways

1. **Types are documentation** — embrace them
2. **Errors are values** — handle them explicitly
3. **Composition over inheritance** — embed, don't extend
4. **Explicit over implicit** — no magic
5. **Goroutines over async/await** — lightweight threads
6. **Zero values over null** — usable defaults
7. **Standard library first** — npm ≠ go get

---

## What's Next

In Lesson 43, we'll provide an **Idiomatic Go Checklist** — a quick reference for writing Go the right way.

---

**When you're ready, say "continue" to proceed to Lesson 43.**
