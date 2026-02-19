# Lesson 51: io.Reader and io.Writer — The Unix Pipe Pattern

## Concept Goal

By the end of this lesson, you should understand:
- Why `io.Reader` and `io.Writer` are Go's most important interfaces
- How to compose them like Unix pipes
- The key io utilities: `io.Copy`, `io.TeeReader`, `io.MultiWriter`, `io.LimitReader`
- `bufio` for efficient line-by-line reading
- How HTTP, files, compression, and encryption all speak the same language

---

## The Two Most Important Interfaces in Go

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}
```

That's it. Two methods. These two interfaces power almost everything in Go's standard library:
- Files
- Network connections
- HTTP request/response bodies
- Compression (gzip, zlib)
- Encryption
- Hashing
- Buffered I/O
- JSON/XML encoding

---

## The Mental Model: Everything Is a Stream

Think of `io.Reader` as a source of bytes and `io.Writer` as a destination for bytes. Like Unix pipes:

```
Unix:     cat file.txt | gzip | base64 > output.txt
Go:       file → gzipReader → base64Encoder → outputFile
```

In Unix, every command reads from stdin and writes to stdout. In Go, every component reads from `io.Reader` and writes to `io.Writer`. This composability is Go's superpower.

---

## Reading: io.Reader

### The Read Contract

```go
// Read reads up to len(p) bytes into p.
// Returns the number of bytes read and any error.
// Returns io.EOF when the stream is exhausted.
func (r SomeReader) Read(p []byte) (n int, err error)
```

Key rules:
1. `Read` may return fewer bytes than `len(p)` — that's normal
2. `Read` returns `io.EOF` when done (not an error, a signal)
3. A `Read` can return `n > 0` AND `io.EOF` at the same time
4. Never assume one `Read` gets everything

### Reading Manually (Educational — Don't Do This in Production)

```go
file, err := os.Open("data.txt")
if err != nil {
    log.Fatal(err)
}
defer file.Close()

buf := make([]byte, 1024)
for {
    n, err := file.Read(buf)
    if n > 0 {
        fmt.Print(string(buf[:n]))  // Process ONLY the bytes read
    }
    if err == io.EOF {
        break
    }
    if err != nil {
        log.Fatal(err)
    }
}
```

**Why check `n > 0` before checking `err`?** Because a Read can return data AND an error simultaneously. Always process the data first.

### Reading Everything at Once

```go
data, err := io.ReadAll(file)  // Returns []byte of entire contents
if err != nil {
    log.Fatal(err)
}
fmt.Println(string(data))
```

Use `io.ReadAll` for small files. For large files, stream with `Read` or `bufio.Scanner`.

---

## Writing: io.Writer

### The Write Contract

```go
// Write writes len(p) bytes from p.
// Returns the number of bytes written and any error.
// If n < len(p), err must be non-nil.
func (w SomeWriter) Write(p []byte) (n int, err error)
```

### Writing to Files

```go
file, err := os.Create("output.txt")
if err != nil {
    log.Fatal(err)
}
defer file.Close()

n, err := file.Write([]byte("Hello, World!\n"))
// Or use io.WriteString:
n, err = io.WriteString(file, "Hello again!\n")
// Or use fmt.Fprintf:
fmt.Fprintf(file, "Count: %d\n", 42)
```

### Writing to Multiple Destinations

```go
// Write to both a file AND stdout simultaneously
file, _ := os.Create("log.txt")
defer file.Close()

multi := io.MultiWriter(os.Stdout, file)
fmt.Fprintln(multi, "This goes to both console and file")
```

---

## io.Copy — The Bridge

`io.Copy` is the workhorse that connects any Reader to any Writer:

```go
func Copy(dst Writer, src Reader) (written int64, err error)
```

```go
// Copy a file
src, _ := os.Open("source.txt")
dst, _ := os.Create("dest.txt")
defer src.Close()
defer dst.Close()

written, err := io.Copy(dst, src)
fmt.Printf("Copied %d bytes\n", written)
```

```go
// Download a URL to a file
resp, _ := http.Get("https://example.com/data.json")
defer resp.Body.Close()

file, _ := os.Create("data.json")
defer file.Close()

io.Copy(file, resp.Body)  // Streams — doesn't load entire file into memory
```

```go
// Discard output (like /dev/null)
io.Copy(io.Discard, resp.Body)  // Read and throw away
```

---

## Composition: Building Pipelines

### Compress While Writing

```go
import "compress/gzip"

file, _ := os.Create("data.gz")
defer file.Close()

gz := gzip.NewWriter(file)
defer gz.Close()

fmt.Fprintln(gz, "This will be compressed")
// Data flows: string → gzip compressor → file
```

### Decompress While Reading

```go
file, _ := os.Open("data.gz")
defer file.Close()

gz, _ := gzip.NewReader(file)
defer gz.Close()

data, _ := io.ReadAll(gz)
fmt.Println(string(data))
// Data flows: file → gzip decompressor → []byte
```

### Hash While Copying

```go
import "crypto/sha256"

file, _ := os.Open("important.dat")
defer file.Close()

hasher := sha256.New()
tee := io.TeeReader(file, hasher)  // Reads from file, writes copy to hasher

data, _ := io.ReadAll(tee)
hash := hasher.Sum(nil)
fmt.Printf("Data: %d bytes, SHA256: %x\n", len(data), hash)
```

`io.TeeReader` splits a stream: everything read from it is also written to the provided Writer. Like the Unix `tee` command.

### The Full Pipeline

```go
// Read a file, compress it, compute its hash, write to output
input, _ := os.Open("data.txt")
defer input.Close()

output, _ := os.Create("data.txt.gz")
defer output.Close()

hasher := sha256.New()
multiOut := io.MultiWriter(output, hasher)  // Write to file AND hasher
gz := gzip.NewWriter(multiOut)
defer gz.Close()

io.Copy(gz, input)
// Flow: input → gz compressor → multiWriter → [output file, hasher]
```

---

## bufio — Buffered I/O

`bufio` wraps Readers and Writers with a buffer, reducing system calls and enabling line-by-line reading.

### Reading Lines

```go
file, _ := os.Open("log.txt")
defer file.Close()

scanner := bufio.NewScanner(file)
for scanner.Scan() {
    line := scanner.Text()  // Returns the line WITHOUT the newline
    fmt.Println(line)
}
if err := scanner.Err(); err != nil {
    log.Fatal(err)
}
```

### Reading Lines from Stdin

```go
scanner := bufio.NewScanner(os.Stdin)
fmt.Print("Enter name: ")
if scanner.Scan() {
    name := scanner.Text()
    fmt.Printf("Hello, %s!\n", name)
}
```

### Custom Split Functions

```go
// Split by words instead of lines
scanner := bufio.NewScanner(strings.NewReader("hello world foo bar"))
scanner.Split(bufio.ScanWords)
for scanner.Scan() {
    fmt.Println(scanner.Text())  // "hello", "world", "foo", "bar"
}
```

### Scanner Buffer Size Limit

`bufio.Scanner` has a default max line size of 64KB. For larger lines:

```go
scanner := bufio.NewScanner(file)
buf := make([]byte, 0, 1024*1024)         // 1MB initial
scanner.Buffer(buf, 10*1024*1024)          // 10MB max
```

### Buffered Writer

```go
file, _ := os.Create("output.txt")
defer file.Close()

w := bufio.NewWriter(file)
for i := 0; i < 10000; i++ {
    fmt.Fprintln(w, "line", i)  // Writes to buffer, not disk
}
w.Flush()  // IMPORTANT: flush remaining buffer to disk
```

---

## Who Implements These Interfaces?

| Type | Reader | Writer |
|------|--------|--------|
| `*os.File` | Yes | Yes |
| `*http.Response.Body` | Yes | No |
| `http.ResponseWriter` | No | Yes |
| `*bytes.Buffer` | Yes | Yes |
| `*strings.Reader` | Yes | No |
| `*gzip.Reader` | Yes | No |
| `*gzip.Writer` | No | Yes |
| `*bufio.Reader` | Yes | No |
| `*bufio.Writer` | No | Yes |
| `os.Stdin` | Yes | No |
| `os.Stdout` | No | Yes |
| `crypto/hash.Hash` | No | Yes |
| `net.Conn` | Yes | Yes |

Because they all speak the same interface, you can plug any of them together.

---

## JS Comparison: Streams

```javascript
// Node.js streams are similar but event-based
const fs = require('fs');
const zlib = require('zlib');

fs.createReadStream('input.txt')
  .pipe(zlib.createGzip())
  .pipe(fs.createWriteStream('output.gz'));
```

```go
// Go — same concept, but synchronous and composable
input, _ := os.Open("input.txt")
output, _ := os.Create("output.gz")
gz := gzip.NewWriter(output)

io.Copy(gz, input)

gz.Close()
output.Close()
input.Close()
```

Go's approach is simpler: no event listeners, no backpressure callbacks, no "data" events. Just Read and Write.

---

## Common Utilities

```go
// Limit how much is read
limited := io.LimitReader(bigFile, 1024*1024)  // Read at most 1MB

// Create a Reader from a string
r := strings.NewReader("hello world")

// Create a Reader from bytes
r := bytes.NewReader([]byte{1, 2, 3})

// Combine multiple Readers into one
r := io.MultiReader(header, body, footer)  // Reads header first, then body, then footer

// Read exactly N bytes
buf := make([]byte, 100)
_, err := io.ReadFull(r, buf)  // Error if fewer than 100 bytes available

// Pipe: connected Reader/Writer pair
pr, pw := io.Pipe()
go func() {
    fmt.Fprintln(pw, "hello from goroutine")
    pw.Close()
}()
data, _ := io.ReadAll(pr)
```

---

## Thinking Exercises

1. You receive an `io.Reader` that might contain 100GB of data. How do you process it without running out of memory?

2. Write a function `CountLines(r io.Reader) (int, error)` that counts lines without loading the entire content into memory.

3. How would you write a function that copies data from a Reader to a Writer while printing a progress bar?

4. Why does `http.Response.Body` implement `io.Reader` instead of returning `[]byte`?

---

## Key Takeaways

| Tool | Purpose |
|------|---------|
| `io.Reader` / `io.Writer` | The universal stream interface |
| `io.Copy` | Connect any Reader to any Writer |
| `io.TeeReader` | Read + copy to a Writer |
| `io.MultiWriter` | Write to multiple destinations |
| `bufio.Scanner` | Line-by-line reading |
| `bufio.Writer` | Buffered writes (fewer syscalls) |
| `strings.NewReader` | String → Reader |

> **Mantra: "If your function accepts `io.Reader`, it can handle files, HTTP bodies, compressed streams, and things that don't exist yet."**

---

Next: [Lesson 52: File I/O Patterns](./lesson-52-file-io.md)
