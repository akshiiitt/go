# Lesson 9: Arrays vs Slices — Deep Dive

## Concept Goal

By the end of this lesson, you should understand:
- Why Go has both arrays AND slices
- When to use each
- The fundamental differences in memory and behavior
- Why slices are used 99% of the time

---

## The Core Distinction

| Feature | Array | Slice |
|---------|-------|-------|
| Size | Fixed at compile time | Dynamic |
| Part of type | Yes (`[5]int` ≠ `[6]int`) | No (`[]int` is always `[]int`) |
| When passed to function | Copied entirely | Header copied (shares data) |
| Common usage | Rare | Extremely common |

---

## Arrays: Fixed-Size Collections

### Declaration

```go
var scores [5]int                    // 5 zeros
grades := [3]int{90, 85, 88}         // Literal with size
auto := [...]int{1, 2, 3, 4, 5}      // Size inferred from elements
```

### Key Property: Size is Part of the Type

```go
var a [3]int
var b [4]int

// a = b  // ✗ ERROR: cannot use [4]int as [3]int

// These are completely different types!
fmt.Printf("%T\n", a)  // [3]int
fmt.Printf("%T\n", b)  // [4]int
```

This is why arrays are rarely used — you can't write a function that accepts arrays of any size.

```go
// This only works for exactly 3-element arrays
func sum(arr [3]int) int {
    return arr[0] + arr[1] + arr[2]
}

sum([3]int{1, 2, 3})  // ✓ Works
sum([4]int{1, 2, 3, 4})  // ✗ ERROR: wrong type
```

### Arrays Are Value Types (Copied!)

```go
a := [3]int{1, 2, 3}
b := a      // Full copy!
b[0] = 100

fmt.Println(a[0])  // 1 (unchanged)
fmt.Println(b[0])  // 100
```

Passing to functions also copies:

```go
func modify(arr [3]int) {
    arr[0] = 999  // Modifies the copy
}

nums := [3]int{1, 2, 3}
modify(nums)
fmt.Println(nums[0])  // 1 (unchanged!)
```

---

## Slices: Dynamic Views into Arrays

### Declaration

```go
var s []int                   // nil slice
s := []int{1, 2, 3}           // Literal (creates backing array)
s := make([]int, 5)           // 5 elements, all zero
s := make([]int, 5, 10)       // Length 5, capacity 10
```

### Slices Have Three Components

A slice is a **small header** containing:

1. **Pointer** — to the first element in the backing array
2. **Length** — number of accessible elements
3. **Capacity** — number of elements in the backing array from the pointer

```
Slice header:
┌─────────────────────────┐
│ ptr ──────────────┐     │
│ len: 3            │     │
│ cap: 5            │     │
└───────────────────│─────┘
                    ▼
Backing array: [10][20][30][  ][  ]
               └─── len ───┘
               └────── cap ──────┘
```

### Getting Length and Capacity

```go
s := make([]int, 3, 5)
fmt.Println(len(s))  // 3
fmt.Println(cap(s))  // 5
```

---

## Creating Slices from Arrays

```go
arr := [5]int{10, 20, 30, 40, 50}

// Slice from array
s := arr[1:4]  // [20, 30, 40]

fmt.Println(len(s))  // 3
fmt.Println(cap(s))  // 4 (from index 1 to end of arr)
```

The slice **shares memory** with the array:

```go
arr := [5]int{10, 20, 30, 40, 50}
s := arr[1:4]

s[0] = 999           // Modifies arr[1]!
fmt.Println(arr[1])  // 999
```

---

## Slice Syntax

```go
arr := [5]int{10, 20, 30, 40, 50}

arr[0:3]   // [10, 20, 30]     — index 0, 1, 2
arr[:3]    // [10, 20, 30]     — from start to 3
arr[2:]    // [30, 40, 50]     — from 2 to end
arr[:]     // [10, 20, 30, 40, 50] — entire array
```

**The pattern:** `arr[start:end]` gives elements from `start` to `end-1`.

---

## Slices Share Underlying Arrays

This is critical to understand:

```go
original := []int{1, 2, 3, 4, 5}
slice1 := original[1:4]  // [2, 3, 4]
slice2 := original[2:5]  // [3, 4, 5]

slice1[1] = 999  // Modifies index 2 in original

fmt.Println(original)  // [1. 2, 999, 4, 5]
fmt.Println(slice1)    // [2, 999, 4]
fmt.Println(slice2)    // [999, 4, 5]
```

```
original: [1][2][999][4][5]
               ▲
slice1:   ────[2][999][4]
slice2:       ───[999][4][5]
```

---

## The `append` Function

```go
s := []int{1, 2, 3}
s = append(s, 4)       // Add one element
s = append(s, 5, 6)    // Add multiple
s = append(s, []int{7, 8}...)  // Append another slice
```

### Critical: `append` May Return a New Backing Array

```go
s := make([]int, 3, 3)  // len=3, cap=3, fully used
s[0], s[1], s[2] = 1, 2, 3

t := append(s, 4)  // No room! New backing array created

s[0] = 999
fmt.Println(s[0])  // 999
fmt.Println(t[0])  // 1 (different backing array!)
```

**Always use the return value of append!**

```go
// Wrong
append(s, 4)  // Return value discarded!

// Right
s = append(s, 4)
```

---

## JavaScript Comparison

### JavaScript Arrays

```javascript
const arr = [1, 2, 3];
arr.push(4);              // Modifies in place
const arr2 = arr;         // Same reference
arr2.push(5);             // Modifies both arr and arr2
console.log(arr);         // [1, 2, 3, 4, 5]
```

### Go Slices

```go
s := []int{1, 2, 3}
s = append(s, 4)         // May create new backing array
s2 := s                  // Same backing array (until capacity exceeded)
s2 = append(s2, 5)       // Might create new array, might not!

// Behavior depends on capacity — be careful!
```

### Key Difference

JavaScript arrays are objects with identity. When you append, you modify the same object.

Go slices are headers pointing to arrays. When you append beyond capacity, you get a new array.

---

## nil vs Empty Slice

```go
var nilSlice []int           // nil
emptySlice := []int{}        // empty, not nil
madeSlice := make([]int, 0)  // empty, not nil

fmt.Println(nilSlice == nil)    // true
fmt.Println(emptySlice == nil)  // false

// But they behave the same for most operations:
fmt.Println(len(nilSlice))    // 0
fmt.Println(len(emptySlice))  // 0

nilSlice = append(nilSlice, 1)  // Works!
```

---

## Copying Slices

Assignment doesn't copy — it shares:

```go
a := []int{1, 2, 3}
b := a
b[0] = 999
fmt.Println(a[0])  // 999
```

To actually copy, use `copy`:

```go
a := []int{1, 2, 3}
b := make([]int, len(a))
copy(b, a)

b[0] = 999
fmt.Println(a[0])  // 1 (unchanged)
fmt.Println(b[0])  // 999
```

---

## Common Mistake: Modifying Slice During Iteration

```go
s := []int{1, 2, 3, 4, 5}

for i, v := range s {
    if v%2 == 0 {
        // Remove even numbers? This doesn't work as expected
        s = append(s[:i], s[i+1:]...)
    }
}
// Produces unexpected results!
```

**Fix:** Iterate backwards, or build a new slice:

```go
// Build new slice
var result []int
for _, v := range s {
    if v%2 != 0 {
        result = append(result, v)
    }
}
```

---

## Common Mistake: Forgetting Slices Share Memory

```go
func process(s []int) []int {
    result := s[1:]  // Shares memory with s!
    result[0] = 999  // Modifies the original!
    return result
}

original := []int{1, 2, 3, 4}
modified := process(original)

fmt.Println(original)  // [1, 999, 3, 4] — surprise!
```

**Fix:** Copy if you need independence:

```go
func process(s []int) []int {
    result := make([]int, len(s)-1)
    copy(result, s[1:])
    result[0] = 999  // Only modifies our copy
    return result
}
```

---

## When to Use Arrays

Arrays are rare, but appropriate when:

1. **Size is truly fixed and small** — e.g., RGB color `[3]byte`
2. **Used as map keys** — slices can't be map keys, arrays can
3. **Crypto/low-level** — exact memory layout matters

```go
// Arrays as map keys
type Point [2]int

visited := make(map[Point]bool)
visited[Point{0, 0}] = true
visited[Point{1, 2}] = true

// Can't do this with slices:
// visited := make(map[[]int]bool)  // ERROR
```

---

## Thinking Exercise

What does this print?

```go
func main() {
    s := make([]int, 2, 4)
    s[0], s[1] = 1, 2
    
    a := append(s, 3)
    b := append(s, 4)
    
    fmt.Println(a)
    fmt.Println(b)
}
```

Hint: What's the capacity situation?

---

## Answer

```
[1 2 4]
[1 2 4]
```

Both `a` and `b` share the same backing array. When we `append(s, 3)`, it writes 3 to index 2. When we `append(s, 4)`, it also writes to index 2 (overwriting 3 with 4). Both `a` and `b` see this change because they point to the same memory.

---

## Key Takeaways

1. **Arrays are fixed-size, size is part of type** — rarely used
2. **Slices are dynamic views into arrays** — used everywhere
3. **Slices are headers** — pointer + length + capacity
4. **Slices share underlying arrays** — modifications affect each other
5. **`append` may create new arrays** — always use return value
6. **Use `copy` for true independence**
7. **nil slices work with `append`, `len`, `range`**

---

## What's Next

In Lesson 10, we'll go deeper into **Slice Internals & Capacity Model** — understanding the mechanics that make slices work.

---

**When you're ready, say "continue" to proceed to Lesson 10.**
