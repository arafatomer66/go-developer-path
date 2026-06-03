# GC Tuning

> Go's garbage collector is excellent — but sometimes you need to tune it.

## What
Go uses a tricolor mark-and-sweep concurrent GC. It runs concurrently with your program, stopping the world briefly for marking. The `GOGC` environment variable controls GC aggressiveness; `GOMEMLIMIT` (Go 1.19+) sets a hard memory cap.

## Why It Matters
For latency-sensitive services, GC pauses (even the brief STW phases) add tail latency. For memory-constrained environments, GC must collect more aggressively. Understanding these levers lets you tune for your workload.

## Key Concepts
- `GOGC` (default 100) — trigger GC when heap grows by GOGC% since last collection
- `GOGC=off` — disable GC (use only for batch jobs)
- `GOMEMLIMIT` (Go 1.19+) — hard memory limit; GC runs more aggressively near limit
- `runtime.GC()` — trigger GC manually (rarely needed)
- `runtime/debug.SetGCPercent(n)` — set GOGC programmatically
- `runtime/debug.SetMemoryLimit(n)` — set GOMEMLIMIT programmatically
- Reducing allocations is always better than tuning GC

## Code Examples

```go
package main

import (
    "fmt"
    "runtime"
    "runtime/debug"
)

func main() {
    // ── READ GC STATS ─────────────────────────────────────────────
    var stats runtime.MemStats
    runtime.ReadMemStats(&stats)

    fmt.Printf("Alloc: %d KB\n", stats.Alloc/1024)
    fmt.Printf("TotalAlloc: %d KB\n", stats.TotalAlloc/1024)
    fmt.Printf("Sys: %d KB\n", stats.Sys/1024)
    fmt.Printf("NumGC: %d\n", stats.NumGC)
    fmt.Printf("PauseTotal: %v\n", stats.PauseTotalNs)
    fmt.Printf("LastGCPause: %v ns\n", stats.PauseNs[(stats.NumGC+255)%256])
    fmt.Printf("HeapObjects: %d\n", stats.HeapObjects)
    fmt.Printf("HeapReleased: %d KB\n", stats.HeapReleased/1024)

    // ── SET GOGC PROGRAMMATICALLY ──────────────────────────────────
    prev := debug.SetGCPercent(200) // GC when heap doubles
    fmt.Printf("Previous GOGC: %d\n", prev)

    // Restore
    debug.SetGCPercent(prev)

    // ── SET MEMORY LIMIT (Go 1.19+) ────────────────────────────────
    // Limit total memory to 512MB
    debug.SetMemoryLimit(512 << 20)
    // GC will run more aggressively as this limit is approached
    // Set to math.MaxInt64 to remove limit:
    // debug.SetMemoryLimit(math.MaxInt64)

    // ── MANUAL GC (rarely useful) ──────────────────────────────────
    before := &runtime.MemStats{}
    runtime.ReadMemStats(before)

    // ... allocate lots of stuff ...
    data := make([][]byte, 10000)
    for i := range data {
        data[i] = make([]byte, 1024)
    }
    data = nil // allow GC

    runtime.GC() // force collection

    after := &runtime.MemStats{}
    runtime.ReadMemStats(after)
    fmt.Printf("GC freed: %d KB\n", (before.Alloc-after.Alloc)/1024)

    // ── FINALIZERS (avoid — use defer instead) ─────────────────────
    // runtime.SetFinalizer(obj, func(obj *T) { ... })
    // Finalizers run after GC — non-deterministic timing
    // Better: use defer and explicit cleanup

    // ── GC TRACE ──────────────────────────────────────────────────
    // GODEBUG=gctrace=1 go run main.go
    // Output: gc N @Xs N%: N+N+N ms clock, N+N/N/N+N ms cpu, N->N->N MB, N MB goal, N P
}
```

**Environment variable tuning:**
```bash
# Default — GC when live heap doubles (100% growth)
GOGC=100 ./server

# Less frequent GC — uses more memory, less CPU
GOGC=400 ./server

# More frequent GC — less memory, more CPU/latency
GOGC=50 ./server

# Disable GC — for batch jobs that allocate heavily and exit
GOGC=off ./batch-job

# Hard memory limit (Go 1.19+) — GC aggressively before hitting limit
GOMEMLIMIT=512MiB ./server

# Both together — recommended for production
GOGC=off GOMEMLIMIT=512MiB ./server
# With GOMEMLIMIT set, GOGC=off is safe — GC is triggered by memory limit

# Trace GC activity
GODEBUG=gctrace=1 ./server
# gc 1 @0.007s 3%: 0.012+0.26+0.003 ms clock, ...
# Fields: gc num @elapsed %gctime: wallclock cpu, heap-before->live->after MB
```

**Recommended production strategy:**
```bash
# 1. Profile first (heap profile)
go tool pprof http://localhost:6060/debug/pprof/heap

# 2. Reduce allocations (primary approach)
# See: slice-string-opts.md

# 3. Set GOMEMLIMIT to your container's memory limit - 10%
# Container: 1GB → GOMEMLIMIT=900MiB
GOMEMLIMIT=900MiB ./server

# 4. Optionally raise GOGC if you have spare memory
GOGC=400 GOMEMLIMIT=900MiB ./server

# 5. Monitor with runtime/metrics (Go 1.16+)
```

**Monitoring GC with runtime/metrics:**
```go
import "runtime/metrics"

samples := []metrics.Sample{
    {Name: "/gc/cycles/total:gc-cycles"},
    {Name: "/memory/classes/heap/objects:bytes"},
    {Name: "/sched/latencies:seconds"},
}
metrics.Read(samples)
for _, s := range samples {
    fmt.Printf("%s: %v\n", s.Name, s.Value)
}
```

## Common Pitfalls

- **Setting `GOGC=off` without `GOMEMLIMIT`** — memory grows unbounded; only safe for batch jobs that exit
- **Manual `runtime.GC()` in request handlers** — blocks all goroutines; never call in hot paths
- **Ignoring allocation reduction** — GC tuning is a last resort; reducing allocations always wins
- **Setting `GOMEMLIMIT` too low** — GC spins continuously; set it 10-20% below your container limit

## Interview Questions

1. **What does `GOGC=100` mean?**
   → GC triggers when the heap grows by 100% (doubles) since the last collection. `GOGC=200` means 200% growth (triples) before GC — less frequent GC, more memory use. `GOGC=50` means 50% growth — more frequent GC, less memory.

2. **What is `GOMEMLIMIT` and when should you use it?**
   → A hard limit on the total memory Go can use. When approaching the limit, GC runs more aggressively. Set it for containerized services where OOM kills are worse than GC overhead. Best practice: `GOMEMLIMIT = container_memory_limit * 0.9`.

3. **What is a GC pause and how does Go minimize it?**
   → A GC pause (Stop The World) is when all goroutines are paused so the GC can safely mark live objects. Go's concurrent GC minimizes STW to two brief phases (mark setup and termination). The majority of marking happens concurrently while your program runs. Modern Go GC pauses are typically under 1ms.
