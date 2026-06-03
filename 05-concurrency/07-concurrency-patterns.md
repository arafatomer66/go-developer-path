# Concurrency Patterns

> The canonical patterns every Go developer needs for production concurrent code.

## What
Go's concurrency primitives (goroutines, channels, sync) combine into well-known patterns: worker pools, pipelines, fan-out/fan-in, semaphores, and more. These patterns solve common production problems elegantly.

## Why It Matters
Ad-hoc concurrency leads to goroutine leaks, races, and unpredictable behavior. These patterns are battle-tested, readable, and correct by construction. Knowing them is essential for production Go.

## Key Concepts
- **Worker Pool**: fixed goroutines process unlimited jobs — controls resource usage
- **Pipeline**: stages connected by channels — clean data transformation
- **Fan-out**: one input, many workers — parallelize independent work
- **Fan-in**: many inputs, one output — merge results
- **Semaphore**: limit concurrency — `make(chan struct{}, n)`
- **errgroup**: `golang.org/x/sync/errgroup` — WaitGroup + first error
- **singleflight**: coalesce duplicate calls — `golang.org/x/sync/singleflight`

## Code Examples

```go
package main

import (
    "context"
    "fmt"
    "sync"
    "time"

    "golang.org/x/sync/errgroup"
    "golang.org/x/sync/singleflight"
)

// ── WORKER POOL ───────────────────────────────────────────────────
type Job struct {
    ID   int
    Data string
}

type Result struct {
    JobID  int
    Output string
}

func workerPool(ctx context.Context, numWorkers int, jobs <-chan Job) <-chan Result {
    results := make(chan Result, numWorkers)

    var wg sync.WaitGroup
    for i := 0; i < numWorkers; i++ {
        wg.Add(1)
        go func(workerID int) {
            defer wg.Done()
            for {
                select {
                case job, ok := <-jobs:
                    if !ok {
                        return // channel closed
                    }
                    results <- Result{
                        JobID:  job.ID,
                        Output: fmt.Sprintf("worker%d processed %s", workerID, job.Data),
                    }
                case <-ctx.Done():
                    return
                }
            }
        }(i)
    }

    // Close results when all workers done
    go func() {
        wg.Wait()
        close(results)
    }()

    return results
}

// ── PIPELINE ──────────────────────────────────────────────────────
func generate(ctx context.Context, nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for _, n := range nums {
            select {
            case out <- n:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

func square(ctx context.Context, in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            select {
            case out <- n * n:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

func filter(ctx context.Context, in <-chan int, pred func(int) bool) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            if pred(n) {
                select {
                case out <- n:
                case <-ctx.Done():
                    return
                }
            }
        }
    }()
    return out
}

// ── FAN-OUT / FAN-IN ──────────────────────────────────────────────
func fanOut(ctx context.Context, in <-chan int, n int) []<-chan int {
    channels := make([]<-chan int, n)
    for i := 0; i < n; i++ {
        channels[i] = square(ctx, in) // WRONG: all read from same in
    }
    return channels
    // Note: true fan-out needs each worker to read from the same channel
    // The channel acts as the distributor automatically
}

func merge(ctx context.Context, channels ...<-chan int) <-chan int {
    var wg sync.WaitGroup
    out := make(chan int, len(channels))

    output := func(c <-chan int) {
        defer wg.Done()
        for n := range c {
            select {
            case out <- n:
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

// ── SEMAPHORE ─────────────────────────────────────────────────────
func semaphoreDemo() {
    const maxConcurrency = 3
    sem := make(chan struct{}, maxConcurrency)

    var wg sync.WaitGroup
    for i := 0; i < 10; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            sem <- struct{}{}        // acquire
            defer func() { <-sem }() // release
            fmt.Printf("task %d running\n", id)
            time.Sleep(100 * time.Millisecond)
        }(i)
    }
    wg.Wait()
}

// ── ERRGROUP ──────────────────────────────────────────────────────
func fetchAll(ctx context.Context, urls []string) ([]string, error) {
    g, ctx := errgroup.WithContext(ctx)
    results := make([]string, len(urls))

    for i, url := range urls {
        i, url := i, url // capture
        g.Go(func() error {
            data, err := fetch(ctx, url)
            if err != nil {
                return fmt.Errorf("fetch %s: %w", url, err)
            }
            results[i] = data // safe: each i is unique
            return nil
        })
    }

    if err := g.Wait(); err != nil {
        return nil, err
    }
    return results, nil
}

func fetch(ctx context.Context, url string) (string, error) {
    // Simulate HTTP request
    select {
    case <-ctx.Done():
        return "", ctx.Err()
    case <-time.After(50 * time.Millisecond):
        return "data from " + url, nil
    }
}

// ── SINGLEFLIGHT ──────────────────────────────────────────────────
type UserCache struct {
    sf    singleflight.Group
    cache map[int]string
    mu    sync.Mutex
}

func (c *UserCache) Get(id int) (string, error) {
    key := fmt.Sprintf("user:%d", id)

    // Multiple callers for same key get same result — only one DB call
    v, err, shared := c.sf.Do(key, func() (any, error) {
        fmt.Printf("fetching user %d from DB\n", id)
        time.Sleep(50 * time.Millisecond) // simulate DB
        return fmt.Sprintf("User-%d", id), nil
    })

    fmt.Printf("shared=%v\n", shared)
    if err != nil {
        return "", err
    }
    return v.(string), nil
}

func main() {
    ctx := context.Background()

    // Worker Pool
    jobs := make(chan Job, 10)
    for i := 0; i < 5; i++ {
        jobs <- Job{ID: i, Data: fmt.Sprintf("item-%d", i)}
    }
    close(jobs)

    results := workerPool(ctx, 3, jobs)
    for r := range results {
        fmt.Printf("job %d: %s\n", r.JobID, r.Output)
    }

    // Pipeline
    nums := generate(ctx, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
    squared := square(ctx, nums)
    even := filter(ctx, squared, func(n int) bool { return n%2 == 0 })
    for n := range even {
        fmt.Println(n) // 4, 16, 36, 64, 100
    }

    // Semaphore
    semaphoreDemo()

    // errgroup
    urls := []string{"http://a.com", "http://b.com", "http://c.com"}
    data, err := fetchAll(ctx, urls)
    if err != nil {
        fmt.Println("error:", err)
    } else {
        fmt.Println("fetched:", len(data), "URLs")
    }

    // singleflight
    cache := &UserCache{cache: make(map[int]string)}
    var wg sync.WaitGroup
    for i := 0; i < 5; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            cache.Get(42) // all 5 share one DB call
        }()
    }
    wg.Wait()
}
```

## Common Pitfalls

- **Worker pool without bounded output channel** — if results accumulate faster than consumed, memory grows; use buffered channels sized to your batch
- **Fan-out sharing the same channel pointer** — this works (channel is the distributor), but be intentional; don't spawn goroutines that each recreate the same processing
- **errgroup first-error cancels context** — use `errgroup.WithContext` so all goroutines respect cancellation when the first fails
- **singleflight for write-heavy operations** — singleflight deduplicates in-flight calls; for reads this is great; for writes you may not want deduplication

## Interview Questions

1. **What is a worker pool and why use one instead of a goroutine per task?**
   → A worker pool maintains N goroutines processing from a shared job queue. It bounds memory usage (goroutines have stacks), limits system resource usage (DB connections, file handles), and provides backpressure (senders block when queue is full). Unbounded goroutine-per-task can exhaust memory under load.

2. **What is a pipeline in Go concurrency terms?**
   → A series of stages connected by channels, where each stage receives from the previous stage, transforms data, and sends to the next. Stages run concurrently and data flows through. Advantages: natural parallelism, cancellation via context, and clean separation of concerns.

3. **How does `errgroup` improve on `sync.WaitGroup`?**
   → `errgroup.Group` combines `WaitGroup` with error collection. It captures the first non-nil error from any goroutine and propagates cancellation to a shared context. With `WaitGroup` you need external error collection; `errgroup` handles it correctly and concisely.

4. **What problem does `singleflight` solve?**
   → Cache stampede / thundering herd — when many goroutines simultaneously request the same expensive resource (DB query, API call) because the cache is cold. `singleflight.Group.Do(key, fn)` ensures only one call is made per in-flight key; all concurrent callers for the same key share the result.
