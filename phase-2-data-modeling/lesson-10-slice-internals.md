# Lesson 10: Slice Internals & Capacity Model

## Concept Goal

By the end of this lesson, you should understand:
- How slices work at the memory level
- The capacity growth strategy
- Common slice operations and their memory implications
- How to avoid subtle bugs with shared backing arrays

---

## The Slice Header

A slice is a 24-byte struct (on 64-bit systems):

```go
type slice struct {
    array unsafe.Pointer  // 8 bytes — pointer to underlying array
    len   int             // 8 bytes — number of accessible elements
    cap   int             // 8 bytes — total capacity from pointer
}
```

When you assign or pass a slice, **only this 24-byte header is copied**, not the data.

```go
s := []int{1, 2, 3, 4, 5}
t := s  // Copies the header, not the 40 bytes of data (5 × 8 bytes)
```

---

## Visualizing Slice Operations

### Creating a Slice

```go
s := make([]int, 3, 5)
```

```
Header:                 Backing Array:
┌─────────────┐         ┌───┬───┬───┬───┬───┐
│ ptr ────────│────────▶│ 0 │ 0 │ 0 │ - │ - │
│ len: 3      │         └───┴───┴───┴───┴───┘
│ cap: 5      │          [0] [1] [2] [3] [4]
└─────────────┘              └─len─┘
                             └────cap────┘
```

### Slicing a Slice

```go
s := []int{10, 20, 30, 40, 50}
t := s[1:3]  // [20, 30]
```

```
s Header:               Backing Array:
┌─────────────┐         ┌────┬────┬────┬────┬────┐
│ ptr ────────│────────▶│ 10 │ 20 │ 30 │ 40 │ 50 │
│ len: 5      │         └────┴────┴────┴────┴────┘
│ cap: 5      │            ▲
└─────────────┘            │
                           │
t Header:                  │
┌─────────────┐            │
│ ptr ────────│────────────┘ (points to index 1)
│ len: 2      │
│ cap: 4      │  (4 elements from index 1 to end)
└─────────────┘
```

**t's capacity is 4**, not 2 — it can grow into the remaining space.

---

## The Capacity Rule for Sub-Slices

When you create `s[low:high]`:

- `len` = `high - low`
- `cap` = `cap(original) - low`

```go
original := make([]int, 5, 10)  // len=5, cap=10
sub := original[2:5]            // len=3, cap=8

fmt.Println(len(sub))  // 3 (5-2)
fmt.Println(cap(sub))  // 8 (10-2)
```

### Full Slice Expression

You can limit the capacity explicitly:

```go
s := make([]int, 5, 10)
t := s[1:3:5]  // [low:high:max]

fmt.Println(len(t))  // 2 (3-1)
fmt.Println(cap(t))  // 4 (5-1)
```

This prevents `t` from accidentally growing into `s`'s data.

---

## The `append` Growth Strategy

When `append` needs more capacity, Go allocates a new array with extra space.

### Growth Algorithm (Simplified)

```
if cap < 256:
    new_cap = cap * 2
else:
    new_cap = cap + cap/4  (grow by 25%)
```

### Observing Growth

```go
var s []int
for i := 0; i < 10; i++ {
    s = append(s, i)
    fmt.Printf("len=%d cap=%d\n", len(s), cap(s))
}
```

Output:
```
len=1 cap=1
len=2 cap=2
len=3 cap=4
len=4 cap=4
len=5 cap=8
len=6 cap=8
len=7 cap=8
len=8 cap=8
len=9 cap=16
len=10 cap=16
```

Capacity grows: 1 → 2 → 4 → 8 → 16...

---

## Memory Allocation Implications

### Pre-Allocating for Performance

If you know the final size, pre-allocate:

```go
// Slow: Many reallocations
var s []int
for i := 0; i < 1000000; i++ {
    s = append(s, i)
}

// Fast: One allocation
s := make([]int, 0, 1000000)
for i := 0; i < 1000000; i++ {
    s = append(s, i)
}
```

The second version is significantly faster because it avoids repeated copying.

---

## The Shared Backing Array Trap

This is the most common source of slice bugs.

### The Problem

```go
original := []int{1, 2, 3, 4, 5}
subset := original[1:4]  // [2, 3, 4]

// Later, someone appends to subset
subset = append(subset, 99)

// This overwrote original[4]!
fmt.Println(original)  // [1, 2, 3, 4, 99]
```

Why? Because `subset` had capacity remaining (cap was 4, len was 3), so `append` used the existing backing array.

### The Fix: Copy or Limit Capacity

**Option 1: Copy to new slice**

```go
original := []int{1, 2, 3, 4, 5}
subset := make([]int, 3)
copy(subset, original[1:4])

subset = append(subset, 99)  // New backing array
fmt.Println(original)  // [1, 2, 3, 4, 5] — unchanged
```

**Option 2: Limit capacity with full slice expression**

```go
original := []int{1, 2, 3, 4, 5}
subset := original[1:4:4]  // cap = 4-1 = 3, same as len

subset = append(subset, 99)  // Must allocate new array
fmt.Println(original)  // [1, 2, 3, 4, 5] — unchanged
```

---

## Common Slice Operations

### Remove an Element

```go
s := []int{1, 2, 3, 4, 5}
i := 2  // Remove index 2

s = append(s[:i], s[i+1:]...)
fmt.Println(s)  // [1, 2, 4, 5]
```

**Warning:** This modifies the original backing array!

### Insert an Element

```go
s := []int{1, 2, 4, 5}
i := 2
val := 3

s = append(s[:i], append([]int{val}, s[i:]...)...)
fmt.Println(s)  // [1, 2, 3, 4, 5]
```

### Filter (Keep Only Matching Elements)

```go
s := []int{1, 2, 3, 4, 5, 6}
result := s[:0]  // Same backing array, zero length

for _, v := range s {
    if v%2 == 0 {  // Keep even numbers
        result = append(result, v)
    }
}
fmt.Println(result)  // [2, 4, 6]
```

This is memory-efficient — it reuses the backing array.

---

## Memory Leaks with Slices

### The Problem

```go
func getFirstThree(data []byte) []byte {
    return data[:3]  // Holds reference to entire backing array!
}

func main() {
    huge := make([]byte, 1000000)
    small := getFirstThree(huge)
    
    // huge could be garbage collected, but small keeps it alive
    // The entire 1MB is still in memory!
}
```

### The Fix

```go
func getFirstThree(data []byte) []byte {
    result := make([]byte, 3)
    copy(result, data[:3])
    return result  // No reference to original
}
```

---

## Nil Slice vs Empty Slice: Deep Dive

```go
var nilSlice []int           // nil — no backing array
emptySlice := []int{}        // empty — has a backing array (of size 0)
madeSlice := make([]int, 0)  // empty — same as above
```

### Internal Representation

```
nilSlice:
┌─────────────┐
│ ptr: nil    │
│ len: 0      │
│ cap: 0      │
└─────────────┘

emptySlice:
┌─────────────┐        ┌───┐
│ ptr ────────│───────▶│   │ (zero-size array)
│ len: 0      │        └───┘
│ cap: 0      │
└─────────────┘
```

### When Does It Matter?

1. **`nil` check:**
   ```go
   nilSlice == nil     // true
   emptySlice == nil   // false
   ```

2. **JSON encoding:**
   ```go
   json.Marshal(nilSlice)    // null
   json.Marshal(emptySlice)  // []
   ```

3. **Reflection:**
   ```go
   reflect.DeepEqual(nilSlice, emptySlice)  // false
   ```

### Best Practice

For most code, treat nil and empty the same. Both have `len() == 0` and work with `append`, `range`, etc.

---

## Thinking Exercise

What does this print?

```go
func main() {
    s := []int{1, 2, 3, 4}
    a := s[:2]
    b := s[2:]
    
    a = append(a, 10)
    
    fmt.Println(s)
    fmt.Println(a)
    fmt.Println(b)
}
```

Draw the memory diagram if needed.

---

## Answer

```
[1 2 10 4]
[1 2 10]
[10 4]
```

Explanation:
- `a = s[:2]` → a points to s[0], len=2, cap=4
- `b = s[2:]` → b points to s[2], len=2, cap=2
- `a = append(a, 10)` → cap has room, writes 10 to s[2]
- This overwrites b[0]!

```
Before append:
s: [1][2][3][4]
a: ─────┘  └─len─┘
b:       └─len─┘

After append(a, 10):
s: [1][2][10][4]
a: ───────────┘ len=3
b:     └──len──┘
```

---

## Key Takeaways

1. **Slice is a 24-byte header** — pointer, length, capacity
2. **Sub-slices share backing arrays** — be careful with mutations
3. **`append` may or may not allocate** — depends on capacity
4. **Use `copy` for independence** — when you need a true copy
5. **Use full slice expression `s[low:high:max]`** — to limit capacity
6. **Pre-allocate with `make`** — when you know the final size
7. **Watch for memory leaks** — small slices holding large arrays

---

## What's Next

In Lesson 11, we'll explore **Maps (Behavior, Costs, Pitfalls)** — Go's hash table implementation.

---

**When you're ready, say "continue" to proceed to Lesson 11.**
