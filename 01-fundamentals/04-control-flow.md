# Control Flow

> Go has one loop keyword (`for`), one branch keyword (`if`), and a surprisingly powerful `switch`.

## What
Go's control flow is deliberately minimal: `if/else`, `for` (the only loop), `switch`, and `defer`. No `while`, no `do-while`, no `until`. This simplicity makes Go code immediately readable.

## Why It Matters
Go's control flow has subtleties that trip up newcomers from other languages — particularly `for...range`, the behavior of `switch` without `break`, and how `defer` stacks. These appear constantly in real Go code and in interviews.

## Key Concepts
- `for` is the only loop — covers all C-style, while-style, and range patterns
- `switch` cases don't fall through by default (opposite of C); use `fallthrough` to opt in
- `if` can have an init statement: `if err := foo(); err != nil { ... }`
- `defer` pushes a function call onto a stack, executed LIFO when the surrounding function returns
- `break` and `continue` accept labels for nested loops
- `range` over a string yields runes (not bytes)

## Code Examples

```go
package main

import "fmt"

func main() {
    // ── IF/ELSE ──────────────────────────────────────────────────
    x := 10
    if x > 5 {
        fmt.Println("greater")
    } else if x == 5 {
        fmt.Println("equal")
    } else {
        fmt.Println("less")
    }

    // Init statement in if — err is scoped to the if block
    if err := riskyOp(); err != nil {
        fmt.Println("error:", err)
    }
    // err is not accessible here

    // ── FOR LOOPS ─────────────────────────────────────────────────
    // Classic C-style
    for i := 0; i < 3; i++ {
        fmt.Println(i)
    }

    // While-style
    n := 0
    for n < 3 {
        n++
    }

    // Infinite loop
    // for { ... break ... }

    // Range over slice
    nums := []int{10, 20, 30}
    for i, v := range nums {
        fmt.Printf("nums[%d] = %d\n", i, v)
    }

    // Range — discard index
    for _, v := range nums {
        fmt.Println(v)
    }

    // Range over map (order is random!)
    m := map[string]int{"a": 1, "b": 2}
    for k, v := range m {
        fmt.Printf("%s=%d\n", k, v)
    }

    // Range over string — yields runes, not bytes
    for i, r := range "héllo" {
        fmt.Printf("index=%d char=%c\n", i, r)
    }

    // Range over channel
    ch := make(chan int, 3)
    ch <- 1; ch <- 2; ch <- 3
    close(ch)
    for v := range ch {
        fmt.Println(v)
    }

    // ── SWITCH ────────────────────────────────────────────────────
    day := "Monday"
    switch day {
    case "Monday", "Tuesday", "Wednesday", "Thursday", "Friday":
        fmt.Println("weekday")
    case "Saturday", "Sunday":
        fmt.Println("weekend")
    default:
        fmt.Println("unknown")
    }

    // Switch with no condition (= switch true)
    score := 85
    switch {
    case score >= 90:
        fmt.Println("A")
    case score >= 80:
        fmt.Println("B")
    default:
        fmt.Println("C")
    }

    // fallthrough (uncommon — avoid unless intentional)
    switch 1 {
    case 1:
        fmt.Println("one")
        fallthrough
    case 2:
        fmt.Println("two") // also prints
    }

    // ── DEFER ─────────────────────────────────────────────────────
    deferDemo()

    // ── LABELS / BREAK ────────────────────────────────────────────
outer:
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            if j == 1 {
                break outer // breaks both loops
            }
            fmt.Println(i, j)
        }
    }
}

func riskyOp() error {
    return nil
}

func deferDemo() {
    fmt.Println("start")
    defer fmt.Println("first defer")  // runs last
    defer fmt.Println("second defer") // runs second
    defer fmt.Println("third defer")  // runs first (LIFO)
    fmt.Println("end")
    // Output:
    // start
    // end
    // third defer
    // second defer
    // first defer
}
```

**Defer with loop — common mistake:**
```go
// WRONG: all defers capture same loop variable (Go < 1.22)
for _, f := range files {
    defer f.Close() // closes all when function returns, not each iteration
}

// CORRECT: close in a helper or use immediately
for _, f := range files {
    func(f *os.File) {
        defer f.Close()
        process(f)
    }(f)
}
```

**Defer modifies named return values:**
```go
func double(n int) (result int) {
    defer func() {
        result *= 2 // modifies the named return value
    }()
    result = n
    return // returns n*2
}
fmt.Println(double(5)) // 10
```

## Common Pitfalls

- **`switch` doesn't fall through by default** — opposite of C/Java; use `fallthrough` explicitly
- **`defer` evaluates arguments immediately** but executes later: `defer fmt.Println(x)` captures `x` at defer time
- **Range over map is random order** — never rely on iteration order
- **Range variable capture in goroutines** — classic bug in Go < 1.22:
  ```go
  for _, v := range items {
      go func() { fmt.Println(v) }() // all goroutines see last v!
  }
  // Fix: pass v as argument or use Go 1.22+ loop variable semantics
  ```
- **`break` in a `switch` inside a `for`** only breaks the `switch`, not the `for` — use labels to break the loop

## Interview Questions

1. **Go has no `while` keyword — how do you write a while loop?**
   → `for condition { ... }`. The `for` keyword covers all loop forms.

2. **What is the execution order of multiple `defer` statements?**
   → LIFO (Last In, First Out). The last `defer` registered runs first. This is intentional — mirrors stack-based resource cleanup (open last → close first).

3. **When does `defer` execute?**
   → When the surrounding function returns — whether normally or via `panic`. It does NOT execute when the program exits via `os.Exit()`.

4. **What's different about Go's `switch` compared to C?**
   → No automatic fallthrough — each case is independent. You need explicit `fallthrough` to continue to the next case. Multiple values per case (`case "a", "b":`) and expression-less switch (`switch { case x > 0: }`) are also supported.

5. **What does `range` return when iterating a string?**
   → The byte index and a `rune` (Unicode code point). The index may skip values for multi-byte characters. Use `[]byte(s)` if you need to iterate bytes.
