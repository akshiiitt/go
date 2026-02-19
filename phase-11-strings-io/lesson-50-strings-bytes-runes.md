# Lesson 50: Strings, Bytes, and Runes — Go's Text Model

## Concept Goal

By the end of this lesson, you should understand:
- Why Go strings are byte slices, not character arrays
- The difference between `byte`, `rune`, and `string`
- UTF-8 encoding and why Go chose it
- Common pitfalls with string indexing and length
- The `strings`, `bytes`, and `strconv` packages

---

## The Fundamental Truth

In Go, a string is a **read-only slice of bytes**. Not characters. Not runes. Bytes.

```go
s := "Hello"
fmt.Println(len(s))    // 5 — counts BYTES, not characters
fmt.Println(s[0])      // 72 — the byte value of 'H', not the character
fmt.Printf("%c\n", s[0]) // H — interpreted as a character
```

This is radically different from JavaScript:

```javascript
"Hello".length     // 5 — counts UTF-16 code units (≈ characters for ASCII)
"Hello"[0]         // "H" — returns a string
```

---

## UTF-8: Go's Native Encoding

Go source files are UTF-8. Go strings are UTF-8. This was intentional — Rob Pike and Ken Thompson **invented UTF-8**.

### How UTF-8 Works

UTF-8 uses variable-length encoding: 1 to 4 bytes per character.

```
Character    Bytes    Binary
'A'          1 byte   01000001
'é'          2 bytes  11000011 10101001
'世'         3 bytes  11100100 10111000 10010110
'🔥'         4 bytes  11110000 10011111 10010100 10100101
```

### What This Means in Go

```go
s := "Hello, 世界"
fmt.Println(len(s))           // 13 — NOT 9! "世" and "界" are 3 bytes each
fmt.Println(utf8.RuneCountInString(s))  // 9 — the actual character count
```

```
Index:  0  1  2  3  4  5  6  7  8  9  10 11 12
Byte:   H  e  l  l  o  ,     [世-------] [界-------]
Rune:   H  e  l  l  o  ,     世          界
```

---

## Three Types of Text

| Type | What It Is | Size | When to Use |
|------|-----------|------|-------------|
| `byte` | Alias for `uint8` | 1 byte | Raw data, ASCII, binary protocols |
| `rune` | Alias for `int32` | 4 bytes | A Unicode code point (a "character") |
| `string` | Read-only `[]byte` | Variable | Text that won't be modified |

```go
var b byte = 'A'     // 65
var r rune = '世'    // 19990
var s string = "Hi"  // []byte{72, 105}
```

---

## The Indexing Trap

### String indexing returns BYTES, not characters

```go
s := "café"
fmt.Println(s[3])           // 169 — a byte from the 'é' character, NOT 'é'
fmt.Println(len(s))         // 5 — 'é' is 2 bytes
fmt.Printf("%c\n", s[3])   // © — WRONG character! You got half of 'é'
```

This is the #1 source of bugs for developers from other languages.

### Slicing also operates on bytes

```go
s := "café"
fmt.Println(s[:4])   // "caf\xc3" — BROKEN! You sliced in the middle of 'é'
fmt.Println(s[:5])   // "café" — correct, because 'é' ends at byte 5
```

---

## Iterating Over Strings

### `for i` — Iterates over BYTES (usually wrong)

```go
s := "Go是好的"
for i := 0; i < len(s); i++ {
    fmt.Printf("%d: %x\n", i, s[i])
}
// 0: 47    (G)
// 1: 6f    (o)
// 2: e6    (first byte of 是)
// 3: 98    (second byte of 是)
// 4: af    (third byte of 是)
// ... messy byte-by-byte output
```

### `for range` — Iterates over RUNES (usually right)

```go
s := "Go是好的"
for i, r := range s {
    fmt.Printf("%d: %c (U+%04X)\n", i, r, r)
}
// 0: G (U+0047)
// 1: o (U+006F)
// 2: 是 (U+662F)
// 5: 好 (U+597D)
// 8: 的 (U+7684)
```

Notice the indices jump: 0, 1, 2, 5, 8. That's because each Chinese character is 3 bytes. `range` on a string automatically decodes UTF-8.

### JS Comparison

```javascript
for (const ch of "Go是好的") {
    console.log(ch);  // G, o, 是, 好, 的
}
// JavaScript's for...of iterates over code points (similar to Go's range)
```

---

## String Conversions

### string ↔ []byte

```go
s := "hello"
b := []byte(s)     // Copy string into a mutable byte slice
b[0] = 'H'         // Mutate the copy
s2 := string(b)    // "Hello" — creates a new string from bytes
fmt.Println(s)     // "hello" — original unchanged (strings are immutable)
```

### string ↔ []rune

```go
s := "café"
r := []rune(s)      // [99, 97, 102, 233] — each rune is a code point
fmt.Println(len(r)) // 4 — correct character count
r[3] = 'o'
fmt.Println(string(r)) // "cafo"
```

### int ↔ string (GOTCHA)

```go
// WRONG — this converts the int to a Unicode code point!
s := string(65)     // "A" — NOT "65"!
s2 := string(19990) // "世" — NOT "19990"!

// RIGHT — use strconv
s := strconv.Itoa(65)              // "65"
s2 := strconv.FormatInt(19990, 10) // "19990"

// RIGHT — parse string to int
n, err := strconv.Atoi("42")      // n = 42
f, err := strconv.ParseFloat("3.14", 64)  // f = 3.14
```

---

## The `strings` Package — Your Text Toolkit

```go
import "strings"

// Searching
strings.Contains("seafood", "foo")     // true
strings.HasPrefix("GoLang", "Go")      // true
strings.HasSuffix("test.go", ".go")    // true
strings.Index("chicken", "ken")        // 4
strings.Count("cheese", "e")           // 3

// Transforming
strings.ToUpper("go")                  // "GO"
strings.ToLower("GO")                  // "go"
strings.Title("hello world")           // Deprecated — use golang.org/x/text
strings.TrimSpace("  hello  ")         // "hello"
strings.Trim("***hello***", "*")       // "hello"
strings.TrimPrefix("Mr. Smith", "Mr. ") // "Smith"
strings.TrimSuffix("file.go", ".go")  // "file"

// Splitting and Joining
strings.Split("a,b,c", ",")           // ["a", "b", "c"]
strings.SplitN("a,b,c", ",", 2)       // ["a", "b,c"]
strings.Join([]string{"a", "b"}, "-")  // "a-b"
strings.Fields("  foo   bar  baz  ")   // ["foo", "bar", "baz"]

// Replacing
strings.Replace("oink oink", "oink", "moo", 1)  // "moo oink"
strings.ReplaceAll("oink oink", "oink", "moo")   // "moo moo"

// Repeating
strings.Repeat("na", 3)               // "nanana"
```

---

## The `strings.Builder` — Efficient String Concatenation

String concatenation with `+` creates a new string each time (because strings are immutable). For loops, use `strings.Builder`:

```go
// BAD — O(n²) because each + allocates a new string
var s string
for i := 0; i < 1000; i++ {
    s += strconv.Itoa(i)  // Creates 1000 intermediate strings
}

// GOOD — O(n) with strings.Builder
var b strings.Builder
for i := 0; i < 1000; i++ {
    b.WriteString(strconv.Itoa(i))
}
s := b.String()

// Pre-allocate if you know the size
var b strings.Builder
b.Grow(4096)  // Allocate 4KB upfront
```

### JS Comparison

```javascript
// JavaScript optimizes string concatenation internally
let s = "";
for (let i = 0; i < 1000; i++) {
    s += i;  // V8 optimizes this — no O(n²) in practice
}
// But Go's strings.Builder makes the optimization explicit
```

---

## The `bytes` Package — Mutable Text

When you need to manipulate text heavily, convert to `[]byte` first:

```go
import "bytes"

// bytes.Buffer — like strings.Builder but also implements io.Reader
var buf bytes.Buffer
buf.WriteString("Hello")
buf.WriteByte(' ')
buf.WriteString("World")
fmt.Println(buf.String()) // "Hello World"

// bytes has the same functions as strings, but for []byte
bytes.Contains([]byte("seafood"), []byte("foo"))  // true
bytes.Split([]byte("a,b,c"), []byte(","))         // [[]byte("a"), ...]
```

**When to use which:**
- `strings.Builder` — building a string from parts (write-only)
- `bytes.Buffer` — building bytes AND reading them back (read-write, implements `io.Reader`/`io.Writer`)
- `[]byte` manipulation — heavy text processing, then convert back to `string`

---

## String Immutability — Why It Matters

```go
// Strings are immutable — you cannot change them in place
s := "hello"
// s[0] = 'H'  // COMPILE ERROR

// To "change" a string, you create a new one
s = "H" + s[1:]  // "Hello" — new string allocation

// Under the hood, a string is:
type stringHeader struct {
    Data uintptr  // Pointer to the byte array
    Len  int      // Number of bytes
}
```

This means:
- Strings are safe to share between goroutines (no data races)
- Passing strings to functions is cheap (just copies the header: pointer + length)
- But modifying strings requires allocation

---

## Common Patterns

### Checking for Empty Strings

```go
// GOOD — idiomatic
if s == "" { ... }

// Also fine
if len(s) == 0 { ... }

// BAD — unnecessary
if s == "" || len(s) == 0 { ... }
```

### Counting Characters vs Bytes

```go
s := "Hello, 世界"
byteLen := len(s)                      // 13
charLen := utf8.RuneCountInString(s)   // 9
```

### Safe Substring (Rune-Aware)

```go
func Substring(s string, start, end int) string {
    runes := []rune(s)
    if start > len(runes) { start = len(runes) }
    if end > len(runes) { end = len(runes) }
    return string(runes[start:end])
}

Substring("café", 0, 4)  // "café" — correct!
```

---

## Thinking Exercises

1. What does `len("🔥")` return? Why?

2. What does this print?
```go
s := "résumé"
for i := 0; i < len(s); i++ {
    fmt.Printf("%c", s[i])
}
```

3. Why is `string(65)` equal to `"A"` and not `"65"`? How does Go decide?

4. You're processing a 10MB log file line by line. Should you work with `string` or `[]byte`? Why?

---

## Key Takeaways

| Concept | Details |
|---------|---------|
| `string` | Read-only `[]byte`, UTF-8 encoded |
| `len(s)` | Returns BYTES, not characters |
| `range s` | Iterates over RUNES (characters) |
| `s[i]` | Returns a BYTE, not a character |
| `[]rune(s)` | Convert to work with characters |
| `strings.Builder` | Efficient concatenation in loops |
| `strconv.Itoa` | Int to string (NOT `string(n)`) |

> **Mantra: "In Go, strings are bytes. Runes are characters. Know which one you're working with."**

---

Next: [Lesson 51: io.Reader and io.Writer — The Unix Pipe Pattern](./lesson-51-io-reader-writer.md)
