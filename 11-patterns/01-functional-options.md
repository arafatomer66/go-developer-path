# Functional Options Pattern

> The cleanest way to build configurable APIs in Go.

## What
The functional options pattern (Rob Pike style) uses variadic functions to configure structs. Instead of a long parameter list or a separate config struct, you pass `WithXxx` functions that apply individual settings.

## Why It Matters
It gives callers a readable, self-documenting API, provides sensible defaults, makes all options truly optional, and is backward-compatible — you can add new options without breaking existing callers.

## Code Examples

```go
package server

import (
    "crypto/tls"
    "net/http"
    "time"
)

// ── CORE TYPES ────────────────────────────────────────────────────
type Server struct {
    host         string
    port         int
    timeout      time.Duration
    maxConns     int
    tlsConfig    *tls.Config
    readTimeout  time.Duration
    writeTimeout time.Duration
    logger       Logger
}

// Option is a function that configures a Server
type Option func(*Server)

// ── OPTION CONSTRUCTORS ───────────────────────────────────────────
func WithPort(port int) Option {
    return func(s *Server) {
        s.port = port
    }
}

func WithHost(host string) Option {
    return func(s *Server) {
        s.host = host
    }
}

func WithTimeout(d time.Duration) Option {
    return func(s *Server) {
        s.timeout = d
        s.readTimeout = d
        s.writeTimeout = d
    }
}

func WithMaxConnections(n int) Option {
    return func(s *Server) {
        s.maxConns = n
    }
}

func WithTLS(cert, key string) Option {
    return func(s *Server) {
        cfg, err := tls.LoadX509KeyPair(cert, key)
        if err != nil {
            panic(err) // or: store error, return later
        }
        s.tlsConfig = &tls.Config{Certificates: []tls.Certificate{cfg}}
    }
}

func WithLogger(l Logger) Option {
    return func(s *Server) {
        s.logger = l
    }
}

// ── CONSTRUCTOR WITH DEFAULTS ─────────────────────────────────────
func New(opts ...Option) *Server {
    s := &Server{
        host:         "localhost",
        port:         8080,
        timeout:      30 * time.Second,
        maxConns:     1000,
        readTimeout:  5 * time.Second,
        writeTimeout: 10 * time.Second,
        logger:       defaultLogger,
    }
    for _, opt := range opts {
        opt(s)
    }
    return s
}

func (s *Server) Start() *http.Server {
    addr := fmt.Sprintf("%s:%d", s.host, s.port)
    srv := &http.Server{
        Addr:         addr,
        ReadTimeout:  s.readTimeout,
        WriteTimeout: s.writeTimeout,
    }
    if s.tlsConfig != nil {
        srv.TLSConfig = s.tlsConfig
    }
    return srv
}

// ── USAGE ─────────────────────────────────────────────────────────
func main() {
    // Zero options — all defaults
    s1 := New()

    // Some options — only override what you need
    s2 := New(
        WithPort(9090),
        WithTimeout(60*time.Second),
        WithMaxConnections(5000),
    )

    // All options
    s3 := New(
        WithHost("0.0.0.0"),
        WithPort(443),
        WithTLS("cert.pem", "key.pem"),
        WithTimeout(30*time.Second),
        WithLogger(myLogger),
    )

    _, _, _ = s1, s2, s3
}
```

**Validation in options:**
```go
type config struct {
    retries  int
    timeout  time.Duration
    err      error // accumulate errors
}

type Option func(*config)

func WithRetries(n int) Option {
    return func(c *config) {
        if n < 0 {
            c.err = fmt.Errorf("retries must be >= 0, got %d", n)
            return
        }
        c.retries = n
    }
}

func New(opts ...Option) (*Client, error) {
    cfg := &config{retries: 3, timeout: 30 * time.Second}
    for _, opt := range opts {
        opt(cfg)
        if cfg.err != nil {
            return nil, cfg.err
        }
    }
    return &Client{cfg: cfg}, nil
}
```

## Common Pitfalls

- **Panicking in options** — prefer returning an error from `New()` using an error accumulation pattern
- **Options with side effects** — options should configure, not execute; save effects for `Start()`/`Build()`
- **Too many options** — if you have 20 options, consider grouping related ones into a config struct nested within

## Interview Questions

1. **Why use functional options instead of a config struct?**
   → Config structs require callers to create and populate the whole struct even for simple cases. Functional options provide self-documenting default values, allow partial configuration, and are backward-compatible — new options don't break existing callers since they're variadic.

2. **How is the functional options pattern backward-compatible?**
   → Since options are variadic (`...Option`), adding a new `WithXxx` function adds a new option without changing the function signature. Existing callers compile and work with the new default value for the new option.
