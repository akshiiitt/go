# Lesson 13: Composition Over Inheritance

## Concept Goal

By the end of this lesson, you should understand:
- Why Go doesn't have inheritance
- How to use embedding for code reuse
- The difference between embedding and inheritance
- When and how to compose types effectively

---

## The Problem with Inheritance

In JavaScript/Java/Python, you might write:

```javascript
class Animal {
    constructor(name) { this.name = name; }
    speak() { console.log("Some sound"); }
}

class Dog extends Animal {
    constructor(name, breed) {
        super(name);
        this.breed = breed;
    }
    speak() { console.log("Woof!"); }
}

class SledDog extends Dog {
    constructor(name, breed, speed) {
        super(name, breed);
        this.speed = speed;
    }
    pull() { console.log("Pulling sled"); }
}
```

Inheritance problems:
- **Deep hierarchies** become rigid and hard to change
- **The fragile base class problem** — changing parent breaks children
- **Is-a vs Has-a confusion** — SledDog "is a" Dog, but also "has" pulling ability
- **Diamond problem** with multiple inheritance

---

## Go's Alternative: Composition

Go says: **Don't think "what IS this thing?" Think "what can this thing DO?"**

Instead of:

```
Animal
  └── Dog
        └── SledDog
```

Go encourages:

```
SledDog
├── has DogInfo (name, breed)
└── can Pull()
└── can Speak()
```

---

## Embedding: Go's Power Feature

### Basic Embedding

```go
type Animal struct {
    Name string
}

func (a Animal) Speak() {
    fmt.Println("Some sound")
}

type Dog struct {
    Animal       // Embedded — not "inherits from"
    Breed string
}

func main() {
    d := Dog{
        Animal: Animal{Name: "Rex"},
        Breed:  "Labrador",
    }
    
    fmt.Println(d.Name)   // Works! Promoted from Animal
    d.Speak()             // Works! Method also promoted
}
```

### What Embedding Actually Does

When you embed `Animal` in `Dog`:

1. All fields of `Animal` become accessible on `Dog`
2. All methods of `Animal` become accessible on `Dog`
3. You can still access `d.Animal.Name` explicitly

```go
d := Dog{Animal: Animal{Name: "Rex"}}

d.Name        // Promoted access
d.Animal.Name // Explicit access — same field

d.Speak()        // Promoted method
d.Animal.Speak() // Explicit — same method
```

---

## This is NOT Inheritance

### Key Differences

| Inheritance | Embedding |
|-------------|-----------|
| "Dog IS an Animal" | "Dog HAS an Animal" |
| Subclass automatically substitutes for parent | No automatic substitution |
| Deep, rigid hierarchies | Flat, flexible composition |
| Runtime polymorphism built-in | Interfaces provide polymorphism |

### Example: No Automatic Substitution

```go
func feedAnimal(a Animal) {
    fmt.Println("Feeding", a.Name)
}

d := Dog{Animal: Animal{Name: "Rex"}}

// feedAnimal(d)  // ERROR: cannot use Dog as Animal

feedAnimal(d.Animal)  // Works — explicitly pass the embedded field
```

In true inheritance, `Dog` would be usable anywhere `Animal` is expected. With embedding, you must be explicit.

---

## Method Overriding (Sort Of)

You can define a method with the same name:

```go
type Animal struct {
    Name string
}

func (a Animal) Speak() {
    fmt.Println("Some sound")
}

type Dog struct {
    Animal
}

func (d Dog) Speak() {
    fmt.Println("Woof!")
}

func main() {
    d := Dog{Animal{Name: "Rex"}}
    
    d.Speak()        // "Woof!" — Dog's method
    d.Animal.Speak() // "Some sound" — Animal's method still accessible
}
```

This isn't true overriding — both methods exist. The embedded type's method is just shadowed.

---

## Multiple Embedding

Go allows embedding multiple types:

```go
type Writer struct {
    Target string
}

func (w Writer) Write(data string) {
    fmt.Printf("Writing to %s: %s\n", w.Target, data)
}

type Reader struct {
    Source string
}

func (r Reader) Read() string {
    return "data from " + r.Source
}

type ReadWriter struct {
    Reader  // Embed
    Writer  // Embed
}

func main() {
    rw := ReadWriter{
        Reader: Reader{Source: "file.txt"},
        Writer: Writer{Target: "output.txt"},
    }
    
    data := rw.Read()    // Promoted from Reader
    rw.Write(data)       // Promoted from Writer
}
```

No diamond problem because there's no inheritance — just data composition.

---

## Embedding Pointers

You can embed pointer types:

```go
type Logger struct {
    prefix string
}

func (l *Logger) Log(msg string) {
    fmt.Printf("[%s] %s\n", l.prefix, msg)
}

type Service struct {
    *Logger  // Embedded pointer
    Name string
}

func main() {
    s := Service{
        Logger: &Logger{prefix: "SVC"},
        Name:   "MyService",
    }
    
    s.Log("Started")  // Works
}
```

### Why Embed Pointers?

1. **Shared state** — Multiple values can share the same embedded instance
2. **Optional embedding** — Pointer can be nil
3. **Large embedded types** — Avoid copying

### Danger: nil Embedded Pointer

```go
var s Service
s.Log("Hello")  // PANIC: nil pointer dereference
```

---

## Embedding Interfaces

You can embed interfaces in structs:

```go
type Reader interface {
    Read() []byte
}

type LoggingReader struct {
    Reader  // Embedded interface
    Logger  *log.Logger
}

func (lr LoggingReader) Read() []byte {
    lr.Logger.Println("Reading...")
    return lr.Reader.Read()
}
```

This is the **decorator pattern** in Go:

```go
// Any Reader can be wrapped
var r Reader = SomeReader{}
logged := LoggingReader{Reader: r, Logger: log.Default()}
data := logged.Read()  // Logs and reads
```

---

## Composition Patterns

### Pattern 1: Has-A Composition

```go
type Engine struct {
    Horsepower int
}

func (e Engine) Start() {
    fmt.Println("Engine starting...")
}

type Car struct {
    engine Engine  // Has-an engine (not embedded, lowercase)
}

func (c Car) Start() {
    c.engine.Start()
    fmt.Println("Car started")
}
```

Methods are NOT promoted. You explicitly delegate.

### Pattern 2: Embedded for Promotion

```go
type Car struct {
    Engine  // Embedded (capital E)
}

// Engine.Start() is automatically available on Car
c := Car{Engine{Horsepower: 200}}
c.Start()  // "Engine starting..."
```

### When to Embed vs Has-A?

| Use Embedding | Use Has-A Field |
|---------------|-----------------|
| Want promoted methods | Want encapsulation |
| Logical "is partly" relationship | No logical relationship |
| Typical for behavior mixing | Typical for dependencies |

---

## Real-World Example: HTTP Handlers

```go
type BaseHandler struct {
    Logger *log.Logger
}

func (h BaseHandler) LogRequest(r *http.Request) {
    h.Logger.Printf("%s %s", r.Method, r.URL)
}

type UserHandler struct {
    BaseHandler  // Embed for common functionality
    UserService  *UserService
}

func (h UserHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    h.LogRequest(r)  // Promoted from BaseHandler
    // Handle user-specific logic
}

type OrderHandler struct {
    BaseHandler
    OrderService *OrderService
}

func (h OrderHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    h.LogRequest(r)
    // Handle order-specific logic
}
```

Both handlers get logging capability through embedding, not inheritance.

---

## JavaScript Class Hierarchy vs Go Composition

### JavaScript

```javascript
class Repository {
    constructor(db) { this.db = db; }
    save(entity) { this.db.insert(entity); }
}

class UserRepository extends Repository {
    findByEmail(email) {
        return this.db.query('users', { email });
    }
}
```

### Go

```go
type Repository struct {
    db *Database
}

func (r *Repository) Save(entity interface{}) error {
    return r.db.Insert(entity)
}

type UserRepository struct {
    Repository  // Embedded
}

func (ur *UserRepository) FindByEmail(email string) (*User, error) {
    return ur.db.Query("users", map[string]string{"email": email})
}
```

They look similar! But Go's version is composition, not inheritance.

---

## Thinking Exercise

What does this print?

```go
type Counter struct {
    count int
}

func (c *Counter) Increment() {
    c.count++
}

func (c Counter) Value() int {
    return c.count
}

type NamedCounter struct {
    Counter
    Name string
}

func main() {
    nc := NamedCounter{
        Counter: Counter{count: 10},
        Name:    "MyCounter",
    }
    
    nc.Increment()
    nc.Increment()
    
    fmt.Println(nc.Value())
    fmt.Println(nc.count)
}
```

---

## Answer

```
12
12
```

- Methods are promoted, including pointer receiver methods
- `Increment` modifies the embedded `Counter`
- Both `Value()` and direct `count` access see the updated value

---

## Key Takeaways

1. **Go doesn't have inheritance** — by design
2. **Embedding promotes fields and methods** — not inheritance
3. **No automatic type substitution** — Dog is not Animal
4. **Multiple embedding is allowed** — no diamond problem
5. **Embedding interfaces creates decorators** — powerful pattern
6. **Prefer composition** — flexible, explicit, changeable
7. **Use interfaces for polymorphism** — not embedding

---

## Phase 2 Complete!

You've finished **Data Modeling the Go Way**.

You now understand:
- ✅ Arrays vs Slices
- ✅ Slice internals and capacity
- ✅ Maps
- ✅ Structs
- ✅ Composition over inheritance

**Phase 3: Functions & Behavior** begins with:
- Lesson 14: Functions as Value Transformers

---

**When you're ready, say "continue" to begin Phase 3 — Lesson 14.**
