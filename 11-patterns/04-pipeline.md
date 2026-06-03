# Pipeline Pattern

> Chain processing stages with channels — clean, concurrent data transformation.

## What
A pipeline consists of stages, each receiving from the previous via a channel, transforming data, and sending to the next. All stages run concurrently, and the pipeline naturally handles cancellation via context.

## Code Examples

```go
package main

import (
    "context"
    "fmt"
    "strings"
)

// ── STAGE FUNCTIONS ───────────────────────────────────────────────
func generate(ctx context.Context, items ...string) <-chan string {
    out := make(chan string)
    go func() {
        defer close(out)
        for _, item := range items {
            select {
            case out <- item:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

func toUpper(ctx context.Context, in <-chan string) <-chan string {
    out := make(chan string)
    go func() {
        defer close(out)
        for s := range in {
            select {
            case out <- strings.ToUpper(s):
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

func addPrefix(ctx context.Context, prefix string, in <-chan string) <-chan string {
    out := make(chan string)
    go func() {
        defer close(out)
        for s := range in {
            select {
            case out <- prefix + s:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

func filterNonEmpty(ctx context.Context, in <-chan string) <-chan string {
    out := make(chan string)
    go func() {
        defer close(out)
        for s := range in {
            if s == "" { continue }
            select {
            case out <- s:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}

// ── WIRE THE PIPELINE ─────────────────────────────────────────────
func main() {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()

    // Build pipeline: generate → filter → toUpper → prefix
    stage1 := generate(ctx, "hello", "", "world", "go", "")
    stage2 := filterNonEmpty(ctx, stage1)
    stage3 := toUpper(ctx, stage2)
    stage4 := addPrefix(ctx, ">>> ", stage3)

    // Consume
    for result := range stage4 {
        fmt.Println(result)
    }
    // >>> HELLO
    // >>> WORLD
    // >>> GO
}
```

**Pipeline with error handling:**
```go
type result struct {
    value string
    err   error
}

func stageWithErrors(ctx context.Context, in <-chan result) <-chan result {
    out := make(chan result)
    go func() {
        defer close(out)
        for r := range in {
            if r.err != nil {
                out <- r // pass errors through
                continue
            }
            // process r.value
            out <- result{value: strings.ToUpper(r.value)}
        }
    }()
    return out
}
```

## Interview Questions

1. **What makes the pipeline pattern concurrent?**
   → Each stage runs in its own goroutine, reading from its input channel and writing to its output channel. Stages run simultaneously — while stage 2 processes item 1, stage 1 is already generating item 2.

2. **How do you cancel a pipeline mid-way?**
   → Pass a `context.Context` to each stage. Each stage selects on both its input channel and `ctx.Done()`. Canceling the context causes all stages to exit their goroutines and close their output channels, cascading the cancellation downstream.
