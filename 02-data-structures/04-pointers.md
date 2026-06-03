# Pointers

> Go has pointers but no pointer arithmetic — you get control without the footguns.

## What
A pointer holds the memory address of a value. `&x` gives the address of `x`; `*p` dereferences a pointer to get the value it points to. Pointers enable mutation, avoid large copies, and model optional/nullable values.

## Why It Matters
Every Go developer needs to understand when to pass by value vs by pointer. Getting this wrong either silently fails (mutation doesn't propagate) or wastes CPU copying large structs on every call.

## Key Concepts
- `&x` — address-of operator, gives `*T`
- `*p` — dereference operator, gives the value at address
- `new(T)` — allocates zero value of T, returns `*T`
- Zero value of a pointer is `nil`
- Dereferencing nil panics
- Go does NOT have pointer arithmetic (`p++` is illegal)
- The GC tracks pointers — heap allocation happens automatically when needed
- Passing a pointer to a function allows the function to mutate the caller's variable

## Code Examples

```go
package main

import "fmt"

func main() {
    // ── BASIC POINTER ─────────────────────────────────────────────
    x := 42
    p := &x       // p is *int — holds address of x
    fmt.Println(p)  // 0xc000018050 (memory address)
    fmt.Println(*p) // 42 — dereference: value at address

    *p = 100        // modify via pointer
    fmt.Println(x)  // 100 — x changed!

    // ── NEW ───────────────────────────────────────────────────────
    p2 := new(int) // allocates zero int, returns *int
    *p2 = 55
    fmt.Println(*p2) // 55

    // ── POINTER TO STRUCT ──────────────────────────────────────────
    type Point struct{ X, Y int }

    pt := &Point{X: 1, Y: 2}
    pt.X = 10          // shorthand for (*pt).X = 10
    fmt.Println(*pt)   // {10 2}

    // ── VALUE vs POINTER SEMANTICS ────────────────────────────────
    a := 5
    byValue(a)
    fmt.Println(a) // 5 — unchanged

    byPointer(&a)
    fmt.Println(a) // 6 — changed

    // ── NIL POINTER ───────────────────────────────────────────────
    var np *int
    fmt.Println(np)        // <nil>
    fmt.Println(np == nil) // true
    // fmt.Println(*np)    // PANIC: nil pointer dereference

    // Safe nil check
    if np != nil {
        fmt.Println(*np)
    }

    // ── POINTER RETURN ────────────────────────────────────────────
    // It's safe to return a pointer to a local variable — Go handles escape to heap
    result := newPoint(3, 4)
    fmt.Println(*result) // {3 4}

    // ── DOUBLE POINTER (rare, but valid) ──────────────────────────
    n := 10
    pp := &p  // *(*int) — pointer to pointer
    **pp = 200
    fmt.Println(n)   // unchanged — p points to x, not n
    fmt.Println(x)   // 200

    // ── COMPARING POINTERS ────────────────────────────────────────
    i1 := 1
    i2 := 1
    p3 := &i1
    p4 := &i1
    p5 := &i2

    fmt.Println(p3 == p4) // true — same address
    fmt.Println(p3 == p5) // false — different addresses, same value
}

func byValue(n int) {
    n++  // only modifies local copy
}

func byPointer(n *int) {
    *n++ // modifies the caller's variable
}

func newPoint(x, y int) *Point {
    type Point struct{ X, Y int }
    return &Point{X: x, Y: y} // escapes to heap — safe to return
}
```

**When to use pointers:**
```go
// 1. Mutation — function needs to modify caller's variable
func (c *Counter) Increment() { c.count++ }

// 2. Large structs — avoid copying on every call
func processUser(u *User) { ... } // instead of func processUser(u User)

// 3. Optional / nullable values
func findUser(id int) *User {
    // return nil if not found
    if id == 0 { return nil }
    return &User{ID: id}
}
user := findUser(0)
if user != nil {
    fmt.Println(user.Name)
}

// 4. Shared state — multiple callers see same value
type Config struct { Debug bool }
cfg := &Config{Debug: true}
startServer(cfg)
startWorker(cfg) // both see same Config, changes are shared
```

**When NOT to use pointers:**
```go
// Small, immutable data — value is cheaper
func add(a, b int) int { return a + b } // not *int, *int

// Primitive types — pointer adds indirection overhead
// func increment(n *int) — fine, but n++ at call site is cleaner:
// x++ is better than increment(&x)
```

**Escape analysis — stack vs heap:**
```go
// The compiler decides — you don't need to think about this usually
func stackAlloc() int {
    x := 42
    return x  // x stays on stack, value copied on return
}

func heapAlloc() *int {
    x := 42
    return &x // x escapes to heap — compiler handles it safely
}
// Both are correct; Go GC handles heap cleanup automatically
```

## Common Pitfalls

- **Nil pointer dereference** — always check `if p != nil` before `*p`
- **Thinking pointer comparison checks value** — `p1 == p2` compares addresses, not the values they point to; use `*p1 == *p2` for value comparison
- **Mutations not visible when passing value types** — if you pass a struct by value and want the caller to see changes, pass a pointer
- **Pointer to loop variable** — classic bug:
  ```go
  ptrs := make([]*int, 3)
  for i := 0; i < 3; i++ {
      ptrs[i] = &i // all point to same i!
  }
  // After loop, i == 3, so *ptrs[0] == *ptrs[1] == *ptrs[2] == 3
  // Fix: capture a copy
  for i := 0; i < 3; i++ {
      v := i
      ptrs[i] = &v
  }
  ```

## Interview Questions

1. **When would you pass a struct by pointer vs by value?**
   → By pointer: when the function needs to mutate the struct, or when the struct is large enough that copying is expensive. By value: for small, immutable structs where clarity is more important than avoiding allocation.

2. **Is it safe to return a pointer to a local variable in Go?**
   → Yes. The Go compiler's escape analysis detects that the variable's address escapes the function and allocates it on the heap instead of the stack. The GC ensures it's not collected until no longer referenced.

3. **What is a nil pointer dereference and how do you avoid it?**
   → Attempting `*p` when `p == nil` panics at runtime. Avoid by: always initializing pointers before use, checking `if p != nil` before dereferencing, and using constructor functions that return initialized structs.

4. **What's the difference between `new(T)` and `&T{}`?**
   → `new(T)` allocates a zero-value T and returns `*T`. `&T{}` allocates a T with the given field values (or zero values if empty) and returns `*T`. They're equivalent for zero initialization; `&T{}` is more idiomatic for structs.
