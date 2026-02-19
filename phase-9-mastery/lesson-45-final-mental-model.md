# Lesson 45: Final Mental Model Summary

## 🎯 Your Go Mental Model

Congratulations on completing this course. Here's your complete mental model — the framework for thinking in Go.

---

## The Five Pillars of Go Thinking

### 1. Explicitness Over Magic

Everything is visible in the code:
- Dependencies are in imports
- Errors are returned values
- No hidden inheritance
- No implicit type conversion
- What you see is what happens

**Mantra:** "If it's not in the code, it's not happening."

---

### 2. Composition Over Inheritance

Go builds complex types from simple ones:
- Embed structs for field promotion
- Interfaces define behaviors, not hierarchies
- Small interfaces compose into larger ones
- "Has-a" relationships, not "is-a"

**Mantra:** "Build with LEGO blocks, not family trees."

---

### 3. Values Have Semantics

Understand how data moves:
- **Value types** (numbers, strings, arrays, structs): Copy on assignment
- **Reference types** (slices, maps, channels, pointers): Share underlying data
- Choose consciously: immutability vs. sharing

**Mantra:** "Know whether you're copying or sharing."

---

### 4. Errors Are Values

Handle errors where they occur:
- Functions return `(result, error)`
- Check immediately: `if err != nil`
- Wrap with context: `fmt.Errorf("context: %w", err)`
- No hidden exception paths

**Mantra:** "Errors are data, handle them explicitly."

---

### 5. Concurrency Through Communication

Go's CSP model:
- Goroutines are cheap, use them
- Channels transfer data and ownership
- "Share by communicating" not "communicate by sharing"
- WaitGroup for synchronization, context for cancellation

**Mantra:** "Don't share memory; pass messages."

---

## The Go Type System

```
┌──────────────────────────────────────────────────────┐
│                    TYPES                              │
├──────────────────────────────────────────────────────┤
│  Basic Types        Composite Types    Reference Types│
│  ───────────        ───────────────    ───────────────│
│  int, float64       arrays             slices         │
│  string             structs            maps           │
│  bool                                  channels       │
│  rune, byte                            pointers       │
│                                        functions      │
│                                        interfaces     │
├──────────────────────────────────────────────────────┤
│  Copied on assignment    │    Share underlying data  │
└──────────────────────────────────────────────────────┘
```

---

## The Interface Mental Model

```
┌─────────────────────────────────────────────────────┐
│   io.Reader                                          │
│   └── Read([]byte) (int, error)                     │
└─────────────────────────────────────────────────────┘
        ▲           ▲           ▲           ▲
        │           │           │           │
   ┌────┴───┐  ┌────┴───┐  ┌────┴───┐  ┌────┴───┐
   │os.File │  │bytes.  │  │strings.│  │ Your   │
   │        │  │Buffer  │  │Reader  │  │ Type   │
   └────────┘  └────────┘  └────────┘  └────────┘

Implicit implementation: if it has the methods, it implements.
```

---

## The Concurrency Mental Model

```
┌─────────────────────────────────────────────────────┐
│                    main goroutine                    │
└───────────────────────┬─────────────────────────────┘
                        │ go func()
            ┌───────────┼───────────┐
            ▼           ▼           ▼
       ┌────────┐  ┌────────┐  ┌────────┐
       │ worker │  │ worker │  │ worker │
       └────┬───┘  └────┬───┘  └────┬───┘
            │           │           │
            └─────────┬─────────────┘
                      ▼
              ┌──────────────┐
              │   channel    │  ← Coordination point
              └──────────────┘
```

---

## The Error Handling Model

```
┌─────────────────────────────────────────────────────┐
│  Operation happened                                  │
└───────────────────────┬─────────────────────────────┘
                        │
            ┌───────────┴───────────┐
            ▼                       ▼
      ┌──────────┐            ┌──────────┐
      │ Success  │            │  Error   │
      │ (value)  │            │ (value)  │
      └──────────┘            └──────────┘
            │                       │
            ▼                       ▼
      Use result              Handle or return
                              ┌───────────────┐
                              │ Wrap + return │
                              │ or            │
                              │ Log + handle  │
                              └───────────────┘
```

---

## Decision Flowcharts

### Value or Pointer?

```
Need to modify the value? ──────────► Pointer
                │
                No
                │
Is the type large (> 64 bytes)? ────► Pointer
                │
                No
                │
Want immutability? ─────────────────► Value
                │
                No
                │
Consistency with other methods? ────► Match others
                │
                No
                │
Default ────────────────────────────► Value
```

### Interface or Concrete Type?

```
Does the function need flexibility? ─► Interface
                │
                No
                │
Will there be multiple implementations? ► Interface
                │
                No
                │
Is this a library API? ─────────────► Return concrete
                │                     Accept interfaces
                │
Concrete type is fine ──────────────► Concrete
```

---

## Quick Reference Card

### Package

```go
package name       // lowercase, singular
import "path"      // explicit dependencies
Name               // Exported (capital)
name               // unexported (lowercase)
```

### Variables

```go
x := value         // short declaration
var x Type         // zero value
const X = value    // compile-time constant
```

### Functions

```go
func Name(param Type) (Result, error) {
    if err != nil {
        return zero, fmt.Errorf("context: %w", err)
    }
    return result, nil
}
```

### Methods

```go
func (r Receiver) Method() Type { }   // value receiver
func (r *Receiver) Method() Type { }  // pointer receiver
```

### Interfaces

```go
type Interface interface {
    Method() Type
}
```

### Structs

```go
type Name struct {
    Field Type `tag:"value"`
}
```

### Goroutines & Channels

```go
go func() { }()                  // start goroutine
ch := make(chan Type)            // unbuffered
ch := make(chan Type, n)         // buffered
ch <- value                      // send
value := <-ch                    // receive
close(ch)                        // close
```

### Error Handling

```go
if err != nil {
    return fmt.Errorf("context: %w", err)
}
```

---

## Your Journey Continues

You now have:
- ✅ Deep understanding of Go's philosophy
- ✅ Mental models for all core concepts
- ✅ Patterns for idiomatic code
- ✅ Knowledge to read any Go codebase

### Next Steps

1. **Build projects** — the best way to solidify knowledge
2. **Read open source** — learn from great Go code
3. **Practice concurrency** — it's Go's superpower
4. **Contribute** — even docs/tests help

---

## Final Go Proverb

> "Clear is better than clever."

Write code that your future self — and your teammates — will thank you for.

---

## 🎉 Congratulations!

You've completed the **Go Mastery Course**.

You now think in Go.

---

*Thank you for learning with this course. Go build something amazing!*
