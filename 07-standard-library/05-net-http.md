# net/http Package

> Go's built-in HTTP server is production-ready — no framework required for basic use.

## What
`net/http` provides both an HTTP client and server. The server is high-performance, handles each request in a goroutine, and the `Handler` interface makes middleware composition natural. The client supports all HTTP methods, custom headers, timeouts, and transport control.

## Why It Matters
Go's HTTP server powers major production systems (Docker, Kubernetes, Cloudflare). Understanding the `Handler` interface, middleware chaining, and client configuration is essential for any Go web developer.

## Key Concepts
- `http.Handler` interface: `ServeHTTP(ResponseWriter, *Request)`
- `http.HandlerFunc` — adapter to use a plain function as a Handler
- `http.ServeMux` — default request router (improved in Go 1.22)
- `http.ResponseWriter` — write status code, headers, body
- `http.Request` — URL, method, headers, body, context
- **Always** set server timeouts — default server has none
- `http.Client` — configure with `Transport`, timeouts
- Middleware = function wrapping a `Handler`

## Code Examples

```go
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "log"
    "net/http"
    "time"
)

// ── HANDLER INTERFACE ─────────────────────────────────────────────
type helloHandler struct {
    message string
}

func (h *helloHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, h.message)
}

// ── HANDLER FUNCTION ──────────────────────────────────────────────
func indexHandler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "Hello, World!")
}

// ── JSON RESPONSE HELPER ──────────────────────────────────────────
func writeJSON(w http.ResponseWriter, status int, data any) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(data)
}

// ── USER HANDLER ──────────────────────────────────────────────────
type User struct {
    ID   int    `json:"id"`
    Name string `json:"name"`
}

func usersHandler(w http.ResponseWriter, r *http.Request) {
    switch r.Method {
    case http.MethodGet:
        users := []User{{1, "Alice"}, {2, "Bob"}}
        writeJSON(w, http.StatusOK, users)

    case http.MethodPost:
        var u User
        if err := json.NewDecoder(r.Body).Decode(&u); err != nil {
            http.Error(w, "invalid JSON", http.StatusBadRequest)
            return
        }
        u.ID = 3 // assign new ID
        writeJSON(w, http.StatusCreated, u)

    default:
        http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
    }
}

// ── MIDDLEWARE ────────────────────────────────────────────────────
func logging(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
    })
}

func auth(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        token := r.Header.Get("Authorization")
        if token != "Bearer secret" {
            http.Error(w, "unauthorized", http.StatusUnauthorized)
            return
        }
        next.ServeHTTP(w, r)
    })
}

// Middleware chain helper
func chain(h http.Handler, middlewares ...func(http.Handler) http.Handler) http.Handler {
    for i := len(middlewares) - 1; i >= 0; i-- {
        h = middlewares[i](h)
    }
    return h
}

// ── SERVER SETUP ──────────────────────────────────────────────────
func startServer() {
    mux := http.NewServeMux()

    // Go 1.22+: method + path pattern routing
    mux.HandleFunc("GET /", indexHandler)
    mux.HandleFunc("GET /users", usersHandler)
    mux.HandleFunc("POST /users", usersHandler)

    // Apply middleware
    protected := chain(
        http.HandlerFunc(usersHandler),
        logging,
        auth,
    )
    mux.Handle("GET /admin/users", protected)

    // Static files
    mux.Handle("/static/", http.StripPrefix("/static/", http.FileServer(http.Dir("./static"))))

    // Production-ready server — ALWAYS set timeouts
    server := &http.Server{
        Addr:         ":8080",
        Handler:      mux,
        ReadTimeout:  5 * time.Second,
        WriteTimeout: 10 * time.Second,
        IdleTimeout:  120 * time.Second,
    }

    log.Println("server starting on :8080")
    if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
        log.Fatal("server error:", err)
    }
}

// ── GRACEFUL SHUTDOWN ──────────────────────────────────────────────
func startWithShutdown() {
    mux := http.NewServeMux()
    mux.HandleFunc("/", indexHandler)

    server := &http.Server{Addr: ":8080", Handler: mux}

    go func() {
        if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            log.Fatal(err)
        }
    }()

    // Wait for interrupt signal
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    if err := server.Shutdown(ctx); err != nil {
        log.Fatal("shutdown error:", err)
    }
    log.Println("server stopped gracefully")
}

// ── HTTP CLIENT ───────────────────────────────────────────────────
func httpClientDemo() {
    // Always configure timeouts
    client := &http.Client{
        Timeout: 10 * time.Second,
    }

    // GET
    resp, err := client.Get("https://api.example.com/users")
    if err != nil {
        log.Fatal(err)
    }
    defer resp.Body.Close() // ALWAYS close body

    if resp.StatusCode != http.StatusOK {
        log.Fatalf("unexpected status: %d", resp.StatusCode)
    }

    var users []User
    json.NewDecoder(resp.Body).Decode(&users)

    // POST with JSON body
    body, _ := json.Marshal(User{Name: "Alice"})
    req, _ := http.NewRequestWithContext(
        context.Background(),
        http.MethodPost,
        "https://api.example.com/users",
        bytes.NewReader(body),
    )
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("Authorization", "Bearer token")

    resp2, err := client.Do(req)
    if err != nil {
        log.Fatal(err)
    }
    defer resp2.Body.Close()
    fmt.Println("created, status:", resp2.StatusCode)
}

func main() {
    // startServer()
    // startWithShutdown()
    httpClientDemo()
}
```

**Reading request data:**
```go
func handler(w http.ResponseWriter, r *http.Request) {
    // URL path
    r.URL.Path        // "/users/42"

    // Query params
    id := r.URL.Query().Get("id")       // ?id=42
    page := r.URL.Query().Get("page")   // ?page=1

    // Path values (Go 1.22+)
    // mux.HandleFunc("/users/{id}", ...)
    id2 := r.PathValue("id")

    // Headers
    ct := r.Header.Get("Content-Type")
    auth := r.Header.Get("Authorization")

    // Form data
    r.ParseForm()
    name := r.FormValue("name")

    // Context
    ctx := r.Context()
    _ = ctx, id, id2, page, ct, auth, name
}
```

## Common Pitfalls

- **No server timeouts** — default `http.Server` has no timeouts; slow clients hold connections forever, exhausting goroutines
- **Not closing response body** — `defer resp.Body.Close()` is required; failing to do so leaks connections
- **Default client for production** — `http.Get` uses `http.DefaultClient` which has no timeout; always use a configured `http.Client`
- **Writing header after body** — calling `w.WriteHeader(code)` after `w.Write(...)` is a no-op; set headers first, then write body
- **Calling `w.WriteHeader` twice** — second call is ignored; Go logs a warning

## Interview Questions

1. **What is the `http.Handler` interface and how does middleware use it?**
   → `http.Handler` has one method: `ServeHTTP(ResponseWriter, *Request)`. Middleware is a function that takes a `Handler` and returns a `Handler` — it wraps the inner handler to add behavior (logging, auth, etc.) before or after calling `next.ServeHTTP`.

2. **Why should you always set timeouts on `http.Server`?**
   → Without timeouts, a slow or malicious client holds a goroutine and connection open indefinitely. Under load, this exhausts goroutines and file descriptors. Set `ReadTimeout`, `WriteTimeout`, and `IdleTimeout` for production servers.

3. **What does `defer resp.Body.Close()` do and why is it required?**
   → The response body is a network connection. Closing it returns the connection to the pool (if keep-alive is enabled) and releases the associated resources. Not closing it leaks connections and eventually exhausts the connection pool.

4. **How do you handle path parameters in Go 1.22?**
   → In Go 1.22, `http.ServeMux` supports `{param}` placeholders in patterns: `mux.HandleFunc("/users/{id}", handler)`. Retrieve with `r.PathValue("id")`. Before 1.22, you had to parse `r.URL.Path` manually or use a third-party router.
