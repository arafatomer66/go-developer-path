# Atomic Operations

> Lock-free synchronization for simple shared values — faster than mutexes for counters and flags.

## What
The `sync/atomic` package provides atomic memory primitives — reads, writes, adds, and compare-and-swaps on integers and pointers that are guaranteed to be indivisible (no partial update visible to other goroutines).

## Why It Matters
Atomic operations are the building blocks of lock-free data structures and are significantly faster than mutexes for simple counters, flags, and reference counts. They're used inside the Go runtime itself and in high-performance code.

## Key Concepts
- Operations in `sync/atomic` are **indivisible** — no two goroutines can observe a partial update
- Available on: `int32`, `int64`, `uint32`, `uint64`, `uintptr`, `unsafe.Pointer`
- `atomic.Value` — atomic store/load of any value (type must not change after first store)
- `atomic.Add*` — increment/decrement counters
- `atomic.CompareAndSwap*` — CAS: swap only if current value equals expected
- Go 1.19+: generic `atomic.Int64`, `atomic.Bool`, `atomic.Pointer[T]` in `sync/atomic`
- Use atomics for simple scalars; use `sync.Mutex` for compound operations

## Code Examples

```go
package main

import (
    "fmt"
    "sync"
    "sync/atomic"
)

func main() {
    // ── ATOMIC COUNTER ────────────────────────────────────────────
    var counter int64

    var wg sync.WaitGroup
    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            atomic.AddInt64(&counter, 1)
        }()
    }
    wg.Wait()
    fmt.Println("counter:", counter) // always 1000

    // Load / Store
    atomic.StoreInt64(&counter, 0)
    val := atomic.LoadInt64(&counter)
    fmt.Println("reset:", val) // 0

    // ── COMPARE AND SWAP (CAS) ────────────────────────────────────
    var state int64 = 0 // 0=idle, 1=running

    // Only one goroutine can transition from 0→1
    if atomic.CompareAndSwapInt64(&state, 0, 1) {
        fmt.Println("started — was idle, now running")
    } else {
        fmt.Println("already running")
    }
    fmt.Println("state:", atomic.LoadInt64(&state)) // 1

    // Swap — atomic exchange
    old := atomic.SwapInt64(&state, 0)
    fmt.Println("old state:", old, "new state:", atomic.LoadInt64(&state)) // 1 0

    // ── ATOMIC BOOL (Go 1.19+) ────────────────────────────────────
    var shutdown atomic.Bool
    shutdown.Store(false)

    go func() {
        // Simulate signal
        shutdown.Store(true)
    }()

    // Polling (bad in production — use channels instead)
    for !shutdown.Load() {
        // busy wait — just for demo
    }
    fmt.Println("shutdown signal received")

    // ── ATOMIC INT64 (Go 1.19+ typed API) ─────────────────────────
    var hits atomic.Int64
    hits.Add(1)
    hits.Add(5)
    fmt.Println("hits:", hits.Load()) // 6

    var flag atomic.Bool
    flag.CompareAndSwap(false, true)
    fmt.Println("flag:", flag.Load()) // true

    // ── ATOMIC.VALUE — any type ────────────────────────────────────
    type Config struct {
        Host    string
        Timeout int
    }

    var cfg atomic.Value
    cfg.Store(Config{Host: "localhost", Timeout: 30})

    // Read atomically (no lock needed for hot-path readers)
    current := cfg.Load().(Config)
    fmt.Println("config:", current.Host)

    // Update atomically (hot config reload)
    cfg.Store(Config{Host: "prod.example.com", Timeout: 60})
    updated := cfg.Load().(Config)
    fmt.Println("updated:", updated.Host)

    // ── ATOMIC POINTER (Go 1.19+) ──────────────────────────────────
    type Node struct {
        Value int
        Next  *Node
    }

    var head atomic.Pointer[Node]
    node := &Node{Value: 42}
    head.Store(node)
    fmt.Println("head:", head.Load().Value) // 42
}
```

**Lock-free counter pattern:**
```go
type AtomicCounter struct {
    value int64
}

func (c *AtomicCounter) Inc()            { atomic.AddInt64(&c.value, 1) }
func (c *AtomicCounter) Dec()            { atomic.AddInt64(&c.value, -1) }
func (c *AtomicCounter) Get() int64      { return atomic.LoadInt64(&c.value) }
func (c *AtomicCounter) Set(v int64)     { atomic.StoreInt64(&c.value, v) }
func (c *AtomicCounter) Reset() int64    { return atomic.SwapInt64(&c.value, 0) }
```

**CAS-based spin lock:**
```go
type SpinLock struct{ locked int32 }

func (s *SpinLock) Lock() {
    for !atomic.CompareAndSwapInt32(&s.locked, 0, 1) {
        runtime.Gosched() // yield to other goroutines
    }
}

func (s *SpinLock) Unlock() {
    atomic.StoreInt32(&s.locked, 0)
}
// Note: prefer sync.Mutex in most cases — spinlocks waste CPU
```

**When atomics are NOT enough:**
```go
// WRONG — read-modify-write is not atomic even with atomic ops
if atomic.LoadInt64(&counter) == 0 {
    atomic.StoreInt64(&counter, 1) // race: another goroutine can modify between Load and Store
}
// Use CAS: atomic.CompareAndSwapInt64(&counter, 0, 1)

// WRONG — multiple atomics together are not atomic as a group
atomic.StoreInt64(&x, newX)
atomic.StoreInt64(&y, newY) // x and y are momentarily inconsistent
// Use sync.Mutex for compound atomic state
```

## Common Pitfalls

- **Atomic operations on struct fields** — the field must be 64-bit aligned on 32-bit platforms; put `int64` fields first in structs or use `atomic.Int64`
- **`atomic.Value` type must not change** — storing an `int` then a `string` panics; the type is fixed by the first `Store`
- **Atomics don't compose** — two separate atomic operations can't be made atomic together; use a mutex for compound state
- **Not using `atomic.Load` for reads** — `x := counter` without `atomic.LoadInt64` is a data race even if writes use atomics

## Interview Questions

1. **When would you use an atomic operation instead of a mutex?**
   → For simple independent operations on a single value: counters, flags, references. Atomics have no syscall overhead and avoid goroutine scheduling. Use mutex when: you need compound operations (read-modify-write spans multiple variables), you need a critical section with multiple statements, or the operation is more complex than a single variable update.

2. **What is a compare-and-swap (CAS) and why is it useful?**
   → CAS atomically compares a value with an expected value and, only if equal, replaces it with a new value. It's the foundation of lock-free algorithms — multiple goroutines can try CAS simultaneously; only one succeeds. Used for implementing counters, spin locks, and lock-free data structures.

3. **What is `atomic.Value` and what constraint does it have?**
   → `atomic.Value` stores any value atomically. Constraint: once stored, all subsequent stores must be the same concrete type (enforced at runtime — panics on type change). Ideal for hot-path config reloading where many readers need current config with no lock overhead.

4. **Is reading an `int64` without atomics safe if only one goroutine writes?**
   → No. On 32-bit platforms, reading/writing 64-bit values is not atomic — you might see a partial update (high 32 bits from old, low 32 bits from new). Always use `atomic.LoadInt64`/`atomic.StoreInt64` even for single-writer scenarios.
