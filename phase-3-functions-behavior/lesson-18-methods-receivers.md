# Lesson 18: Methods & Receivers

## Concept Goal

By the end of this lesson, you should understand:
- How Go attaches methods to types
- Value receivers vs pointer receivers
- When to use each
- Method sets and interface satisfaction

---

## What Is a Method?

A method is a function with a **receiver** — a type that the function "belongs to":

```go
type Rectangle struct {
    Width, Height float64
}

// Method on Rectangle
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func main() {
    rect := Rectangle{Width: 10, Height: 5}
    area := rect.Area()  // Call method
    fmt.Println(area)    // 50
}
```

The receiver `(r Rectangle)` appears between `func` and the method name.

---

## Methods vs Functions

### Function

```go
func Area(r Rectangle) float64 {
    return r.Width * r.Height
}

area := Area(rect)  // Pass as argument
```

### Method

```go
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

area := rect.Area()  // Call on value
```

Methods:
- Group related behavior with the type
- Enable interface satisfaction
- Provide cleaner call syntax

---

## Value Receivers

The receiver gets a **copy** of the value:

```go
type Counter struct {
    count int
}

func (c Counter) Value() int {
    return c.count
}

func (c Counter) Increment() {
    c.count++  // Modifies the COPY
}

func main() {
    counter := Counter{count: 1}
    counter.Increment()
    fmt.Println(counter.Value())  // 1  — original unchanged!
}
```

---

## Pointer Receivers

The receiver is a **pointer** to the value:

```go
func (c *Counter) Increment() {
    c.count++  // Modifies the original
}

func main() {
    counter := Counter{count: 1}
    counter.Increment()  // Go automatically takes address
    fmt.Println(counter.Value())  // 2
}
```

### Automatic Address-Taking

Go is helpful: you can call pointer receiver methods on values:

```go
counter := Counter{count: 1}
counter.Increment()  // Go converts to (&counter).Increment()
```

And value receiver methods on pointers:

```go
counterPtr := &Counter{count: 1}
val := counterPtr.Value()  // Go converts to (*counterPtr).Value()
```

---

## When to Use Which Receiver

### Use Pointer Receiver When:

1. **The method modifies the receiver**
   ```go
   func (c *Counter) Reset() {
       c.count = 0
   }
   ```

2. **The receiver is large (avoid copying)**
   ```go
   type BigData struct {
       data [10000]byte
   }
   
   func (b *BigData) Process() {  // Copying 10KB would be expensive
       // ...
   }
   ```

3. **Consistency** — if any method needs pointer, use pointer for all
   ```go
   type User struct { ... }
   
   func (u *User) Save() error { ... }       // Needs pointer
   func (u *User) Name() string { return u.name }  // Use pointer for consistency
   ```

### Use Value Receiver When:

1. **The method doesn't modify the receiver**
   ```go
   func (p Point) Distance(other Point) float64 {
       return math.Sqrt(...)
   }
   ```

2. **The receiver is small (primitives, small structs)**
   ```go
   type Point struct { X, Y float64 }
   
   func (p Point) String() string {
       return fmt.Sprintf("(%f, %f)", p.X, p.Y)
   }
   ```

3. **Immutability is desired**

---

## The Consistency Rule

> **If any method needs a pointer receiver, make all methods use pointer receivers.**

```go
// Inconsistent — avoid
type User struct { name string }

func (u User) Name() string { return u.name }
func (u *User) SetName(n string) { u.name = n }

// Consistent — preferred
type User struct { name string }

func (u *User) Name() string { return u.name }
func (u *User) SetName(n string) { u.name = n }
```

Why? Interface satisfaction depends on receiver types (more on this later).

---

## Methods on Any Type

You can define methods on any type **in the same package**:

```go
// Custom type based on int
type Celsius float64

func (c Celsius) ToFahrenheit() float64 {
    return float64(c)*9/5 + 32
}

temp := Celsius(100)
fmt.Println(temp.ToFahrenheit())  // 212
```

### Restrictions

1. **Can't add methods to types from other packages:**
   ```go
   func (s string) Shout() string {  // ERROR: can't define on string
       return strings.ToUpper(s)
   }
   ```

2. **Can't add methods to pointers or interfaces:**
   ```go
   type MyInt *int
   func (m MyInt) Double() {}  // ERROR: invalid receiver type
   ```

---

## Method Sets

The **method set** of a type determines which interfaces it can implement.

### Value Type (T)

Method set of `T` includes:
- All methods with value receiver `(t T)`

### Pointer Type (*T)

Method set of `*T` includes:
- All methods with value receiver `(t T)`
- All methods with pointer receiver `(t *T)`

```go
type Counter struct { count int }

func (c Counter) Value() int { return c.count }
func (c *Counter) Increment() { c.count++ }

// Counter's method set: { Value }
// *Counter's method set: { Value, Increment }
```

### Why This Matters for Interfaces

```go
type Incrementer interface {
    Increment()
}

var c Counter
var i Incrementer = c      // ERROR: Counter doesn't have Increment()
var i Incrementer = &c     // OK: *Counter has Increment()
```

---

## JavaScript Comparison

### JavaScript: Methods in Objects/Classes

```javascript
class Rectangle {
    constructor(width, height) {
        this.width = width;
        this.height = height;
    }
    
    area() {
        return this.width * this.height;
    }
}

const rect = new Rectangle(10, 5);
console.log(rect.area());  // 50
```

### Go: Methods Separate from Type

```go
type Rectangle struct {
    Width, Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

rect := Rectangle{Width: 10, Height: 5}
fmt.Println(rect.Area())  // 50
```

**Key differences:**

| JavaScript | Go |
|------------|-----|
| `this` is implicit | Receiver is explicit |
| Methods inside class | Methods outside struct |
| `this` always mutable | Choice of value/pointer |

---

## Common Patterns

### Fluent Interface (Method Chaining)

```go
type Query struct {
    table   string
    columns []string
    where   string
}

func (q *Query) From(table string) *Query {
    q.table = table
    return q
}

func (q *Query) Select(cols ...string) *Query {
    q.columns = cols
    return q
}

func (q *Query) Where(condition string) *Query {
    q.where = condition
    return q
}

// Usage
query := (&Query{}).
    From("users").
    Select("id", "name").
    Where("age > 18")
```

### Stringer Interface

```go
type Person struct {
    Name string
    Age  int
}

func (p Person) String() string {
    return fmt.Sprintf("%s (%d years old)", p.Name, p.Age)
}

person := Person{Name: "Alice", Age: 30}
fmt.Println(person)  // "Alice (30 years old)"
```

`fmt.Println` automatically uses `String()` if available.

---

## Nil Receivers

Methods can be called on nil pointers:

```go
type List struct {
    data []int
}

func (l *List) Length() int {
    if l == nil {
        return 0
    }
    return len(l.data)
}

var list *List  // nil
fmt.Println(list.Length())  // 0, not a panic!
```

This is useful for:
- Linked list node traversal
- Optional functionality
- Safe defaults

**But be careful:** Most methods should check for nil or document that nil is invalid.

---

## Thinking Exercise

What does this print?

```go
type Temperature float64

func (t Temperature) Celsius() float64 {
    return float64(t)
}

func (t *Temperature) Adjust(delta float64) {
    *t += Temperature(delta)
}

func main() {
    temp := Temperature(25)
    temp.Adjust(5)
    fmt.Printf("%.1f°C\n", temp.Celsius())
}
```

---

## Answer

```
30.0°C
```

- `Adjust` has a pointer receiver, so it modifies the original
- Go automatically converts `temp.Adjust` to `(&temp).Adjust`
- After adjusting by 5, temperature is 30

---

## Key Takeaways

1. **Methods have receivers** — the type they "belong to"
2. **Value receivers get copies** — can't modify original
3. **Pointer receivers share** — can modify original
4. **Be consistent** — all methods should use same receiver type
5. **Method set of *T ⊃ method set of T** — pointers have more methods
6. **This affects interface satisfaction** — important for polymorphism
7. **Nil receivers are valid** — handle them explicitly

---

## Phase 3 Complete!

You've finished **Functions & Behavior**.

You now understand:
- ✅ Functions as values
- ✅ Multiple return values
- ✅ Error handling philosophy
- ✅ Defer mechanism
- ✅ Methods and receivers

**Phase 4: Interfaces (The Heart of Go)** begins with:
- Lesson 19: Interfaces as Behavior Contracts

---

**When you're ready, say "continue" to begin Phase 4 — Lesson 19.**
