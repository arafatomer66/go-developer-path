# Basic Types

> Go has a small, orthogonal type system — learn it once, use it everywhere.

## What
Go's built-in types cover integers (signed/unsigned, sized), floats, complex numbers, booleans, strings, bytes, and runes. Every type has a fixed size and zero value.

## Why It Matters
Choosing the right type prevents overflow bugs, controls memory layout, and interfaces correctly with external systems (JSON, binary protocols, OS APIs). Knowing `byte` vs `rune` is essential for correct string handling.

## Key Concepts
- **Integer types**: `int8`, `int16`, `int32`, `int64`, `int` (platform-sized), and unsigned variants
- **`int`** is either 32 or 64 bits depending on the platform — use it by default
- **`byte`** is an alias for `uint8`; **`rune`** is an alias for `int32` (Unicode code point)
- **`string`** is immutable, UTF-8 encoded bytes; indexing gives bytes not characters
- **Type conversions** are always explicit — no implicit casting
- **`any`** is an alias for `interface{}` (Go 1.18+)

## Code Examples

```go
package main

import (
    "fmt"
    "math"
    "unicode/utf8"
)

func main() {
    // Integer types
    var i8 int8 = 127            // -128 to 127
    var i16 int16 = 32767        // -32768 to 32767
    var i32 int32 = 2147483647
    var i64 int64 = math.MaxInt64
    var i int = 42               // platform-sized, use this by default
    var u uint = 42              // unsigned

    fmt.Println(i8, i16, i32, i64, i, u)

    // Float types
    var f32 float32 = 3.14
    var f64 float64 = 3.141592653589793 // use float64 by default
    fmt.Println(f32, f64)

    // Complex
    c := complex(3, 4)
    fmt.Println(real(c), imag(c)) // 3 4

    // Boolean
    var b bool = true
    fmt.Println(b, !b) // true false

    // String
    s := "Hello, 世界"
    fmt.Println(len(s))                    // 13 — BYTES, not characters!
    fmt.Println(utf8.RuneCountInString(s)) // 9 — actual characters

    // Iterating bytes vs runes
    for i, b := range s {
        fmt.Printf("index=%d rune=%c\n", i, b) // range gives runes
    }

    // byte and rune
    var b2 byte = 'A'   // byte = uint8
    var r rune = '世'   // rune = int32 (Unicode code point)
    fmt.Println(b2, r)  // 65 19990
    fmt.Printf("%c %c\n", b2, r) // A 世
}
```

**Type conversions (always explicit):**
```go
var i int = 42
var f float64 = float64(i)  // explicit conversion
var u uint = uint(f)

// String conversions
n := 65
s := string(rune(n))  // "A" — interprets as Unicode code point
// string(n) where n is int works but converts code point, not digit

import "strconv"
s2 := strconv.Itoa(n)       // "65" — integer to string
n2, _ := strconv.Atoi("42") // 42 — string to integer
```

**Constants and typed vs untyped:**
```go
const x = 1.5         // untyped floating-point
const y float32 = 1.5 // typed

var a float64 = x // works — untyped adapts
// var b float64 = y // ERROR: cannot use float32 as float64
```

**String internals:**
```go
s := "hello"
// s[0] gives a byte (uint8), not a rune
b := s[0]      // b == 104 (ASCII 'h')
// s[0] = 'H' // ERROR: strings are immutable

// Convert to []byte to modify
bs := []byte(s)
bs[0] = 'H'
s2 := string(bs) // "Hello"

// Convert to []rune for Unicode-safe indexing
rs := []rune("Hello, 世界")
fmt.Println(rs[7]) // 19990 ('世')
```

## Common Pitfalls

- **`len(string)` returns bytes, not characters** — use `utf8.RuneCountInString()` for Unicode strings
- **Integer overflow is silent** — `var x int8 = 127; x++` wraps to -128
- **Comparing floats with `==`** is unreliable — use a tolerance: `math.Abs(a-b) < 1e-9`
- **`string(42)`** gives `"*"` (Unicode code point 42), not `"42"` — use `strconv.Itoa`
- **No implicit type conversion** — `int` and `int32` are different types even on 32-bit platforms
- **`rune` literal uses single quotes**: `'A'`; **string uses double quotes**: `"A"`

## Interview Questions

1. **What's the difference between `byte` and `rune`?**
   → `byte` is `uint8`, represents a single ASCII byte. `rune` is `int32`, represents a Unicode code point. A single character like `'世'` is one rune but three bytes in UTF-8.

2. **Why does `len("Hello, 世界")` return 13, not 9?**
   → `len` on a string counts bytes, not characters. The Chinese characters each take 3 bytes in UTF-8. Use `utf8.RuneCountInString()` or `len([]rune(s))` for character count.

3. **How do you safely convert between numeric types in Go?**
   → Always explicitly: `float64(i)`, `int(f)`. Go has no implicit numeric coercion. Truncation happens silently when converting float → int, so check ranges if needed.

4. **When should you use `int` vs `int64`?**
   → Use `int` for most integers — it's the natural size for the platform (loop counters, slice indices, etc.). Use `int64` when you need guaranteed 64-bit range (file sizes, Unix timestamps, database IDs).
