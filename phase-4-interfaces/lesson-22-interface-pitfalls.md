# Lesson 22: Interface Pitfalls & Anti-Patterns

## Concept Goal

By the end of this lesson, you should understand:
- Common mistakes with interfaces
- The nil interface trap
- Pointer receiver gotchas
- How to avoid interface anti-patterns

---

## Pitfall 1: nil Interface vs nil Concrete Value

This is the most confusing interface behavior.

### The Trap

```go
func returnsError() error {
    var err *MyError = nil
    return err  // Returns a nil pointer wrapped in an interface!
}

func main() {
    err := returnsError()
    if err != nil {
        fmt.Println("ERROR!")  // This prints!
    }
}
```

Wait, what? We returned nil, but `err != nil`?

### Understanding Interface Values

An interface has two components:

```
┌─────────────────┐
│  Type:  ???     │
│  Value: ???     │
└─────────────────┘
```

**nil interface:**
```
┌─────────────────┐
│  Type:  nil     │
│  Value: nil     │
└─────────────────┘
```

**Interface with nil value:**
```
┌─────────────────┐
│  Type:  *MyError│  ← NOT nil!
│  Value: nil     │
└─────────────────┘
```

`err != nil` checks if the **interface** is nil, not the value inside.

### The Fix

```go
func returnsError() error {
    var err *MyError = nil
    if err == nil {
        return nil  // Return nil directly, not a nil pointer
    }
    return err
}
```

Or better — never return typed nil:

```go
func mayFail() error {
    if somethingWrong {
        return &MyError{msg: "failed"}
    }
    return nil  // Always return untyped nil
}
```

---

## Pitfall 2: Pointer vs Value Receiver with Interfaces

```go
type Animal interface {
    Speak() string
}

type Dog struct{}

func (d *Dog) Speak() string {  // Pointer receiver
    return "Woof"
}

func main() {
    var a Animal
    
    a = &Dog{}  // ✓ OK
    a = Dog{}   // ✗ ERROR: Dog does not implement Animal
}
```

### Why?

Method sets:
- `Dog` has methods: (none with pointer receiver)
- `*Dog` has methods: `Speak()` (from pointer receiver)

### The Rules

| Receiver Type | Methods on T | Methods on *T |
|---------------|--------------|----------------|
| `(t T)` value receiver | ✓ | ✓ |
| `(t *T)` pointer receiver | ✗ | ✓ |

### Recommendations

1. **Be consistent** — if any method needs pointer, use pointer for all
2. **Use pointers in interface variables** for types with pointer receivers
3. **Remember:** You can take address of addressable values, but not interface values

```go
a = Dog{}     // Can't take address of Dog{} inside interface assignment
d := Dog{}
a = &d        // ✓ This works
```

---

## Pitfall 3: Type Assertion Panic

```go
var w io.Writer = os.Stdout

// Panic if w is not *os.File!
f := w.(*os.File)
```

### The Fix: Use Comma-OK

```go
f, ok := w.(*os.File)
if !ok {
    // Handle the case where w is not *os.File
}
```

### Or Use Type Switch

```go
switch v := w.(type) {
case *os.File:
    // v is *os.File
case *bytes.Buffer:
    // v is *bytes.Buffer
default:
    // Unknown type
}
```

---

## Pitfall 4: Interface Pollution

### Anti-Pattern: Massive Interfaces

```go
type UserService interface {
    CreateUser(u *User) error
    GetUser(id int) (*User, error)
    UpdateUser(u *User) error
    DeleteUser(id int) error
    ListUsers() ([]*User, error)
    GetUserByEmail(email string) (*User, error)
    GetUserByUsername(username string) (*User, error)
    ValidateUser(u *User) error
    HashPassword(password string) (string, error)
    SendWelcomeEmail(u *User) error
    GenerateResetToken(u *User) (string, error)
    // ... more methods
}
```

Problems:
- Hard to implement for tests
- Violates Interface Segregation Principle
- Forces consumers to depend on methods they don't use

### The Fix: Small, Focused Interfaces

```go
type UserCreator interface {
    CreateUser(u *User) error
}

type UserGetter interface {
    GetUser(id int) (*User, error)
}

type PasswordHasher interface {
    HashPassword(password string) (string, error)
}
```

---

## Pitfall 5: Premature Abstraction

### Anti-Pattern

```go
// Day 1: "We might need different databases someday!"
type Database interface {
    Query(sql string) ([]Row, error)
    Execute(sql string) error
    Begin() (Transaction, error)
}

// One year later: still only PostgreSQL
```

### The Fix

Start with concrete types. Extract interfaces when you actually have multiple implementations or need testing flexibility.

```go
// Just use the concrete type
type PostgresDB struct { ... }

// Extract interface later when needed
```

---

## Pitfall 6: Returning Interfaces

### Anti-Pattern

```go
func NewReader() io.Reader {
    return &MyReader{}
}
```

Problems:
- Caller can't access MyReader-specific methods
- Nil interface issues
- Less documentation value

### Better: Return Concrete Types

```go
func NewReader() *MyReader {
    return &MyReader{}
}

// Caller can still use as io.Reader
var r io.Reader = NewReader()
```

**Proverb:** "Accept interfaces, return structs."

---

## Pitfall 7: Empty Interface Overuse

### Anti-Pattern

```go
func Process(data interface{}) {
    // Type assertions everywhere
    switch v := data.(type) {
    case string:
        // ...
    case int:
        // ...
    case []byte:
        // ...
    }
}
```

### Better: Use Specific Types or Interfaces

```go
func ProcessString(s string) { ... }
func ProcessBytes(b []byte) { ... }

// Or define an interface
type Processable interface {
    Process() error
}
```

### When interface{} Is OK

- Truly generic containers (but consider generics in Go 1.18+)
- JSON unmarshaling
- Printf-style variadic functions
- Reflection-based code

---

## Pitfall 8: Interface on Wrong Side

### Anti-Pattern: Package A defines interface for Package B

```go
// package a
type Fetcher interface {
    Fetch(url string) ([]byte, error)
}

// package b
type HTTPClient struct{}
func (c HTTPClient) Fetch(url string) ([]byte, error) { ... }

// package a should define what it needs, not what b provides
```

### Better: Consumer Defines Interface

```go
// package consumer
type DataSource interface {
    Fetch(url string) ([]byte, error)
}

func Process(src DataSource) error {
    data, err := src.Fetch("...")
    // ...
}

// package httpclient
type Client struct{}
func (c Client) Fetch(url string) ([]byte, error) { ... }

// Consumer doesn't depend on httpclient's types
```

---

## Pitfall 9: Forgetting Interface Comparability

```go
type MyInterface interface {
    DoSomething()
}

type Implementation struct {
    data []int  // Slices are not comparable!
}

func (i Implementation) DoSomething() {}

var a MyInterface = Implementation{[]int{1}}
var b MyInterface = Implementation{[]int{1}}

// fmt.Println(a == b)  // PANIC: comparing uncomparable type
```

### The Fix

Either:
- Don't compare interfaces with uncomparable dynamic types
- Use `reflect.DeepEqual` if you must compare

---

## Checklist: Interface Best Practices

- [ ] Interfaces defined at consumer, not implementer
- [ ] Prefer small interfaces (1-3 methods)
- [ ] Return concrete types, accept interfaces
- [ ] Never return typed nil from error functions
- [ ] Use comma-ok for type assertions
- [ ] Be consistent with receiver types (all value or all pointer)
- [ ] Don't create interfaces until you need abstraction
- [ ] Avoid empty interface when specific types work

---

## Thinking Exercise

What's wrong with this code?

```go
type Result struct {
    err error
}

func (r *Result) Error() error {
    return r.err
}

func getResult() error {
    r := &Result{err: nil}
    return r.Error()  // Returns nil error
}

func main() {
    if err := getResult(); err != nil {
        fmt.Println("Got error!")  // Does this print?
    }
}
```

---

## Answer

No, it doesn't print.

`r.Error()` returns `nil` (the `error` value inside `r.err`), not a typed nil. This returns `nil` directly, so `err == nil` is true.

This is fine! The danger is when you return the **struct itself** as an interface:

```go
func getResult() error {
    var r *Result = nil
    return r  // Danger! Returns (*Result)(nil)
}
```

---

## Key Takeaways

1. **nil interface ≠ interface with nil value** — the classic trap
2. **Pointer receivers affect interface satisfaction** — be consistent
3. **Use comma-ok for type assertions** — avoid panics
4. **Keep interfaces small** — avoid pollution
5. **Don't abstract prematurely** — start concrete
6. **Return structs, accept interfaces** — Go proverb
7. **Avoid empty interface overuse** — prefer specific types

---

## Phase 4 Complete!

You've finished **Interfaces (The Heart of Go)**.

You now understand:
- ✅ Interface basics and implicit implementation
- ✅ Power of Go's interface model
- ✅ Designing small interfaces
- ✅ Common pitfalls and anti-patterns

**Phase 5: Memory, Pointers, and Escape Analysis** begins with:
- Lesson 23: Pointers (Without Fear)

---

**When you're ready, say "continue" to begin Phase 5 — Lesson 23.**
