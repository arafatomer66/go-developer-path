# Rate Limiting

> Throttle requests to protect services and enforce API quotas.

## What
Rate limiting controls how many operations can happen per time window. Go's standard approach uses the token bucket algorithm via `golang.org/x/time/rate`.

## Why It Matters
Without rate limiting: downstream APIs get hammered, databases get overloaded, and one bad client can take down shared services. Rate limiting is essential for any production API or client.

## Key Concepts
- Token bucket: tokens refill at rate r/sec, burst allows up to b tokens at once
- `limiter.Wait(ctx)` blocks until a token is available (or context cancels)
- `limiter.Allow()` returns immediately — true if token available, false otherwise
- `limiter.Reserve()` lets you check how long to wait without blocking
- Per-client limiting requires a map of limiters (one per client IP/user)

## Code Examples

```go
package main

import (
    "context"
    "fmt"
    "net/http"
    "sync"
    "time"

    "golang.org/x/time/rate"
)

// ── BASIC RATE LIMITER ────────────────────────────────────────────
func basicLimiter() {
    // Allow 5 events/second, burst of 10
    limiter := rate.NewLimiter(5, 10)

    for i := 0; i < 20; i++ {
        // Block until a token is available
        if err := limiter.Wait(context.Background()); err != nil {
            fmt.Println("context cancelled")
            return
        }
        fmt.Printf("request %d at %s\n", i, time.Now().Format("15:04:05.000"))
    }
}

// ── NON-BLOCKING CHECK ────────────────────────────────────────────
func nonBlocking() {
    limiter := rate.NewLimiter(rate.Every(100*time.Millisecond), 1) // 10/sec

    for i := 0; i < 20; i++ {
        if limiter.Allow() {
            fmt.Printf("allowed: %d\n", i)
        } else {
            fmt.Printf("dropped: %d\n", i)
        }
    }
}

// ── RATE-LIMITED HTTP MIDDLEWARE ──────────────────────────────────
type RateLimitMiddleware struct {
    limiter *rate.Limiter
}

func NewRateLimitMiddleware(rps float64, burst int) *RateLimitMiddleware {
    return &RateLimitMiddleware{
        limiter: rate.NewLimiter(rate.Limit(rps), burst),
    }
}

func (rl *RateLimitMiddleware) Middleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if !rl.limiter.Allow() {
            w.Header().Set("Retry-After", "1")
            http.Error(w, "rate limit exceeded", http.StatusTooManyRequests)
            return
        }
        next.ServeHTTP(w, r)
    })
}

// ── PER-CLIENT RATE LIMITING (by IP) ─────────────────────────────
type ClientLimiter struct {
    mu       sync.Mutex
    limiters map[string]*rate.Limiter
    r        rate.Limit
    burst    int
}

func NewClientLimiter(r rate.Limit, burst int) *ClientLimiter {
    return &ClientLimiter{
        limiters: make(map[string]*rate.Limiter),
        r:        r,
        burst:    burst,
    }
}

func (cl *ClientLimiter) getLimiter(ip string) *rate.Limiter {
    cl.mu.Lock()
    defer cl.mu.Unlock()

    l, ok := cl.limiters[ip]
    if !ok {
        l = rate.NewLimiter(cl.r, cl.burst)
        cl.limiters[ip] = l
    }
    return l
}

func (cl *ClientLimiter) Middleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        ip := r.RemoteAddr
        if !cl.getLimiter(ip).Allow() {
            http.Error(w, "rate limit exceeded", http.StatusTooManyRequests)
            return
        }
        next.ServeHTTP(w, r)
    })
}

// ── RATE-LIMITED HTTP CLIENT (outbound) ───────────────────────────
type RateLimitedClient struct {
    client  *http.Client
    limiter *rate.Limiter
}

func NewRateLimitedClient(rps float64) *RateLimitedClient {
    return &RateLimitedClient{
        client:  &http.Client{Timeout: 10 * time.Second},
        limiter: rate.NewLimiter(rate.Limit(rps), int(rps)),
    }
}

func (c *RateLimitedClient) Get(ctx context.Context, url string) (*http.Response, error) {
    if err := c.limiter.Wait(ctx); err != nil {
        return nil, err
    }
    return c.client.Get(url)
}

// ── RESERVE (check delay without blocking) ────────────────────────
func checkDelay() {
    limiter := rate.NewLimiter(10, 10) // 10/sec

    r := limiter.Reserve()
    if !r.OK() {
        fmt.Println("limiter cannot grant tokens")
        return
    }
    delay := r.Delay()
    if delay > 0 {
        fmt.Printf("would need to wait %v\n", delay)
        r.Cancel() // don't actually consume the token
    } else {
        fmt.Println("proceed immediately")
    }
}

// ── FIXED WINDOW (simple alternative) ────────────────────────────
type FixedWindowLimiter struct {
    mu       sync.Mutex
    count    int
    limit    int
    window   time.Duration
    resetAt  time.Time
}

func NewFixedWindow(limit int, window time.Duration) *FixedWindowLimiter {
    return &FixedWindowLimiter{
        limit:   limit,
        window:  window,
        resetAt: time.Now().Add(window),
    }
}

func (fl *FixedWindowLimiter) Allow() bool {
    fl.mu.Lock()
    defer fl.mu.Unlock()

    if time.Now().After(fl.resetAt) {
        fl.count = 0
        fl.resetAt = time.Now().Add(fl.window)
    }

    if fl.count >= fl.limit {
        return false
    }
    fl.count++
    return true
}
```

## Common Pitfalls

```go
// ✗ Sharing one limiter across all clients
var globalLimiter = rate.NewLimiter(100, 100)
// One fast client exhausts the limit for all others

// ✓ Per-client limiters with cleanup for inactive clients
// (see ClientLimiter above — also add a cleanup goroutine for old entries)

// ✗ Not handling context cancellation in Wait
limiter.Wait(context.Background()) // ignores deadline/cancel

// ✓ Always pass the request context
limiter.Wait(r.Context()) // returns error when client disconnects

// ✗ rate.Every creates a Limit, not a duration
rate.NewLimiter(time.Second, 10) // WRONG — time.Duration as rate.Limit

// ✓
rate.NewLimiter(rate.Every(time.Second), 10) // 1 per second, burst 10
rate.NewLimiter(10, 100)                      // 10 per second, burst 100
```

## Interview Questions

1. **What is the difference between the token bucket and leaky bucket algorithms?**
   → Token bucket (used by `golang.org/x/time/rate`): tokens accumulate up to a burst limit, allowing short bursts above the average rate. Leaky bucket: processes requests at a constant rate regardless of burstiness — requests queue up and drain steadily. Token bucket is better for APIs that want to allow burst traffic; leaky bucket gives smoother output.

2. **How do you implement per-user rate limiting in a Go HTTP server?**
   → Maintain a map of `string → *rate.Limiter` keyed by user ID or IP. Protect the map with a `sync.Mutex`. On each request, retrieve (or create) the user's limiter and call `Allow()`. Add a background goroutine that periodically evicts limiters for users inactive for more than a few minutes to prevent unbounded memory growth.
