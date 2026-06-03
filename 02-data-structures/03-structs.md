# Structs

> Structs are Go's way to group related data — and they replace classes entirely.

## What
A struct is a composite type with named fields. Go has no classes, inheritance, or constructors — structs + methods + interfaces give you everything OOP does, more explicitly.

## Why It Matters
Structs are the foundation of all domain modeling in Go. Struct tags power JSON, database, validation, and protobuf serialization. Embedding enables composition without inheritance. Understanding value vs pointer semantics for structs is critical for correctness and performance.

## Key Concepts
- Structs are value types — assignment copies all fields
- Use pointer to struct (`*T`) to avoid copying and to allow mutation
- **Struct tags** (backtick annotations) control encoding behavior
- **Anonymous fields** (embedding) promote methods and fields to the parent struct
- Structs with all comparable fields are comparable with `==`
- Zero value is a fully usable struct with all fields at their zero values
- Constructor functions (`New*`) are idiomatic — Go has no `new` keyword for custom constructors

## Code Examples

```go
package main

import (
    "encoding/json"
    "fmt"
)

// ── BASIC STRUCT ─────────────────────────────────────────────────
type Person struct {
    ID    int
    Name  string
    Email string
    age   int // unexported — package-private
}

// Constructor function (idiomatic)
func NewPerson(id int, name, email string, age int) *Person {
    return &Person{
        ID:    id,
        Name:  name,
        Email: email,
        age:   age,
    }
}

// ── STRUCT TAGS ──────────────────────────────────────────────────
type User struct {
    ID       int    `json:"id"`
    Name     string `json:"name"`
    Email    string `json:"email,omitempty"` // omit if empty string
    Password string `json:"-"`               // always omit
    Age      int    `json:"age,omitempty"`
}

// ── EMBEDDING (composition) ───────────────────────────────────────
type Address struct {
    Street string
    City   string
    Zip    string
}

func (a Address) FullAddress() string {
    return fmt.Sprintf("%s, %s %s", a.Street, a.City, a.Zip)
}

type Employee struct {
    Person            // embedded — Person's fields/methods promoted
    Address           // embedded
    Department string
    Salary     float64
}

// ── ANONYMOUS STRUCT ──────────────────────────────────────────────
// Great for one-off structures (test fixtures, config)
type Config struct {
    Server struct {
        Host string
        Port int
    }
    DB struct {
        DSN string
    }
}

func main() {
    // ── STRUCT LITERAL ────────────────────────────────────────────
    p1 := Person{ID: 1, Name: "Alice", Email: "alice@example.com"}
    p2 := Person{1, "Bob", "bob@example.com", 0} // positional — fragile, avoid

    fmt.Println(p1.Name) // Alice
    fmt.Println(p2.Name) // Bob

    // Pointer to struct — auto-dereferenced
    p3 := &Person{ID: 3, Name: "Carol"}
    p3.Name = "Carol Updated" // same as (*p3).Name = ...

    // Constructor
    emp := NewPerson(4, "Dave", "dave@example.com", 30)
    fmt.Println(emp)

    // ── STRUCT TAGS / JSON ────────────────────────────────────────
    u := User{ID: 1, Name: "Alice", Password: "secret", Age: 0}
    data, _ := json.Marshal(u)
    fmt.Println(string(data))
    // {"id":1,"name":"Alice"} — Password omitted (-), Age omitted (omitempty+0), Email omitted (omitempty+"")

    // ── EMBEDDING ─────────────────────────────────────────────────
    e := Employee{
        Person:     Person{ID: 1, Name: "Alice"},
        Address:    Address{Street: "123 Main St", City: "Dhaka", Zip: "1000"},
        Department: "Engineering",
        Salary:     75000,
    }

    // Promoted fields — access directly
    fmt.Println(e.Name)        // e.Person.Name promoted
    fmt.Println(e.City)        // e.Address.City promoted
    fmt.Println(e.FullAddress()) // e.Address.FullAddress() promoted

    // Explicit access still works
    fmt.Println(e.Person.Name)
    fmt.Println(e.Address.City)

    // ── STRUCT COMPARISON ─────────────────────────────────────────
    p4 := Person{ID: 1, Name: "Alice"}
    p5 := Person{ID: 1, Name: "Alice"}
    fmt.Println(p4 == p5) // true — all fields equal

    // Structs with slice/map fields are NOT comparable
    // type Bad struct { Tags []string }
    // b1 == b2 // COMPILE ERROR

    // ── ANONYMOUS STRUCT (inline) ──────────────────────────────────
    point := struct{ X, Y int }{X: 10, Y: 20}
    fmt.Println(point)

    // Common in tests and one-off JSON
    payload := struct {
        Action string `json:"action"`
        UserID int    `json:"user_id"`
    }{
        Action: "login",
        UserID: 42,
    }
    b, _ := json.Marshal(payload)
    fmt.Println(string(b))
}
```

**Value vs pointer receiver — mutation:**
```go
type Counter struct{ count int }

// Value receiver — works on a copy, original unchanged
func (c Counter) Value() int { return c.count }

// Pointer receiver — modifies original
func (c *Counter) Increment() { c.count++ }

c := Counter{}
c.Increment()  // Go auto-takes address: (&c).Increment()
c.Increment()
fmt.Println(c.Value()) // 2
```

**Zero value usable structs:**
```go
type SafeCounter struct {
    mu    sync.Mutex
    count int
}

// Usable without initialization — zero value of Mutex is unlocked
var c SafeCounter
c.mu.Lock()
c.count++
c.mu.Unlock()
```

## Common Pitfalls

- **Copying large structs by value** is expensive — pass `*T` for large structs
- **Unexported embedded fields** — you can embed an unexported type from another package, but it's unusual and restricted
- **Ambiguous promoted methods** — if two embedded types have a method with the same name, calling it is a compile error (must qualify explicitly)
- **`json:"-"` vs `json:",omitempty"`** — `-` always omits; `omitempty` omits only on zero value; `-,` (with comma) gives the field the JSON key `"-"`
- **Struct tags are just strings** — they're not validated by the compiler; typos cause silent failure

## Interview Questions

1. **How does Go achieve composition without inheritance?**
   → Through struct embedding. An embedded type's methods and fields are promoted to the embedding struct, giving "inherited" behavior. But it's explicit composition — there's no `is-a` relationship, and promoted methods don't override each other silently.

2. **When should you use a pointer receiver vs a value receiver?**
   → Pointer receiver: when the method needs to modify the struct, or when the struct is large (avoid copying). Value receiver: when the method only reads and the struct is small. Consistency matters — if any method uses a pointer receiver, all should (for interface satisfaction).

3. **What are struct tags used for?**
   → Struct tags are backtick-quoted key:"value" annotations on fields, read at runtime via reflection. Used by `encoding/json`, `database/sql` (via sqlx/gorm), validation libraries, protobuf, and more.

4. **Can you compare two structs with `==`?**
   → Yes, if all fields are comparable types (all primitives, arrays, comparable structs). A struct with slice, map, or function fields is not comparable and `==` is a compile error. Use `reflect.DeepEqual` for deep comparison of non-comparable structs.
