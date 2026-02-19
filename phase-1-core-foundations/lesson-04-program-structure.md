# Lesson 4: Program Structure & Compilation Model

## Concept Goal

By the end of this lesson, you should understand:
- How to structure a Go source file
- How Go compilation works
- The role of packages and imports
- Why every Go program looks similar

---

## The Anatomy of a Go File

Every Go source file has the same structure:

```go
// 1. Package declaration (REQUIRED, always first)
package main

// 2. Imports (if any external packages are needed)
import (
    "fmt"
    "strings"
)

// 3. Package-level declarations (variables, constants, types, functions)
const AppName = "MyApp"

var Version = "1.0.0"

type Config struct {
    Debug bool
}

func main() {
    fmt.Println(AppName, Version)
}
```

**Order matters:**
1. Package declaration
2. Imports
3. Everything else

---

## Package Declaration

Every Go file starts with a package declaration:

```go
package mypackage
```

### What is a Package?

A package is:
- A collection of Go files in the same directory
- All sharing the same package name
- The unit of code organization and compilation

```
myapp/
├── main.go          // package main
├── utils/
│   ├── helpers.go   // package utils
│   └── math.go      // package utils (same package!)
└── models/
    └── user.go      // package models
```

### The Special `main` Package

```go
package main

func main() {
    // Program entry point
}
```

- `package main` declares an executable
- `func main()` is where execution begins
- Without `main`, it's a library

**JavaScript Comparison:**

```javascript
// JavaScript has no package declaration
// Any file can be an entry point
// You just run: node myfile.js
```

---

## Imports

### Basic Import

```go
import "fmt"

func main() {
    fmt.Println("Hello")
}
```

### Multiple Imports

```go
import (
    "fmt"
    "strings"
    "time"
)
```

### Import Rules

| Rule | What Happens |
|------|--------------|
| Unused import | Compile error! |
| Circular import | Compile error! |
| Import path is the full path | `"github.com/user/repo/package"` |

```go
import (
    "fmt"      // Standard library
    "os"       // Standard library
    
    "github.com/gin-gonic/gin"  // External package
    
    "myapp/utils"  // Local package (relative to module)
)
```

### Import Aliases

You can rename an import to avoid conflicts or for brevity:

```go
import (
    "fmt"
    
    // Rename an import
    mymath "math"
    
    // When two packages have the same name
    myjson "github.com/myorg/json"
    stdjson "encoding/json"
)

func main() {
    mymath.Sqrt(16)    // Using the alias
    stdjson.Marshal()  // Disambiguated
    myjson.Parse()     // Disambiguated
}
```

### Dot Import (Avoid in Most Cases)

```go
import . "fmt"  // Imports all exported names into current namespace

func main() {
    Println("Hello")  // No need to write fmt.Println
}
```

**Why to avoid it:** It pollutes your namespace and makes it unclear where names come from. It's mostly used in test files.

### Blank Import (Side Effects)

```go
import _ "net/http/pprof"  // Runs init() for side effects, uses none of the exports
import _ "image/png"       // Registers PNG decoder
```

This is the only legitimate way to have an "unused" import.

### Unused Import: JavaScript vs Go

**JavaScript (works fine):**

```javascript
import moment from 'moment';
// moment is never used — no error
```

**Go (compile error):**

```go
import "fmt"
// fmt is never used
// ERROR: imported and not used: "fmt"
```

Why? Because unused imports slow down compilation and indicate dead code.

---

## The Compilation Model

### How Go Compiles

```
┌─────────────────────────────────────────────────────────┐
│                    go build                              │
│                                                          │
│  ┌──────────┐                                           │
│  │ main.go  │────┐                                      │
│  └──────────┘    │     ┌───────────────┐                │
│  ┌──────────┐    ├────▶│   Compiler    │───▶ Binary     │
│  │ utils.go │────┤     │   (very fast) │    (one file)  │
│  └──────────┘    │     └───────────────┘                │
│  ┌──────────┐    │                                      │
│  │ deps...  │────┘                                      │
│  └──────────┘                                           │
└─────────────────────────────────────────────────────────┘
```

The output is a **single static binary**.

### Why This Matters

| Benefit | Explanation |
|---------|-------------|
| No runtime required | The binary includes everything |
| Easy deployment | Copy one file, run it |
| Fast startup | No interpretation step |
| Cross-compilation | Build for any OS from any OS |

### Cross-Compilation Example

```bash
# On Linux, build for Windows
GOOS=windows GOARCH=amd64 go build -o myapp.exe

# On Mac, build for Linux
GOOS=linux GOARCH=amd64 go build -o myapp
```

---

## The Go Module System

Modern Go uses **modules** for dependency management.

### Creating a Module

```bash
go mod init myapp
```

This creates `go.mod`:

```
module myapp

go 1.26
```

### Adding Dependencies

```bash
go get github.com/gin-gonic/gin
```

This updates `go.mod`:

```
module myapp

go 1.26

require github.com/gin-gonic/gin v1.9.0
```

### The `go.sum` File

When you add a dependency, Go also creates/updates `go.sum`:

```
github.com/gin-gonic/gin v1.9.0 h1:ZDYWgBd6QM3h9a7R9/WAMR1aKl7s9z7jF1oFwkMG3Ls=
github.com/gin-gonic/gin v1.9.0/go.mod h1:W1Lt9nDQelm...
```

`go.sum` contains **cryptographic hashes** of every dependency. When you run `go build`, Go checks that what you downloaded matches these hashes exactly.

- **Never edit `go.sum` manually**
- **Commit both `go.mod` and `go.sum` to version control**
- `go.sum` is your security guarantee that dependencies haven't been tampered with

### Tool Dependencies (Go 1.24+)

Before Go 1.24, development tools (like code generators, linters) were managed outside of `go.mod`. Since Go 1.24, you can track them directly:

```bash
# Add a tool to go.mod
go get -tool golang.org/x/tools/cmd/stringer

# Run it
go tool stringer -type=Direction ./...
```

The `go.mod` records it as a tool dependency:

```
tool (
    golang.org/x/tools/cmd/stringer
)
```

This means everyone on your team uses the same version of the same tools — no more "it works on my machine" problems with generators and linters.

---

### Module vs Package

| Concept | Definition |
|---------|------------|
| Module | A collection of packages with a `go.mod` file |
| Package | A directory of Go files with the same `package` declaration |

A module contains one or more packages.

---

## Package Naming Conventions

Go has strict conventions for package names:

| Rule | Good | Bad |
|------|------|-----|
| All lowercase | `utils` | `Utils`, `UTILS` |
| No underscores | `httputil` | `http_util` |
| No hyphens | `ratelimit` | `rate-limit` |
| Short and descriptive | `fmt`, `http`, `json` | `format`, `httputils` |
| Singular (not plural) | `user`, `item` | `users`, `items` |
| Match directory name | dir `auth/`, package `auth` | dir `auth/`, package `authorization` |

```go
// Good package names
package auth
package user
package httputil
package config

// Bad package names (don't do this)
package authUtils       // mixed case
package user_service    // underscore
package helpers         // too vague
```

**The name matters because callers use it:** if your package is `httputil`, users write `httputil.ParseURL()`. If it's `utils`, they write `utils.ParseURL()` — which tells them nothing about where it came from.

---

## The `internal` Package

```
myapp/
├── internal/
│   ├── auth/
│   │   └── auth.go   // package auth
│   └── db/
│       └── db.go     // package db
└── main.go
```

The `internal` directory is **special**:
- Code inside `internal/` can only be imported by code in the **parent** of `internal/`
- External packages (outside your module) **cannot** import your internal packages
- The compiler enforces this — it's not just a convention

```go
// myapp/main.go — ALLOWED (parent of internal/)
import "myapp/internal/auth"

// someothermodule/main.go — COMPILE ERROR
import "myapp/internal/auth"  // ✗ Use of internal package not allowed
```

This lets you have shared private code across packages in the same module without exposing it to the world.

---

## File Organization

### Minimal Program

```go
// main.go
package main

import "fmt"

func main() {
    fmt.Println("Hello, Go!")
}
```

### Real Application Structure

```
myapp/
├── go.mod              // Module definition
├── go.sum              // Dependency checksums
├── main.go             // package main, entry point
├── cmd/                // Additional commands
│   └── migrate/
│       └── main.go     // Another package main
├── internal/           // Private packages (can't be imported externally)
│   ├── auth/
│   │   └── auth.go
│   └── database/
│       └── db.go
├── pkg/                // Public packages (can be imported)
│   └── api/
│       └── client.go
└── vendor/             // Vendored dependencies (optional)
```

---

## Visibility Rules

Go uses capitalization for visibility:

```go
package mypackage

// Exported (public) — starts with uppercase
func PublicFunction() {}
type PublicType struct {}
const PublicConst = 1
var PublicVar = "visible"

// Unexported (private) — starts with lowercase
func privateFunction() {}
type privateType struct {}
const privateConst = 2
var privateVar = "hidden"
```

### How It Works

```go
// In package "mypackage"
package mypackage

func DoSomething() {}    // Can be called from other packages
func helper() {}         // Can only be called within mypackage
```

```go
// In package "main"
package main

import "mypackage"

func main() {
    mypackage.DoSomething()  // ✓ Works
    mypackage.helper()       // ✗ Compile error: unexported
}
```

### JavaScript Comparison

**JavaScript (explicit exports):**

```javascript
// mymodule.js
export function publicFunction() {}
function privateFunction() {}
```

**Go (implicit via naming):**

```go
// mypackage.go
func PublicFunction() {}     // Exported
func privateFunction() {}    // Not exported
```

---

## The `init` Function

Go files can have an `init` function that runs automatically:

```go
package main

import "fmt"

var config string

func init() {
    // Runs before main()
    config = "loaded"
    fmt.Println("Initializing...")
}

func main() {
    fmt.Println("Main running, config:", config)
}
```

Output:
```
Initializing...
Main running, config: loaded
```

### Order of Execution

```
1. Package-level variables are initialized
2. init() functions run (in order of file names)
3. main() runs
```

---

## Compilation Errors Are Your Friend

Go's compiler is strict, but helpful:

```go
package main

import "fmt"
import "strings"  // unused

func main() {
    x := 5  // unused
    fmt.Println("Hello")
}
```

Compiler output:
```
./main.go:4:8: imported and not used: "strings"
./main.go:7:2: x declared but not used
```

Every error tells you:
- File name
- Line number
- Column number
- Exact problem

---

## Common Mistake: Forgetting the Package

```go
// WRONG — no package declaration
import "fmt"

func main() {
    fmt.Println("Hello")
}
```

Error: `expected 'package', found 'import'`

Every Go file must start with `package`.

---

## Common Mistake: Wrong Package Name

```go
// In file: utils/helper.go
package utilities  // Doesn't match directory name

// This works but is confusing
// Convention: package name should match directory name
```

**Best Practice:** Package name should match the directory name.

---

## Common Mistake: Circular Imports

```go
// package a
import "myapp/b"

// package b  
import "myapp/a"  // ERROR: import cycle

```

Go doesn't allow circular imports. This forces cleaner architecture.

**Solution:** Create a third package that both import, or redesign.

---

## Thinking Exercise

Given this directory structure:

```
calculator/
├── go.mod
├── main.go
└── math/
    ├── add.go
    └── multiply.go
```

1. **What package declarations go in each file?**
2. **How does `main.go` import the math package?**
3. **What functions in math/ are visible to main.go?**

---

## Answers

**main.go:**
```go
package main

import "calculator/math"

func main() {
    result := math.Add(2, 3)
}
```

**math/add.go:**
```go
package math

func Add(a, b int) int {
    return a + b
}
```

Only functions starting with uppercase (`Add`, not `add`) are visible.

---

## Key Takeaways

1. **Every file starts with `package`**
2. **`package main` + `func main()` = executable**
3. **Imports must be used or compilation fails**
4. **Capital letter = exported (public)**
5. **Go compiles to a single static binary**
6. **Modules contain packages, packages contain files**

---

## What's Next

In Lesson 5, we'll explore **Values, Types, and Memory** — the core mental model for how Go thinks about data.

---

**When you're ready, say "continue" to proceed to Lesson 5.**
