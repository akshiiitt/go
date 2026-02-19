# Lesson 41: Reading Large Go Codebases

## Concept Goal

By the end of this lesson, you should understand:
- How to approach unfamiliar Go code
- Navigation strategies
- Common patterns to recognize
- Tools for exploration

---

## The Approach

Reading Go code is different from other languages because:
1. **Explicit dependencies** — imports show everything
2. **No hidden behavior** — no magic, no inheritance chains
3. **Consistent style** — gofmt means uniform formatting
4. **Small interfaces** — easy to trace behavior

---

## Step 1: Start with go.mod

```
module github.com/example/project

go 1.21

require (
    github.com/gin-gonic/gin v1.9.0
    github.com/spf13/cobra v1.7.0
    ...
)
```

This tells you:
- Module name
- Go version
- Major dependencies (indicates what the project does)

---

## Step 2: Look at Directory Structure

```
project/
├── cmd/           → Entry points
├── internal/      → Private packages
├── pkg/           → Public packages
├── api/           → API definitions
└── main.go        → Simple projects
```

Start with `cmd/` or `main.go` to find entry points.

---

## Step 3: Find the Entry Point

```go
// cmd/server/main.go
func main() {
    cfg := config.Load()
    server := server.New(cfg)
    server.Run()
}
```

This shows the program's starting flow.

---

## Step 4: Follow the Imports

```go
import (
    "github.com/example/project/internal/server"
    "github.com/example/project/internal/config"
)
```

Imports are the dependency graph. Follow them to understand structure.

---

## Step 5: Read Interface Definitions

Interfaces define contracts:

```go
type UserStore interface {
    Get(id string) (*User, error)
    Save(u *User) error
}
```

Find interfaces to understand what behaviors exist.

---

## Step 6: Find Constructors

```go
func NewServer(cfg *Config) *Server {
    return &Server{
        router: gin.New(),
        db:     database.Connect(cfg.DSN),
    }
}
```

Constructors show how components are wired together.

---

## Navigation Tools

### IDE Features

- **Go to Definition** — jump to function/type definition
- **Find Usages** — where is this used?
- **Outline** — see file structure

### Command Line

```bash
# Find type definitions
grep -r "type.*struct" --include="*.go"

# Find interface definitions  
grep -r "type.*interface" --include="*.go"

# Find where function is called
grep -r "FunctionName(" --include="*.go"

# Go doc
go doc package/path.Type
```

### Go Tools

```bash
# List dependencies
go list -m all

# Show import graph
go mod graph

# Find what imports a package
go mod why package
```

---

## Patterns to Recognize

### Constructor Pattern

```go
func New(...) *Type
func NewWithOptions(..., ...Option) *Type
```

### Functional Options

```go
type Option func(*Config)
func WithTimeout(d time.Duration) Option
```

### Interface + Implementation

```go
type Store interface { ... }
type postgresStore struct { ... }
func NewPostgresStore() Store { ... }
```

### Handler Pattern

```go
func handleRequest(w http.ResponseWriter, r *http.Request) { ... }
```

### Service/Repository Pattern

```go
type UserService struct {
    repo UserRepository
}
```

---

## Reading Tests First

Tests often document behavior:

```go
func TestCreateUser(t *testing.T) {
    // Shows expected inputs/outputs
    user := CreateUser("alice", "alice@example.com")
    
    // Shows expected behavior
    if user.ID == "" {
        t.Error("expected user to have ID")
    }
}
```

---

## Example: Reading a New Codebase

### 1. Clone and Get Overview

```bash
git clone repo
cd repo
cat README.md
cat go.mod
ls -la
```

### 2. Find Entry Point

```bash
ls cmd/
cat cmd/server/main.go
```

### 3. Trace Main Flow

```go
func main() {
    cfg := config.New()          // → internal/config
    db := database.Connect(...)  // → internal/database
    srv := server.New(db, cfg)   // → internal/server
    srv.Start()
}
```

### 4. Explore Key Package

```bash
ls internal/server/
cat internal/server/server.go
```

### 5. Look at Interfaces

```bash
grep -r "type.*interface" internal/
```

### 6. Check Tests

```bash
cat internal/server/server_test.go
```

---

## Common Structures

### HTTP Server

```
internal/
├── server/
│   ├── server.go      — Server struct, Start()
│   ├── routes.go      — Route definitions
│   └── middleware.go  — HTTP middleware
├── handler/
│   ├── user.go        — User handlers
│   └── product.go     — Product handlers
└── service/
    └── user.go        — Business logic
```

### CLI Application

```
internal/
├── cmd/
│   ├── root.go        — Root command
│   ├── serve.go       — serve subcommand
│   └── migrate.go     — migrate subcommand
└── app/
    └── app.go         — Core logic
```

---

## Key Takeaways

1. **Start with go.mod** — understand dependencies
2. **Find main()** — trace from entry point
3. **Follow imports** — explicit dependency graph
4. **Read interfaces** — understand contracts
5. **Find constructors** — see how things connect
6. **Tests document behavior** — read them
7. **Patterns repeat** — recognize common structures

---

## What's Next

In Lesson 42, we'll explore **Refactoring JS Thinking into Go Thinking** — final adjustments to your mental model.

---

**When you're ready, say "continue" to proceed to Lesson 42.**
