# Profiling with pprof

> Find where your program spends time and allocates memory — before optimizing.

## What
`pprof` is Go's built-in profiling tool. It collects CPU, memory, goroutine, and block profiles, then visualizes them as flamegraphs, call graphs, or text reports. Profile first — never optimize by intuition.

## Why It Matters
Profiling finds the actual bottleneck (usually one function consuming 80% of CPU or 90% of allocations). Without it, you optimize the wrong thing. With it, targeted optimizations can yield 10-100x improvements.

## Key Concepts
- **CPU profile**: where is time spent? (`go test -cpuprofile`)
- **Memory/heap profile**: what's allocating? (`go test -memprofile`)
- **Goroutine profile**: how many goroutines, where are they blocked?
- **Block profile**: where do goroutines block on sync operations?
- `net/http/pprof` — serve profiles over HTTP (for long-running servers)
- `go tool pprof` — interactive analysis tool
- `runtime/pprof` — programmatic profile collection

## Code Examples

**Method 1 — Test-driven profiling:**
```bash
# CPU profile while running benchmarks
go test -bench=BenchmarkMyFunc -cpuprofile=cpu.prof ./...
go tool pprof cpu.prof

# Memory profile
go test -bench=BenchmarkMyFunc -memprofile=mem.prof ./...
go tool pprof -alloc_space mem.prof  # total allocations
go tool pprof -inuse_space mem.prof  # live allocations

# Inside go tool pprof:
(pprof) top10          # top 10 functions by CPU/mem
(pprof) top10 -cum     # top 10 cumulative (including callees)
(pprof) list funcName  # annotated source for a function
(pprof) web            # open flamegraph in browser (requires graphviz)
(pprof) svg > flame.svg # export SVG flamegraph
```

**Method 2 — HTTP endpoint (for servers):**
```go
package main

import (
    "net/http"
    _ "net/http/pprof" // side effect: registers /debug/pprof/ routes
    "log"
)

func main() {
    // Your server
    go func() {
        log.Println(http.ListenAndServe(":6060", nil)) // pprof on separate port
    }()

    // ... your application server on :8080 ...
    http.ListenAndServe(":8080", yourRouter)
}
```

```bash
# Collect 30-second CPU profile from running server
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# Memory profile
go tool pprof http://localhost:6060/debug/pprof/heap

# Goroutine profile (what's every goroutine doing?)
go tool pprof http://localhost:6060/debug/pprof/goroutine

# Block profile (where are goroutines blocking?)
go tool pprof http://localhost:6060/debug/pprof/block

# Mutex contention
go tool pprof http://localhost:6060/debug/pprof/mutex

# View in browser
go tool pprof -http=:8081 http://localhost:6060/debug/pprof/profile?seconds=10
```

**Method 3 — Programmatic profiling:**
```go
package main

import (
    "os"
    "runtime/pprof"
    "runtime"
)

func main() {
    // CPU profile
    f, _ := os.Create("cpu.prof")
    defer f.Close()
    pprof.StartCPUProfile(f)
    defer pprof.StopCPUProfile()

    // ... run your code ...
    doWork()

    // Heap profile
    f2, _ := os.Create("mem.prof")
    defer f2.Close()
    runtime.GC()                        // get up-to-date stats
    pprof.WriteHeapProfile(f2)
}
```

**Reading the flamegraph:**
```
Each horizontal bar = a function
Width = % of time/memory spent in that function
Deeper = further down the call stack
Click to zoom in
```

**Profiling example output:**
```
(pprof) top5
      flat  flat%   sum%        cum   cum%
   800ms 40.00% 40.00%     1000ms 50.00%  myapp.processItem
   200ms 10.00% 50.00%      200ms 10.00%  runtime.mallocgc
   150ms  7.50% 57.50%      150ms  7.50%  encoding/json.Marshal
   100ms  5.00% 62.50%      100ms  5.00%  strings.Builder.WriteString
    80ms  4.00% 66.50%       80ms  4.00%  sync.(*Mutex).Lock
```

**Enable block and mutex profiling:**
```go
import "runtime"

func main() {
    runtime.SetBlockProfileRate(1)    // 1 = sample every block event
    runtime.SetMutexProfileFraction(5) // 1/5 of mutex events sampled
}
```

## Common Pitfalls

- **Profiling in test mode with -benchtime too short** — profiles need enough data; use `-benchtime=5s` for stable results
- **Optimizing before profiling** — always profile first; the bottleneck is rarely where you think
- **Forgetting to enable block/mutex profiling** — they're off by default and must be enabled programmatically
- **Profile from production traffic** — microbenchmark profiles may not reflect real workloads; profile with realistic data

## Interview Questions

1. **What types of profiles does Go's pprof support?**
   → CPU (where is time spent), heap/memory (what allocates), goroutine (what is each goroutine doing), block (where do goroutines block on sync operations), mutex (mutex contention), and thread create profiles.

2. **How do you profile a running Go server?**
   → Import `_ "net/http/pprof"` (side-effect import registers HTTP handlers) and serve on a port. Then `go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30` collects a 30-second CPU profile. Add `-http=:8081` to view in browser.

3. **What's the difference between `flat` and `cum` in pprof top output?**
   → `flat` is time spent directly in a function (excluding callees). `cum` (cumulative) includes time in all functions called by it. A function with low `flat` but high `cum` is a gateway — optimize its callees. High `flat` means the function itself is the bottleneck.
