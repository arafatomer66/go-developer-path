# Panic & Recover

> Panic is for the unrecoverable. Recover is for the boundaries where you must not crash.

## What
`panic` stops normal execution and unwinds the goroutine's call stack, running deferred functions along the way. `recover` inside a deferred function catches a panic and returns the value passed to `panic`. Together they let you build crash-safe boundaries without using panics for normal error handling.

## Why It Matters
Go panics are not exceptions — they signal programming errors (nil dereference, out-of-bounds, type assertion failures). But in servers, you must catch panics to prevent one bad request from crashing the process. Understanding panic/recover enables proper middleware and safe library design.

## Key Concepts
- `panic(value)` — any value, most commonly a string or error
- Deferred functions run during panic unwinding
- `recover()` — only works inside a deferred function; returns the panic value
- After `recover()`, execution continues normally in the deferred function
- Goroutines have independent panic stacks — a panic in one goroutine cannot be recovered in another
- Use `panic` for programming errors (impossible states); use `error` for expected failures

## Code Examples

```go
package main

import (
    "fmt"
    "runtime/debug"
)

// ── BASIC PANIC ───────────────────────────────────────────────────
func mustDivide(a, b int) int {
    if b == 0 {
        panic("cannot divide by zero") // programming contract violated
    }
    return a / b
}

// ── RECOVER IN DEFER ──────────────────────────────────────────────
func safeDiv(a, b int) (result int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered from panic: %v", r)
        }
    }()
    result = mustDivide(a, b)
    return
}

// ── SERVER MIDDLEWARE PATTERN ─────────────────────────────────────
type HandlerFunc func(req string) string

func withRecovery(h HandlerFunc) HandlerFunc {
    return func(req string) (response string) {
        defer func() {
            if r := recover(); r != nil {
                fmt.Printf("panic recovered: %v\n%s\n", r, debug.Stack())
                response = "internal server error"
            }
        }()
        return h(req)
    }
}

// ── PANIC WITH STACK TRACE ────────────────────────────────────────
func riskyHandler(req string) string {
    if req == "bad" {
        panic("unexpected request")
    }
    return "OK: " + req
}

// ── MUST PATTERN ──────────────────────────────────────────────────
// Functions that panic on error, used for initialization
func mustParseConfig(data []byte) map[string]string {
    result := map[string]string{}
    if len(data) == 0 {
        panic("config data is empty")
    }
    result["status"] = "ok"
    return result
}

// Wraps functions returning (T, error) — panics on error
func must[T any](v T, err error) T {
    if err != nil {
        panic(err)
    }
    return v
}

// ── PANIC IN GOROUTINE ─────────────────────────────────────────────
// A panic in a goroutine crashes the WHOLE program if not recovered in that goroutine
func safeGoroutine(f func()) {
    go func() {
        defer func() {
            if r := recover(); r != nil {
                fmt.Println("goroutine panic recovered:", r)
            }
        }()
        f()
    }()
}

func main() {
    // Basic panic recovery
    result, err := safeDiv(10, 2)
    fmt.Println(result, err) // 5 <nil>

    result, err = safeDiv(10, 0)
    fmt.Println(result, err) // 0 recovered from panic: cannot divide by zero

    // Server middleware
    handler := withRecovery(riskyHandler)
    fmt.Println(handler("hello")) // OK: hello
    fmt.Println(handler("bad"))   // internal server error (panic recovered)

    // Must pattern — use at init time, not request time
    config := mustParseConfig([]byte("..."))
    fmt.Println(config["status"])

    // Generic must helper
    // n := must(strconv.Atoi("42"))  // 42
    // must(strconv.Atoi("bad"))      // panics

    // Safe goroutine
    safeGoroutine(func() {
        panic("goroutine panicked")
    })

    // Give goroutine time to run
    var wg sync.WaitGroup
    wg.Add(1)
    go func() {
        defer wg.Done()
        defer func() {
            if r := recover(); r != nil {
                fmt.Println("caught:", r)
            }
        }()
        panic("oops")
    }()
    wg.Wait()
}
```

**When to use panic vs error:**
```go
// USE error — expected, recoverable conditions
func readFile(path string) ([]byte, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, fmt.Errorf("readFile: %w", err)
    }
    return data, nil
}

// USE panic — programming contract violation (should never happen)
func getIndex(s []int, i int) int {
    if i < 0 || i >= len(s) {
        panic(fmt.Sprintf("index %d out of range [0, %d)", i, len(s)))
    }
    return s[i]
}

// USE panic for init-time failures (can't continue without this)
var db = mustOpenDB("postgres://localhost/mydb")

func mustOpenDB(dsn string) *sql.DB {
    db, err := sql.Open("postgres", dsn)
    if err != nil {
        panic(fmt.Errorf("mustOpenDB: %w", err))
    }
    return db
}
```

**Recover only catches current goroutine:**
```go
func main() {
    // This does NOT recover the goroutine panic
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("main defer:", r)
        }
    }()

    go func() {
        panic("goroutine panic") // crashes entire program!
    }()

    time.Sleep(time.Second)
}
// The goroutine panic propagates and kills the process
// Recover must be in the same goroutine as the panic
```

## Common Pitfalls

- **Using panic for normal error handling** — return an error; panic is for bugs, not expected conditions
- **Recovering from another goroutine's panic** — impossible; each goroutine's panic is independent
- **Swallowing panics silently** — always log the recovered value and stack trace in production
- **Continuing after `recover()`** in complex state — recovered state may be corrupt; for servers, abort the current request and start fresh
- **`recover()` returns nil for nil panics** — `panic(nil)` is valid; check if panic happened with a flag, not just `r != nil`

## Interview Questions

1. **What's the difference between `panic` and returning an `error`?**
   → Errors are for expected, recoverable failures — file not found, invalid input, network timeout. Panics are for programming errors that should never happen in correct code — nil dereference, index out of bounds, violated invariants. Library code should almost never panic.

2. **How does `recover` work and where must it be called?**
   → `recover` stops a panic's unwinding and returns the panic value. It must be called inside a deferred function — calling it anywhere else returns `nil` and has no effect. The deferred function runs on the same goroutine as the panic.

3. **Can you recover a panic from a different goroutine?**
   → No. A panic unwinds only the goroutine where it occurred. If a goroutine panics and has no deferred recovery, the entire program crashes. Each goroutine must have its own recovery if needed.

4. **What is the "must" pattern in Go?**
   → A function that wraps a `(T, error)` return and panics on error: `func must[T any](v T, err error) T`. It's used for initialization-time failures where the program cannot reasonably continue — like parsing templates, opening required databases, or compiling regexps at startup.
