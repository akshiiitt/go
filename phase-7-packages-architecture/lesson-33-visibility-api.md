# Lesson 33: Visibility & API Design

## Concept Goal

By the end of this lesson, you should understand:
- Go's visibility rules
- How to design good public APIs
- Documentation practices
- API versioning

---

## Visibility Rules

Go uses capitalization for visibility:

```go
package user

// Exported (visible outside package)
type User struct { ... }
func Create() *User { ... }
const MaxUsers = 100

// Unexported (package-private)
type credentials struct { ... }
func validate() error { ... }
var defaultTimeout = 30
```

### The Rule

| First Letter | Visibility |
|-------------|------------|
| Uppercase | Exported (public) |
| Lowercase | Unexported (private) |

---

## Struct Field Visibility

```go
type User struct {
    ID       string    // Exported
    Email    string    // Exported
    password string    // Unexported — can't be set outside package
}
```

Outside package:

```go
u := user.User{
    ID:    "123",
    Email: "a@b.com",
    // password: "secret",  // ERROR: cannot refer to unexported field
}
```

---

## Struct Tags and JSON

```go
type User struct {
    ID       string `json:"id"`
    Email    string `json:"email"`
    password string `json:"-"`  // Never serialized, never settable
}
```

This is a common pattern for sensitive data.

---

## API Design Principles

### 1. Accept Interfaces, Return Structs

```go
// Good
func ReadAll(r io.Reader) ([]byte, error) { ... }
func NewServer() *Server { ... }

// Avoid
func NewServer() ServerInterface { ... }  // Loses concrete type benefits
```

### 2. Export Minimally

Only export what consumers need:

```go
package cache

// Exported — the public API
type Cache struct { ... }
func New() *Cache { ... }
func (c *Cache) Get(key string) (interface{}, bool) { ... }
func (c *Cache) Set(key string, value interface{}) { ... }

// Unexported — implementation details
type entry struct { ... }
func (c *Cache) evict() { ... }
func hash(key string) uint64 { ... }
```

### 3. Avoid Global State

```go
// Bad
var DefaultClient = &http.Client{}

func Get(url string) (*Response, error) {
    return DefaultClient.Get(url)
}

// Better — explicit dependency
func Get(client *http.Client, url string) (*Response, error) {
    return client.Get(url)
}
```

### 4. Make Zero Values Useful

```go
// Good: zero value is usable
var buf bytes.Buffer
buf.WriteString("hello")

// Bad: requires initialization
var cache Cache
cache.Set("key", val)  // PANIC: map not initialized
```

---

## Documentation

### Package Documentation

```go
// Package sort provides primitives for sorting slices and user-defined collections.
//
// Example:
//
//	sort.Ints([]int{3, 1, 2})
//
// For custom types, implement sort.Interface.
package sort
```

### Function Documentation

```go
// ReadFile reads the named file and returns the contents.
// A successful call returns err == nil, not err == EOF.
// Because ReadFile reads the whole file, it does not treat
// an EOF from Read as an error to be reported.
func ReadFile(name string) ([]byte, error) {
```

### Struct Documentation

```go
// Server defines parameters for running an HTTP server.
// The zero value for Server is a valid configuration.
type Server struct {
    // Addr specifies the TCP address for the server to listen on,
    // in the form "host:port". If empty, ":http" is used.
    Addr string

    // Handler to invoke, http.DefaultServeMux if nil.
    Handler Handler
}
```

### Running Godoc

```bash
go doc package/name
go doc package/name.Function
godoc -http=:6060  # Web server
```

---

## API Stability Patterns

### Functional Options

```go
type Server struct {
    addr    string
    timeout time.Duration
    logger  Logger
}

type Option func(*Server)

func WithTimeout(d time.Duration) Option {
    return func(s *Server) {
        s.timeout = d
    }
}

func WithLogger(l Logger) Option {
    return func(s *Server) {
        s.logger = l
    }
}

func New(addr string, opts ...Option) *Server {
    s := &Server{addr: addr, timeout: 30 * time.Second}
    for _, opt := range opts {
        opt(s)
    }
    return s
}

// Usage
s := New(":8080", WithTimeout(time.Minute), WithLogger(myLogger))
```

Adding new options is backward compatible.

### Config Struct

```go
type Config struct {
    Addr    string
    Timeout time.Duration
    Logger  Logger
    // Future fields are backward compatible if they have zero value defaults
}

func New(cfg Config) *Server {
    if cfg.Timeout == 0 {
        cfg.Timeout = 30 * time.Second
    }
    return &Server{cfg: cfg}
}
```

---

## Versioning

### Module Versioning

```go
// go.mod
module github.com/user/mylib

go 1.21
```

Versions follow semantic versioning: `v1.2.3`

### Major Version in Path

For v2+, include version in module path:

```go
// go.mod for v2
module github.com/user/mylib/v2
```

```go
// Consumers import with version
import "github.com/user/mylib/v2"
```

---

## Breaking Changes

### What's Breaking

- Removing exported types, functions, methods
- Changing function signatures
- Changing behavior in incompatible ways
- Removing or renaming fields

### What's Not Breaking

- Adding new exported types, functions, methods
- Adding new fields (if zero value is valid)
- Adding new optional parameters (via options pattern)
- Bug fixes (usually)

---

## JavaScript Comparison

### JavaScript: Explicit Exports

```javascript
// explicitly mark what's exported
export function publicFunc() { ... }
function privateFunc() { ... }  // not exported

export default class Main { ... }
```

### Go: Name-Based

```go
func PublicFunc() { ... }    // Exported
func privateFunc() { ... }   // Not exported

type Main struct { ... }     // Exported
type helper struct { ... }   // Not exported
```

---

## Thinking Exercise

What's wrong with this API?

```go
package user

type UserData struct {
    UserID   string
    UserName string
    userPass string
}

func GetUser(userID string) *UserData { ... }
func CreateUser(name, pass string) *UserData { ... }
```

---

## Answer

1. **Stuttering**: `user.UserData`, `user.UserID` — redundant
2. **Function names stutter**: `user.GetUser`, `user.CreateUser`

Better:

```go
package user

type Data struct {
    ID   string
    Name string
    pass string
}

func Get(id string) *Data { ... }
func Create(name, pass string) *Data { ... }
```

Reads as: `user.Get()`, `user.Create()`, `user.Data`

---

## Key Takeaways

1. **Uppercase = exported, lowercase = unexported**
2. **Export minimally** — keep API surface small
3. **Document exported items** — godoc generates from comments
4. **Use functional options** — for backward-compatible APIs
5. **Avoid stuttering** — `user.User` is redundant
6. **Major versions in path** — v2+ require `/v2` in import
7. **Make zero values useful** — consumers can use without setup

---

## What's Next

In Lesson 34, we'll explore **Dependency Management** — Go modules and versioning.

---

**When you're ready, say "continue" to proceed to Lesson 34.**
