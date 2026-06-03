# Maps

> Maps are Go's built-in hash table — fast, flexible, and unsafe under concurrent writes.

## What
A map is an unordered collection of key-value pairs. Keys must be comparable types (all primitives, arrays, structs with comparable fields — not slices, maps, or functions). Maps are reference types — passing a map passes a reference to the same underlying data.

## Why It Matters
Maps are used everywhere: caches, configuration, frequency counts, grouping, deduplication. The concurrency trap (concurrent read/write panics the runtime) and the nil map panic are the two most common real-world bugs.

## Key Concepts
- Declare with `make` or a literal — never use a nil map for writing
- Key lookup always returns a value — use the **comma-ok idiom** to distinguish missing from zero value
- `delete(m, key)` is safe even if key doesn't exist
- Range order is **random** — Go randomizes this intentionally
- Not safe for concurrent read/write — use `sync.Mutex` or `sync.Map`
- Maps are not comparable with `==` (only comparable to `nil`)

## Code Examples

```go
package main

import (
    "fmt"
    "sort"
)

func main() {
    // ── DECLARATION ───────────────────────────────────────────────
    var m1 map[string]int   // nil map — safe to read, PANIC on write
    m2 := make(map[string]int) // empty, ready to use
    m3 := map[string]int{   // literal initialization
        "alice": 30,
        "bob":   25,
    }

    _ = m1 // don't write to m1!

    // ── CRUD ──────────────────────────────────────────────────────
    // Create / Update
    m2["age"] = 42
    m3["charlie"] = 35

    // Read
    age := m3["alice"] // 30
    fmt.Println(age)

    // Missing key returns zero value — NOT an error
    missing := m3["nobody"] // 0, no panic
    fmt.Println(missing)

    // Comma-ok idiom — distinguish missing from zero
    v, ok := m3["alice"]
    if ok {
        fmt.Println("found:", v)
    }

    v2, ok2 := m3["nobody"]
    fmt.Println(v2, ok2) // 0 false

    // Delete
    delete(m3, "bob")     // safe even if key doesn't exist
    delete(m3, "nokey")   // no panic

    // ── ITERATION (random order) ───────────────────────────────────
    for k, v := range m3 {
        fmt.Printf("%s: %d\n", k, v)
    }

    // Sorted iteration
    keys := make([]string, 0, len(m3))
    for k := range m3 {
        keys = append(keys, k)
    }
    sort.Strings(keys)
    for _, k := range keys {
        fmt.Printf("%s: %d\n", k, m3[k])
    }

    // ── MAPS AS SETS ──────────────────────────────────────────────
    set := make(map[string]struct{})
    set["apple"] = struct{}{}
    set["banana"] = struct{}{}

    _, exists := set["apple"]
    fmt.Println(exists) // true

    // ── FREQUENCY COUNT ────────────────────────────────────────────
    words := []string{"the", "cat", "sat", "on", "the", "mat"}
    freq := make(map[string]int)
    for _, w := range words {
        freq[w]++ // missing key returns 0, so this is safe
    }
    fmt.Println(freq)

    // ── MAPS OF SLICES ────────────────────────────────────────────
    groups := make(map[string][]int)
    data := []struct{ name string; val int }{
        {"a", 1}, {"b", 2}, {"a", 3},
    }
    for _, d := range data {
        groups[d.name] = append(groups[d.name], d.val)
    }
    fmt.Println(groups) // map[a:[1 3] b:[2]]

    // ── LENGTH AND CLEAR ──────────────────────────────────────────
    fmt.Println(len(m3))
    // Go 1.21+: clear built-in
    // clear(m3) // removes all entries
}
```

**Nil map panic:**
```go
var m map[string]int
// m["key"] = 1 // PANIC: assignment to entry in nil map

// Safe pattern: always initialize
m = make(map[string]int)
m["key"] = 1
```

**Concurrent access — race condition:**
```go
// This PANICS with -race or sometimes silently corrupts data
m := make(map[string]int)
go func() { m["a"] = 1 }()
go func() { _ = m["a"] }()

// Fix 1: sync.Mutex
import "sync"
var mu sync.Mutex
mu.Lock()
m["a"] = 1
mu.Unlock()

// Fix 2: sync.Map (safe for concurrent use, less ergonomic)
var sm sync.Map
sm.Store("a", 1)
v, ok := sm.Load("a")
sm.Delete("a")
sm.Range(func(k, v any) bool {
    fmt.Println(k, v)
    return true // return false to stop iteration
})
```

**Struct keys:**
```go
type Point struct{ X, Y int }
grid := map[Point]string{
    {0, 0}: "origin",
    {1, 0}: "right",
}
fmt.Println(grid[Point{0, 0}]) // "origin"
// Slices cannot be map keys — not comparable
```

## Common Pitfalls

- **Writing to nil map panics** — always initialize with `make` or a literal
- **Comma-ok idiom required** for checking key existence — zero value is ambiguous
- **Map iteration order is random** — never assume ordering; sort keys if order matters
- **Concurrent read+write panics** the Go runtime (detected even without `-race` in many cases)
- **Maps are not comparable** — `m1 == m2` is a compile error; use `reflect.DeepEqual` or compare manually

## Interview Questions

1. **What happens if you read a key that doesn't exist in a map?**
   → You get the zero value for the value type (0, "", false, nil). No panic. Use the comma-ok idiom (`v, ok := m[k]`) to distinguish "key exists with zero value" from "key absent".

2. **Why is concurrent map access dangerous in Go?**
   → Go's map is not safe for concurrent reads + writes. Concurrent writes (or a write + read) cause a race condition detected by the runtime — the program panics with "concurrent map read and map write". Use `sync.Mutex` to guard the map or use `sync.Map`.

3. **How do you implement a set in Go?**
   → Use `map[T]struct{}`. `struct{}` takes zero bytes, so the map only stores keys. Check membership with the comma-ok idiom: `_, ok := set[key]`.

4. **How do you iterate a map in sorted key order?**
   → Extract keys into a slice, sort the slice, then iterate the slice reading from the map: `keys := make([]string, 0, len(m)); for k := range m { keys = append(keys, k) }; sort.Strings(keys)`.
