# Lesson 21: Designing Small Interfaces

## Concept Goal

By the end of this lesson, you should understand:
- Why small interfaces are powerful
- Common Go interface patterns
- How to design your own interfaces
- Interface naming conventions

---

## The Go Philosophy: Small Interfaces

Standard library interfaces are typically tiny:

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type Closer interface {
    Close() error
}

type Stringer interface {
    String() string
}
```

Most have just **one method**.

---

## Why Small?

### 1. Easy to Implement

```go
// One method to implement for io.Reader
type MyReader struct{}

func (r MyReader) Read(p []byte) (int, error) {
    return 0, io.EOF
}
// Done! MyReader is an io.Reader
```

### 2. Easy to Compose

```go
type ReadWriter interface {
    Reader
    Writer
}

type ReadWriteCloser interface {
    Reader
    Writer
    Closer
}
```

Build larger interfaces from small ones.

### 3. More Types Qualify

The larger an interface, the fewer types implement it.

| Interface Size | Implementations |
|----------------|-----------------|
| 1 method | Many types |
| 5 methods | Some types |
| 20 methods | Almost nothing |

### 4. Functions Request Minimum Needed

```go
// Only needs reading
func CountLines(r io.Reader) (int, error) { ... }

// Only needs writing
func WriteHeader(w io.Writer) error { ... }
```

---

## Interface Naming Convention

### Single-Method Interfaces: Method + "er"

| Method | Interface |
|--------|-----------|
| `Read` | `Reader` |
| `Write` | `Writer` |
| `Close` | `Closer` |
| `String` | `Stringer` |
| `Flush` | `Flusher` |
| `Handle` | `Handler` |

### Multi-Method Interfaces

Combine names or describe the capability:

```go
type ReadWriter interface { ... }  // Reads and writes
type ReadCloser interface { ... }  // Reads and closes
type Handler interface { ... }     // Handles something
```

---

## Common Standard Library Patterns

### io.Reader / io.Writer

The workhorses of Go I/O:

```go
// Copy from any Reader to any Writer
func io.Copy(dst Writer, src Reader) (int64, error)

// Works with files, network, buffers, compressed streams...
io.Copy(file, httpResponse.Body)
io.Copy(compressor, file)
io.Copy(os.Stdout, strings.NewReader("hello"))
```

### http.Handler

```go
type Handler interface {
    ServeHTTP(ResponseWriter, *Request)
}

// Any type with ServeHTTP is an HTTP handler
type MyHandler struct{}

func (h MyHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "Hello!")
}
```

### http.HandlerFunc

Function adapter pattern:

```go
type HandlerFunc func(ResponseWriter, *Request)

func (f HandlerFunc) ServeHTTP(w ResponseWriter, r *Request) {
    f(w, r)
}

// Allows functions to be handlers
http.Handle("/", http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "Hello!")
}))
```

### sort.Interface

```go
type Interface interface {
    Len() int
    Less(i, j int) bool
    Swap(i, j int)
}
```

Any collection with these three methods can be sorted.

---

## Designing Your Own Interfaces

### Step 1: Start with Concrete Types

Don't design interfaces first. Write concrete types:

```go
type PostgresUserStore struct {
    db *sql.DB
}

func (s *PostgresUserStore) GetUser(id int) (*User, error) { ... }
func (s *PostgresUserStore) SaveUser(u *User) error { ... }
```

### Step 2: Identify Abstraction Points

Where do you need flexibility? Usually:
- Testing (mocking)
- Different implementations
- Plugin systems

### Step 3: Extract Minimal Interface

```go
// Only extract what consumers need
type UserGetter interface {
    GetUser(id int) (*User, error)
}

// Function that needs to read users
func LoadUserProfile(store UserGetter, id int) (*Profile, error) {
    user, err := store.GetUser(id)
    // ...
}
```

### Step 4: Place Interface Near Consumer

Interfaces belong where they're used:

```go
// package profile

// Define interface here, not in the store package
type UserGetter interface {
    GetUser(id int) (*User, error)
}

func LoadProfile(store UserGetter, id int) (*Profile, error) { ... }
```

---

## Anti-Pattern: Interface Pollution

### Bad: Large Pre-Designed Interface

```go
type Repository interface {
    GetUser(id int) (*User, error)
    SaveUser(u *User) error
    DeleteUser(id int) error
    GetAllUsers() ([]*User, error)
    GetUserByEmail(email string) (*User, error)
    GetUsersByRole(role string) ([]*User, error)
    GetProduct(id int) (*Product, error)
    SaveProduct(p *Product) error
    // ... 30 more methods
}
```

Problems:
- Hard to implement for tests
- Forces consumers to care about everything
- Brittle — any change affects all consumers

### Good: Small, Focused Interfaces

```go
type UserReader interface {
    GetUser(id int) (*User, error)
}

type UserWriter interface {
    SaveUser(u *User) error
}

type UserDeleter interface {
    DeleteUser(id int) error
}

// Compose when needed
type UserStore interface {
    UserReader
    UserWriter
    UserDeleter
}
```

---

## The One-Method Interface Pattern

Many powerful patterns use single-method interfaces:

### Functional Options

```go
type Option func(*Config)

// All options implement the same "interface"
func WithTimeout(d time.Duration) Option {
    return func(c *Config) {
        c.Timeout = d
    }
}
```

### Middleware

```go
type Middleware func(http.Handler) http.Handler

func Logger(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        log.Printf("%s %s", r.Method, r.URL)
        next.ServeHTTP(w, r)
    })
}
```

### Validators

```go
type Validator interface {
    Validate() error
}

func ValidateAll(validators ...Validator) error {
    for _, v := range validators {
        if err := v.Validate(); err != nil {
            return err
        }
    }
    return nil
}
```

---

## When NOT to Use Interfaces

### 1. When There's Only One Implementation

```go
// Unnecessary abstraction
type Configurer interface {
    LoadConfig(path string) (*Config, error)
}

type ConfigLoader struct{}
func (c ConfigLoader) LoadConfig(path string) (*Config, error) { ... }

// Just use the struct directly!
```

### 2. For Internal Implementation Details

Not everything needs to be pluggable. It's okay to have concrete types internally.

### 3. When Performance Is Critical

Interface method calls have minimal overhead, but in extremely hot paths, concrete types are faster.

---

## Thinking Exercise

Design interfaces for a notification system that can send via:
- Email
- SMS
- Push notifications

What would your interfaces look like?

---

## Answer

**Good Design:**

```go
// Small, focused
type Sender interface {
    Send(recipient, message string) error
}

// Each implementation
type EmailSender struct { ... }
func (e EmailSender) Send(recipient, message string) error { ... }

type SMSSender struct { ... }
func (s SMSSender) Send(recipient, message string) error { ... }

type PushSender struct { ... }
func (p PushSender) Send(recipient, message string) error { ... }

// Usage
func Notify(s Sender, recipient, message string) error {
    return s.Send(recipient, message)
}
```

**Better if messages differ:**

```go
type Message interface {
    Content() string
    Recipient() string
}

type Sender interface {
    Send(m Message) error
}
```

---

## Key Takeaways

1. **Small interfaces are powerful** — one or two methods ideally
2. **Name pattern: Method + "er"** — Reader, Writer, Handler
3. **Compose from small pieces** — ReadWriteCloser from Reader+Writer+Closer
4. **Define interfaces at consumer** — not at implementation
5. **Don't pre-design interfaces** — extract from concrete types
6. **Avoid interface pollution** — not everything needs an interface
7. **Single-method interfaces enable patterns** — middleware, options, validators

---

## What's Next

In Lesson 22, we'll explore **Interface Pitfalls & Anti-Patterns** — common mistakes when working with interfaces.

---

**When you're ready, say "continue" to proceed to Lesson 22.**
