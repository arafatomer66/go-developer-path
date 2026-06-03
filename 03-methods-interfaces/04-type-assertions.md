# Type Assertions & Type Switches

> When you have an interface value and need the concrete type back.

## What
A **type assertion** extracts the concrete value from an interface variable. A **type switch** dispatches on the concrete type of an interface value. Both are how you "open" an interface when you need type-specific behavior.

## Why It Matters
Type assertions are essential for working with `any`/`interface{}` values, error type checking, and working with polymorphic data. Overusing them is a code smell — well-designed interfaces rarely need type assertions.

## Key Concepts
- `v := i.(T)` — panics if wrong type; use comma-ok form in production
- `v, ok := i.(T)` — safe; ok is false if type doesn't match
- Type switch: `switch v := i.(type) { case T: ... }`
- `reflect.TypeOf(v)` — get the runtime type as a `reflect.Type`
- For errors, prefer `errors.Is` and `errors.As` over type assertions

## Code Examples

```go
package main

import (
    "errors"
    "fmt"
)

type Animal interface {
    Sound() string
}

type Dog struct{ Name string }
type Cat struct{ Name string }

func (d Dog) Sound() string { return "Woof" }
func (c Cat) Sound() string { return "Meow" }

func main() {
    // ── TYPE ASSERTION ────────────────────────────────────────────
    var a Animal = Dog{Name: "Rex"}

    // Unsafe — panics if wrong type
    d := a.(Dog)
    fmt.Println(d.Name) // Rex

    // Safe — comma-ok idiom (always prefer this)
    if dog, ok := a.(Dog); ok {
        fmt.Println("It's a dog:", dog.Name)
    } else {
        fmt.Println("Not a dog")
    }

    if _, ok := a.(Cat); !ok {
        fmt.Println("Not a cat") // prints this
    }

    // ── TYPE SWITCH ───────────────────────────────────────────────
    animals := []Animal{Dog{"Rex"}, Cat{"Whiskers"}, Dog{"Buddy"}}

    for _, animal := range animals {
        switch v := animal.(type) {
        case Dog:
            fmt.Printf("Dog named %s says %s\n", v.Name, v.Sound())
        case Cat:
            fmt.Printf("Cat named %s says %s\n", v.Name, v.Sound())
        default:
            fmt.Printf("Unknown animal: %T\n", v)
        }
    }

    // ── TYPE SWITCH ON ANY ────────────────────────────────────────
    values := []any{42, "hello", true, 3.14, []int{1, 2, 3}}
    for _, v := range values {
        describe(v)
    }

    // ── ERRORS — prefer errors.As over type assertion ──────────────
    err := doWork()
    var ve *ValidationError
    if errors.As(err, &ve) {
        fmt.Println("Validation failed on field:", ve.Field)
    }
}

func describe(v any) {
    switch x := v.(type) {
    case int:
        fmt.Printf("int: %d\n", x)
    case string:
        fmt.Printf("string: %q (len=%d)\n", x, len(x))
    case bool:
        fmt.Printf("bool: %v\n", x)
    case float64:
        fmt.Printf("float64: %f\n", x)
    case []int:
        fmt.Printf("[]int: %v (len=%d)\n", x, len(x))
    default:
        fmt.Printf("other: %T = %v\n", x, x)
    }
}

// ── ERROR TYPE ASSERTIONS ─────────────────────────────────────────
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation error on %s: %s", e.Field, e.Message)
}

type NetworkError struct {
    Code    int
    Message string
}

func (e *NetworkError) Error() string {
    return fmt.Sprintf("network error %d: %s", e.Code, e.Message)
}

func (e *NetworkError) Temporary() bool { return e.Code == 503 }

func doWork() error {
    return fmt.Errorf("wrapped: %w", &ValidationError{Field: "email", Message: "invalid format"})
}
```

**Interface to interface assertion:**
```go
type Reader interface{ Read() string }
type ReadWriter interface {
    Reader
    Write(string)
}

type File struct{ content string }
func (f *File) Read() string         { return f.content }
func (f *File) Write(s string)       { f.content = s }

var r Reader = &File{content: "hello"}

// Assert Reader to ReadWriter
if rw, ok := r.(ReadWriter); ok {
    rw.Write("world")
    fmt.Println(rw.Read())
}
```

**Type assertion vs reflect.TypeOf:**
```go
import "reflect"

var v any = 42

// Type assertion — use when you know the expected types
if n, ok := v.(int); ok {
    fmt.Println(n * 2)
}

// reflect.TypeOf — inspect type at runtime generically
t := reflect.TypeOf(v)
fmt.Println(t.Name())  // int
fmt.Println(t.Kind())  // int
```

## Common Pitfalls

- **Unchecked type assertion panics** — always use `v, ok := x.(T)` in production code; only use `x.(T)` when you are 100% certain of the type
- **Type asserting to wrong type silently** — with comma-ok, `ok` is false but you get a zero value; handle it
- **Asserting error types directly instead of errors.As** — `errors.As` handles wrapped errors; direct assertion `err.(*ValidationError)` misses wrapped errors
- **Type switch doesn't work on non-interface types** — `switch v := myInt.(type)` is a compile error if `myInt` is `int`, not an interface

## Interview Questions

1. **What is the difference between a type assertion and a type switch?**
   → A type assertion extracts a specific concrete type from an interface (`v := i.(T)`). A type switch checks multiple possible types in sequence (`switch v := i.(type) { case T1: ... case T2: ... }`). Use type assertions when you expect one type; use type switches for multiple possibilities.

2. **When would you prefer `errors.As` over a direct type assertion on an error?**
   → `errors.As` unwraps error chains — it works even if the error is wrapped with `fmt.Errorf("%w", err)`. Direct type assertion only matches the outermost type. Since errors are often wrapped, always use `errors.As` for error type checking.

3. **What happens if you do an unchecked type assertion on the wrong type?**
   → The program panics with a runtime error: `interface conversion: interface is X, not Y`. Always use the comma-ok form: `v, ok := i.(T)` — check `ok` before using `v`.

4. **Can you type-assert a concrete type? E.g., `myInt.(int64)`?**
   → No. Type assertions only work on interface types. If `myInt` is already a concrete type (`int`), use explicit conversion: `int64(myInt)`.
