# Lesson 39: Common Standard Library Patterns

## Concept Goal

By the end of this lesson, you should understand:
- Key packages in the standard library
- Common usage patterns
- When to use standard library vs third-party

---

## The Philosophy

Go's standard library is comprehensive and well-designed. Before reaching for third-party packages, check if the standard library has what you need.

---

## fmt — Formatted I/O

```go
// Print
fmt.Println("Hello")
fmt.Printf("Name: %s, Age: %d\n", name, age)

// Sprint (return string)
s := fmt.Sprintf("Value: %v", value)

// Fprint (write to io.Writer)
fmt.Fprintln(os.Stderr, "error message")

// Scan
var name string
fmt.Scanln(&name)
```

### Common Format Verbs

| Verb | Meaning |
|------|---------|
| `%v` | Default format |
| `%+v` | With field names (structs) |
| `%#v` | Go syntax |
| `%T` | Type |
| `%d` | Integer |
| `%s` | String |
| `%q` | Quoted string |
| `%x` | Hex |
| `%p` | Pointer |

---

## io — I/O Primitives

```go
// Copy everything
io.Copy(dst, src)

// Copy with limit
io.CopyN(dst, src, 1024)

// Read all
data, err := io.ReadAll(reader)

// Multi-writer
w := io.MultiWriter(file, os.Stdout)
fmt.Fprintln(w, "goes to both")

// Pipe
r, w := io.Pipe()
```

---

## os — Operating System Interface

```go
// Files
f, err := os.Open("file.txt")     // Read only
f, err := os.Create("file.txt")   // Create/truncate
f, err := os.OpenFile("file.txt", os.O_APPEND|os.O_WRONLY, 0644)
defer f.Close()

// Read entire file
data, err := os.ReadFile("file.txt")

// Write entire file
err := os.WriteFile("file.txt", data, 0644)

// Environment
value := os.Getenv("HOME")
os.Setenv("KEY", "value")

// Working directory
dir, _ := os.Getwd()
os.Chdir("/tmp")

// Exit
os.Exit(1)
```

---

## strings — String Manipulation

```go
strings.Contains(s, "substring")
strings.HasPrefix(s, "prefix")
strings.HasSuffix(s, "suffix")
strings.Split(s, ",")
strings.Join(parts, ",")
strings.TrimSpace(s)
strings.ToLower(s)
strings.ToUpper(s)
strings.Replace(s, "old", "new", -1)  // -1 = all
strings.Fields(s)  // Split on whitespace
strings.Index(s, "substr")  // -1 if not found
```

### strings.Builder

Efficient string concatenation:

```go
var b strings.Builder
b.WriteString("Hello")
b.WriteString(" ")
b.WriteString("World")
result := b.String()
```

---

## strconv — String Conversions

```go
// String to int
i, err := strconv.Atoi("42")

// Int to string
s := strconv.Itoa(42)

// Parse with more control
i, err := strconv.ParseInt("42", 10, 64)  // base 10, 64-bit
f, err := strconv.ParseFloat("3.14", 64)
b, err := strconv.ParseBool("true")

// Format
s := strconv.FormatInt(42, 16)  // "2a"
```

---

## time — Time and Duration

```go
// Current time
now := time.Now()
now.Year(), now.Month(), now.Day()

// Parse time
t, err := time.Parse("2006-01-02", "2024-01-15")

// Format time (Go uses reference time: Mon Jan 2 15:04:05 MST 2006)
s := t.Format("2006-01-02 15:04:05")

// Duration
d := 5 * time.Second
d := time.Hour + 30*time.Minute

// Sleep
time.Sleep(time.Second)

// Timers and tickers
timer := time.NewTimer(time.Second)
<-timer.C

ticker := time.NewTicker(time.Second)
for t := range ticker.C {
    fmt.Println("Tick at", t)
}
ticker.Stop()
```

---

## encoding/json — JSON

```go
// Struct to JSON
type User struct {
    Name  string `json:"name"`
    Email string `json:"email,omitempty"`
}

u := User{Name: "Alice", Email: "a@b.com"}
data, err := json.Marshal(u)

// Pretty print
data, err := json.MarshalIndent(u, "", "  ")

// JSON to struct
var u User
err := json.Unmarshal(data, &u)

// Streaming
decoder := json.NewDecoder(reader)
err := decoder.Decode(&u)

encoder := json.NewEncoder(writer)
err := encoder.Encode(u)
```

---

## net/http — HTTP Client and Server

### Client

```go
// Simple GET
resp, err := http.Get("https://api.example.com")
defer resp.Body.Close()
body, _ := io.ReadAll(resp.Body)

// With custom client
client := &http.Client{Timeout: 10 * time.Second}
resp, err := client.Get(url)

// POST with body
resp, err := http.Post(url, "application/json", bytes.NewReader(data))
```

### Server

```go
http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "Hello!")
})

http.ListenAndServe(":8080", nil)
```

---

## context — Cancellation and Deadlines

```go
// With timeout
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

// With cancellation
ctx, cancel := context.WithCancel(context.Background())
cancel()  // Signal cancellation

// Check cancellation
select {
case <-ctx.Done():
    return ctx.Err()
default:
    // continue
}

// Pass values (use sparingly)
ctx := context.WithValue(parentCtx, "key", "value")
value := ctx.Value("key")
```

---

## sync — Synchronization

```go
// Mutex
var mu sync.Mutex
mu.Lock()
defer mu.Unlock()

// RWMutex
var rw sync.RWMutex
rw.RLock()    // Multiple readers
rw.RUnlock()
rw.Lock()     // Exclusive writer
rw.Unlock()

// WaitGroup
var wg sync.WaitGroup
wg.Add(1)
go func() {
    defer wg.Done()
    // work
}()
wg.Wait()

// Once
var once sync.Once
once.Do(func() {
    // Runs exactly once
})
```

---

## errors — Error Handling (Go 1.13+)

```go
// Create error
err := errors.New("something failed")
err := fmt.Errorf("failed with %d", code)

// Wrap error
err := fmt.Errorf("open config: %w", originalErr)

// Check error type
if errors.Is(err, os.ErrNotExist) {
    // Handle not found
}

// Extract error type
var pathErr *os.PathError
if errors.As(err, &pathErr) {
    fmt.Println(pathErr.Path)
}
```

---

## regexp — Regular Expressions

```go
// Compile once, use many times
re := regexp.MustCompile(`\d+`)

// Match
matched := re.MatchString("hello123")

// Find
match := re.FindString("hello123world456")  // "123"
matches := re.FindAllString("hello123world456", -1)  // ["123", "456"]

// Replace
result := re.ReplaceAllString("hello123", "X")  // "helloX"
```

---

## Key Takeaways

1. **fmt** — formatted I/O, Printf-style
2. **io** — Reader/Writer interfaces, Copy
3. **os** — file operations, environment
4. **strings** — manipulation, Builder
5. **time** — time operations, Duration
6. **encoding/json** — Marshal/Unmarshal
7. **net/http** — client and server
8. **context** — cancellation, timeouts
9. **sync** — Mutex, WaitGroup, Once

---

## What's Next

In Lesson 40, we'll explore **Writing Production-Grade Go** — best practices for production code.

---

**When you're ready, say "continue" to proceed to Lesson 40.**
