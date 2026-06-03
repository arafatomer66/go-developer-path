# Middleware Pattern

> Wrap handlers to add cross-cutting concerns — logging, auth, recovery, rate limiting.

## What
Middleware is a function that takes an `http.Handler` and returns an `http.Handler`, wrapping it to add behavior before or after the inner handler executes. Middlewares chain together to form a pipeline.

## Code Examples

```go
package main

import (
    "context"
    "log"
    "net/http"
    "time"
)

// Middleware type alias for clarity
type Middleware func(http.Handler) http.Handler

// ── LOGGING MIDDLEWARE ────────────────────────────────────────────
func logging(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        lrw := &loggingResponseWriter{ResponseWriter: w, statusCode: 200}
        next.ServeHTTP(lrw, r)
        log.Printf("%s %s %d %v", r.Method, r.URL.Path, lrw.statusCode, time.Since(start))
    })
}

type loggingResponseWriter struct {
    http.ResponseWriter
    statusCode int
}

func (lrw *loggingResponseWriter) WriteHeader(code int) {
    lrw.statusCode = code
    lrw.ResponseWriter.WriteHeader(code)
}

// ── AUTH MIDDLEWARE ───────────────────────────────────────────────
type contextKey string
const userIDKey contextKey = "userID"

func auth(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        token := r.Header.Get("Authorization")
        userID, err := validateToken(token)
        if err != nil {
            http.Error(w, "unauthorized", http.StatusUnauthorized)
            return
        }
        ctx := context.WithValue(r.Context(), userIDKey, userID)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

func validateToken(token string) (int, error) {
    if token == "Bearer valid" { return 42, nil }
    return 0, fmt.Errorf("invalid token")
}

// ── RECOVERY MIDDLEWARE ───────────────────────────────────────────
func recovery(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if err := recover(); err != nil {
                log.Printf("panic: %v", err)
                http.Error(w, "internal server error", http.StatusInternalServerError)
            }
        }()
        next.ServeHTTP(w, r)
    })
}

// ── CORS MIDDLEWARE ───────────────────────────────────────────────
func cors(allowedOrigins []string) Middleware {
    allowed := make(map[string]bool)
    for _, o := range allowedOrigins { allowed[o] = true }

    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            origin := r.Header.Get("Origin")
            if allowed[origin] || allowed["*"] {
                w.Header().Set("Access-Control-Allow-Origin", origin)
                w.Header().Set("Access-Control-Allow-Methods", "GET,POST,PUT,DELETE")
                w.Header().Set("Access-Control-Allow-Headers", "Content-Type,Authorization")
            }
            if r.Method == http.MethodOptions {
                w.WriteHeader(http.StatusNoContent)
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}

// ── RATE LIMITER MIDDLEWARE ───────────────────────────────────────
func rateLimit(rps int) Middleware {
    tokens := make(chan struct{}, rps)
    ticker := time.NewTicker(time.Second / time.Duration(rps))
    go func() {
        for range ticker.C {
            select {
            case tokens <- struct{}{}:
            default:
            }
        }
    }()
    for i := 0; i < rps; i++ { tokens <- struct{}{} } // fill initially

    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            select {
            case <-tokens:
                next.ServeHTTP(w, r)
            default:
                http.Error(w, "too many requests", http.StatusTooManyRequests)
            }
        })
    }
}

// ── CHAIN ─────────────────────────────────────────────────────────
func chain(h http.Handler, middlewares ...Middleware) http.Handler {
    // Apply in reverse so first middleware runs first
    for i := len(middlewares) - 1; i >= 0; i-- {
        h = middlewares[i](h)
    }
    return h
}

// ── WIRING ────────────────────────────────────────────────────────
func main() {
    mux := http.NewServeMux()

    // Public routes
    mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprint(w, "ok")
    })

    // Protected routes
    userHandler := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        userID := r.Context().Value(userIDKey).(int)
        fmt.Fprintf(w, "user: %d", userID)
    })

    mux.Handle("GET /api/users", chain(userHandler, logging, auth, recovery))

    // Apply global middleware to all routes
    handler := chain(mux,
        recovery,
        logging,
        cors([]string{"https://myapp.com"}),
        rateLimit(100),
    )

    http.ListenAndServe(":8080", handler)
}
```

## Interview Questions

1. **What is middleware in Go's HTTP context?**
   → A function `func(http.Handler) http.Handler` that wraps a handler to add behavior. Middlewares form a pipeline — each wraps the next, allowing pre/post processing around a request.

2. **How do you chain multiple middlewares?**
   → Apply in reverse order: `h = mw3(mw2(mw1(handler)))` — mw1 runs first. A `chain` helper function makes this readable. Some frameworks provide their own chaining mechanism.

3. **How do you pass data between middleware and handler?**
   → Use `context.WithValue(r.Context(), key, value)` in middleware, then `r.Context().Value(key)` in the handler. Use a custom unexported type for the key to avoid collisions.
