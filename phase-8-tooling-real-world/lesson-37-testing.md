# Lesson 37: Testing Philosophy

## Concept Goal

By the end of this lesson, you should understand:
- Go's built-in testing framework
- Test file conventions
- Table-driven tests
- Test helpers and utilities

---

## Testing Basics

Tests go in `_test.go` files:

```go
// math.go
package math

func Add(a, b int) int {
    return a + b
}
```

```go
// math_test.go
package math

import "testing"

func TestAdd(t *testing.T) {
    result := Add(2, 3)
    if result != 5 {
        t.Errorf("Add(2, 3) = %d; want 5", result)
    }
}
```

Run:
```bash
go test
```

---

## Test Function Signature

```go
func TestXxx(t *testing.T) {
    // Test code
}
```

Rules:
- Starts with `Test`
- Takes `*testing.T`
- In `_test.go` file

---

## Reporting Failures

```go
func TestSomething(t *testing.T) {
    // Report error but continue
    t.Error("something went wrong")
    t.Errorf("got %d, want %d", got, want)
    
    // Report error and stop this test
    t.Fatal("critical failure")
    t.Fatalf("cannot continue: %v", err)
    
    // Log without failing
    t.Log("info message")
    t.Logf("value: %v", value)
}
```

---

## Table-Driven Tests

The idiomatic way to test multiple cases:

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name string
        a, b int
        want int
    }{
        {"positive", 2, 3, 5},
        {"zero", 0, 0, 0},
        {"negative", -1, -2, -3},
        {"mixed", -1, 5, 4},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := Add(tt.a, tt.b)
            if got != tt.want {
                t.Errorf("Add(%d, %d) = %d; want %d", tt.a, tt.b, got, tt.want)
            }
        })
    }
}
```

### Why Table-Driven?

1. Easy to add new cases
2. All cases use same logic
3. Clear structure
4. Subtests with `t.Run`

---

## Subtests

`t.Run` creates named subtests:

```go
func TestSomething(t *testing.T) {
    t.Run("case 1", func(t *testing.T) {
        // ...
    })
    
    t.Run("case 2", func(t *testing.T) {
        // ...
    })
}
```

Run specific subtest:
```bash
go test -run TestSomething/case_1
```

---

## Test Helpers

```go
func assertEqual(t *testing.T, got, want int) {
    t.Helper()  // Marks this as helper — errors show caller's line
    if got != want {
        t.Errorf("got %d; want %d", got, want)
    }
}

func TestAdd(t *testing.T) {
    assertEqual(t, Add(2, 3), 5)
    assertEqual(t, Add(0, 0), 0)
}
```

---

## Setup and Teardown

### Per-Test Setup

```go
func TestDatabase(t *testing.T) {
    // Setup
    db := setupTestDB(t)
    defer db.Close()  // Teardown
    
    // Test
    // ...
}
```

### Package-Level Setup

```go
func TestMain(m *testing.M) {
    // Setup
    setup()
    
    // Run tests
    code := m.Run()
    
    // Teardown
    teardown()
    
    os.Exit(code)
}
```

---

## Test Fixtures

Use `testdata/` directory:

```
mypackage/
├── parser.go
├── parser_test.go
└── testdata/
    ├── input.json
    └── expected.json
```

```go
func TestParser(t *testing.T) {
    input, _ := os.ReadFile("testdata/input.json")
    expected, _ := os.ReadFile("testdata/expected.json")
    
    result := Parse(input)
    if !bytes.Equal(result, expected) {
        t.Error("output mismatch")
    }
}
```

---

## Black-Box Testing

Test only the public API:

```go
// user_test.go
package user_test  // Note: _test suffix

import (
    "testing"
    "myapp/user"
)

func TestCreate(t *testing.T) {
    // Can only use exported API
    u := user.Create("alice")
    // ...
}
```

---

## Mocking

Go doesn't need mocking frameworks. Use interfaces:

```go
// Production code
type Store interface {
    GetUser(id int) (*User, error)
}

func LoadProfile(store Store, id int) (*Profile, error) {
    user, err := store.GetUser(id)
    // ...
}

// Test
type mockStore struct {
    users map[int]*User
}

func (m *mockStore) GetUser(id int) (*User, error) {
    if u, ok := m.users[id]; ok {
        return u, nil
    }
    return nil, errors.New("not found")
}

func TestLoadProfile(t *testing.T) {
    store := &mockStore{
        users: map[int]*User{1: {Name: "Alice"}},
    }
    
    profile, err := LoadProfile(store, 1)
    // assertions
}
```

---

## Coverage

```bash
go test -cover                      # Show coverage percentage
go test -coverprofile=c.out         # Write coverage data
go tool cover -html=c.out           # View in browser
go tool cover -func=c.out           # Show by function
```

---

## JavaScript Comparison

| Jest/Mocha | Go Testing |
|------------|------------|
| `describe` | Table-driven or `t.Run` |
| `it` | `func TestXxx` |
| `expect().toBe()` | `if got != want { t.Error() }` |
| `beforeEach` | Setup in each test |
| `beforeAll` | `TestMain` |
| `jest.mock()` | Interface + struct |

---

## Anti-Patterns

### 1. Assert Libraries in Simple Cases

```go
// Unnecessary
assert.Equal(t, got, want)

// Just use
if got != want {
    t.Errorf("got %v; want %v", got, want)
}
```

### 2. Testing Implementation Details

```go
// Bad: tests internal state
if cache.items != nil { ... }

// Good: tests behavior
if _, ok := cache.Get("key"); !ok { ... }
```

---

## Key Takeaways

1. **Tests in `_test.go` files** — same package or `_test` suffix
2. **`func TestXxx(t *testing.T)`** — test function signature
3. **Table-driven tests** — idiomatic for multiple cases
4. **`t.Run` for subtests** — named, runnable separately
5. **`t.Helper()`** — make helper functions report caller line
6. **Interfaces for mocking** — no frameworks needed
7. **`testdata/`** — for test fixtures

---

## What's Next

In Lesson 38, we'll explore **Benchmarks & Profiling** — measuring and optimizing performance.

---

**When you're ready, say "continue" to proceed to Lesson 38.**
