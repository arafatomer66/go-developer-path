# Go 1.24 — Toolchain Improvements & Generic Type Aliases

> `go tool` improvements, generic type aliases, and `testing/synctest`.

## What
Go 1.24 added generic type aliases (finally completing the generics story), stronger `go tool` support, `sync.Map` generic methods, weak pointers for caches, and `testing/synctest` for deterministic concurrency tests.

## Code Examples

```go
package main

import (
    "fmt"
    "sync"
    "unique" // Go 1.23+ — string interning
    "weak"   // Go 1.24 — weak references
)

// ── GENERIC TYPE ALIASES (Go 1.24) ────────────────────────────────
// Before 1.24: type aliases could not have type parameters
// type Pair[A, B any] = struct{ A; B } ← compile error

// Go 1.24:
type Pair[A, B any] = struct {
    First  A
    Second B
}

type StringIntPair = Pair[string, int]

func genericAliases() {
    p := Pair[string, int]{First: "hello", Second: 42}
    fmt.Println(p)

    var q StringIntPair
    q.First = "world"
    fmt.Println(q)
}

// ── WEAK REFERENCES (Go 1.24) ────────────────────────────────────
// Weak pointers don't prevent GC from collecting the object.
// Useful for caches: entry can be collected if memory is tight.

type Cache[K comparable, V any] struct {
    mu    sync.Mutex
    items map[K]weak.Pointer[V]
}

func NewCache[K comparable, V any]() *Cache[K, V] {
    return &Cache[K, V]{
        items: make(map[K]weak.Pointer[V]),
    }
}

func (c *Cache[K, V]) Set(key K, val *V) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.items[key] = weak.Make(val)
}

func (c *Cache[K, V]) Get(key K) (*V, bool) {
    c.mu.Lock()
    defer c.mu.Unlock()
    wp, ok := c.items[key]
    if !ok {
        return nil, false
    }
    val := wp.Value() // nil if GC collected it
    if val == nil {
        delete(c.items, key) // clean up dead entry
        return nil, false
    }
    return val, true
}

// ── UNIQUE PACKAGE (Go 1.23) — String Interning ──────────────────
// unique.Make returns a canonical handle — same string = same handle
// Enables O(1) equality checks on interned values

func uniquePackage() {
    // Intern strings — two equal strings share the same Handle
    h1 := unique.Make("hello")
    h2 := unique.Make("hello")
    h3 := unique.Make("world")

    fmt.Println(h1 == h2) // true — same canonical handle
    fmt.Println(h1 == h3) // false

    // Retrieve the value
    fmt.Println(h1.Value()) // "hello"
}

// ── sync.Map IMPROVEMENTS (Go 1.24) ──────────────────────────────
func syncMapImprovements() {
    var m sync.Map

    // Existing API (still works)
    m.Store("key", "value")
    v, ok := m.Load("key")
    fmt.Println(v, ok)

    // New in 1.24: typed Map via generics (proposal — check release notes)
    // The sync.Map is not yet generic in 1.24, but improvements were made
    // to its internal structure for better performance.

    // Clear (Go 1.23)
    m.Clear() // delete all entries atomically
}

// ── go tool IN go.mod (Go 1.24) ──────────────────────────────────
// Before 1.24: tool dependencies were managed with blank imports in tools.go
// // +build tools
// import _ "github.com/sqlc-dev/sqlc/cmd/sqlc"

// Go 1.24: declare tool dependencies in go.mod
// go tool sqlc generate
// go tool stringer -type=Status

// go.mod:
// tool (
//     github.com/sqlc-dev/sqlc/cmd/sqlc
//     golang.org/x/tools/cmd/stringer
// )

// ── testing/synctest (Go 1.24, experimental) ─────────────────────
// Deterministic testing of concurrent code by controlling the Go scheduler
// import "testing/synctest"
//
// func TestWithSynctest(t *testing.T) {
//     synctest.Run(func() {
//         ch := make(chan int)
//         go func() { ch <- 42 }()
//         synctest.Wait() // wait for all goroutines to block
//         v := <-ch
//         fmt.Println(v)
//     })
// }
```

## Go Version Timeline Summary

```
Go 1.18 (2022-03) — Generics, fuzzing, workspace mode
Go 1.19 (2022-08) — sync/atomic typed generics (atomic.Int64, etc.), GOMEMLIMIT
Go 1.20 (2023-02) — PGO, errors.Join, comparable relaxed, auto-seed math/rand
Go 1.21 (2023-08) — slices, maps, cmp packages; min/max/clear built-ins; log/slog
Go 1.22 (2024-02) — range over integers; enhanced ServeMux; loop variable fix
Go 1.23 (2024-08) — iter package; range over functions; unique; weak (preview)
Go 1.24 (2025-02) — generic type aliases; weak pointers; go tool in go.mod; synctest
```

## Upgrade Advice

```bash
# Check current version
go version

# Upgrade toolchain (Go 1.21+)
go get go@1.24

# Or update go.mod directly
# go 1.24

# Check for deprecated patterns
go vet ./...

# Use staticcheck for modern idioms
staticcheck ./...
```

## Interview Questions

1. **What was the significance of generic type aliases added in Go 1.24?**
   → Generic type aliases complete the generics feature: you can now define `type Result[T any] = struct{ Value T; Err error }` as a true alias (same underlying type, no new type created). This was a long-requested feature that enables library authors to provide ergonomic type aliases for complex generic types and backwards-compatible API evolution.

2. **What are weak pointers and when would you use them?**
   → `weak.Pointer[T]` (Go 1.24) holds a reference to an object that doesn't prevent garbage collection. If no other references exist, the GC can reclaim the object, and `wp.Value()` returns `nil`. Use case: memory-sensitive caches where entries should be collected under memory pressure (the cache misses but doesn't crash). This is safer than finalizers and more precise than just letting Go's GC manage pressure.
