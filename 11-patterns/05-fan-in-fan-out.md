# Fan-Out / Fan-In Pattern

> Distribute work across goroutines, then merge results back into one channel.

## What
**Fan-out**: distribute items from one channel to multiple goroutines. **Fan-in**: merge results from multiple channels into one. Together they parallelize independent work while keeping the consumer simple.

## Code Examples

```go
package main

import (
    "context"
    "fmt"
    "sync"
    "time"
)

// ── FAN-OUT ───────────────────────────────────────────────────────
// One input, N workers all reading from it (channel distributes naturally)
func fanOut(ctx context.Context, in <-chan int, numWorkers int) []<-chan int {
    channels := make([]<-chan int, numWorkers)
    for i := 0; i < numWorkers; i++ {
        channels[i] = worker(ctx, in, i)
    }
    return channels
}

func worker(ctx context.Context, jobs <-chan int, id int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for job := range jobs {
            select {
            case out <- job * job: // expensive computation
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

// ── FAN-IN ────────────────────────────────────────────────────────
// Merge N channels into one
func fanIn(ctx context.Context, channels ...<-chan int) <-chan int {
    out := make(chan int)
    var wg sync.WaitGroup

    output := func(c <-chan int) {
        defer wg.Done()
        for v := range c {
            select {
            case out <- v:
            case <-ctx.Done():
                return
            }
        }
    }

    wg.Add(len(channels))
    for _, c := range channels {
        go output(c)
    }

    go func() {
        wg.Wait()
        close(out)
    }()

    return out
}

// ── COMPLETE EXAMPLE ──────────────────────────────────────────────
func slowFetch(ctx context.Context, id int) (string, error) {
    select {
    case <-time.After(100 * time.Millisecond):
        return fmt.Sprintf("result-%d", id), nil
    case <-ctx.Done():
        return "", ctx.Err()
    }
}

func parallelFetch(ctx context.Context, ids []int) []string {
    type result struct {
        idx int
        val string
    }
    results := make(chan result, len(ids))
    var wg sync.WaitGroup

    for i, id := range ids {
        wg.Add(1)
        go func(idx, id int) {
            defer wg.Done()
            val, _ := slowFetch(ctx, id)
            results <- result{idx: idx, val: val}
        }(i, id)
    }

    go func() { wg.Wait(); close(results) }()

    out := make([]string, len(ids))
    for r := range results {
        out[r.idx] = r.val // preserve order
    }
    return out
}

func main() {
    ctx := context.Background()

    // Feed jobs into a channel
    jobs := make(chan int, 10)
    go func() {
        defer close(jobs)
        for i := 0; i < 10; i++ {
            jobs <- i
        }
    }()

    // Fan-out: 3 workers processing from jobs
    workers := fanOut(ctx, jobs, 3)

    // Fan-in: merge worker outputs
    merged := fanIn(ctx, workers...)

    // Consume merged results
    for v := range merged {
        fmt.Println(v) // squares, out of order
    }

    // Parallel fetch
    ids := []int{1, 2, 3, 4, 5}
    start := time.Now()
    results := parallelFetch(ctx, ids)
    fmt.Printf("fetched %d items in %v\n", len(results), time.Since(start))
    // ~100ms instead of ~500ms (sequential)
}
```

## Interview Questions

1. **How does fan-out naturally distribute work in Go?**
   → Multiple goroutines all read from the same channel. Go's channel send/receive is synchronized — each item is received by exactly one goroutine. The channel itself acts as the distributor with natural load balancing (first available worker gets the next job).

2. **What is the fan-in pattern used for?**
   → Merging results from multiple concurrent producers (goroutines) into a single output channel. The consumer reads from one channel instead of coordinating multiple channels. Fan-in is the collector that allows a simple `for range` at the end.
