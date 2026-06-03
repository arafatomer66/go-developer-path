# log & slog Packages

> From basic logging to structured, production-grade observability.

## What
The `log` package is Go's basic logger (prefix + timestamp, no levels). `slog` (Go 1.21+) is the modern structured logging package with levels, key-value attributes, and pluggable handlers (JSON, text, custom).

## Why It Matters
Structured logging is essential for production observability. Log lines that can be parsed by log aggregators (Elasticsearch, CloudWatch, Datadog) enable searching, alerting, and dashboards. `slog` makes this native to Go.

## Key Concepts
- `log.Println`, `log.Printf` — basic unstructured logging to stderr
- `log.Fatal` — logs then calls `os.Exit(1)`
- `log.Panic` — logs then panics
- `slog.Info`, `slog.Warn`, `slog.Error`, `slog.Debug` — leveled, structured
- `slog.With(key, val...)` — logger with pre-attached fields
- `slog.NewJSONHandler(w, opts)` — JSON output for production
- `slog.NewTextHandler(w, opts)` — human-readable for development
- `slog.SetDefault(logger)` — set package-level default logger

## Code Examples

```go
package main

import (
    "context"
    "log"
    "log/slog"
    "os"
    "time"
)

func main() {
    // ── BASIC LOG PACKAGE ─────────────────────────────────────────
    log.Println("starting server")
    log.Printf("listening on port %d", 8080)

    // Configure prefix and flags
    log.SetPrefix("[APP] ")
    log.SetFlags(log.Ldate | log.Ltime | log.Lshortfile)
    log.Println("configured logger")
    // [APP] 2026/06/03 14:30:00 main.go:20: configured logger

    // Fatal / Panic (use sparingly)
    // log.Fatal("unrecoverable error") // logs + os.Exit(1)
    // log.Panic("something went wrong") // logs + panic

    // Custom logger
    file, _ := os.OpenFile("app.log", os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0644)
    fileLogger := log.New(file, "FILE: ", log.Ldate|log.Ltime)
    fileLogger.Println("writing to file")

    // ── SLOG — STRUCTURED LOGGING (Go 1.21+) ──────────────────────

    // Default logger (text to stderr)
    slog.Info("server starting", "port", 8080, "env", "production")
    slog.Warn("deprecated endpoint called", "path", "/old-api")
    slog.Error("database connection failed", "host", "localhost", "err", "timeout")

    // Set log level
    opts := &slog.HandlerOptions{
        Level: slog.LevelDebug, // show all levels
        // AddSource: true,     // add file:line to every log
    }

    // ── TEXT HANDLER (development) ────────────────────────────────
    textHandler := slog.NewTextHandler(os.Stdout, opts)
    textLogger := slog.New(textHandler)
    textLogger.Info("text handler", "key", "value")
    // time=2026-06-03T14:30:00.000Z level=INFO msg="text handler" key=value

    // ── JSON HANDLER (production) ─────────────────────────────────
    jsonHandler := slog.NewJSONHandler(os.Stdout, opts)
    jsonLogger := slog.New(jsonHandler)
    jsonLogger.Info("user logged in",
        "user_id", 42,
        "ip", "192.168.1.1",
        "duration_ms", 23,
    )
    // {"time":"2026-06-03T14:30:00Z","level":"INFO","msg":"user logged in","user_id":42,"ip":"192.168.1.1","duration_ms":23}

    // ── SET DEFAULT ────────────────────────────────────────────────
    slog.SetDefault(jsonLogger) // all package-level slog.Info() etc. use this

    // ── WITH — pre-attached fields ─────────────────────────────────
    // Great for request-scoped fields
    requestLogger := jsonLogger.With(
        "request_id", "req-123",
        "user_id", 42,
    )
    requestLogger.Info("handling request", "method", "GET", "path", "/users")
    requestLogger.Info("query executed", "query", "SELECT users", "rows", 15)
    // Both lines include request_id and user_id automatically

    // ── STRUCTURED ATTRS ──────────────────────────────────────────
    // Using slog.Attr for type safety
    jsonLogger.Info("event",
        slog.Int("count", 42),
        slog.String("action", "create"),
        slog.Duration("elapsed", 150*time.Millisecond),
        slog.Group("user",
            slog.Int("id", 1),
            slog.String("name", "Alice"),
        ),
    )
    // {"user":{"id":1,"name":"Alice"}}

    // ── CONTEXT-AWARE LOGGING ──────────────────────────────────────
    ctx := context.Background()
    slog.InfoContext(ctx, "request processed") // ctx can carry trace info

    // ── DEBUG ─────────────────────────────────────────────────────
    opts2 := &slog.HandlerOptions{Level: slog.LevelDebug}
    debugLogger := slog.New(slog.NewTextHandler(os.Stdout, opts2))
    debugLogger.Debug("verbose detail", "sql", "SELECT * FROM users")
    // Only shown if level is Debug or lower

    // ── LOG LEVELS CHECK ──────────────────────────────────────────
    if jsonLogger.Enabled(context.Background(), slog.LevelDebug) {
        // Only compute expensive debug info if debug is enabled
        expensiveInfo := computeDebugInfo()
        jsonLogger.Debug("debug info", "info", expensiveInfo)
    }
}

func computeDebugInfo() string {
    return "expensive computation"
}
```

**Custom slog handler (e.g., send to external system):**
```go
type DatadogHandler struct {
    attrs []slog.Attr
    group string
}

func (h *DatadogHandler) Enabled(_ context.Context, level slog.Level) bool {
    return level >= slog.LevelInfo
}

func (h *DatadogHandler) Handle(ctx context.Context, r slog.Record) error {
    // Send r to Datadog API
    fmt.Printf("[DATADOG] level=%s msg=%s\n", r.Level, r.Message)
    return nil
}

func (h *DatadogHandler) WithAttrs(attrs []slog.Attr) slog.Handler {
    return &DatadogHandler{attrs: append(h.attrs, attrs...)}
}

func (h *DatadogHandler) WithGroup(name string) slog.Handler {
    return &DatadogHandler{group: name}
}
```

**Migration path from `log` to `slog`:**
```go
// Old:
log.Printf("user %d logged in from %s", userID, ip)

// New (slog):
slog.Info("user logged in", "user_id", userID, "ip", ip)
// JSON: {"msg":"user logged in","user_id":42,"ip":"1.2.3.4"}
```

## Common Pitfalls

- **`log.Fatal` in library code** — libraries should never call `log.Fatal`; return errors instead. Fatal is only for main programs that can't continue.
- **Unstructured strings in slog** — `slog.Info(fmt.Sprintf("user %d", id))` defeats the purpose; use `slog.Info("user", "id", id)`
- **Odd number of key-value args** — `slog.Info("msg", "key")` without a value logs a warning; always pair keys and values
- **Logging sensitive data** — passwords, tokens, PII should never appear in logs; explicitly exclude or mask them

## Interview Questions

1. **What is the difference between `log` and `slog`?**
   → `log` is unstructured text logging — useful for simple scripts. `slog` (Go 1.21+) is structured logging with levels (Debug/Info/Warn/Error), key-value attributes, and pluggable handlers (JSON for production, text for development). `slog` output is machine-parseable.

2. **Why is structured logging preferred in production?**
   → Structured logs (JSON) can be parsed, indexed, and queried by log aggregators (Elasticsearch, Splunk, CloudWatch). You can filter `level=ERROR`, search `user_id=42`, and build dashboards — impossible with free-text logs.

3. **What does `slog.With(key, value...)` do?**
   → Returns a new logger with pre-attached fields. Every log entry from this logger includes those fields automatically. Essential for request-scoped logging — attach `request_id`, `user_id` once, then log throughout the request handler without repeating them.
