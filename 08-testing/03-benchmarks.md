# Benchmarks

> Measure before you optimize. Go's built-in benchmarking is the right tool.

## What
Benchmarks use `testing.B` and run the code under test `b.N` times, where N is tuned by the framework to give statistically meaningful results. They live in `_test.go` files alongside unit tests.

## Why It Matters
Premature optimization wastes time. Benchmarks give you data to justify optimizations and verify that changes actually improved performance. Combined with profiling, they pinpoint bottlenecks.

## Key Concepts
- Benchmark function: `func BenchmarkXxx(b *testing.B)`
- `for i := 0; i < b.N; i++` — run N times; framework finds the right N
- `b.ResetTimer()` — exclude setup time from measurement
- `b.StopTimer()` / `b.StartTimer()` — pause timing during expensive setup
- `b.ReportAllocs()` — show allocation count per operation
- `b.ReportMetric(n, unit)` — report custom metrics
- `b.RunParallel(fn)` — benchmark concurrent code
- Run: `go test -bench=. -benchmem`

## Code Examples

```go
package strings_test

import (
    "bytes"
    "fmt"
    "strings"
    "testing"
)

// ── FUNCTIONS TO BENCHMARK ─────────────────────────────────────────
func ConcatPlus(n int) string {
    s := ""
    for i := 0; i < n; i++ {
        s += fmt.Sprintf("item%d", i)
    }
    return s
}

func ConcatBuilder(n int) string {
    var b strings.Builder
    for i := 0; i < n; i++ {
        fmt.Fprintf(&b, "item%d", i)
    }
    return b.String()
}

func ConcatBuffer(n int) string {
    var b bytes.Buffer
    for i := 0; i < n; i++ {
        fmt.Fprintf(&b, "item%d", i)
    }
    return b.String()
}

// ── BASIC BENCHMARK ───────────────────────────────────────────────
func BenchmarkConcatPlus(b *testing.B) {
    for i := 0; i < b.N; i++ {
        ConcatPlus(100)
    }
}

func BenchmarkConcatBuilder(b *testing.B) {
    for i := 0; i < b.N; i++ {
        ConcatBuilder(100)
    }
}

func BenchmarkConcatBuffer(b *testing.B) {
    for i := 0; i < b.N; i++ {
        ConcatBuffer(100)
    }
}

// ── WITH ALLOCATION REPORTING ─────────────────────────────────────
func BenchmarkMapLookup(b *testing.B) {
    m := map[string]int{"key": 42}
    b.ReportAllocs() // show allocs/op even without -benchmem

    b.ResetTimer() // don't count map setup time
    for i := 0; i < b.N; i++ {
        _ = m["key"]
    }
}

// ── BENCHMARK SUBTESTS ────────────────────────────────────────────
func BenchmarkConcat(b *testing.B) {
    sizes := []int{10, 100, 1000}

    for _, n := range sizes {
        n := n
        b.Run(fmt.Sprintf("n=%d/plus", n), func(b *testing.B) {
            for i := 0; i < b.N; i++ {
                ConcatPlus(n)
            }
        })
        b.Run(fmt.Sprintf("n=%d/builder", n), func(b *testing.B) {
            for i := 0; i < b.N; i++ {
                ConcatBuilder(n)
            }
        })
    }
}

// ── SETUP EXCLUDED FROM TIMING ────────────────────────────────────
func BenchmarkWithSetup(b *testing.B) {
    // Setup — not timed
    data := make([]int, 10000)
    for i := range data {
        data[i] = i
    }

    b.ResetTimer() // start timing from here
    for i := 0; i < b.N; i++ {
        sum := 0
        for _, v := range data {
            sum += v
        }
        _ = sum
    }
}

// ── STOP/START TIMER FOR COMPLEX SETUP ────────────────────────────
func BenchmarkWithPerIterationSetup(b *testing.B) {
    for i := 0; i < b.N; i++ {
        b.StopTimer()
        data := generateData() // don't time this
        b.StartTimer()

        process(data) // only time this
    }
}

func generateData() []int { return make([]int, 1000) }
func process(data []int) int {
    sum := 0
    for _, v := range data { sum += v }
    return sum
}

// ── PARALLEL BENCHMARK ────────────────────────────────────────────
func BenchmarkParallel(b *testing.B) {
    m := sync.Map{}
    m.Store("key", 42)

    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            m.Load("key")
        }
    })
}

// ── CUSTOM METRIC ─────────────────────────────────────────────────
func BenchmarkThroughput(b *testing.B) {
    data := make([]byte, 1<<20) // 1MB
    b.SetBytes(int64(len(data)))
    b.ResetTimer()

    for i := 0; i < b.N; i++ {
        _ = process([]int{len(data)})
    }
    // Reports MB/s automatically
}
```

**Running benchmarks:**
```bash
go test -bench=.                     # all benchmarks
go test -bench=BenchmarkConcat       # specific benchmark
go test -bench=. -benchmem           # with memory stats
go test -bench=. -benchtime=5s       # run for 5 seconds
go test -bench=. -count=5            # run 5 times for stability
go test -bench=. -cpu=1,2,4,8        # test with different GOMAXPROCS

# Compare with benchstat tool
go test -bench=. -count=5 > old.txt
# make changes
go test -bench=. -count=5 > new.txt
benchstat old.txt new.txt
```

**Reading benchmark output:**
```
BenchmarkConcatPlus-8       10000    120543 ns/op    85312 B/op    1001 allocs/op
BenchmarkConcatBuilder-8    50000     28234 ns/op    16384 B/op       8 allocs/op
```
- `-8` — GOMAXPROCS=8
- `10000` — ran 10000 iterations
- `120543 ns/op` — nanoseconds per operation
- `85312 B/op` — bytes allocated per operation
- `1001 allocs/op` — number of allocations per operation

## Common Pitfalls

- **Compiler optimizing away the result** — assign to a package-level `var result T` to prevent the compiler from eliminating your code as dead
- **Not resetting timer** — expensive setup inflates the timing; always `b.ResetTimer()` after setup
- **Benchmarking with `i < b.N` incorrectly** — the outer loop must be exactly `for i := 0; i < b.N; i++` — the framework needs to control N
- **Small input sizes** — benchmark with realistic data sizes; `n=10` often shows different behavior than `n=10000`

## Interview Questions

1. **What is `b.N` in a Go benchmark?**
   → The framework sets `b.N` to the number of iterations it wants the benchmark to run. It starts small and increases until the benchmark runs long enough to get stable measurements. Your code inside the benchmark loop must run exactly `b.N` times.

2. **How do you exclude setup time from a benchmark?**
   → Call `b.ResetTimer()` after setup — it resets the elapsed time and allocation counters. For per-iteration setup that's expensive, use `b.StopTimer()` / `b.StartTimer()` around it.

3. **What does `-benchmem` show?**
   → Memory allocation stats: bytes allocated per operation (`B/op`) and number of allocations per operation (`allocs/op`). Reducing allocations often has a bigger impact than reducing CPU time, since allocations trigger GC.
