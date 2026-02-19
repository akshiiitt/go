# Lesson 20: Implicit Implementation — Why This Is Huge

## Concept Goal

By the end of this lesson, you should understand:
- The power of implicit interface satisfaction
- How it enables loose coupling
- Patterns this unlocks
- Why Go's approach is different from other languages

---

## The Traditional Approach (Explicit)

In Java, C#, TypeScript:

```java
// Define interface
interface Storable {
    void save();
    void load();
}

// Type MUST declare it implements the interface
class User implements Storable {
    public void save() { ... }
    public void load() { ... }
}
```

Problems with explicit implementation:

1. **Forward knowledge required** — User must know about Storable at compile time
2. **Coupling** — User is permanently tied to Storable
3. **Can't retrofit** — Can't make third-party types implement your interfaces

---

## Go's Approach (Implicit)

```go
// User doesn't know or care about interfaces
type User struct {
    Name string
}

func (u User) Save() { ... }
func (u User) Load() { ... }

// Later, anywhere, by anyone:
type Storable interface {
    Save()
    Load()
}

// User automatically implements Storable!
```

---

## Why This Is Revolutionary

### 1. Consumer-Defined Interfaces

You define interfaces where they're **used**, not where types are **defined**:

```go
// In your package
type DataFetcher interface {
    Fetch(url string) ([]byte, error)
}

func ProcessData(f DataFetcher) error {
    data, err := f.Fetch("https://api.example.com")
    if err != nil {
        return err
    }
    // process data
    return nil
}
```

Any type with `Fetch(string) ([]byte, error)` works — you don't need to modify those types.

### 2. Third-Party Type Integration

```go
// os.File has Read() and Write() methods
// Even though io.Reader/Writer were defined later in a different package
var r io.Reader = os.Stdin  // Works!
var w io.Writer = os.Stdout // Works!
```

### 3. Mocking for Tests

```go
// Production code
type UserStore interface {
    GetUser(id int) (*User, error)
}

func HandleRequest(store UserStore, id int) (*User, error) {
    return store.GetUser(id)
}

// Test code — create a mock
type MockStore struct {
    users map[int]*User
}

func (m MockStore) GetUser(id int) (*User, error) {
    if u, ok := m.users[id]; ok {
        return u, nil
    }
    return nil, errors.New("not found")
}

func TestHandleRequest(t *testing.T) {
    mock := MockStore{users: map[int]*User{1: {Name: "Test"}}}
    user, _ := HandleRequest(mock, 1)
    // Assert...
}
```

No mocking frameworks needed. Just define a type with the right methods.

---

## Interface Segregation Principle

> "Clients should not be forced to depend on methods they do not use."

Go makes this natural through small, focused interfaces.

### Bad: Large Interface

```go
type DataStore interface {
    GetUser(id int) (*User, error)
    UpdateUser(u *User) error
    DeleteUser(id int) error
    GetProduct(id int) (*Product, error)
    UpdateProduct(p *Product) error
    DeleteProduct(id int) error
    // ... 20 more methods
}
```

Any consumer must deal with all methods.

### Good: Small Interfaces

```go
type UserGetter interface {
    GetUser(id int) (*User, error)
}

type UserUpdater interface {
    UpdateUser(u *User) error
}

func ListUsers(store UserGetter) ([]*User, error) {
    // Only needs GetUser
}

func SaveUser(store UserUpdater, u *User) error {
    // Only needs UpdateUser
}
```

Functions depend only on what they need.

---

## The Accept Interfaces, Return Structs Pattern

A Go proverb:

> "Accept interfaces, return structs."

### Accept Interfaces

```go
func Copy(dst io.Writer, src io.Reader) (int64, error) {
    // Accepts any Reader and Writer
}
```

This function works with files, network connections, buffers, custom types...

### Return Structs

```go
func NewServer(addr string) *Server {
    return &Server{addr: addr}
}
```

Returning concrete types:
- Gives callers full access to methods
- Allows adding methods without breaking interface contracts
- Avoids nil interface issues

---

## Designing Around Behaviors

Think in terms of **what things do**, not **what things are**.

### Object-Oriented Thinking

```
           Animal
          /      \
       Dog        Cat
      /   \
  Poodle  Bulldog
```

### Go Thinking

```
Speak() string   ← Any type that can speak
Run() distance   ← Any type that can run
Fetch()          ← Any type that can fetch
```

```go
type Speaker interface {
    Speak() string
}

type Runner interface {
    Run() int
}

// A dog can speak and run
type Dog struct{}
func (d Dog) Speak() string { return "Woof" }
func (d Dog) Run() int { return 100 }

// A robot can speak but not run
type Robot struct{}
func (r Robot) Speak() string { return "Beep" }

// Both work with functions that need speakers
func MakeNoise(s Speaker) {
    fmt.Println(s.Speak())
}

MakeNoise(Dog{})   // Works
MakeNoise(Robot{}) // Works
```

---

## Interface Discovery

You can discover interfaces from existing code:

```go
// You have various types:
file, _ := os.Open("data.txt")
buffer := &bytes.Buffer{}
response, _ := http.Get("https://example.com")

// They all have Read() — discover the pattern
type Reader interface {
    Read(p []byte) (n int, err error)
}

// Now write generic code
func ProcessBytes(r Reader) {
    // Works with file, buffer, response.Body, etc.
}
```

---

## Compile-Time Interface Check

Ensure a type implements an interface:

```go
type MyWriter struct{}

func (m MyWriter) Write(p []byte) (int, error) {
    return len(p), nil
}

// Compile-time check
var _ io.Writer = MyWriter{}      // Zero value
var _ io.Writer = (*MyWriter)(nil) // Nil pointer
```

If `MyWriter` doesn't implement `io.Writer`, this won't compile.

---

## The Power of io.Reader / io.Writer

Nearly everything in Go uses these interfaces:

```go
// Files
f, _ := os.Open("file.txt")
io.Copy(os.Stdout, f)

// HTTP responses
resp, _ := http.Get("https://example.com")
io.Copy(os.Stdout, resp.Body)

// Strings
s := strings.NewReader("hello world")
io.Copy(os.Stdout, s)

// Compression
gz, _ := gzip.NewReader(f)
io.Copy(os.Stdout, gz)

// All work with the same io.Copy function!
```

---

## Thinking Exercise

You're writing a logging library. Which design is better?

**Option A:**
```go
type Logger interface {
    Debug(msg string)
    Info(msg string)
    Warn(msg string)
    Error(msg string)
    Fatal(msg string)
    SetLevel(level int)
    GetLevel() int
    AddHook(hook LogHook)
    RemoveHook(name string)
    Close() error
}
```

**Option B:**
```go
type Logger interface {
    Log(level int, msg string)
}
```

---

## Answer

**Option B is better.**

Why?
1. Smaller interfaces are easier to implement
2. Consumers often only need one capability
3. Level-specific methods can be helper functions, not interface requirements
4. Hooks and settings are implementation details, not consumer needs

```go
type Logger interface {
    Log(level int, msg string)
}

// Helper functions on top
func Debug(l Logger, msg string) { l.Log(LevelDebug, msg) }
func Info(l Logger, msg string)  { l.Log(LevelInfo, msg) }
func Error(l Logger, msg string) { l.Log(LevelError, msg) }
```

---

## Key Takeaways

1. **Implicit implementation decouples** — types don't know about interfaces
2. **Consumer defines the interface** — where behavior is needed
3. **Enables mocking without frameworks** — just implement the methods
4. **Keep interfaces small** — one or two methods ideally
5. **Accept interfaces, return structs** — flexibility in, clarity out
6. **Think behaviors, not hierarchies** — what things DO, not what they ARE
7. **Discover interfaces from existing code** — find common patterns

---

## What's Next

In Lesson 21, we'll explore **Designing Small Interfaces** — best practices for interface design in Go.

---

**When you're ready, say "continue" to proceed to Lesson 21.**
