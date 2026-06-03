# Context

> Context propagates cancellation, deadlines, and request-scoped values across goroutines and API boundaries.

## What
`context.Context` is an interface that carries deadlines, cancellation signals, and key-value pairs across goroutine boundaries. Every long-running operation (HTTP requests, DB queries, RPC calls) should accept a `ctx context.Context` as its first parameter.

## Why It Matters
Without context, you have no way to tell goroutines to stop. When an HTTP request is canceled (client disconnects), all downstream goroutines — DB queries, downstream API calls, file operations — should stop too. Context is how that cancellation signal flows.

## Key Concepts
- `context.Background()` — root context, use at top level (main, server handlers)
- `context.TODO()` — placeholder when unsure which context to use
- `context.WithCancel(parent)` — returns child ctx + `cancel()` function
- `context.WithTimeout(parent, d)` — auto-cancels after duration `d`
- `context.WithDeadline(parent, t)` — auto-cancels at absolute time `t`
- `context.WithValue(parent, key, val)` — attach request-scoped data
- `ctx.Done()` returns a channel closed when context is canceled
- `ctx.Err()` returns the reason: `context.Canceled` or `context.DeadlineExceeded`
- **Always call `cancel()`** — even if context already expired (prevents resource leak)
- Context values are for request-scoped data only (trace ID, user ID) — not for passing function parameters

## Code Examples

```go
package main

import (
    "context"
    "fmt"
    "time"
)

// ── WITHCANCEL ────────────────────────────────────────────────────
func worker(ctx context.Context, id int) {
    for {
        select {
        case <-ctx.Done():
            fmt.Printf("worker %d stopping: %v\n", id, ctx.Err())
            return
        default:
            fmt.Printf("worker %d working...\n", id)
            time.Sleep(100 * time.Millisecond)
        }
    }
}

// ── WITHTIMEOUT ───────────────────────────────────────────────────
func fetchData(ctx context.Context, url string) (string, error) {
    // Simulate slow operation
    done := make(chan string, 1)
    go func() {
        time.Sleep(200 * time.Millisecond) // pretend HTTP call
        done <- "data from " + url
    }()

    select {
    case data := <-done:
        return data, nil
    case <-ctx.Done():
        return "", ctx.Err()
    }
}

// ── WITHVALUE ─────────────────────────────────────────────────────
type contextKey string

const (
    UserIDKey  contextKey = "userID"
    TraceIDKey contextKey = "traceID"
)

func middleware(next func(ctx context.Context)) func(ctx context.Context) {
    return func(ctx context.Context) {
        // Attach request-scoped data
        ctx = context.WithValue(ctx, UserIDKey, "user-123")
        ctx = context.WithValue(ctx, TraceIDKey, "trace-abc")
        next(ctx)
    }
}

func handler(ctx context.Context) {
    userID := ctx.Value(UserIDKey).(string)
    traceID := ctx.Value(TraceIDKey).(string)
    fmt.Printf("handling request for user=%s trace=%s\n", userID, traceID)
    processRequest(ctx)
}

func processRequest(ctx context.Context) {
    // ctx.Value propagates automatically
    traceID, _ := ctx.Value(TraceIDKey).(string)
    fmt.Println("processing, trace:", traceID)
}

// ── PROPAGATION THROUGH LAYERS ─────────────────────────────────────
func dbQuery(ctx context.Context, query string) (string, error) {
    // Real: db.QueryContext(ctx, query)
    select {
    case <-ctx.Done():
        return "", fmt.Errorf("dbQuery canceled: %w", ctx.Err())
    case <-time.After(50 * time.Millisecond): // simulate query
        return "result", nil
    }
}

func getUser(ctx context.Context, id int) (string, error) {
    return dbQuery(ctx, fmt.Sprintf("SELECT name FROM users WHERE id=%d", id))
}

func handleGetUser(ctx context.Context, id int) error {
    name, err := getUser(ctx, id)
    if err != nil {
        return fmt.Errorf("handleGetUser: %w", err)
    }
    fmt.Println("user:", name)
    return nil
}

func main() {
    // ── WithCancel ────────────────────────────────────────────────
    ctx, cancel := context.WithCancel(context.Background())

    go worker(ctx, 1)
    go worker(ctx, 2)

    time.Sleep(250 * time.Millisecond)
    cancel() // stop both workers
    time.Sleep(50 * time.Millisecond)

    // ── WithTimeout ───────────────────────────────────────────────
    // Timeout long enough
    ctx2, cancel2 := context.WithTimeout(context.Background(), 500*time.Millisecond)
    defer cancel2() // ALWAYS defer cancel, even with timeout
    data, err := fetchData(ctx2, "https://api.example.com")
    if err != nil {
        fmt.Println("fetch error:", err)
    } else {
        fmt.Println("fetch success:", data)
    }

    // Timeout too short
    ctx3, cancel3 := context.WithTimeout(context.Background(), 50*time.Millisecond)
    defer cancel3()
    _, err = fetchData(ctx3, "https://slow.example.com")
    fmt.Println("short timeout:", err) // context deadline exceeded

    // ── WithDeadline ──────────────────────────────────────────────
    deadline := time.Now().Add(1 * time.Second)
    ctx4, cancel4 := context.WithDeadline(context.Background(), deadline)
    defer cancel4()
    fmt.Println("deadline:", ctx4.Deadline())

    // ── WithValue ─────────────────────────────────────────────────
    wrapped := middleware(handler)
    wrapped(context.Background())

    // ── Check cancellation ────────────────────────────────────────
    ctx5, cancel5 := context.WithCancel(context.Background())
    cancel5() // cancel immediately

    select {
    case <-ctx5.Done():
        fmt.Println("already canceled:", ctx5.Err())
    default:
        fmt.Println("not canceled")
    }

    // ── Propagation chain ─────────────────────────────────────────
    ctx6, cancel6 := context.WithTimeout(context.Background(), 200*time.Millisecond)
    defer cancel6()
    if err := handleGetUser(ctx6, 1); err != nil {
        fmt.Println("error:", err)
    }
}
```

**HTTP server — context in handlers:**
```go
func userHandler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context() // already has deadline from server timeouts

    user, err := getUser(ctx, 42)
    if err != nil {
        if errors.Is(err, context.Canceled) {
            // Client disconnected — don't write anything
            return
        }
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    json.NewEncoder(w).Encode(user)
}
```

## Common Pitfalls

- **Not calling `cancel()`** — even if context expires naturally, call cancel() to release resources (goroutines, timers). Always: `ctx, cancel := ...; defer cancel()`
- **Storing context in struct** — pass context as a function parameter, not stored in a struct. It's request-scoped, not object-scoped
- **Using `context.WithValue` for function parameters** — values should only be request-scoped metadata (trace IDs, auth tokens), not config or dependencies
- **Untyped keys in context values** — use a custom type (`type contextKey string`) to avoid collisions with other packages' keys
- **Not checking `ctx.Done()`** in long operations — a blocked DB call ignores cancellation; use context-aware APIs (`db.QueryContext`)

## Interview Questions

1. **What is `context.Context` and why does every function signature include it?**
   → Context carries cancellation signals, deadlines, and request-scoped values across goroutine and API boundaries. Functions accept it as first parameter so they can stop work early when canceled (client disconnect, timeout). It's the standard way to propagate cancellation through Go call chains.

2. **What's the difference between `WithCancel`, `WithTimeout`, and `WithDeadline`?**
   → `WithCancel` returns a cancel function you call manually. `WithTimeout` auto-cancels after a relative duration. `WithDeadline` auto-cancels at an absolute time. All return a child context and a cancel function — always call the cancel function to clean up resources.

3. **Why should you call `cancel()` even when using `WithTimeout`?**
   → `WithTimeout` creates a timer internally. If the function completes before the timeout, the timer still runs. Calling `cancel()` (via `defer cancel()`) stops the timer immediately, releasing resources. Not calling it leaks the timer goroutine until the deadline.

4. **When is it appropriate to store data in context with `WithValue`?**
   → Only for request-scoped metadata that crosses API boundaries: trace IDs, request IDs, authenticated user IDs, locale. Never for: optional function parameters, configuration, database connections, or anything that could be passed as a regular function parameter.
