# Lesson 36: Go Toolchain

## Concept Goal

By the end of this lesson, you should understand:
- Essential Go commands
- Building and running programs
- Code formatting and vetting
- Environment and configuration

---

## Essential Commands

| Command | Purpose |
|---------|---------|
| `go run` | Compile and run |
| `go build` | Compile to binary |
| `go install` | Compile and install |
| `go test` | Run tests |
| `go fmt` | Format code |
| `go vet` | Check for errors |
| `go mod` | Module management |
| `go get` | Add dependencies |
| `go doc` | Documentation |

---

## go run

Compile and execute in one step:

```bash
go run main.go
go run .              # Run package in current directory
go run ./cmd/server   # Run specific package
```

Good for development and scripts.

---

## go build

Compile to a binary:

```bash
go build                    # Binary named after directory
go build -o myapp           # Custom output name
go build ./cmd/server       # Build specific package
```

### Cross-Compilation

```bash
# Build for Linux on any OS
GOOS=linux GOARCH=amd64 go build -o myapp-linux

# Build for Windows
GOOS=windows GOARCH=amd64 go build -o myapp.exe

# Build for macOS ARM (M1/M2)
GOOS=darwin GOARCH=arm64 go build -o myapp-mac
```

### Build Flags

```bash
go build -v              # Verbose output
go build -race           # Race detector
go build -ldflags="-s -w"  # Smaller binary (strip debug)
go build -tags=prod      # Build tags
```

---

## go install

Build and install to `$GOPATH/bin`:

```bash
go install github.com/user/tool@latest
go install ./cmd/myapp
```

---

## go test

```bash
go test               # Test current package
go test ./...         # Test all packages
go test -v            # Verbose output
go test -run TestName # Run specific test
go test -cover        # Coverage report
go test -race         # Race detection
```

### Coverage

```bash
go test -coverprofile=coverage.out
go tool cover -html=coverage.out  # View in browser
```

---

## go fmt / gofmt

Format code to Go style:

```bash
go fmt ./...          # Format all packages
gofmt -w file.go      # Format and write single file
gofmt -d file.go      # Show diff without writing
```

Go has **one official style**. Everyone uses it.

---

## go vet

Static analysis for common errors:

```bash
go vet ./...
```

Catches:
- Printf format errors
- Unreachable code
- Suspicious constructs
- Common mistakes

---

## go mod Commands

```bash
go mod init module/path    # Create new module
go mod tidy                # Sync dependencies
go mod download            # Download dependencies
go mod vendor              # Create vendor directory
go mod verify              # Verify checksums
go mod why package         # Why is this dependency needed?
go mod graph               # Dependency graph
```

---

## go doc

View documentation:

```bash
go doc fmt.Println
go doc io.Reader
go doc -all package       # Complete package docs
```

Run local documentation server:

```bash
godoc -http=:6060
```

---

## go env

View and set environment:

```bash
go env                    # All variables
go env GOPATH             # Specific variable
go env -w GOPROXY=direct  # Set variable
```

### Key Variables

| Variable | Purpose |
|----------|---------|
| `GOROOT` | Go installation directory |
| `GOPATH` | Workspace (legacy, but still used for install) |
| `GOPROXY` | Module proxy URL |
| `GOPRIVATE` | Private module patterns |
| `GOOS` | Target operating system |
| `GOARCH` | Target architecture |

---

## Build Tags

Conditional compilation:

```go
//go:build linux
// +build linux

package main
// Only compiled on Linux
```

```go
//go:build !windows

package main
// Compiled on everything except Windows
```

```go
//go:build integration

package main
// Only with: go test -tags=integration
```

---

## go generate

Run code generation:

```go
//go:generate stringer -type=Status

type Status int

const (
    Pending Status = iota
    Active
    Done
)
```

```bash
go generate ./...
```

---

## Common Workflows

### Development

```bash
go run .                    # Quick run
go test ./...               # Run tests
go vet ./...                # Check for issues
```

### Before Commit

```bash
go fmt ./...
go vet ./...
go test ./...
go mod tidy
```

### Building Release

```bash
go build -ldflags="-s -w" -o release/myapp
```

---

## JavaScript Comparison

| npm | Go |
|-----|-----|
| `npm run dev` | `go run .` |
| `npm run build` | `go build` |
| `npm test` | `go test ./...` |
| `npm install` | `go mod download` |
| `prettier` | `go fmt` |
| `eslint` | `go vet` |

---

## Key Takeaways

1. **`go run`** — quick development execution
2. **`go build`** — create binary, cross-compile easily
3. **`go test`** — testing with built-in tooling
4. **`go fmt`** — mandatory code formatting
5. **`go vet`** — catch common mistakes
6. **`go mod`** — dependency management
7. **Cross-compilation is trivial** — just set GOOS/GOARCH

---

## What's Next

In Lesson 37, we'll explore **Testing Philosophy** — how Go approaches testing.

---

**When you're ready, say "continue" to proceed to Lesson 37.**
