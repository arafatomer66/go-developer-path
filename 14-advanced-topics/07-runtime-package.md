# runtime Package

> Interact with Go's runtime: goroutines, GC, stack traces, and CPU counts.

## What
The `runtime` package exposes Go's runtime internals: control goroutine scheduling, read memory stats, capture stack traces, and tune the GC. Most production code uses only a few functions; understanding the rest helps with debugging.

## Key Concepts
- `runtime.GOMAXPROCS(n)` sets the number of OS threads that can run Go code simultaneously (default = NumCPU)
- `runtime.NumGoroutine()` returns current goroutine count — useful for leak detection
- `runtime.Caller(skip)` returns the file/line of the call site — used in logging and error reporting
- `runtime.Stack(buf, all)` captures stack traces — essential for debugging
- `runtime.GC()` triggers a manual GC — almost never the right call in production

## Code Examples

```go
package main

import (
    "fmt"
    "runtime"
    "runtime/debug"
    "time"
)

// ── GOROUTINE COUNT ───────────────────────────────────────────────
func goroutineCount() {
    fmt.Printf("goroutines: %d\n", runtime.NumGoroutine())

    // Goroutine leak detection
    before := runtime.NumGoroutine()

    // ... run some code ...
    go func() {
        time.Sleep(time.Hour) // leaked goroutine
    }()

    time.Sleep(10 * time.Millisecond)
    after := runtime.NumGoroutine()
    if after > before+5 {
        fmt.Printf("potential goroutine leak: %d → %d\n", before, after)
    }
}

// ── CPU / THREAD CONTROL ──────────────────────────────────────────
func cpuControl() {
    // Current setting
    fmt.Printf("GOMAXPROCS: %d\n", runtime.GOMAXPROCS(0)) // 0 = query, don't change
    fmt.Printf("NumCPU:     %d\n", runtime.NumCPU())

    // Set to specific value (rarely needed — default is correct)
    prev := runtime.GOMAXPROCS(4)
    fmt.Printf("was: %d, now: 4\n", prev)
    runtime.GOMAXPROCS(prev) // restore

    // OS thread count (includes blocked threads)
    fmt.Printf("NumCgoCall: %d\n", runtime.NumCgoCall())
}

// ── CALLER: WHO CALLED ME ─────────────────────────────────────────
func callerInfo(skip int) (file string, line int, funcName string) {
    pc, file, line, ok := runtime.Caller(skip + 1)
    if !ok {
        return "unknown", 0, "unknown"
    }
    fn := runtime.FuncForPC(pc)
    if fn != nil {
        funcName = fn.Name()
    }
    return file, line, funcName
}

// Logger that includes caller info
func logWithCaller(msg string) {
    file, line, fn := callerInfo(1)
    fmt.Printf("[%s:%d %s] %s\n", file, line, fn, msg)
}

// ── STACK TRACES ──────────────────────────────────────────────────
func captureStack() string {
    buf := make([]byte, 4096)
    n := runtime.Stack(buf, false) // false = current goroutine only
    return string(buf[:n])
}

func captureAllStacks() string {
    buf := make([]byte, 1<<20) // 1MB for all goroutines
    n := runtime.Stack(buf, true) // true = all goroutines
    return string(buf[:n])
}

// Recover with stack trace
func safeRun(fn func()) (err error) {
    defer func() {
        if r := recover(); r != nil {
            stack := debug.Stack() // shorter than runtime.Stack
            err = fmt.Errorf("panic: %v\n%s", r, stack)
        }
    }()
    fn()
    return nil
}

// ── MEMORY STATS ──────────────────────────────────────────────────
func memStats() {
    var ms runtime.MemStats
    runtime.ReadMemStats(&ms)

    fmt.Printf("Alloc:      %v MB\n", ms.Alloc/1024/1024)         // current heap
    fmt.Printf("TotalAlloc: %v MB\n", ms.TotalAlloc/1024/1024)    // cumulative
    fmt.Printf("Sys:        %v MB\n", ms.Sys/1024/1024)           // from OS
    fmt.Printf("NumGC:      %v\n", ms.NumGC)                      // GC cycles
    fmt.Printf("HeapObjects:%v\n", ms.HeapObjects)                 // live objects
    fmt.Printf("GCPause avg:%v\n", time.Duration(ms.PauseTotalNs/uint64(ms.NumGC)))
}

// ── GC CONTROL ────────────────────────────────────────────────────
func gcControl() {
    // Force GC — almost never appropriate in production
    // Use only in tests or startup memory cleanup
    runtime.GC()

    // Free OS memory immediately (returned to OS, not just GC'd)
    debug.FreeOSMemory()

    // Set GC target percentage (default 100 = double memory before GC)
    // Prefer GOGC env var over runtime.SetGCPercent
    debug.SetGCPercent(200) // less frequent GC, more memory usage

    // Set memory limit (Go 1.19+) — prefer GOMEMLIMIT env var
    debug.SetMemoryLimit(512 * 1024 * 1024) // 512MB
}

// ── FINALIZERS (use sparingly) ────────────────────────────────────
type Resource struct {
    name string
}

func NewResource(name string) *Resource {
    r := &Resource{name: name}
    runtime.SetFinalizer(r, func(r *Resource) {
        fmt.Printf("cleaning up: %s\n", r.name)
    })
    return r
}

// Finalizers are called by GC — timing is non-deterministic
// Prefer defer + Close() over finalizers for resource cleanup

// ── GOEXIT (terminate current goroutine) ──────────────────────────
func goroutineExit() {
    go func() {
        defer fmt.Println("cleanup in exiting goroutine")
        runtime.Goexit() // runs all defers, then exits goroutine
        fmt.Println("never reached")
    }()
    time.Sleep(50 * time.Millisecond)
}

// ── GOSCHED (yield to scheduler) ──────────────────────────────────
func yieldExample() {
    for i := 0; i < 1000; i++ {
        if i%100 == 0 {
            runtime.Gosched() // cooperatively yield — rarely needed
        }
    }
}
```

## Common Pitfalls

```go
// ✗ Calling runtime.GC() in handlers to "free memory"
func handler(w http.ResponseWriter, r *http.Request) {
    // ... handle request ...
    runtime.GC() // blocks while GC runs — increases latency for ALL requests
}

// ✓ Trust the runtime. Tune GOGC/GOMEMLIMIT via env vars if needed.

// ✗ Using runtime.Stack with small buffer — truncates silently
buf := make([]byte, 256) // too small for real stacks
n := runtime.Stack(buf, true)
// Stack output cut off!

// ✓ Use a large buffer or debug.Stack() which allocates as needed
stack := debug.Stack() // returns []byte, allocated to fit

// ✗ runtime.SetFinalizer on non-pointer types — panics
// runtime.SetFinalizer(value, ...) // only works on pointers

// ✓
runtime.SetFinalizer(&value, cleanup)

// ✗ Relying on finalizer timing for correctness
// Finalizers may never run if the program exits, and run in a separate goroutine
// Use defer + Close() for deterministic cleanup
```

## Interview Questions

1. **What does `runtime.GOMAXPROCS` control, and what is the default?**
   → It controls the maximum number of OS threads that can execute Go code simultaneously (P = processor in the GMP scheduler). The default is `runtime.NumCPU()` — all available cores. Increasing it beyond NumCPU rarely helps and can hurt (more context switching). Decreasing it to 1 makes goroutines run concurrently but not in parallel — useful for detecting race conditions that only appear with single-threaded execution.

2. **How do you detect goroutine leaks programmatically?**
   → Compare `runtime.NumGoroutine()` before and after a test or operation. If the count keeps growing, goroutines are leaking. In tests, use the `goleak` package (`go.uber.org/goleak`) which captures the goroutine list at test start and asserts all non-runtime goroutines have completed at test end.

3. **When would you use `runtime.Caller`?**
   → In custom logging and error-reporting libraries that need to capture the call site (file, line number, function name) where an error or log statement originated — similar to how `log.Lshortfile` works. `runtime.Caller(0)` = current function, `runtime.Caller(1)` = caller, etc. Use `debug.Stack()` for full stack traces in panic handlers.
