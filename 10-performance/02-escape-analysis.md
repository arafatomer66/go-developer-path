# Escape Analysis

> Understand where variables live — stack vs heap — and why it matters for performance.

## What
Escape analysis determines whether a variable can live on the goroutine's stack (fast, no GC) or must be allocated on the heap (slower, GC must collect it). Go's compiler does this automatically, but understanding it helps you write allocation-efficient code.

## Why It Matters
Heap allocations trigger garbage collection. For high-throughput services (thousands of requests/second), reducing allocations directly reduces GC pauses and CPU time spent on GC. The goal is fewer, smaller allocations — not zero.

## Key Concepts
- **Stack**: goroutine-local, automatically freed when function returns — very fast
- **Heap**: shared memory, managed by GC — slower allocation and collection
- Variable **escapes** to heap when: its address is returned, stored in a global, passed to interface, captured in closure
- `go build -gcflags="-m"` shows escape analysis decisions
- `go build -gcflags="-m -m"` for more detail
- Interfaces always cause heap allocation of the concrete value
- Large structs may escape even without explicit pointer return

## Code Examples

```go
package main

import "fmt"

// ── STACK ALLOCATION ──────────────────────────────────────────────
func stackAlloc() int {
    x := 42        // x lives on stack
    return x       // value copied out, x freed
}

// ── HEAP ESCAPE — address returned ────────────────────────────────
func heapEscape() *int {
    x := 42
    return &x  // x escapes to heap — address outlives function
}

// ── HEAP ESCAPE — interface boxing ────────────────────────────────
func passToInterface(v interface{}) {
    fmt.Println(v) // v is interface — concrete value escapes to heap
}

// EACH of these allocates on heap (boxing):
passToInterface(42)       // int boxed
passToInterface("hello")  // string header boxed
passToInterface(myStruct{}) // struct boxed

// ── HEAP ESCAPE — closure capture ─────────────────────────────────
func closureEscape() func() int {
    x := 0
    return func() int {
        x++ // x captured by closure, escapes to heap
        return x
    }
}

// ── CHECK ESCAPE ANALYSIS ─────────────────────────────────────────
// go build -gcflags="-m" ./...
// Output:
// ./main.go:10:2: moved to heap: x    ← escape
// ./main.go:5:2: x does not escape    ← stack

// ── REDUCING ALLOCATIONS ──────────────────────────────────────────
// BAD: allocates interface every call
func logValue(v interface{}) {
    fmt.Println(v)
}

// BETTER: use specific type
func logInt(v int) {
    fmt.Printf("%d\n", v)
}

// BEST for hot path: avoid fmt entirely
func logIntFast(v int) {
    // write directly to buffer, no fmt
    os.Stdout.WriteString(strconv.Itoa(v))
}
```

```go
package bench_test

import (
    "strconv"
    "strings"
    "testing"
)

// ── BENCHMARK: interface vs concrete ──────────────────────────────
func BenchmarkInterface(b *testing.B) {
    var v interface{}
    for i := 0; i < b.N; i++ {
        v = i  // boxes int into interface — heap allocation
        _ = v
    }
}

func BenchmarkConcrete(b *testing.B) {
    var v int
    for i := 0; i < b.N; i++ {
        v = i  // no boxing
        _ = v
    }
}

// ── BENCHMARK: string concat ───────────────────────────────────────
func BenchmarkStringPlus(b *testing.B) {
    for i := 0; i < b.N; i++ {
        s := ""
        for j := 0; j < 10; j++ {
            s += strconv.Itoa(j) // each concat allocates
        }
        _ = s
    }
}

func BenchmarkStringBuilder(b *testing.B) {
    for i := 0; i < b.N; i++ {
        var sb strings.Builder
        for j := 0; j < 10; j++ {
            sb.WriteString(strconv.Itoa(j)) // one allocation for the backing buffer
        }
        _ = sb.String()
    }
}

// ── SLICE PRE-ALLOCATION ──────────────────────────────────────────
func BenchmarkSliceGrow(b *testing.B) {
    for i := 0; i < b.N; i++ {
        var s []int
        for j := 0; j < 1000; j++ {
            s = append(s, j) // multiple reallocations
        }
        _ = s
    }
}

func BenchmarkSlicePrealloc(b *testing.B) {
    for i := 0; i < b.N; i++ {
        s := make([]int, 0, 1000) // one allocation
        for j := 0; j < 1000; j++ {
            s = append(s, j) // no reallocation
        }
        _ = s
    }
}
```

**View escape analysis:**
```bash
go build -gcflags="-m" ./...
# main.go:15:6: &x escapes to heap
# main.go:22:2: x does not escape
# main.go:28:14: v escapes to heap

# More verbose
go build -gcflags="-m -m" ./...

# With inlining decisions
go build -gcflags="-m -l" ./...
```

**sync.Pool for reducing allocations:**
```go
var bufPool = sync.Pool{
    New: func() any { return new(bytes.Buffer) },
}

func processRequest(data []byte) string {
    buf := bufPool.Get().(*bytes.Buffer)
    buf.Reset()
    defer bufPool.Put(buf)

    // Use buf — reused, not newly allocated each call
    buf.Write(data)
    return buf.String()
}
```

## Common Pitfalls

- **Premature optimization** — don't avoid heap allocations unless profiling shows it's the bottleneck
- **All interfaces escape** — if you pass a concrete type to an `interface{}` parameter, it allocates; for hot paths, use concrete types
- **Closures always escape captured vars** — `var x int; f := func() { x++ }; _ = f` — x escapes
- **`new(T)` vs `&T{}`** — both allocate on heap if they escape; the syntax doesn't matter

## Interview Questions

1. **What determines whether a variable is stack-allocated vs heap-allocated?**
   → Escape analysis. If a variable's lifetime can be bounded to the function's stack frame (no pointer returned, not captured in closure, not stored in heap-allocated data), it's stack-allocated. Otherwise it escapes to the heap.

2. **Why are heap allocations expensive?**
   → Heap allocation requires finding and locking a region of memory. More importantly, heap-allocated objects must be tracked by the garbage collector — GC scans, marks, and sweeps them, adding latency. Stack allocations are trivially freed when the function returns.

3. **How do interfaces cause heap allocations?**
   → An interface value is a (type pointer, data pointer) pair. When you store a concrete value in an interface, Go must allocate the value on the heap so the data pointer remains valid. For small values (pointer-sized or less), some optimizations avoid this, but generally interface boxing causes allocation.
