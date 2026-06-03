# Embedding

> Go's answer to inheritance — but honest about it.

## What
Embedding includes one type inside another without naming it. The embedded type's methods and fields are **promoted** to the outer type. This is composition, not inheritance — the outer type does not "become" the inner type.

## Why It Matters
Embedding is the idiomatic way to reuse behavior in Go. It powers the standard library (`http.ResponseWriter` embeds), enables mixin-like patterns, and lets you extend types you don't own by wrapping them.

## Key Concepts
- Embed by including a type without a field name: `type Dog struct { Animal }`
- Promoted fields and methods are accessible directly on the outer type
- The outer type can still access the embedded type explicitly: `d.Animal.Speak()`
- **Embedding is not inheritance** — `Dog` is not an `Animal`; you can't pass `Dog` where `Animal` is expected
- Interface embedding composes interfaces
- Ambiguous promotions (two embedded types with same method name) are compile errors unless explicitly qualified

## Code Examples

```go
package main

import "fmt"

// ── STRUCT EMBEDDING ──────────────────────────────────────────────
type Animal struct {
    Name string
}

func (a Animal) Speak() string {
    return a.Name + " makes a sound"
}

func (a Animal) Breathe() {
    fmt.Println(a.Name, "breathes")
}

type Dog struct {
    Animal           // embedded — no field name
    Breed  string
}

// Override promoted method
func (d Dog) Speak() string {
    return d.Name + " barks" // d.Name promoted from Animal
}

type ServiceDog struct {
    Dog
    Certification string
}

func main() {
    d := Dog{
        Animal: Animal{Name: "Rex"},
        Breed:  "Labrador",
    }

    // Promoted fields — access directly
    fmt.Println(d.Name)      // Rex — from Animal
    fmt.Println(d.Breed)     // Labrador — Dog's own field

    // Promoted methods
    d.Breathe()              // Rex breathes — from Animal
    fmt.Println(d.Speak())   // Rex barks — Dog overrides Animal

    // Explicit access
    fmt.Println(d.Animal.Speak()) // Rex makes a sound — Animal's version

    // Multi-level embedding
    sd := ServiceDog{
        Dog:           d,
        Certification: "Guide-K9",
    }
    fmt.Println(sd.Name)          // Rex — promoted through Dog → Animal
    fmt.Println(sd.Speak())       // Rex barks — promoted from Dog
    sd.Breathe()                  // Rex breathes — promoted through Dog → Animal

    // ── EMBEDDING IS NOT INHERITANCE ──────────────────────────────
    // Dog does NOT satisfy an interface requiring Animal methods (unless it has them)
    // You cannot pass Dog where Animal is expected
    // var a Animal = d // COMPILE ERROR: cannot use Dog as Animal
}
```

**Interface embedding — composing interfaces:**
```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

// ReadWriter is the composition of Reader and Writer
type ReadWriter interface {
    Reader
    Writer
}

// Closer
type ReadWriteCloser interface {
    ReadWriter
    Close() error
}

// Any type implementing all three methods satisfies ReadWriteCloser
```

**Embedding for extending external types:**
```go
import "sync"

// Extend sync.Mutex with a checked unlock
type SafeMutex struct {
    sync.Mutex
    locked bool
}

func (m *SafeMutex) Lock() {
    m.Mutex.Lock()
    m.locked = true
}

func (m *SafeMutex) Unlock() {
    if !m.locked {
        panic("unlock of unlocked mutex")
    }
    m.locked = false
    m.Mutex.Unlock()
}

// Embedding http.ResponseWriter to add tracking
type trackingResponseWriter struct {
    http.ResponseWriter
    statusCode int
}

func (rw *trackingResponseWriter) WriteHeader(code int) {
    rw.statusCode = code
    rw.ResponseWriter.WriteHeader(code) // delegate to embedded
}
```

**Ambiguity — two embedded types with same field/method:**
```go
type A struct{ ID int }
type B struct{ ID int }

type C struct {
    A
    B
}

c := C{A: A{ID: 1}, B: B{ID: 2}}
// c.ID // COMPILE ERROR: ambiguous selector
c.A.ID // 1 — must qualify
c.B.ID // 2
```

**Embedded pointer:**
```go
type Logger struct{}
func (l *Logger) Log(msg string) { fmt.Println("[LOG]", msg) }

type Server struct {
    *Logger // embedded pointer — must initialize
    Addr string
}

s := Server{Logger: &Logger{}, Addr: ":8080"}
s.Log("started") // promoted from *Logger
```

## Common Pitfalls

- **Confusing embedding with inheritance** — `Dog` embedding `Animal` does NOT make `Dog` usable as `Animal` in function signatures
- **Nil embedded pointer** — if you embed `*T` and forget to initialize it, calling promoted methods panics
- **Ambiguous promoted names** — resolved only with explicit qualification; the compiler will tell you
- **Method set confusion** — embedding `T` promotes value receiver methods; embedding `*T` promotes both value and pointer receiver methods

## Interview Questions

1. **Is Go embedding the same as inheritance?**
   → No. Embedding is composition — the embedded type's methods and fields are promoted, but there's no is-a relationship. You can't substitute an embedding type for the embedded type in function signatures. It's like a "has-a" relationship with forwarded method calls.

2. **What happens when two embedded types have a method with the same name?**
   → It's a compile error if you try to access the ambiguous method directly. You must qualify with the embedded type name: `c.A.Method()` or `c.B.Method()`.

3. **How does Go's embedding differ from decorating/wrapping?**
   → Embedding automatically promotes methods — no forwarding code needed. Wrapping means manually writing delegating methods. Both are composition, but embedding is more concise. Use embedding when you want transparent promotion; use explicit wrapping when you need more control (e.g., to intercept all calls).

4. **How do you extend an external type you don't own?**
   → Embed it in your own struct. For example, `type ExtendedWriter struct { io.Writer }`. You get all promoted methods and can add new ones or override specific ones by defining methods on your struct.
