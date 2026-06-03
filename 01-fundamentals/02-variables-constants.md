# Variables & Constants

> Go gives you two ways to declare variables; one of them you'll use 90% of the time.

## What
Variables hold values that can change. Constants hold values fixed at compile time. Go is statically typed — every variable has a type, either declared explicitly or inferred.

## Why It Matters
Go's variable system is designed to prevent bugs: unused variables are compile errors, zero values eliminate uninitialized-memory bugs, and `:=` makes short declarations readable without sacrificing type safety.

## Key Concepts
- `var x int` — explicit declaration, zero value is `0`
- `x := 42` — short declaration, type inferred, only inside functions
- `const Pi = 3.14` — compile-time constant, cannot be addressed (`&Pi` is illegal)
- `iota` — auto-incrementing integer for const blocks
- Every type has a **zero value**: `0`, `false`, `""`, `nil`
- Multiple assignment: `a, b := 1, 2` and swap: `a, b = b, a`
- Package-level variables must use `var` (no `:=` at package scope)

## Code Examples

```go
package main

import "fmt"

// Package-level variables (must use var)
var (
    appName = "MyApp"
    version = "1.0.0"
    debug   = false
)

// Constants
const (
    MaxRetries = 3
    Timeout    = 30 // seconds
)

// iota — auto-increments in const blocks
type Direction int

const (
    North Direction = iota // 0
    East                   // 1
    South                  // 2
    West                   // 3
)

// iota with expressions
type ByteSize float64

const (
    _           = iota // ignore first value
    KB ByteSize = 1 << (10 * iota) // 1024
    MB                              // 1048576
    GB                              // 1073741824
)

func main() {
    // Short declaration (most common inside functions)
    name := "Alice"
    age := 30

    // Explicit declaration
    var score int
    fmt.Println(score) // 0 — zero value, not garbage

    // Multiple assignment
    x, y := 10, 20
    fmt.Println(x, y) // 10 20

    // Swap without temp variable
    x, y = y, x
    fmt.Println(x, y) // 20 10

    // Blank identifier to discard
    result, _ := divide(10, 3)
    fmt.Println(result)

    fmt.Println(name, age)
    fmt.Println(North, East, South, West) // 0 1 2 3
    fmt.Println(KB, MB, GB)               // 1024 1.048576e+06 1.073741824e+09
}

func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a / b, nil
}
```

**Zero values in practice:**
```go
var i int       // 0
var f float64   // 0.0
var b bool      // false
var s string    // ""
var p *int      // nil
var sl []int    // nil
var m map[string]int // nil

// Zero values mean you can use without explicit init:
var count int
count++ // works fine, starts at 0
```

**Typed vs untyped constants:**
```go
const typedInt int = 10
const untypedInt = 10 // untyped — adapts to context

var x float64 = untypedInt // works — untyped 10 fits float64
// var y float64 = typedInt  // ERROR: cannot use int as float64
```

## Common Pitfalls

- **`:=` doesn't work at package level** — use `var` there
- **Shadowing**: inner `:=` creates a new variable, doesn't modify outer
  ```go
  x := 1
  if true {
      x := 2 // NEW variable — outer x still 1
      _ = x
  }
  fmt.Println(x) // 1, not 2
  ```
- **iota resets** to 0 at each `const` block — not global
- **Constants can't be pointers** — `const p *int = ...` is illegal
- **Untyped constants have high precision** — `const Big = 1 << 100` is valid even though it won't fit in an int64

## Interview Questions

1. **What is the zero value in Go and why does it matter?**
   → Every type has a zero value (`0`, `false`, `""`, `nil`) assigned automatically. This eliminates uninitialized-memory bugs common in C/C++ and means you can always safely use a declared variable.

2. **What's the difference between `var x = 5` and `x := 5`?**
   → Functionally equivalent inside a function. `:=` is shorthand — it infers the type and declares+assigns in one step. `var` works at package level too; `:=` does not.

3. **Can you redeclare a variable with `:=`?**
   → Yes, if at least one variable on the left side is new. `x, err := foo()` then `y, err := bar()` — `err` is reassigned, `y` is new. If all variables exist, it's a compile error.

4. **What is `iota` and how would you use it?**
   → `iota` is a predeclared identifier in `const` blocks that starts at 0 and increments by 1 for each spec. Used for enums and bit flags: `Read = 1 << iota` gives powers of 2.
