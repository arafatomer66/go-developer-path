# Channels

> "Do not communicate by sharing memory; share memory by communicating." — Go proverb

## What
A channel is a typed conduit for sending values between goroutines. Channels provide synchronization — a send blocks until a receiver is ready (unbuffered), or until the buffer is full (buffered).

## Why It Matters
Channels are Go's primary concurrency primitive. They replace shared-memory patterns with message-passing, making data ownership explicit and races much harder to introduce. Core patterns like pipelines, fan-out, worker pools, and done signals all use channels.

## Key Concepts
- `make(chan T)` — unbuffered: send blocks until receiver is ready (and vice versa)
- `make(chan T, n)` — buffered: send blocks only when buffer is full
- `close(ch)` — signals no more values; receivers drain remaining values then get zero value
- `range ch` — receives until channel is closed
- Sending to a closed channel panics
- Receiving from a nil channel blocks forever
- Use **directional channels** (`chan<- T` send-only, `<-chan T` receive-only) in function signatures

## Code Examples

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

func main() {
    // ── UNBUFFERED CHANNEL ────────────────────────────────────────
    ch := make(chan int)

    go func() {
        ch <- 42  // blocks until main receives
    }()

    v := <-ch     // blocks until goroutine sends
    fmt.Println(v) // 42

    // ── BUFFERED CHANNEL ──────────────────────────────────────────
    buf := make(chan string, 3)
    buf <- "a" // doesn't block — buffer available
    buf <- "b"
    buf <- "c"
    // buf <- "d" // would block — buffer full

    fmt.Println(<-buf) // a
    fmt.Println(<-buf) // b
    fmt.Println(<-buf) // c

    // ── CLOSE AND RANGE ───────────────────────────────────────────
    jobs := make(chan int, 5)
    for i := 1; i <= 5; i++ {
        jobs <- i
    }
    close(jobs) // signal: no more jobs

    for j := range jobs { // receives until closed and drained
        fmt.Printf("job %d\n", j)
    }

    // ── COMMA-OK ON RECEIVE ───────────────────────────────────────
    ch2 := make(chan int, 1)
    ch2 <- 10
    close(ch2)

    v1, ok := <-ch2
    fmt.Println(v1, ok) // 10 true

    v2, ok := <-ch2
    fmt.Println(v2, ok) // 0 false (channel closed and empty)

    // ── DIRECTIONAL CHANNELS ──────────────────────────────────────
    ping := make(chan string, 1)
    pong := make(chan string, 1)

    go sendPing(ping)  // send-only
    go recvPong(ping, pong) // recv from ping, send to pong
    fmt.Println(<-pong) // "PONG"

    // ── DONE CHANNEL PATTERN ──────────────────────────────────────
    done := make(chan struct{})
    go func() {
        defer close(done)
        fmt.Println("working...")
        time.Sleep(100 * time.Millisecond)
        fmt.Println("done!")
    }()
    <-done // wait for goroutine to finish (close sends zero value immediately)

    // ── RESULT COLLECTION ─────────────────────────────────────────
    numWorkers := 3
    results := make(chan int, numWorkers)
    var wg sync.WaitGroup

    for i := 1; i <= numWorkers; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            results <- id * id
        }(i)
    }

    go func() {
        wg.Wait()
        close(results)
    }()

    total := 0
    for r := range results {
        total += r
    }
    fmt.Println("total:", total) // 1+4+9 = 14
}

// Directional channels enforce send/receive intent
func sendPing(out chan<- string) {
    out <- "PING"
}

func recvPong(in <-chan string, out chan<- string) {
    msg := <-in
    out <- "PONG (got " + msg + ")"
}
```

**Channel direction in pipelines:**
```go
// generator — only sends
func generate(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        for _, n := range nums {
            out <- n
        }
        close(out)
    }()
    return out
}

// stage — receives and sends
func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in {
            out <- n * n
        }
        close(out)
    }()
    return out
}

// consumer
func main() {
    c := generate(2, 3, 4)
    out := square(c)
    for v := range out {
        fmt.Println(v) // 4, 9, 16
    }
}
```

**Nil channel — blocks forever:**
```go
var ch chan int // nil channel
// <-ch         // blocks forever
// ch <- 1      // blocks forever

// Useful: disable a case in select by setting to nil
var timer <-chan time.Time
if withTimeout {
    timer = time.After(5 * time.Second)
}
select {
case <-work:
    // handle work
case <-timer: // never triggered if timer is nil
    fmt.Println("timeout")
}
```

## Common Pitfalls

- **Sending to a closed channel panics** — only the sender should close; receivers should never close
- **Closing a channel twice panics** — use a `sync.Once` to guard closing
- **Receiving from a nil channel blocks forever** — use comma-ok or check before receiving
- **Goroutine leak from unclosed channels** — always close channels when done sending, or use context cancellation
- **Buffered channels as semaphores** — `make(chan struct{}, n)` limits concurrency to n:
  ```go
  sem := make(chan struct{}, 5) // max 5 concurrent
  for _, item := range items {
      sem <- struct{}{}
      go func(item T) {
          defer func() { <-sem }()
          process(item)
      }(item)
  }
  ```

## Interview Questions

1. **What's the difference between a buffered and unbuffered channel?**
   → An unbuffered channel synchronizes sender and receiver — both must be ready simultaneously. A buffered channel (capacity n) lets the sender proceed without a receiver until the buffer is full. Unbuffered = synchronous rendezvous; buffered = async up to capacity.

2. **What happens when you receive from a closed channel?**
   → You immediately receive the zero value for the channel's type, and `ok` is `false` in the comma-ok form. Remaining buffered values are drained first. This is how `for range ch` terminates.

3. **Who should close a channel — the sender or the receiver?**
   → The sender. Closing signals "no more values." Receivers should never close because the sender might still be sending (which would panic). If multiple goroutines send, use a `sync.WaitGroup` and have a coordinator close after all senders are done.

4. **How do directional channels improve API safety?**
   → `chan<- T` (send-only) and `<-chan T` (receive-only) communicate intent and are enforced by the compiler. A function accepting `<-chan T` can only receive — it can't accidentally close or send on it. This makes data flow explicit.
