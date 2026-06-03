# sync.Cond — Condition Variables

> Signal goroutines when a condition becomes true — more precise than polling or channels.

## What
`sync.Cond` is a condition variable: goroutines wait until some condition is met, and other goroutines signal when the condition changes. It pairs with a `sync.Locker` (usually `*sync.Mutex`).

## Why It Matters
Channels handle one-to-one communication. `sync.Cond` handles one-to-many notifications: "wake up all goroutines waiting for new data." It's the right primitive for bounded queues, thread pools, and producer/consumer patterns.

## Key Concepts
- `Wait()` atomically releases the lock and suspends the goroutine
- `Signal()` wakes one waiting goroutine; `Broadcast()` wakes all
- Always check the condition in a loop — spurious wakeups are possible
- Never call Wait/Signal/Broadcast without holding the associated lock

## Code Examples

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

// ── BASIC USAGE ───────────────────────────────────────────────────
func basicCond() {
    var mu sync.Mutex
    cond := sync.NewCond(&mu)
    ready := false

    // Consumer goroutine
    go func() {
        mu.Lock()
        for !ready { // ALWAYS loop — spurious wakeups possible
            cond.Wait() // atomically releases mu and suspends
        }
        fmt.Println("consumer: condition met!")
        mu.Unlock()
    }()

    time.Sleep(100 * time.Millisecond) // simulate some work

    // Producer: set condition and signal
    mu.Lock()
    ready = true
    cond.Signal() // wake one waiter
    mu.Unlock()
}

// ── BROADCAST: NOTIFY ALL WAITERS ────────────────────────────────
func broadcastExample() {
    var mu sync.Mutex
    cond := sync.NewCond(&mu)
    started := false

    var wg sync.WaitGroup

    // Multiple goroutines waiting for start signal
    for i := 0; i < 5; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            mu.Lock()
            for !started {
                cond.Wait()
            }
            fmt.Printf("worker %d started\n", id)
            mu.Unlock()
        }(i)
    }

    time.Sleep(100 * time.Millisecond)

    mu.Lock()
    started = true
    cond.Broadcast() // wake ALL waiters at once
    mu.Unlock()

    wg.Wait()
}

// ── BOUNDED QUEUE (classic sync.Cond use case) ───────────────────
type BoundedQueue struct {
    mu       sync.Mutex
    notEmpty *sync.Cond
    notFull  *sync.Cond
    items    []int
    capacity int
}

func NewBoundedQueue(capacity int) *BoundedQueue {
    q := &BoundedQueue{
        items:    make([]int, 0, capacity),
        capacity: capacity,
    }
    q.notEmpty = sync.NewCond(&q.mu)
    q.notFull = sync.NewCond(&q.mu)
    return q
}

func (q *BoundedQueue) Put(item int) {
    q.mu.Lock()
    for len(q.items) == q.capacity { // block if full
        q.notFull.Wait()
    }
    q.items = append(q.items, item)
    q.notEmpty.Signal() // notify a consumer
    q.mu.Unlock()
}

func (q *BoundedQueue) Get() int {
    q.mu.Lock()
    for len(q.items) == 0 { // block if empty
        q.notEmpty.Wait()
    }
    item := q.items[0]
    q.items = q.items[1:]
    q.notFull.Signal() // notify a producer
    q.mu.Unlock()
    return item
}

func boundedQueueDemo() {
    q := NewBoundedQueue(3)

    // Producer
    go func() {
        for i := 0; i < 10; i++ {
            q.Put(i)
            fmt.Printf("put: %d\n", i)
        }
    }()

    // Consumer
    for i := 0; i < 10; i++ {
        item := q.Get()
        fmt.Printf("got: %d\n", item)
        time.Sleep(50 * time.Millisecond)
    }
}

// ── WHEN TO USE sync.Cond vs CHANNEL ─────────────────────────────
//
// Use sync.Cond when:
//   - Multiple goroutines wait for the same condition to change
//   - You need Broadcast() to wake all waiters simultaneously
//   - The condition is complex (not just "data available")
//   - You're building a thread-safe data structure with complex waits
//
// Use channels when:
//   - One-to-one communication (send a value to one receiver)
//   - Signaling done/cancel (close the channel)
//   - Timeout/select patterns
//   - Data has to flow between goroutines (not just signals)
//
// Bounded queue with channels — simpler for many cases:
func channelQueue(capacity int) (put chan<- int, get <-chan int) {
    ch := make(chan int, capacity)
    return ch, ch
}
```

## Common Pitfalls

```go
// ✗ Not looping around Wait — spurious wakeups
mu.Lock()
if !ready {       // ← if, not for
    cond.Wait()
}
// proceed even though ready might still be false

// ✓ Always use for loop
mu.Lock()
for !ready {      // ← always for
    cond.Wait()
}

// ✗ Calling Wait without holding the lock — data race
cond.Wait() // panics: "sync: unlock of unlocked mutex"

// ✓ Must hold the lock before Wait
mu.Lock()
for !condition {
    cond.Wait() // releases lock, suspends, re-acquires lock on wakeup
}
mu.Unlock()

// ✗ Calling Signal/Broadcast without holding the lock — race condition
// The condition may change between the check and the signal
ready = true
cond.Signal() // race: other goroutine may have already checked ready

// ✓ Hold lock when modifying condition AND signaling
mu.Lock()
ready = true
cond.Signal()
mu.Unlock()
```

## Interview Questions

1. **When would you choose `sync.Cond` over a channel?**
   → `sync.Cond.Broadcast()` wakes all waiting goroutines simultaneously — channels can't do this cleanly (you'd need to close and recreate). Use `sync.Cond` for "gate" patterns (all workers wait for a start signal), bounded queues where you need both "not full" and "not empty" conditions, or when the signaling condition is a predicate over a shared struct rather than data transfer.

2. **Why must you always check the condition in a `for` loop, not an `if`?**
   → Two reasons: (1) spurious wakeups — the OS can wake a waiting goroutine without a corresponding signal; (2) by the time your goroutine re-acquires the lock after waking, another goroutine may have run and changed the condition back. The `for` loop re-checks the condition after every wakeup, ensuring correctness regardless of scheduling.
