# Lesson 34: Dependency Management

## Concept Goal

By the end of this lesson, you should understand:
- Go modules system
- go.mod and go.sum files
- Version selection
- Common dependency operations

---

## Go Modules

Since Go 1.11 (default since 1.13), Go uses **modules** for dependencies.

A module is a collection of packages with a `go.mod` file at the root.

---

## Creating a Module

```bash
mkdir myproject
cd myproject
go mod init github.com/user/myproject
```

Creates `go.mod`:

```
module github.com/user/myproject

go 1.21
```

---

## Adding Dependencies

### Automatic Detection

```go
// main.go
import "github.com/gin-gonic/gin"
```

```bash
go build
# or
go mod tidy
```

Go automatically adds the dependency to `go.mod`.

### Explicit Add

```bash
go get github.com/gin-gonic/gin@v1.9.0
```

---

## go.mod File

```
module github.com/user/myproject

go 1.21

require (
    github.com/gin-gonic/gin v1.9.0
    github.com/spf13/cobra v1.7.0
)

require (
    // Indirect dependencies (required by direct deps)
    github.com/spf13/pflag v1.0.5 // indirect
)
```

### Sections

| Section | Meaning |
|---------|---------|
| `module` | This module's path |
| `go` | Minimum Go version |
| `require` | Direct and indirect dependencies |
| `replace` | Local overrides |
| `exclude` | Versions to skip |

---

## go.sum File

Contains cryptographic checksums:

```
github.com/gin-gonic/gin v1.9.0 h1:...
github.com/gin-gonic/gin v1.9.0/go.mod h1:...
```

**Purpose:** Ensures reproducible builds by verifying exact content.

**Never edit manually.** Run `go mod tidy` to update.

---

## Version Selection

Go uses **Minimal Version Selection (MVS)**:

If A requires X v1.2 and B requires X v1.3, Go uses v1.3.

```
Your module
├── requires A (needs X v1.2)
└── requires B (needs X v1.3)

Result: X v1.3 is selected (minimum viable version)
```

### Why MVS?

- Reproducible builds
- No solver conflicts
- Predictable behavior

---

## Version Numbers

Go uses **Semantic Versioning**:

```
v1.2.3
 │ │ └─ Patch: bug fixes
 │ └─── Minor: new features, backward compatible
 └───── Major: breaking changes
```

### Special Versions

```
v1.2.3      — release version
v0.0.0-...  — pseudo-version (commit hash)
v1.2.3+incompatible — non-module compatible
```

---

## Common Commands

### Add/Update Dependency

```bash
go get package@version
go get package@latest
go get package@v1.2.3
go get package@commit-hash
```

### Update All Dependencies

```bash
go get -u ./...           # Update all to latest minor/patch
go get -u=patch ./...     # Update to latest patch only
```

### Remove Unused Dependencies

```bash
go mod tidy
```

### View Dependencies

```bash
go list -m all            # All dependencies
go list -m -versions pkg  # Available versions
```

### Download Dependencies

```bash
go mod download
```

### Verify Checksums

```bash
go mod verify
```

---

## Replacing Dependencies

For local development or forks:

```bash
go mod edit -replace github.com/user/pkg=../local/pkg
```

In `go.mod`:

```
replace github.com/user/pkg => ../local/pkg
```

### Remove Replace

```bash
go mod edit -dropreplace github.com/user/pkg
```

---

## Vendoring

Copy dependencies into `vendor/` directory:

```bash
go mod vendor
```

Build with vendor:

```bash
go build -mod=vendor
```

### Why Vendor?

- Reproducibility without network access
- Some CI/CD environments
- Company policies

---

## Private Modules

For private repositories:

```bash
# Set private module pattern
go env -w GOPRIVATE=github.com/mycompany/*

# Or in shell
export GOPRIVATE=github.com/mycompany/*
```

Configures Go to not use the public proxy for these modules.

---

## Module Proxies

By default, Go uses:

```
https://proxy.golang.org  — module proxy
https://sum.golang.org    — checksum database
```

Configure with:

```bash
go env -w GOPROXY=https://proxy.golang.org,direct
go env -w GOSUMDB=sum.golang.org
```

---

## JavaScript Comparison

### package.json vs go.mod

**JavaScript:**
```json
{
  "name": "myproject",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.18.0"
  }
}
```

**Go:**
```
module github.com/user/myproject

go 1.21

require github.com/gin-gonic/gin v1.9.0
```

### Key Differences

| npm/yarn | Go Modules |
|----------|------------|
| `node_modules/` | Module cache |
| `package-lock.json` | `go.sum` |
| `npm install` | `go build` / `go mod tidy` |
| Semver ranges (`^`, `~`) | Exact versions + MVS |

---

## Upgrading Major Versions

For v2+, the import path changes:

```go
// v1
import "github.com/user/lib"

// v2
import "github.com/user/lib/v2"
```

This allows using both versions simultaneously if needed.

---

## Thinking Exercise

Your `go.mod` looks like this:

```
module myapp

go 1.21

require (
    github.com/pkg/errors v0.9.1
    github.com/sirupsen/logrus v1.9.0
)
```

You want to:
1. Update logrus to the latest version
2. Add gin framework
3. Remove unused dependencies

What commands do you run?

---

## Answer

```bash
# 1. Update logrus
go get github.com/sirupsen/logrus@latest

# 2. Add gin
go get github.com/gin-gonic/gin

# 3. Remove unused
go mod tidy
```

---

## Key Takeaways

1. **`go mod init`** — creates a module
2. **`go.mod`** — defines module and dependencies
3. **`go.sum`** — checksums for reproducibility
4. **`go get`** — add/update dependencies
5. **`go mod tidy`** — sync deps with code
6. **MVS** — minimal version selection, no conflicts
7. **Major versions in path** — v2+ require `/v2`

---

## What's Next

In Lesson 35, we'll explore **Project Layouts** — how to structure Go projects.

---

**When you're ready, say "continue" to proceed to Lesson 35.**
