# Lesson 11: Maps — Behavior, Costs, Pitfalls

## Concept Goal

By the end of this lesson, you should understand:
- How Go maps work
- Key constraints and valid types
- Read vs write operations on nil maps
- Common pitfalls and performance considerations

---

## What is a Map?

A map is Go's hash table: a collection of key-value pairs where each key is unique.

```go
ages := map[string]int{
    "Alice": 30,
    "Bob":   25,
}

fmt.Println(ages["Alice"])  // 30
```

### Syntax Breakdown

```go
map[KeyType]ValueType
```

- `KeyType` must be **comparable** (more on this below)
- `ValueType` can be anything

---

## Creating Maps

### Map Literal

```go
scores := map[string]int{
    "math":    95,
    "science": 88,
}
```

### Using `make`

```go
scores := make(map[string]int)       // Empty map
scores := make(map[string]int, 100)  // Hint: expect ~100 entries
```

The size hint is for optimization, not a limit.

### Nil Map (Dangerous!)

```go
var scores map[string]int  // nil map

// Reading works (returns zero value):
val := scores["math"]  // val is 0

// Writing panics!
scores["math"] = 95  // PANIC: assignment to entry in nil map
```

**Always initialize maps before writing!**

---

## Map Operations

### Read

```go
m := map[string]int{"a": 1, "b": 2}

val := m["a"]  // 1
val := m["z"]  // 0 (zero value — key doesn't exist)
```

### The Comma-OK Idiom

```go
val, ok := m["z"]
if ok {
    fmt.Println("Found:", val)
} else {
    fmt.Println("Not found")
}
```

This is the **only way** to distinguish between "key exists with zero value" and "key doesn't exist."

```go
m := map[string]int{"zero": 0}

val1 := m["zero"]    // 0
val2 := m["missing"] // 0 — same!

// Must use comma-ok:
_, ok1 := m["zero"]    // ok1 = true
_, ok2 := m["missing"] // ok2 = false
```

### Write

```go
m["key"] = value
```

### Delete

```go
delete(m, "key")  // Remove key; no error if key doesn't exist
```

### Length

```go
len(m)  // Number of key-value pairs
```

---

## Valid Key Types

Keys must be **comparable** — they must support `==` and `!=`.

| Valid Key Types | Invalid Key Types |
|-----------------|-------------------|
| `int`, `string`, `bool` | `[]slice` (slices) |
| `float32`, `float64` | `map[...]...` (maps) |
| `*pointer` | `func` (functions) |
| `struct` (if all fields comparable) | `struct` (if any field is slice/map/func) |
| `array` (if elements comparable) | |
| `interface{}` (if dynamic value comparable) | |

```go
// Valid:
map[string]int{}
map[int]string{}
map[[3]byte]bool{}  // Array of comparable type

type Point struct { X, Y int }
map[Point]string{}  // Struct with comparable fields

// Invalid:
map[[]int]string{}  // ERROR: slice cannot be map key
map[map[string]int]string{}  // ERROR: map cannot be map key
```

---

## JavaScript Comparison

### JavaScript Object

```javascript
const ages = {
    alice: 30,
    bob: 25
};

// Any value can be a key (converted to string)
const obj = {};
obj[123] = "number";      // Key is "123"
obj[{x: 1}] = "object";   // Key is "[object Object]"
```

### Go Map

```go
ages := map[string]int{
    "alice": 30,
    "bob":   25,
}

// Key types are strict
intMap := map[int]string{
    123: "number",
    456: "another",
}

// Objects as keys? Use structs:
type Point struct { X, Y int }
pointMap := map[Point]string{
    {1, 2}: "origin",
}
```

---

## Maps Are Reference Types

Like slices, maps are passed by reference:

```go
func addEntry(m map[string]int) {
    m["new"] = 100
}

func main() {
    m := map[string]int{"a": 1}
    addEntry(m)
    fmt.Println(m["new"])  // 100 — original modified!
}
```

### But Replacing the Map Doesn't Affect Caller

```go
func replaceMap(m map[string]int) {
    m = map[string]int{"x": 999}  // Local variable, doesn't affect caller
}

func main() {
    m := map[string]int{"a": 1}
    replaceMap(m)
    fmt.Println(m["a"])  // 1 — unchanged
    fmt.Println(m["x"])  // 0 — doesn't exist
}
```

---

## Iteration Order is Random

```go
m := map[string]int{"a": 1, "b": 2, "c": 3}

for k, v := range m {
    fmt.Println(k, v)
}
// Order changes between runs!
```

**This is intentional.** Go randomizes iteration order to prevent developers from relying on what's undefined behavior.

### If You Need Sorted Keys

```go
m := map[string]int{"c": 3, "a": 1, "b": 2}

// Get keys and sort them
keys := make([]string, 0, len(m))
for k := range m {
    keys = append(keys, k)
}
sort.Strings(keys)

// Iterate in sorted order
for _, k := range keys {
    fmt.Println(k, m[k])
}
```

---

## Concurrent Access is Unsafe

Maps are **not safe** for concurrent read/write:

```go
m := make(map[string]int)

go func() {
    for i := 0; i < 1000; i++ {
        m["a"] = i  // Writing
    }
}()

go func() {
    for i := 0; i < 1000; i++ {
        _ = m["a"]  // Reading
    }
}()

// RUNTIME ERROR: fatal error: concurrent map read and map write
```

### The Fix: Use `sync.RWMutex` or `sync.Map`

**Option 1: Mutex**

```go
var mu sync.RWMutex
m := make(map[string]int)

// Write
mu.Lock()
m["a"] = 1
mu.Unlock()

// Read
mu.RLock()
val := m["a"]
mu.RUnlock()
```

**Option 2: sync.Map (for specific use cases)**

```go
var m sync.Map

m.Store("a", 1)
val, ok := m.Load("a")
```

`sync.Map` is optimized for when entries are only written once and read many times, or when many goroutines access disjoint keys.

---

## Maps with Struct Values

### Value Semantics Issue

```go
type Person struct {
    Name string
    Age  int
}

people := map[string]Person{
    "alice": {"Alice", 30},
}

// This doesn't work:
// people["alice"].Age = 31  // ERROR: cannot assign to struct field

// Because m["key"] returns a copy, not a reference
```

### Fix: Use Pointer Values

```go
people := map[string]*Person{
    "alice": {"Alice", 30},
}

people["alice"].Age = 31  // Works!
```

### Alternative: Replace Entire Value

```go
people := map[string]Person{
    "alice": {"Alice", 30},
}

p := people["alice"]
p.Age = 31
people["alice"] = p
```

---

## Common Mistakes

### 1. Writing to nil Map

```go
var m map[string]int
m["key"] = 1  // PANIC!

// Fix:
m := make(map[string]int)
m["key"] = 1  // ✓
```

### 2. Assuming Order

```go
m := map[int]string{1: "a", 2: "b", 3: "c"}
for k, v := range m {
    // WRONG: Don't assume keys come in 1, 2, 3 order
}
```

### 3. Modifying Map During Iteration

```go
m := map[string]int{"a": 1, "b": 2, "c": 3}

for k := range m {
    if k == "b" {
        delete(m, "c")  // Deleting is okay
        m["d"] = 4      // Adding is UNDEFINED behavior!
    }
}
```

Deleting entries during iteration is safe. Adding entries is not.

### 4. Using Floats as Keys

```go
m := map[float64]string{}
m[0.1+0.2] = "value"
fmt.Println(m[0.3])  // "" — not found!

// Because: 0.1 + 0.2 != 0.3 in floating point
```

Floats are technically valid keys, but NaN and precision issues make them dangerous.

---

## Performance Considerations

### Pre-allocate When Possible

```go
// If you know you'll have ~1000 entries
m := make(map[string]int, 1000)
```

This prevents rehashing as the map grows.

### Lookup is O(1) Average

Maps use hash tables, so average lookup is constant time. But:

- Worst case is O(n) if too many hash collisions
- Small maps with <10 entries may be slower than linear search

---

## Thinking Exercise

What does this print?

```go
func main() {
    m := make(map[string]*int)
    
    for _, v := range []string{"a", "b", "c"} {
        i := 0
        m[v] = &i
    }
    
    for k, v := range m {
        fmt.Println(k, *v)
    }
}
```

---

## Answer

```
a 0
b 0
c 0
```

Each iteration creates a **new** `i` variable (because `:=` inside the loop creates a new scope each time). Each key points to a different `i`.

But watch out for this classic bug:

```go
func main() {
    m := make(map[string]*int)
    
    for i, v := range []string{"a", "b", "c"} {
        m[v] = &i  // All point to same loop variable!
    }
    
    for k, v := range m {
        fmt.Println(k, *v)
    }
}
// Prints: a 2, b 2, c 2 (all point to final i value)
```

---

## Key Takeaways

1. **nil maps panic on write** — always initialize with `make` or literal
2. **Use comma-ok to check existence** — `val, ok := m[key]`
3. **Keys must be comparable** — no slices, maps, or funcs
4. **Iteration order is random** — by design
5. **Maps are not concurrent-safe** — use mutex or sync.Map
6. **Maps are reference types** — modifications affect the original
7. **Can't modify struct values directly** — use pointer values or reassign

---

## What's Next

In Lesson 12, we'll explore **Structs (Data-First Design)** — Go's primary way of modeling complex data.

---

**When you're ready, say "continue" to proceed to Lesson 12.**
