# fmt Package

> Go's formatting package — for printing, scanning, and building error messages.

## What
The `fmt` package implements formatted I/O with functions analogous to C's `printf`/`scanf`. It handles output (`Print`, `Println`, `Printf`, `Fprintf`, `Sprintf`), error creation (`Errorf`), and input scanning.

## Why It Matters
`fmt` is in virtually every Go program. The formatting verbs control how values are displayed, the `Stringer` interface integrates custom types with `fmt`, and `fmt.Errorf` with `%w` is how errors are wrapped.

## Key Concepts
- `%v` — default format for any value
- `%+v` — struct with field names
- `%#v` — Go syntax representation
- `%T` — type of value
- `%d`, `%f`, `%s`, `%b`, `%x` — integer, float, string, binary, hex
- `%p` — pointer address
- `%q` — quoted string
- Implement `fmt.Stringer` (`String() string`) for custom formatting
- Implement `fmt.GoStringer` (`GoString() string`) for `%#v`
- `fmt.Fprintf(w, ...)` writes to any `io.Writer`

## Code Examples

```go
package main

import (
    "fmt"
    "os"
)

type Point struct {
    X, Y int
}

// Implement Stringer for custom formatting
func (p Point) String() string {
    return fmt.Sprintf("(%d, %d)", p.X, p.Y)
}

type Person struct {
    Name string
    Age  int
}

func main() {
    // ── PRINTING ──────────────────────────────────────────────────
    fmt.Print("no newline")
    fmt.Println("with newline") // adds \n
    fmt.Printf("hello %s\n", "world")

    // ── VERBS ─────────────────────────────────────────────────────
    n := 42
    f := 3.14159
    s := "hello"
    b := true
    p := Point{3, 4}

    fmt.Printf("%v\n", n)    // 42
    fmt.Printf("%v\n", f)    // 3.14159
    fmt.Printf("%v\n", s)    // hello
    fmt.Printf("%v\n", b)    // true
    fmt.Printf("%v\n", p)    // (3, 4) — uses String()

    // Integers
    fmt.Printf("%d %05d %+d\n", n, n, n) // 42 00042 +42
    fmt.Printf("%b %o %x %X\n", n, n, n, n) // 101010 52 2a 2A

    // Floats
    fmt.Printf("%f %.2f %e %g\n", f, f, f, f)
    // 3.141590 3.14 3.141590e+00 3.14159

    // Strings
    fmt.Printf("%s %q %10s %-10s\n", s, s, s, s)
    // hello "hello"      hello hello

    // Structs
    person := Person{"Alice", 30}
    fmt.Printf("%v\n", person)   // {Alice 30}
    fmt.Printf("%+v\n", person)  // {Name:Alice Age:30}
    fmt.Printf("%#v\n", person)  // main.Person{Name:"Alice", Age:30}
    fmt.Printf("%T\n", person)   // main.Person

    // Pointers
    ptr := &n
    fmt.Printf("%p\n", ptr) // 0xc0000b4008

    // ── SPRINTF — build strings ────────────────────────────────────
    msg := fmt.Sprintf("user %s is %d years old", "Bob", 25)
    fmt.Println(msg) // user Bob is 25 years old

    // ── FPRINTF — write to io.Writer ──────────────────────────────
    fmt.Fprintf(os.Stderr, "error: %v\n", "something went wrong")

    // Write to a buffer
    var buf strings.Builder
    fmt.Fprintf(&buf, "count=%d", 42)
    fmt.Println(buf.String()) // count=42

    // ── ERRORF — create error ──────────────────────────────────────
    err := fmt.Errorf("user %d not found", 99)
    fmt.Println(err)

    // With wrapping (%w)
    base := errors.New("base error")
    wrapped := fmt.Errorf("context: %w", base)
    fmt.Println(errors.Is(wrapped, base)) // true

    // ── SCANNING ──────────────────────────────────────────────────
    var x int
    var name string
    // fmt.Scan(&x)          // reads from stdin, space-delimited
    // fmt.Scanf("%d", &x)   // reads formatted input
    // fmt.Sscan("42 bob", &x, &name) // scans from string
    fmt.Sscanf("42 bob", "%d %s", &x, &name)
    fmt.Println(x, name) // 42 bob

    // ── STRINGER INTERFACE ────────────────────────────────────────
    fmt.Println(p)           // (3, 4) — String() called automatically
    fmt.Printf("%v\n", p)   // (3, 4)
    fmt.Printf("%s\n", p)   // (3, 4)
}
```

**Width and padding:**
```go
fmt.Printf("%10d\n", 42)    // "        42" — right-aligned, width 10
fmt.Printf("%-10d|\n", 42)  // "42        |" — left-aligned
fmt.Printf("%010d\n", 42)   // "0000000042" — zero-padded
fmt.Printf("%+d %+d\n", 42, -42) // "+42 -42" — always show sign
```

**Stringer on error types:**
```go
type DBError struct { Code int; Msg string }

func (e *DBError) Error() string {
    return fmt.Sprintf("DB error %d: %s", e.Code, e.Msg)
}

err := &DBError{404, "record not found"}
fmt.Println(err) // DB error 404: record not found
```

## Common Pitfalls

- **Using `%s` on a non-string that doesn't implement Stringer** — results in `%!s(type=value)` output; use `%v` for safe formatting
- **`fmt.Sprintf` for hot-path string building** — allocates; use `strings.Builder` or `bytes.Buffer` for performance
- **`%d` on a float** — won't convert; use `int(f)` first
- **Forgetting `%w` vs `%v` in `fmt.Errorf`** — `%v` breaks the error chain; `%w` wraps it

## Interview Questions

1. **What's the difference between `%v`, `%+v`, and `%#v`?**
   → `%v` uses default format. `%+v` for structs adds field names. `%#v` prints Go syntax representation (e.g., `main.Person{Name:"Alice", Age:30}`). Use `%#v` for debugging, `%+v` for logging struct values.

2. **What interface does a type implement to customize its `fmt` output?**
   → `fmt.Stringer` with `String() string`. When `%v` or `%s` is used, fmt calls `String()` if available. For `%#v`, implement `fmt.GoStringer` with `GoString() string`.

3. **How does `fmt.Fprintf` differ from `fmt.Printf`?**
   → `fmt.Printf` always writes to `os.Stdout`. `fmt.Fprintf(w, ...)` writes to any `io.Writer` — file, network connection, buffer, test helper. `fmt.Fprintf` is more flexible and testable.
