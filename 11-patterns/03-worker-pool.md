# Worker Pool Pattern

> Process unlimited jobs with a fixed number of goroutines.

## What
A worker pool creates N goroutines that all read from a shared job channel. Jobs flow in; results flow out. The channel provides natural backpressure — producers block when the queue is full.

## Code Examples

```go
package main

import (
    "context"
    "fmt"
    "sync"
)

type Job struct {
    ID   int
    Data string
}

type Result struct {
    JobID  int
    Output string
    Err    error
}

// ── BASIC WORKER POOL ─────────────────────────────────────────────
func WorkerPool(ctx context.Context, numWorkers int, jobs <-chan Job) <-chan Result {
    results := make(chan Result, numWorkers)
    var wg sync.WaitGroup

    for i := 0; i < numWorkers; i++ {
        wg.Add(1)
        go func(workerID int) {
            defer wg.Done()
            for {
                select {
                case job, ok := <-jobs:
                    if !ok { return }
                    result := process(job)
                    select {
                    case results <- result:
                    case <-ctx.Done():
                        return
                    }
                case <-ctx.Done():
                    return
                }
            }
        }(i)
    }

    go func() {
        wg.Wait()
        close(results)
    }()

    return results
}

func process(j Job) Result {
    return Result{JobID: j.ID, Output: "processed: " + j.Data}
}

// ── USAGE ─────────────────────────────────────────────────────────
func main() {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()

    // Buffered job queue — prevents producer blocking if workers are busy
    jobs := make(chan Job, 100)
    results := WorkerPool(ctx, 5, jobs)

    // Producer goroutine
    go func() {
        defer close(jobs)
        for i := 0; i < 20; i++ {
            jobs <- Job{ID: i, Data: fmt.Sprintf("item-%d", i)}
        }
    }()

    // Collect results
    var errs []error
    for r := range results {
        if r.Err != nil {
            errs = append(errs, r.Err)
            continue
        }
        fmt.Println(r.Output)
    }

    if len(errs) > 0 {
        fmt.Printf("%d jobs failed\n", len(errs))
    }
}
```

**With errgroup:**
```go
import "golang.org/x/sync/errgroup"

func processWithErrGroup(ctx context.Context, items []string) error {
    g, ctx := errgroup.WithContext(ctx)
    jobs := make(chan string, 10)

    // Launch fixed workers
    for i := 0; i < 5; i++ {
        g.Go(func() error {
            for item := range jobs {
                if err := processItem(ctx, item); err != nil {
                    return err // cancels context for all workers
                }
            }
            return nil
        })
    }

    // Feed jobs
    go func() {
        defer close(jobs)
        for _, item := range items {
            select {
            case jobs <- item:
            case <-ctx.Done():
                return
            }
        }
    }()

    return g.Wait()
}
```

## Interview Questions

1. **Why use a fixed worker pool instead of one goroutine per job?**
   → Unbounded goroutines exhaust memory, file descriptors, and downstream connections under load. A fixed pool bounds resource usage and provides backpressure — the job queue blocks producers when workers are busy, preventing overload.

2. **How do you gracefully shut down a worker pool?**
   → Close the jobs channel — workers will drain remaining jobs then exit their `range` loops. Use `context.WithCancel` to cancel in-progress work. Use `sync.WaitGroup` to wait for all workers to finish before proceeding.
