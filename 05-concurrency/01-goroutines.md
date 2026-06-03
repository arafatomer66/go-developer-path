# Goroutines

> Goroutines are Go's lightweight threads — you can run millions of them.

## What
A goroutine is a function executing concurrently with other goroutines in the same address space. Created with the `go` keyword, goroutines are multiplexed onto OS threads by the Go runtime scheduler. They start with a tiny stack (~2KB) that grows as needed.

## Why It Matters
Goroutines are why Go is great for servers, microservices, and concurrent systems. Each request handler in a Go HTTP server runs in its own goroutine. Understanding how to launch them, wait for them, and avoid leaking them is fundamental.

## Key Concepts
- `go f()` — launches f as a goroutine; returns immediately
- Goroutines are cheap — millions can run simultaneously
- `runtime.GOMAXPROCS(n)` — sets how many OS threads run in parallel (default: number of CPUs)
- **Goroutine leak**: goroutine stuck forever waiting — use context cancellation to prevent
- The `main` goroutine exiting terminates all goroutines — use `sync.WaitGroup` to wait
- Goroutines communicate via channels (preferred) or share memory via `sync` primitives

## Code Examples

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
    "time"
)

func main() {
    // ── BASIC GOROUTINE ───────────────────────────────────────────
    go fmt.Println("Hello from goroutine") // fire and forget
    // main might exit before goroutine runs!

    // ── WAITING WITH WAITGROUP ────────────────────────────────────
    var wg sync.WaitGroup

    for i := 0; i < 5; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            fmt.Printf("worker %d done\n", id)
        }(i) // pass i as arg — capture by value, not by reference
    }
    wg.Wait() // blocks until all Done() called

    // ── GOROUTINE COUNT ───────────────────────────────────────────
    fmt.Println("GOMAXPROCS:", runtime.GOMAXPROCS(0)) // current value
    fmt.Println("NumGoroutine:", runtime.NumGoroutine())

    // ── GOROUTINE LEAK (bad pattern) ──────────────────────────────
    // This goroutine leaks if nobody ever sends to ch
    ch := make(chan int)
    go func() {
        v := <-ch // blocked forever if nobody sends
        fmt.Println("received:", v)
    }()
    // Fix: use context cancellation or close the channel

    // ── GOROUTINE WITH CONTEXT (leak-safe) ────────────────────────
    runWithTimeout()

    // ── COMMON PATTERNS ───────────────────────────────────────────

    // Pattern 1: Fan-out — launch N goroutines for N tasks
    tasks := []string{"a", "b", "c", "d"}
    results := make(chan string, len(tasks))

    var wg2 sync.WaitGroup
    for _, t := range tasks {
        wg2.Add(1)
        go func(task string) {
            defer wg2.Done()
            results <- process(task)
        }(t)
    }

    go func() {
        wg2.Wait()
        close(results) // signal consumers we're done
    }()

    for r := range results {
        fmt.Println("result:", r)
    }
}

func process(task string) string {
    return "processed-" + task
}

func runWithTimeout() {
    ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
    defer cancel()

    done := make(chan struct{})
    go func() {
        defer close(done)
        // simulate work
        select {
        case <-ctx.Done():
            fmt.Println("goroutine canceled:", ctx.Err())
            return
        case <-time.After(500 * time.Millisecond):
            fmt.Println("work done")
        }
    }()

    <-done
}
```

**Goroutine vs thread — why goroutines are cheap:**
```go
// OS threads: ~1MB stack, expensive context switch
// Goroutines: ~2KB initial stack, cooperative+preemptive scheduling, ~100ns to start

// You can run 100,000 goroutines easily
func spawnMany() {
    var wg sync.WaitGroup
    for i := 0; i < 100_000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            time.Sleep(time.Second)
        }()
    }
    wg.Wait()
    fmt.Println("all done")
}
```

**Closure capture bug (pre Go 1.22):**
```go
// BUG: all goroutines capture the same `i` variable
for i := 0; i < 3; i++ {
    go func() {
        fmt.Println(i) // all print 3 (loop is done by the time goroutines run)
    }()
}

// FIX 1: pass as parameter
for i := 0; i < 3; i++ {
    go func(i int) {
        fmt.Println(i) // each gets its own copy
    }(i)
}

// FIX 2: shadow variable (pre-1.22)
for i := 0; i < 3; i++ {
    i := i // new variable per iteration
    go func() {
        fmt.Println(i)
    }()
}

// Go 1.22+: loop variables have per-iteration scope — no fix needed
```

## Common Pitfalls

- **Not waiting for goroutines** — `main` exits and kills all goroutines; always `wg.Wait()` or use a channel
- **Goroutine leak** — goroutine blocked on channel read/write forever; always provide a cancel path (context, done channel)
- **Closure captures loop variable by reference** (fixed in Go 1.22 — but know for interviews)
- **Firing goroutine without `wg.Add(1)` before the `go` statement** — race condition: `wg.Wait()` might return before goroutines run
- **Data races** — multiple goroutines reading/writing shared memory without synchronization; run with `go test -race`

## Interview Questions

1. **What is a goroutine and how is it different from a thread?**
   → A goroutine is a lightweight coroutine managed by the Go runtime. It starts with ~2KB stack (vs ~1MB for OS threads), is much cheaper to create, and is multiplexed onto OS threads by Go's M:N scheduler. You can run millions of goroutines, but only thousands of OS threads practically.

2. **What is a goroutine leak and how do you prevent it?**
   → A goroutine leak happens when a goroutine is started but never terminates — it blocks forever (e.g., waiting on a channel nobody sends to). Prevent it by: passing context for cancellation, always providing a "done" signal (closed channel), and avoiding goroutines that block indefinitely without cancellation paths.

3. **How do you wait for goroutines to finish?**
   → Use `sync.WaitGroup`: `wg.Add(1)` before `go`, `defer wg.Done()` inside the goroutine, `wg.Wait()` to block until all complete. Or use a channel: `done := make(chan struct{})` and send to it when done.

4. **What does `GOMAXPROCS` control?**
   → The number of OS threads that can execute Go code simultaneously. Default is `runtime.NumCPU()`. Setting it to 1 makes Go single-threaded (goroutines still concurrent but not parallel). Rarely needs manual tuning in production.
