# Functions

> Functions are first-class citizens in Go — they can be assigned, passed, and returned like any value.

## What
Functions in Go support multiple return values, named returns, variadic parameters, closures, and anonymous functions. The `init()` function is special — it runs before `main()` automatically.

## Why It Matters
Go's function features enable clean error handling (multiple returns), flexible APIs (variadic + functional options), and powerful abstractions (closures, higher-order functions). These are used everywhere in idiomatic Go.

## Key Concepts
- Multiple return values are idiomatic — `(result, error)` is the standard error pattern
- Named return values can be used with bare `return` but reduce clarity — use sparingly
- Variadic functions accept zero or more arguments of a type: `func sum(nums ...int)`
- Functions are values — assignable to variables, passable as arguments
- Closures capture variables by reference — the captured variable must outlive the closure
- `init()` runs automatically once per package, before `main()`; multiple `init()` functions are allowed

## Code Examples

```go
package main

import "fmt"

// ── BASIC FUNCTION ─────────────────────────────────────────────
func add(a, b int) int {
    return a + b
}

// Multiple parameters of same type — shorthand
func multiply(a, b int) int { // not (a int, b int)
    return a * b
}

// ── MULTIPLE RETURN VALUES ──────────────────────────────────────
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("cannot divide by zero")
    }
    return a / b, nil
}

// ── NAMED RETURN VALUES ────────────────────────────────────────
// Use sparingly — best for short functions where names document intent
func minMax(nums []int) (min, max int) {
    min, max = nums[0], nums[0]
    for _, n := range nums[1:] {
        if n < min { min = n }
        if n > max { max = n }
    }
    return // bare return — returns min and max
}

// ── VARIADIC FUNCTIONS ─────────────────────────────────────────
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

// ── FIRST-CLASS FUNCTIONS ──────────────────────────────────────
func apply(nums []int, fn func(int) int) []int {
    result := make([]int, len(nums))
    for i, n := range nums {
        result[i] = fn(n)
    }
    return result
}

// Returning a function
func multiplier(factor int) func(int) int {
    return func(n int) int {
        return n * factor
    }
}

// ── CLOSURES ──────────────────────────────────────────────────
func counter() func() int {
    count := 0
    return func() int {
        count++  // captures count by reference
        return count
    }
}

// ── ANONYMOUS FUNCTIONS ────────────────────────────────────────
// Immediately invoked
var result = func(x, y int) int { return x + y }(3, 4)

// ── RECURSION ─────────────────────────────────────────────────
func fibonacci(n int) int {
    if n <= 1 {
        return n
    }
    return fibonacci(n-1) + fibonacci(n-2)
}

// ── INIT ──────────────────────────────────────────────────────
var db string

func init() {
    db = "connected" // setup before main runs
}

func main() {
    // Multiple return values
    q, err := divide(10, 3)
    if err != nil {
        fmt.Println("error:", err)
        return
    }
    fmt.Printf("%.4f\n", q) // 3.3333

    // Named returns
    min, max := minMax([]int{3, 1, 4, 1, 5, 9})
    fmt.Println(min, max) // 1 9

    // Variadic
    fmt.Println(sum(1, 2, 3))       // 6
    fmt.Println(sum())              // 0
    nums := []int{1, 2, 3}
    fmt.Println(sum(nums...))       // spread slice: 6

    // Higher-order function
    doubled := apply([]int{1, 2, 3}, func(n int) int { return n * 2 })
    fmt.Println(doubled) // [2 4 6]

    // Closure — each counter is independent
    c1 := counter()
    c2 := counter()
    fmt.Println(c1(), c1(), c1()) // 1 2 3
    fmt.Println(c2(), c2())       // 1 2

    // Returning function
    triple := multiplier(3)
    fmt.Println(triple(5)) // 15

    // Recursion
    fmt.Println(fibonacci(10)) // 55

    fmt.Println(db) // connected
}
```

**Function type as variable:**
```go
type MathFn func(int, int) int

func calculate(a, b int, op MathFn) int {
    return op(a, b)
}

add := MathFn(func(a, b int) int { return a + b })
fmt.Println(calculate(3, 4, add)) // 7
```

**Closures and goroutine capture bug (pre Go 1.22):**
```go
fns := make([]func(), 3)
for i := 0; i < 3; i++ {
    i := i // shadow to capture each value
    fns[i] = func() { fmt.Println(i) }
}
for _, f := range fns { f() } // 0 1 2 — correct
// Without i := i, all print 3 (the final value of i)
```

## Common Pitfalls

- **Named returns with bare `return`** obscure what's being returned in long functions — use explicit returns
- **Variadic spread**: `f(slice...)` passes a slice as individual args; without `...` you'd pass the slice itself
- **Closures capture by reference** — the variable, not the value at capture time; rebind if needed in loops
- **`init()` order** across packages follows import order but within a file is top-to-bottom; don't depend on cross-package init order

## Interview Questions

1. **How does Go's error handling using multiple return values differ from exceptions?**
   → Go errors are values returned explicitly — callers must handle them. Exceptions (try/catch) create implicit control flow. Go's approach forces explicit handling at each call site, making error paths visible in code.

2. **What is a closure and how does variable capture work in Go?**
   → A closure is a function that references variables from its enclosing scope. The variable is captured by reference (address), not by value. So if the outer variable changes, the closure sees the new value.

3. **What's the difference between `func(nums ...int)` and `func(nums []int)`?**
   → Variadic `...int` lets callers pass `f(1,2,3)` or `f(slice...)`. `[]int` requires the caller to explicitly pass a slice: `f([]int{1,2,3})`. Internally both receive a slice.

4. **When would you use named return values?**
   → When the return value names serve as documentation (e.g., `min, max int`) or in a deferred function that needs to modify the return value. Avoid in functions longer than a few lines — bare returns hide what's being returned.
