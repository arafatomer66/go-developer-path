# Go Memory Model

> When goroutines can see each other's writes — and when they can't.

## What
The Go Memory Model defines when reads in one goroutine are guaranteed to observe writes made by another. "Happens-before" is the key relationship. Without it, data races cause undefined behavior.

## Key Concepts
- **Happens-before**: if event A happens-before event B, the effects of A are visible to B
- **Data race**: concurrent unsynchronized access to the same memory, with at least one write — undefined behavior
- **Channel send happens-before channel receive** (unbuffered: send after receive starts)
- **`sync.Mutex.Unlock` happens-before the next `Lock`**
- **`sync.WaitGroup.Done` happens-before `Wait` returns**
- Run with `-race` to detect data races
- `atomic` operations provide sequentially consistent ordering

## Code Examples

```go
package main

import (
    "fmt"
    "sync"
    "sync/atomic"
)

// ── DATA RACE EXAMPLE ─────────────────────────────────────────────
var counter int // NOT safe

func dataRaceDemo() {
    var wg sync.WaitGroup
    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            counter++ // DATA RACE: read-modify-write is not atomic
        }()
    }
    wg.Wait()
    fmt.Println(counter) // not reliably 1000
}

// ── RACE DETECTOR ─────────────────────────────────────────────────
// go test -race ./...
// go build -race ./...
// Detects races at runtime — run in CI, not production (2-20x slower)

// ── SAFE: MUTEX ───────────────────────────────────────────────────
var mu sync.Mutex
var safeCounter int

func safeIncrement() {
    mu.Lock()
    defer mu.Unlock()
    safeCounter++ // safe: mu.Lock establishes happens-before
}

// ── SAFE: ATOMIC ──────────────────────────────────────────────────
var atomicCounter int64

func atomicIncrement() {
    atomic.AddInt64(&atomicCounter, 1) // guaranteed atomic
}

// ── HAPPENS-BEFORE via CHANNEL ────────────────────────────────────
func channelSync() {
    var x int
    done := make(chan struct{})

    go func() {
        x = 42            // write
        done <- struct{}{} // happens-before the receive below
    }()

    <-done
    fmt.Println(x) // guaranteed to see 42 — happens-before established
}

// ── HAPPENS-BEFORE via SYNC.ONCE ─────────────────────────────────
var once sync.Once
var sharedValue string

func initShared() {
    once.Do(func() {
        sharedValue = "initialized" // happens-before all reads after once.Do returns
    })
}

// ── INCORRECT: communication via shared variable ───────────────────
var ready bool
var data string

// WRONG — no happens-before guarantee even with "ready" flag
func brokenSync() {
    go func() {
        data = "hello"
        ready = true // goroutine might see data write reordered
    }()

    for !ready {} // busy wait — CPU may reorder, cache may not sync
    fmt.Println(data) // undefined! may see empty string
}

// CORRECT: use channel or mutex
func correctSync() {
    ch := make(chan string)
    go func() { ch <- "hello" }()
    fmt.Println(<-ch) // guaranteed
}

// ── COMMON RACE PATTERNS ──────────────────────────────────────────
type SafeMap struct {
    mu sync.RWMutex
    m  map[string]int
}

func (s *SafeMap) Set(k string, v int) {
    s.mu.Lock()
    defer s.mu.Unlock()
    s.m[k] = v // map access is NOT goroutine-safe
}

func (s *SafeMap) Get(k string) int {
    s.mu.RLock()
    defer s.mu.RUnlock()
    return s.m[k]
}
```

**Detecting races:**
```bash
# Build with race detector
go build -race ./...

# Test with race detector (recommended for CI)
go test -race ./...

# Run with race detector
./myapp -race

# Race report example:
# WARNING: DATA RACE
# Write at 0x00c0000b6040 by goroutine 7:
#   main.dataRaceDemo.func1()
#       /main.go:17 +0x38
# Previous read at 0x00c0000b6040 by goroutine 6:
#   main.dataRaceDemo.func1()
#       /main.go:17 +0x30
```

## Memory Model Rules (Summary)

```
Synchronized operations that establish happens-before:
├── Channel send happens-before receive completes
├── Close(ch) happens-before receive of zero value from closed channel
├── sync.Mutex.Unlock happens-before next Lock
├── sync.RWMutex.Unlock happens-before next RLock or Lock
├── sync.WaitGroup.Done happens-before Wait returns
├── sync.Once.Do call happens-before Do returns to all callers
└── atomic operations are sequentially consistent with each other

NOT synchronized (data races):
├── Reading a variable concurrently written without sync
├── Goroutine start does NOT establish happens-before (go keyword is async)
└── Goroutine exit does NOT establish happens-before (use WaitGroup)
```

## Interview Questions

1. **What is a data race in Go?**
   → When two goroutines access the same memory concurrently with at least one write, without synchronization. Data races cause undefined behavior — the program may crash, silently produce wrong results, or behave non-deterministically. Use `-race` to detect them.

2. **Does using an atomic operation prevent all data races?**
   → Atomic operations on a single variable prevent races on that variable. But compound operations (read-modify-write spans multiple variables) still need a mutex. `atomic.AddInt64(&x, 1)` is safe. `read x, compute, write y` based on x is NOT safe with just atomics.

3. **How does the Go memory model guarantee channel communication is safe?**
   → Channel operations establish happens-before relationships: a send on an unbuffered channel happens-before the corresponding receive completes. All writes before the send are visible to the goroutine that completes the receive. This makes channel-based communication correctly synchronized.
