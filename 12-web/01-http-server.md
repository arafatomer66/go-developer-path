# HTTP Server

> A production-ready Go HTTP server in under 50 lines.

## What
Go's `net/http` package provides a full HTTP/1.1 and HTTP/2 server. Each request is handled in its own goroutine automatically. A production server needs timeouts, graceful shutdown, and proper error handling.

## Code Examples

```go
package main

import (
    "context"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
)

func main() {
    mux := http.NewServeMux()

    // Routes (Go 1.22+ syntax: method + path)
    mux.HandleFunc("GET /health", healthHandler)
    mux.HandleFunc("GET /users", listUsers)
    mux.HandleFunc("POST /users", createUser)
    mux.HandleFunc("GET /users/{id}", getUser)  // path parameter

    // ALWAYS set timeouts — default server has none
    server := &http.Server{
        Addr:              ":8080",
        Handler:           mux,
        ReadTimeout:       5 * time.Second,   // time to read request headers + body
        ReadHeaderTimeout: 2 * time.Second,   // time to read request headers only
        WriteTimeout:      10 * time.Second,  // time to write response
        IdleTimeout:       120 * time.Second, // keep-alive connection idle timeout
        MaxHeaderBytes:    1 << 20,           // 1MB max header size
    }

    // Start server in goroutine
    go func() {
        log.Printf("server listening on %s", server.Addr)
        if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            log.Fatalf("server error: %v", err)
        }
    }()

    // ── GRACEFUL SHUTDOWN ─────────────────────────────────────────
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit // block until signal

    log.Println("shutting down server...")
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    if err := server.Shutdown(ctx); err != nil {
        log.Fatalf("forced shutdown: %v", err)
    }
    log.Println("server stopped")
}

func healthHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    w.Write([]byte(`{"status":"ok"}`))
}

func listUsers(w http.ResponseWriter, r *http.Request) {
    // query params: ?page=1&limit=20
    page := r.URL.Query().Get("page")
    limit := r.URL.Query().Get("limit")
    _ = page; _ = limit
    w.Write([]byte(`[]`))
}

func createUser(w http.ResponseWriter, r *http.Request) {
    // decode body, validate, create
    w.WriteHeader(http.StatusCreated)
}

func getUser(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id") // Go 1.22+
    _ = id
    w.Write([]byte(`{"id":"` + id + `"}`))
}
```

**HTTPS / TLS:**
```go
server := &http.Server{Addr: ":443", Handler: mux}

// Auto TLS with Let's Encrypt:
// import "golang.org/x/crypto/acme/autocert"
// m := &autocert.Manager{Domains: []string{"example.com"}, Email: "admin@example.com"}
// server.TLSConfig = m.TLSConfig()
// server.ListenAndServeTLS("", "") // cert from autocert

// Manual TLS:
server.ListenAndServeTLS("cert.pem", "key.pem")
```

## Interview Questions

1. **What server timeouts should you set and why?**
   → `ReadTimeout` (prevent slow request body attacks), `WriteTimeout` (prevent goroutine holding connection too long), `IdleTimeout` (close keep-alive connections that aren't being used). Without them, a slow client can hold a goroutine indefinitely.

2. **How does graceful shutdown work in Go?**
   → `server.Shutdown(ctx)` stops accepting new connections, then waits for active requests to complete (up to the context deadline). In-flight requests finish; the server returns `http.ErrServerClosed` from `ListenAndServe`. This avoids dropping active requests on restart.
