# Lesson 35: Project Layouts

## Concept Goal

By the end of this lesson, you should understand:
- Common Go project structures
- When to use different layouts
- Standard directory conventions
- Anti-patterns to avoid

---

## Simple Project

For small applications or libraries:

```
myproject/
├── go.mod
├── go.sum
├── main.go
├── handler.go
└── store.go
```

All code in the root, single `main` package. Perfect for:
- Small tools
- Simple services
- Learning projects

---

## Library Project

For reusable packages:

```
mylib/
├── go.mod
├── go.sum
├── lib.go           — main library code
├── lib_test.go      — tests
├── helper.go        — internal helpers
└── doc.go           — package documentation
```

Or with sub-packages:

```
mylib/
├── go.mod
├── go.sum
├── parser/
│   ├── parser.go
│   └── lexer.go
├── formatter/
│   └── format.go
└── doc.go
```

---

## Application Project

For production applications:

```
myapp/
├── go.mod
├── go.sum
├── cmd/                     — Entry points
│   └── myapp/
│       └── main.go
├── internal/                — Private packages
│   ├── server/
│   │   └── server.go
│   ├── database/
│   │   └── db.go
│   └── config/
│       └── config.go
├── pkg/                     — Public packages (optional)
│   └── api/
│       └── types.go
├── api/                     — API definitions
│   └── openapi.yaml
├── configs/                 — Configuration files
│   └── config.yaml
├── scripts/                 — Scripts
│   └── migrate.sh
├── Makefile
├── Dockerfile
└── README.md
```

---

## Key Directories

### cmd/

Entry points for executables:

```
cmd/
├── server/
│   └── main.go    — builds myapp-server
├── worker/
│   └── main.go    — builds myapp-worker
└── cli/
    └── main.go    — builds myapp-cli
```

Each subdirectory produces a separate binary:

```bash
go build ./cmd/server
go build ./cmd/worker
```

### internal/

**Private** code — can only be imported within the module:

```
internal/
├── auth/          — only myapp/* can import
├── cache/
└── database/
```

Go enforces this at compile time.

### pkg/

**Public** packages for other projects to use:

```
pkg/
├── api/
│   └── types.go   — anyone can import myapp/pkg/api
└── client/
    └── client.go  — anyone can import myapp/pkg/client
```

**Note:** `pkg/` is optional and somewhat dated. Many prefer flat structure.

---

## Real-World Examples

### Kubernetes

```
kubernetes/
├── cmd/
│   ├── kubectl/
│   ├── kubelet/
│   └── kube-apiserver/
├── pkg/
│   ├── api/
│   ├── client/
│   └── controller/
├── staging/
└── vendor/
```

### Docker

```
docker/
├── cmd/
│   └── dockerd/
├── api/
├── client/
├── daemon/
└── pkg/
```

---

## Domain-Driven Layout

Organize by business domain:

```
myapp/
├── cmd/
│   └── server/
├── user/              — User domain
│   ├── user.go
│   ├── service.go
│   ├── repository.go
│   └── handler.go
├── order/             — Order domain
│   ├── order.go
│   ├── service.go
│   └── handler.go
├── payment/           — Payment domain
│   └── processor.go
└── internal/
    └── postgres/      — Shared infrastructure
```

Each domain is self-contained.

---

## What Goes Where

| Type of Code | Location |
|-------------|----------|
| Main entry point | `cmd/appname/main.go` |
| Private packages | `internal/` |
| Public libraries | `pkg/` or root |
| Domain logic | `domain/` or feature directories |
| API specs | `api/` |
| Configs | `configs/` |
| Scripts | `scripts/` |
| Docs | `docs/` |
| Tests | Same directory as code |

---

## Anti-Patterns

### 1. src/ Directory

**Wrong:**
```
project/
└── src/
    └── main.go
```

Go doesn't use `src/`. The module root is the source.

### 2. models/controllers/services

**Wrong (too generic):**
```
project/
├── models/
├── controllers/
└── services/
```

This is framework-think. Prefer domain/feature-based organization.

### 3. Circular Dependencies via Poor Structure

**Wrong:**
```
user/
├── service.go     — imports order
└── order/
    └── service.go — imports user (cycle!)
```

**Right:**
```
user/
├── service.go
order/
├── service.go     
shared/
└── types.go       — shared types
```

---

## Test File Placement

Tests go next to the code they test:

```
user/
├── user.go
├── user_test.go     — unit tests
├── service.go
└── service_test.go  — unit tests
```

### Integration Tests

For broader tests:

```
myapp/
├── user/
├── order/
└── integration/
    ├── api_test.go
    └── testdata/
```

Or use `_test` package suffix for black-box testing:

```go
// user/user_test.go
package user  // White-box: can access unexported

// user/user_external_test.go
package user_test  // Black-box: only public API
```

---

## Minimal Viable Structure

Don't over-engineer for small projects:

**Good for a simple API:**
```
myapi/
├── go.mod
├── main.go
├── handler.go
├── handler_test.go
├── store.go
└── config.go
```

**Over-engineering:**
```
myapi/
├── cmd/
│   └── myapi/
│       └── main.go
├── internal/
│   ├── infrastructure/
│   │   └── persistence/
│   │       └── repository/
│   └── domain/
│       └── entity/
└── pkg/
    └── api/
```

Start simple. Refactor when complexity demands it.

---

## Thinking Exercise

You're building an API with:
- HTTP server
- PostgreSQL database
- Two features: Users and Products
- A CLI admin tool

Sketch the project structure.

---

## Answer

```
myapi/
├── go.mod
├── go.sum
├── cmd/
│   ├── server/
│   │   └── main.go      — HTTP server
│   └── admin/
│       └── main.go      — CLI tool
├── internal/
│   ├── server/
│   │   ├── server.go
│   │   └── routes.go
│   ├── user/
│   │   ├── handler.go
│   │   ├── service.go
│   │   └── repository.go
│   ├── product/
│   │   ├── handler.go
│   │   ├── service.go
│   │   └── repository.go
│   └── database/
│       └── postgres.go
├── configs/
│   └── config.yaml
├── Makefile
└── README.md
```

---

## Key Takeaways

1. **Start simple** — don't over-engineer
2. **`cmd/` for entry points** — each subdirectory = one binary
3. **`internal/` for private code** — enforced by compiler
4. **Organize by domain** — not by layer
5. **Tests next to code** — `file_test.go`
6. **Avoid src/, models/, controllers/** — not idiomatic Go
7. **Grow structure with complexity** — refactor when needed

---

## Phase 7 Complete!

You've finished **Packages & Architecture**.

You now understand:
- ✅ Package design
- ✅ Visibility and API design
- ✅ Dependency management
- ✅ Project layouts

**Phase 8: Tooling & Real-World Go** begins with:
- Lesson 36: Go Toolchain

---

**When you're ready, say "continue" to begin Phase 8 — Lesson 36.**
