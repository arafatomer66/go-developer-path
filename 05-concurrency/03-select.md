# Select

> `select` is the switch statement for channels — it waits on multiple channel operations simultaneously.

## What
`select` blocks until one of its cases can proceed, then executes that case. If multiple cases are ready, one is chosen at random. A `default` case makes it non-blocking.

## Why It Matters
`select` is how Go handles timeouts, cancellation, and multiplexing multiple data sources. It's used in every non-trivial concurrent Go program — `context.Done()`, `time.After()`, and done channels all rely on `select`.

## Key Concepts
- `select` blocks until at least one case can proceed
- If multiple cases are ready, **one is chosen at random** (not the first)
- `default` makes `select` non-blocking — executes immediately if no other case is ready
- `select {}` blocks forever (useful for keeping `main` alive)
- A nil channel case is never selected — used to dynamically disable cases
- Combine with `for` to continuously multiplex channels

## Code Examples

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    // ── BASIC SELECT ──────────────────────────────────────────────
    ch1 := make(chan string)
    ch2 := make(chan string)

    go func() {
        time.Sleep(1 * time.Millisecond)
        ch1 <- "one"
    }()
    go func() {
        time.Sleep(2 * time.Millisecond)
        ch2 <- "two"
    }()

    // Waits for whichever arrives first
    select {
    case msg := <-ch1:
        fmt.Println("received from ch1:", msg)
    case msg := <-ch2:
        fmt.Println("received from ch2:", msg)
    }

    // ── TIMEOUT PATTERN ───────────────────────────────────────────
    result := make(chan string, 1)

    go func() {
        time.Sleep(200 * time.Millisecond) // simulate slow work
        result <- "data"
    }()

    select {
    case r := <-result:
        fmt.Println("got:", r)
    case <-time.After(100 * time.Millisecond): // timeout
        fmt.Println("timeout!")
    }

    // ── DEFAULT — NON-BLOCKING ────────────────────────────────────
    ch3 := make(chan int, 1)

    select {
    case v := <-ch3:
        fmt.Println("received:", v)
    default:
        fmt.Println("no value ready") // executes immediately
    }

    ch3 <- 42
    select {
    case v := <-ch3:
        fmt.Println("received:", v) // 42
    default:
        fmt.Println("no value ready")
    }

    // ── DONE CHANNEL CANCELLATION ─────────────────────────────────
    done := make(chan struct{})
    data := make(chan int)

    go producer(data, done)

    // receive 3 values then cancel
    for i := 0; i < 3; i++ {
        fmt.Println(<-data)
    }
    close(done) // signal producer to stop

    time.Sleep(50 * time.Millisecond)

    // ── CONTEXT.DONE PATTERN ──────────────────────────────────────
    ctx, cancel := context.WithTimeout(context.Background(), 500*time.Millisecond)
    defer cancel()

    ch4 := make(chan int, 1)
    go func() {
        time.Sleep(200 * time.Millisecond)
        ch4 <- 99
    }()

    select {
    case v := <-ch4:
        fmt.Println("got:", v)
    case <-ctx.Done():
        fmt.Println("context canceled:", ctx.Err())
    }

    // ── SEND SELECT ───────────────────────────────────────────────
    out1 := make(chan int, 1)
    out2 := make(chan int, 1)

    // Non-blocking send — try out1 first, then out2, then give up
    val := 42
    select {
    case out1 <- val:
        fmt.Println("sent to out1")
    case out2 <- val:
        fmt.Println("sent to out2")
    default:
        fmt.Println("both full, dropped")
    }

    // ── FOR+SELECT LOOP ───────────────────────────────────────────
    tick := time.NewTicker(100 * time.Millisecond)
    boom := time.After(500 * time.Millisecond)
    defer tick.Stop()

    for {
        select {
        case t := <-tick.C:
            fmt.Println("tick:", t.UnixMilli()%1000)
        case <-boom:
            fmt.Println("BOOM!")
            return
        }
    }
}

func producer(out chan<- int, done <-chan struct{}) {
    for i := 0; ; i++ {
        select {
        case out <- i:
        case <-done:
            fmt.Println("producer stopped")
            return
        }
    }
}
```

**Random selection when multiple cases ready:**
```go
// If both channels have data, select picks randomly
ch1 := make(chan int, 1)
ch2 := make(chan int, 1)
ch1 <- 1
ch2 <- 2

for i := 0; i < 10; i++ {
    select {
    case v := <-ch1: fmt.Println("ch1:", v); ch1 <- v
    case v := <-ch2: fmt.Println("ch2:", v); ch2 <- v
    }
}
// Output: random mix of ch1 and ch2
```

**Disabling a case with nil channel:**
```go
var ch1, ch2 <-chan int = make(chan int, 1), make(chan int, 1)
ch1.(chan int) <- 1 // conceptually

// To disable ch1 after first receive:
for {
    select {
    case v, ok := <-ch1:
        if !ok { ch1 = nil } // nil channel never selected
        fmt.Println("ch1:", v)
    case v := <-ch2:
        fmt.Println("ch2:", v)
    }
}
```

## Common Pitfalls

- **`select` with only one case** is identical to a direct channel operation — add a `default` or combine with `time.After` if you need non-blocking or timeout behavior
- **Assuming first case wins** — multiple ready cases are chosen randomly; don't design logic that depends on ordering
- **`default` in tight loop = busy-wait** — `for { select { case ...: default: } }` spins the CPU; add a small sleep or redesign with channels

## Interview Questions

1. **What happens in `select` if multiple cases are ready?**
   → One case is chosen at random. This is intentional — it prevents starvation and avoids giving any channel priority. Design your code to handle any case executing.

2. **How do you implement a timeout with `select`?**
   → Use `time.After(d)` which returns a `<-chan time.Time` that sends once after duration `d`. Add it as a case in `select`: `case <-time.After(5 * time.Second): return ErrTimeout`. For repeated timeouts, use `time.NewTimer` and reset it.

3. **What does a `default` case in `select` do?**
   → It makes the `select` non-blocking. If no other case is immediately ready, `default` executes. This enables "try to receive/send, but don't block" patterns. Without `default`, `select` blocks until at least one case is ready.

4. **How would you stop a goroutine that's running a `for`+`select` loop?**
   → Pass a done channel or `context.Context`. Add `case <-done: return` or `case <-ctx.Done(): return` to the `select`. Close the done channel or call `cancel()` from outside to stop the goroutine.
