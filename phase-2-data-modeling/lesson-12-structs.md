# Lesson 12: Structs — Data-First Design

## Concept Goal

By the end of this lesson, you should understand:
- How Go uses structs instead of classes
- Value semantics vs reference semantics for structs
- Embedding and struct composition
- Common struct patterns and idioms

---

## What is a Struct?

A struct is a collection of named fields, each with a type:

```go
type Person struct {
    Name string
    Age  int
    City string
}
```

Think of it as a "custom type" that groups related data together.

---

## Structs vs JavaScript Objects

### JavaScript Object

```javascript
const person = {
    name: "Alice",
    age: 30,
    city: "NYC"
};

person.hobby = "reading";  // Can add fields anytime
delete person.city;         // Can remove fields
person.age = "thirty";      // Can change types
```

### Go Struct

```go
type Person struct {
    Name string
    Age  int
    City string
}

p := Person{Name: "Alice", Age: 30, City: "NYC"}

// p.Hobby = "reading"  // ERROR: does not have field Hobby
// p.Age = "thirty"     // ERROR: cannot use string as int
```

Go structs are:
- **Statically typed** — fields defined at compile time
- **Fixed shape** — can't add/remove fields at runtime
- **Type-safe** — field types enforced

---

## Creating Structs

### Named Fields

```go
p := Person{
    Name: "Alice",
    Age:  30,
    City: "NYC",
}
```

### Positional (Order Matters — Avoid!)

```go
p := Person{"Alice", 30, "NYC"}  // Fragile!
```

If struct definition changes order, this breaks silently.

### Partial Initialization

```go
p := Person{Name: "Bob"}
// Age = 0, City = "" (zero values)
```

### Zero Value Struct

```go
var p Person  // All fields zero-valued
fmt.Println(p.Name)  // ""
fmt.Println(p.Age)   // 0
```

---

## Accessing and Modifying Fields

```go
p := Person{Name: "Alice", Age: 30}

// Read
fmt.Println(p.Name)  // Alice

// Write
p.Age = 31
```

### With Pointers (Same Syntax!)

```go
pp := &Person{Name: "Alice", Age: 30}

// Go automatically dereferences
fmt.Println(pp.Name)  // Alice (not (*pp).Name)
pp.Age = 31           // Works
```

This automatic dereferencing is syntactic sugar.

---

## Structs Are Value Types

**Assignment copies the entire struct:**

```go
p1 := Person{Name: "Alice", Age: 30}
p2 := p1      // Full copy
p2.Age = 31

fmt.Println(p1.Age)  // 30 (unchanged)
fmt.Println(p2.Age)  // 31
```

**Function parameters receive copies:**

```go
func birthday(p Person) {
    p.Age++  // Modifies the copy
}

alice := Person{Name: "Alice", Age: 30}
birthday(alice)
fmt.Println(alice.Age)  // 30 (unchanged!)
```

### To Modify Original: Use Pointers

```go
func birthday(p *Person) {
    p.Age++  // Modifies original
}

alice := Person{Name: "Alice", Age: 30}
birthday(&alice)
fmt.Println(alice.Age)  // 31
```

---

## When to Use Pointer vs Value

| Use Value (Person) | Use Pointer (*Person) |
|-------------------|----------------------|
| Struct is small (<64 bytes) | Struct is large |
| You want immutability | You need to modify |
| Copying is intentional | Sharing is intentional |
| No nil needed | nil is a valid state |

**Rule of thumb:** Start with values. Use pointers when you need mutation or the struct is large.

---

## Nested Structs

```go
type Address struct {
    Street string
    City   string
    ZIP    string
}

type Person struct {
    Name    string
    Age     int
    Address Address  // Nested struct
}

p := Person{
    Name: "Alice",
    Age:  30,
    Address: Address{
        Street: "123 Main St",
        City:   "NYC",
        ZIP:    "10001",
    },
}

fmt.Println(p.Address.City)  // NYC
```

---

## Anonymous Structs

For one-off data structures:

```go
// Inline definition
person := struct {
    Name string
    Age  int
}{
    Name: "Alice",
    Age:  30,
}

// Useful for:
// - Test data
// - JSON parsing
// - Temporary groupings
```

### Anonymous Struct for JSON

```go
data := struct {
    Name  string `json:"name"`
    Count int    `json:"count"`
}{
    Name:  "test",
    Count: 42,
}

json.Marshal(data)  // {"name":"test","count":42}
```

---

## Struct Tags

Tags are metadata attached to fields:

```go
type User struct {
    ID       int    `json:"id" db:"user_id"`
    Email    string `json:"email" db:"email_address"`
    Password string `json:"-"`  // Exclude from JSON
}
```

Tags are used by:
- `encoding/json` for serialization
- Database libraries for column mapping
- Validation libraries
- etc.

### Reading Tags with Reflection

```go
t := reflect.TypeOf(User{})
field, _ := t.FieldByName("ID")
fmt.Println(field.Tag.Get("json"))  // "id"
fmt.Println(field.Tag.Get("db"))    // "user_id"
```

---

## Comparing Structs

Structs are comparable if all fields are comparable:

```go
type Point struct {
    X, Y int
}

p1 := Point{1, 2}
p2 := Point{1, 2}
p3 := Point{3, 4}

fmt.Println(p1 == p2)  // true
fmt.Println(p1 == p3)  // false
```

### Structs with Slices/Maps Are NOT Comparable

```go
type Config struct {
    Items []string
}

c1 := Config{Items: []string{"a"}}
c2 := Config{Items: []string{"a"}}

// c1 == c2  // ERROR: cannot compare

// Use reflect.DeepEqual instead:
reflect.DeepEqual(c1, c2)  // true
```

---

## Common Struct Patterns

### Constructor Function

```go
type Server struct {
    host     string
    port     int
    timeout  time.Duration
}

func NewServer(host string, port int) *Server {
    return &Server{
        host:    host,
        port:    port,
        timeout: 30 * time.Second,  // Default
    }
}
```

### Functional Options Pattern

```go
type ServerOption func(*Server)

func WithTimeout(d time.Duration) ServerOption {
    return func(s *Server) {
        s.timeout = d
    }
}

func WithPort(p int) ServerOption {
    return func(s *Server) {
        s.port = p
    }
}

func NewServer(host string, opts ...ServerOption) *Server {
    s := &Server{
        host:    host,
        port:    8080,
        timeout: 30 * time.Second,
    }
    for _, opt := range opts {
        opt(s)
    }
    return s
}

// Usage:
s := NewServer("localhost",
    WithPort(9000),
    WithTimeout(1 * time.Minute),
)
```

### Builder Pattern (Less Common in Go)

```go
type RequestBuilder struct {
    method  string
    url     string
    headers map[string]string
}

func (b *RequestBuilder) Method(m string) *RequestBuilder {
    b.method = m
    return b
}

func (b *RequestBuilder) URL(u string) *RequestBuilder {
    b.url = u
    return b
}

func (b *RequestBuilder) Build() *http.Request {
    req, _ := http.NewRequest(b.method, b.url, nil)
    for k, v := range b.headers {
        req.Header.Set(k, v)
    }
    return req
}
```

---

## Visibility Rules

```go
package user

// Exported struct with mixed visibility
type User struct {
    ID       int    // Exported
    Name     string // Exported
    password string // unexported — only accessible within package
}
```

From another package:

```go
u := user.User{ID: 1, Name: "Alice"}
// u.password = "secret"  // ERROR: unexported field
```

---

## Empty Struct: Zero Memory

```go
type Empty struct{}

var e Empty
fmt.Println(unsafe.Sizeof(e))  // 0
```

### Use Cases for Empty Struct

**1. Signals/Events (no data needed):**
```go
done := make(chan struct{})
go func() {
    // work...
    done <- struct{}{}
}()
<-done
```

**2. Set data structure:**
```go
set := make(map[string]struct{})
set["a"] = struct{}{}
set["b"] = struct{}{}

if _, exists := set["a"]; exists {
    fmt.Println("found")
}
```

---

## Thinking Exercise

What prints?

```go
type Counter struct {
    count int
}

func (c Counter) Increment() {
    c.count++
}

func main() {
    c := Counter{count: 0}
    c.Increment()
    c.Increment()
    c.Increment()
    fmt.Println(c.count)
}
```

---

## Answer

```
0
```

The `Increment` method has a **value receiver**, so it operates on a copy. To fix:

```go
func (c *Counter) Increment() {  // Pointer receiver
    c.count++
}
```

Now it prints `3`.

---

## Key Takeaways

1. **Structs are value types** — assignment copies
2. **Use pointers for mutation** — or when struct is large
3. **No classes** — structs hold data, methods are separate
4. **Named fields in literals** — safer than positional
5. **Tags provide metadata** — for JSON, DB, validation
6. **Empty struct has zero size** — good for signals/sets
7. **Fields starting with lowercase are unexported**

---

## What's Next

In Lesson 13, we'll explore **Composition Over Inheritance** — how Go builds complex types without class hierarchies.

---

**When you're ready, say "continue" to proceed to Lesson 13.**
