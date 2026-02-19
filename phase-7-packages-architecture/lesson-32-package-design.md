# Lesson 32: Package Design Principles

## Concept Goal

By the end of this lesson, you should understand:
- How to organize code into packages
- Naming conventions
- Dependencies and coupling
- Best practices for package design

---

## What Is a Package?

A package is Go's unit of code organization:

- All files in a directory with the same `package` declaration
- The smallest unit of compilation
- The mechanism for visibility control

```go
// All files in /myapp/user/ declare:
package user
```

---

## Package Naming

### Rules

1. **Lowercase, single word** — no underscores or camelCase
2. **Short and descriptive** — `http`, `json`, `user`
3. **Singular, not plural** — `user` not `users`
4. **Avoid generic names** — `util`, `common`, `misc`

### Good Names

```
user     — user-related functionality
http     — HTTP handling
json     — JSON encoding/decoding
database — database access
auth     — authentication
```

### Bad Names

```
utils      — what utilities? be specific
helpers    — too vague
common     — meaningless
models     — ORM-speak, not Go
controllers — framework-speak
```

---

## Package Organization

### By Feature/Domain

```
myapp/
├── user/           — everything about users
│   ├── user.go
│   ├── service.go
│   └── store.go
├── order/          — everything about orders
│   ├── order.go
│   └── service.go
└── payment/        — everything about payment
    └── processor.go
```

### By Layer (Less Preferred in Go)

```
myapp/
├── models/
│   ├── user.go
│   └── order.go
├── services/
│   ├── user_service.go
│   └── order_service.go
└── controllers/
    ├── user_controller.go
    └── order_controller.go
```

**Go prefers feature-based over layer-based organization.**

---

## The import Cycle Problem

Go forbids circular imports:

```go
// package a
import "myapp/b"

// package b
import "myapp/a"  // ERROR: import cycle
```

### Solution: Dependency Direction

```
         ┌───────┐
         │  main │  — imports everything
         └───┬───┘
             │
     ┌───────┼───────┐
     ▼       ▼       ▼
  ┌─────┐ ┌─────┐ ┌─────┐
  │user │ │order│ │pay  │  — may import lower packages
  └──┬──┘ └──┬──┘ └──┬──┘
     │       │       │
     └───────┼───────┘
             ▼
         ┌───────┐
         │  db   │  — imported by all, imports nothing
         └───────┘
```

Dependencies flow one direction: down.

---

## internal Packages

Packages under `internal/` can only be imported by packages in the same module:

```
myapp/
├── internal/           — private to myapp
│   ├── auth/          — can only be imported by myapp/*
│   └── cache/
├── public/            — can be imported by anyone
│   └── api/
└── main.go
```

```go
// Outside myapp
import "myapp/internal/auth"  // ERROR: use of internal package not allowed
import "myapp/public/api"     // OK
```

---

## Package Design Principles

### 1. One Purpose

Each package should do one thing well:

```go
// Good: clear purpose
package json

// Bad: kitchen sink
package utils
```

### 2. Name Matches Function

Package name appears in usage:

```go
import "encoding/json"

json.Marshal(data)  // json.Marshal reads naturally
```

Avoid stuttering:

```go
// Bad: user.User
type User struct{}

// Good: just User
user.User  // reads as user.User — already stutters

// Better: more specific export
user.Profile
user.Account
```

### 3. Minimal API Surface

Export only what's necessary:

```go
package database

// Exported — part of API
func Connect(dsn string) (*DB, error) { ... }
func (d *DB) Query(sql string) (Rows, error) { ... }

// unexported — implementation detail
func validateDSN(dsn string) error { ... }
func buildConnection(opts options) *connection { ... }
```

### 4. Avoid Dependency on Globals

```go
// Bad: relies on global state
package config

var Settings = loadSettings()

func GetPort() int {
    return Settings.Port
}

// Good: explicit dependencies
package config

type Config struct {
    Port int
}

func Load(path string) (*Config, error) { ... }
```

---

## Package Documentation

```go
// Package user provides user management functionality.
//
// It handles user creation, authentication, and profile management.
// The main types are User, Profile, and Credentials.
package user

// User represents a registered user in the system.
type User struct {
    ID    string
    Email string
}

// New creates a new user with the given email.
// It returns an error if the email is invalid.
func New(email string) (*User, error) {
    // ...
}
```

Package comment goes above the `package` declaration.

---

## JavaScript Comparison

### JavaScript Modules

```javascript
// user.js
export class User { ... }
export function createUser() { ... }

// main.js
import { User, createUser } from './user.js';
```

### Go Packages

```go
// user/user.go
package user

type User struct { ... }
func Create() *User { ... }

// main.go
package main

import "myapp/user"

u := user.Create()
```

**Key difference:** Go always uses the package name as prefix.

---

## Common Patterns

### Package-Level Singleton (With Care)

```go
package db

var defaultDB *Database

func Connect(dsn string) error {
    var err error
    defaultDB, err = open(dsn)
    return err
}

func Query(sql string) ([]Row, error) {
    return defaultDB.Query(sql)
}
```

Use sparingly — makes testing harder.

### Functional Options at Package Level

```go
package server

type Server struct { ... }

func New(opts ...Option) *Server { ... }
```

### Constructor Functions

```go
package cache

type Cache struct {
    data map[string]interface{}
}

func New() *Cache {
    return &Cache{
        data: make(map[string]interface{}),
    }
}
```

---

## Thinking Exercise

Given this code, what's wrong with the package structure?

```
myapp/
├── models/
│   └── user.go      (package models)
├── utils/
│   ├── strings.go   (package utils)
│   └── numbers.go   (package utils)
└── main.go
```

---

## Answer

1. **`models`** — Too generic, ORM-speak. Should be `user` or domain-specific
2. **`utils`** — Too vague. What utilities? Should be split into specific packages

Better:

```
myapp/
├── user/
│   └── user.go      (package user)
├── stringutil/      (if really needed)
│   └── format.go    (package stringutil)
└── main.go
```

Or move string utilities into packages that use them.

---

## Key Takeaways

1. **One package, one purpose** — clear responsibility
2. **Short, lowercase names** — no underscores
3. **Feature-based organization** — not layer-based
4. **internal/ for private packages** — enforced privacy
5. **Dependencies flow down** — avoid cycles
6. **Export minimally** — keep API surface small
7. **Package name is prefix** — avoid stuttering

---

## What's Next

In Lesson 33, we'll explore **Visibility & API Design** — creating good public APIs.

---

**When you're ready, say "continue" to proceed to Lesson 33.**
