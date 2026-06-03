# Interfaces

> Go interfaces are satisfied implicitly — if your type has the methods, it implements the interface.

## What
An interface specifies a set of method signatures. Any type that implements all those methods satisfies the interface — without declaring it. This is called **structural typing** or **duck typing**.

## Why It Matters
Interfaces enable polymorphism, testability (mock via interface), and decoupling (depend on behavior, not implementation). They're the foundation of Go's entire standard library design (`io.Reader`, `io.Writer`, `http.Handler`).

## Key Concepts
- Interface satisfaction is **implicit** — no `implements` keyword
- `interface{}` (or `any` in Go 1.18+) is the empty interface — every type satisfies it
- An interface variable holds a **(type, value)** pair internally
- A nil interface is NOT the same as an interface holding a nil pointer — famous gotcha
- Use `errors.As`/`errors.Is` not type assertions for error types
- Small interfaces are better: `io.Reader` (1 method) beats a 10-method mega-interface
- Verify interface satisfaction at compile time: `var _ io.Reader = (*MyType)(nil)`

## Code Examples

```go
package main

import (
    "fmt"
    "math"
)

// ── DEFINING AN INTERFACE ─────────────────────────────────────────
type Shape interface {
    Area() float64
    Perimeter() float64
}

type Stringer interface {
    String() string
}

// ── IMPLEMENTING INTERFACES (implicitly) ──────────────────────────
type Circle struct {
    Radius float64
}

func (c Circle) Area() float64      { return math.Pi * c.Radius * c.Radius }
func (c Circle) Perimeter() float64 { return 2 * math.Pi * c.Radius }
func (c Circle) String() string     { return fmt.Sprintf("Circle(r=%.1f)", c.Radius) }

type Rectangle struct {
    Width, Height float64
}

func (r Rectangle) Area() float64      { return r.Width * r.Height }
func (r Rectangle) Perimeter() float64 { return 2 * (r.Width + r.Height) }

// ── USING INTERFACES ──────────────────────────────────────────────
func printShapeInfo(s Shape) {
    fmt.Printf("Area: %.2f, Perimeter: %.2f\n", s.Area(), s.Perimeter())
}

func totalArea(shapes []Shape) float64 {
    total := 0.0
    for _, s := range shapes {
        total += s.Area()
    }
    return total
}

// ── INTERFACE COMPOSITION ─────────────────────────────────────────
type Saver interface{ Save() error }
type Loader interface{ Load() error }
type Repository interface {
    Saver
    Loader
    Delete(id int) error
}

// ── EMPTY INTERFACE / ANY ─────────────────────────────────────────
func printAnything(v any) { // same as interface{}
    fmt.Printf("type=%T value=%v\n", v, v)
}

// ── COMPILE-TIME CHECK ────────────────────────────────────────────
// Ensure *Circle satisfies Shape at compile time (fails to build if not)
var _ Shape = (*Circle)(nil)
var _ Shape = Rectangle{} // value type satisfying with value receivers

func main() {
    c := Circle{Radius: 5}
    r := Rectangle{Width: 3, Height: 4}

    printShapeInfo(c) // Area: 78.54, Perimeter: 31.42
    printShapeInfo(r) // Area: 12.00, Perimeter: 14.00

    shapes := []Shape{c, r, Circle{Radius: 1}}
    fmt.Printf("Total area: %.2f\n", totalArea(shapes))

    // fmt.Println calls String() automatically via Stringer interface
    fmt.Println(c) // Circle(r=5.0)

    // Empty interface
    printAnything(42)       // type=int value=42
    printAnything("hello")  // type=string value=hello
    printAnything(c)        // type=main.Circle value={5}
    printAnything(nil)      // type=<nil> value=<nil>

    // Interface variable internals
    var s Shape = c
    fmt.Printf("type: %T\n", s)  // main.Circle
}
```

**Type assertions:**
```go
var s Shape = Circle{Radius: 3}

// Unsafe assertion — panics if wrong type
c := s.(Circle)
fmt.Println(c.Radius)

// Safe assertion — comma-ok idiom
if c, ok := s.(Circle); ok {
    fmt.Println("it's a circle, radius:", c.Radius)
} else {
    fmt.Println("not a circle")
}

// Type switch
func describe(s Shape) string {
    switch v := s.(type) {
    case Circle:
        return fmt.Sprintf("Circle with radius %.1f", v.Radius)
    case Rectangle:
        return fmt.Sprintf("Rectangle %.1f x %.1f", v.Width, v.Height)
    default:
        return fmt.Sprintf("unknown shape: %T", v)
    }
}
```

**The nil interface gotcha:**
```go
type MyError struct{ msg string }
func (e *MyError) Error() string { return e.msg }

// WRONG — returns non-nil interface even though *MyError is nil
func doSomething() error {
    var err *MyError = nil
    // ...
    return err // NOT nil! interface holds (*MyError, nil) — non-nil interface
}

// Check:
err := doSomething()
fmt.Println(err == nil) // false — THIS SURPRISES EVERYONE

// CORRECT
func doSomethingCorrect() error {
    // return the untyped nil
    return nil
}
```

**Interface for testability:**
```go
// Define interface, not concrete type
type EmailSender interface {
    Send(to, subject, body string) error
}

type UserService struct {
    email EmailSender
}

// In tests, pass a mock
type mockEmailSender struct{ sent []string }
func (m *mockEmailSender) Send(to, subject, body string) error {
    m.sent = append(m.sent, to)
    return nil
}
```

## Common Pitfalls

- **Nil interface vs interface with nil pointer** — the most confusing Go gotcha (see above)
- **Large interfaces** — don't create `type UserRepository interface { GetUser(); GetUsers(); CreateUser(); UpdateUser(); DeleteUser(); ... }`. Accept small interfaces, return concrete types.
- **Interface pollution** — don't define interfaces proactively. Define them where they're consumed (caller's package), not where implementations live.
- **Storing a concrete type in `any` then type-asserting** adds overhead — only use `any` when truly needed

## Interview Questions

1. **How does Go implement interfaces? Is there a keyword like `implements`?**
   → No keyword. Go uses structural typing — if a type has all the methods an interface requires, it satisfies the interface implicitly. This allows retroactive interface satisfaction and decouples definitions from implementations.

2. **What's the difference between a nil interface and an interface holding a nil pointer?**
   → A nil interface has no type and no value — `var e error = nil` is truly nil. An interface holding a nil pointer has a type but a nil value — `var p *MyError = nil; var e error = p` gives a non-nil interface because the type is set. Always return untyped `nil` from functions returning interfaces.

3. **What is the empty interface and when should you use it?**
   → `interface{}` (or `any`) is satisfied by every type. Use it when you genuinely don't know the type at design time (e.g., `fmt.Println`, JSON unmarshaling into `map[string]any`). Avoid it as an escape hatch from proper typing.

4. **What does `var _ io.Reader = (*MyType)(nil)` do?**
   → It's a compile-time assertion that `*MyType` implements `io.Reader`. If `*MyType` is missing any `io.Reader` methods, the build fails with a clear error. This is idiomatic in Go for documenting and verifying interface satisfaction.
