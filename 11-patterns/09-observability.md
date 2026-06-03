# Observability — Metrics, Health Checks & Tracing

> Instrument your Go services so you can see what's happening in production.

## What
Observability = metrics (what happened), logs (why it happened), traces (where it happened). This file covers Prometheus metrics, health endpoints, and OpenTelemetry tracing basics.

## Why It Matters
Without observability, production issues are invisible. Health checks enable zero-downtime deployments. Prometheus metrics give you SLO dashboards and alerting. Traces let you debug slow requests across microservices.

## Code Examples

```go
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "net/http"
    "time"

    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promhttp"
    "github.com/prometheus/client_golang/prometheus/promauto"
)

// ── HEALTH CHECK ENDPOINT ─────────────────────────────────────────
type HealthStatus struct {
    Status    string            `json:"status"` // "ok" | "degraded" | "down"
    Version   string            `json:"version"`
    Timestamp string            `json:"timestamp"`
    Checks    map[string]string `json:"checks"`
}

type HealthChecker struct {
    checks map[string]func(ctx context.Context) error
    version string
}

func NewHealthChecker(version string) *HealthChecker {
    return &HealthChecker{
        checks:  make(map[string]func(ctx context.Context) error),
        version: version,
    }
}

func (h *HealthChecker) Add(name string, check func(ctx context.Context) error) {
    h.checks[name] = check
}

func (h *HealthChecker) Handler() http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        ctx, cancel := context.WithTimeout(r.Context(), 5*time.Second)
        defer cancel()

        status := HealthStatus{
            Status:    "ok",
            Version:   h.version,
            Timestamp: time.Now().UTC().Format(time.RFC3339),
            Checks:    make(map[string]string),
        }

        for name, check := range h.checks {
            if err := check(ctx); err != nil {
                status.Checks[name] = "fail: " + err.Error()
                status.Status = "degraded"
            } else {
                status.Checks[name] = "ok"
            }
        }

        code := http.StatusOK
        if status.Status != "ok" {
            code = http.StatusServiceUnavailable
        }

        w.Header().Set("Content-Type", "application/json")
        w.WriteHeader(code)
        json.NewEncoder(w).Encode(status)
    }
}

// ── LIVENESS vs READINESS ─────────────────────────────────────────
// Liveness: is the app alive? (if fails: restart the pod)
// Readiness: can it accept traffic? (if fails: remove from load balancer)

func livenessHandler(w http.ResponseWriter, r *http.Request) {
    // Simple — just confirm the process is running
    w.WriteHeader(http.StatusOK)
    fmt.Fpprint(w, "ok")
}

func readinessHandler(db interface{ PingContext(context.Context) error }) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)
        defer cancel()

        if err := db.PingContext(ctx); err != nil {
            http.Error(w, "db not ready", http.StatusServiceUnavailable)
            return
        }
        w.WriteHeader(http.StatusOK)
    }
}

// ── PROMETHEUS METRICS ────────────────────────────────────────────
var (
    httpRequests = promauto.NewCounterVec(
        prometheus.CounterOpts{
            Name: "http_requests_total",
            Help: "Total HTTP requests by method, path, and status",
        },
        []string{"method", "path", "status"},
    )

    httpDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "http_request_duration_seconds",
            Help:    "HTTP request duration in seconds",
            Buckets: prometheus.DefBuckets, // .005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10
        },
        []string{"method", "path"},
    )

    activeConnections = promauto.NewGauge(prometheus.GaugeOpts{
        Name: "http_active_connections",
        Help: "Current number of active HTTP connections",
    })

    dbPoolSize = promauto.NewGauge(prometheus.GaugeOpts{
        Name: "db_pool_open_connections",
        Help: "Number of open DB connections in pool",
    })

    // Business metrics
    ordersCreated = promauto.NewCounter(prometheus.CounterOpts{
        Name: "orders_created_total",
        Help: "Total orders created",
    })
)

// ── METRICS MIDDLEWARE ────────────────────────────────────────────
type responseWriter struct {
    http.ResponseWriter
    status int
}

func (rw *responseWriter) WriteHeader(code int) {
    rw.status = code
    rw.ResponseWriter.WriteHeader(code)
}

func MetricsMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        activeConnections.Inc()
        defer activeConnections.Dec()

        wrapped := &responseWriter{ResponseWriter: w, status: http.StatusOK}
        next.ServeHTTP(wrapped, r)

        duration := time.Since(start).Seconds()
        status := fmt.Sprintf("%d", wrapped.status)

        httpRequests.WithLabelValues(r.Method, r.URL.Path, status).Inc()
        httpDuration.WithLabelValues(r.Method, r.URL.Path).Observe(duration)
    })
}

// ── EXPVAR (built-in metrics, no deps) ───────────────────────────
/*
import "expvar"
// Auto-registered at /debug/vars

var (
    requestsTotal = expvar.NewInt("requests_total")
    activeConns   = expvar.NewInt("active_connections")
    cacheHitRate  = expvar.NewFloat("cache_hit_rate")
)

// In handler:
requestsTotal.Add(1)
*/

// ── WIRING IT ALL TOGETHER ────────────────────────────────────────
func setupServer() *http.ServeMux {
    health := NewHealthChecker("v1.2.3")
    // health.Add("database", func(ctx context.Context) error {
    //     return db.PingContext(ctx)
    // })
    // health.Add("redis", func(ctx context.Context) error {
    //     return redis.Ping(ctx).Err()
    // })

    mux := http.NewServeMux()

    // Public endpoints
    mux.Handle("/", MetricsMiddleware(http.DefaultServeMux))

    // Observability endpoints (separate port in production)
    mux.HandleFunc("/healthz", livenessHandler)    // liveness
    mux.HandleFunc("/readyz", health.Handler())     // readiness
    mux.Handle("/metrics", promhttp.Handler())      // prometheus scrape

    return mux
}
```

## Common Pitfalls

```go
// ✗ High-cardinality labels — one time series per unique value
httpRequests.WithLabelValues(r.Method, r.URL.Path, userID).Inc()
// URL paths + user IDs = millions of time series → OOM in Prometheus

// ✓ Use route patterns, not raw paths or user IDs
httpRequests.WithLabelValues(r.Method, "/api/users/{id}", status).Inc()

// ✗ Not registering metrics with a custom registry (test conflicts)
prometheus.MustRegister(myCounter) // panics in tests if registered twice

// ✓ Use promauto for package-level registration, or custom registries in tests
reg := prometheus.NewRegistry()
counter := prometheus.NewCounter(...)
reg.MustRegister(counter)

// ✗ Sharing /metrics and /health on the same port as the app
// Security risk: metrics may expose internal info

// ✓ Expose on a separate internal port (e.g., :9090 for metrics)
go http.ListenAndServe(":9090", promhttp.Handler())
```

## Interview Questions

1. **What is the difference between liveness and readiness probes in Kubernetes?**
   → Liveness: is the process alive? If it fails, Kubernetes restarts the pod. Readiness: can the pod serve traffic? If it fails, Kubernetes removes the pod from the service's endpoints but does NOT restart it. Use liveness for detecting deadlocks/crashes; use readiness for checking dependencies (DB, cache) during startup or when the service is temporarily overloaded.

2. **Why is high-cardinality a problem with Prometheus labels?**
   → Each unique combination of label values creates a separate time series in Prometheus memory. Using a user ID, IP address, or raw URL path as a label can create millions of time series, consuming gigabytes of RAM and crashing Prometheus. Keep label cardinality bounded: HTTP method (7 values), status code class (5 values), route pattern (dozens) are fine. User IDs, request IDs, session tokens are not.
