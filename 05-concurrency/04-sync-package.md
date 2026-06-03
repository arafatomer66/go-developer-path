# sync Package

> When channels are overkill, `sync` gives you the primitives to protect shared state.

## What
The `sync` package provides low-level synchronization: `Mutex`, `RWMutex`, `WaitGroup`, `Once`, `Cond`, `Map`, and `Pool`. Use these when goroutines need to safely share and coordinate around memory.

## Why It Matters
Not everything is a pipeline — sometimes goroutines legitimately share state (a cache, a counter, a connection pool). `sync` primitives make this safe and efficient. Misusing them causes deadlocks, races, and subtle bugs.

## Key Concepts
- `sync.Mutex` — exclusive lock; only one goroutine holds it at a time
- `sync.RWMutex` — multiple readers OR one writer; faster for read-heavy workloads
- `sync.WaitGroup` — wait for a collection of goroutines to finish
- `sync.Once` — run a function exactly once, regardless of how many goroutines call it
- `sync.Map` — concurrent-safe map; use for read-heavy, many-key scenarios
- `sync.Pool` — reuse objects to reduce GC pressure
- **Zero value** of all sync types is usable — don't copy them after first use

## Code Examples

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

// ── MUTEX ─────────────────────────────────────────────────────────
type SafeCounter struct {
    mu    sync.Mutex
    count int
}

func (c *SafeCounter) Inc() {
    c.mu.Lock()
    defer c.mu.Unlock() // always defer unlock — ensures unlock even on panic
    c.count++
}

func (c *SafeCounter) Value() int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.count
}

// ── RWMUTEX ───────────────────────────────────────────────────────
type Cache struct {
    mu    sync.RWMutex
    items map[string]string
}

func NewCache() *Cache { return &Cache{items: make(map[string]string)} }

func (c *Cache) Set(key, val string) {
    c.mu.Lock()   // exclusive write lock
    defer c.mu.Unlock()
    c.items[key] = val
}

func (c *Cache) Get(key string) (string, bool) {
    c.mu.RLock()  // shared read lock — multiple readers OK
    defer c.mu.RUnlock()
    v, ok := c.items[key]
    return v, ok
}

// ── WAITGROUP ─────────────────────────────────────────────────────
func runWithWG() {
    var wg sync.WaitGroup
    results := make([]int, 5)

    for i := 0; i < 5; i++ {
        wg.Add(1)
        go func(i int) {
            defer wg.Done()
            results[i] = i * i // safe: each goroutine writes different index
        }(i)
    }

    wg.Wait()
    fmt.Println(results) // [0 1 4 9 16] (order of goroutines is random)
}

// ── ONCE ──────────────────────────────────────────────────────────
type DBConnection struct {
    once sync.Once
    db   *string // simulated DB
}

func (d *DBConnection) Connect() *string {
    d.once.Do(func() {
        fmt.Println("connecting to DB...") // called exactly once
        s := "db-connection"
        d.db = &s
    })
    return d.db
}

// ── SYNC.MAP ──────────────────────────────────────────────────────
func syncMapDemo() {
    var m sync.Map

    // Store
    m.Store("key1", "value1")
    m.Store("key2", 42)

    // Load
    v, ok := m.Load("key1")
    fmt.Println(v, ok) // value1 true

    // LoadOrStore — atomic
    actual, loaded := m.LoadOrStore("key1", "new")
    fmt.Println(actual, loaded) // value1 true (existed)

    // Delete
    m.Delete("key2")

    // Range (not ordered)
    m.Range(func(k, v any) bool {
        fmt.Println(k, v)
        return true // return false to stop
    })
}

// ── POOL ──────────────────────────────────────────────────────────
var bufferPool = sync.Pool{
    New: func() any {
        return make([]byte, 0, 1024) // allocate on miss
    },
}

func processWithPool(data []byte) {
    buf := bufferPool.Get().([]byte)
    defer func() {
        buf = buf[:0]          // reset length, keep capacity
        bufferPool.Put(buf)    // return to pool
    }()
    buf = append(buf, data...)
    // process buf...
}

// ── COND ──────────────────────────────────────────────────────────
type Queue struct {
    mu    sync.Mutex
    cond  *sync.Cond
    items []int
}

func NewQueue() *Queue {
    q := &Queue{}
    q.cond = sync.NewCond(&q.mu)
    return q
}

func (q *Queue) Push(v int) {
    q.mu.Lock()
    q.items = append(q.items, v)
    q.cond.Signal() // wake one waiting goroutine
    q.mu.Unlock()
}

func (q *Queue) Pop() int {
    q.mu.Lock()
    defer q.mu.Unlock()
    for len(q.items) == 0 {
        q.cond.Wait() // releases lock and waits; re-acquires on wake
    }
    v := q.items[0]
    q.items = q.items[1:]
    return v
}

func main() {
    // Mutex
    c := &SafeCounter{}
    var wg sync.WaitGroup
    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            c.Inc()
        }()
    }
    wg.Wait()
    fmt.Println("count:", c.Value()) // always 1000

    // RWMutex
    cache := NewCache()
    cache.Set("name", "Alice")
    v, _ := cache.Get("name")
    fmt.Println(v) // Alice

    // WaitGroup
    runWithWG()

    // Once
    db := &DBConnection{}
    for i := 0; i < 3; i++ {
        go db.Connect()
    }
    time.Sleep(10 * time.Millisecond)
    fmt.Println("db:", *db.Connect()) // "connecting" printed only once

    // sync.Map
    syncMapDemo()

    // Pool
    processWithPool([]byte("hello world"))
}
```

## Common Pitfalls

- **Copying sync types** — never copy `Mutex`, `WaitGroup`, etc. after first use (pass pointer or embed in struct accessed via pointer). `go vet` will warn you.
- **Unlock without defer** — if you return early or panic without unlocking, deadlock ensues; always `defer mu.Unlock()`
- **`wg.Add` inside the goroutine** — race condition: `wg.Wait()` might return before the goroutine calls `wg.Add(1)`. Always call `wg.Add` BEFORE `go`.
- **Holding a lock while calling a function that also locks** — deadlock. Keep critical sections minimal.
- **`sync.Pool` items are not guaranteed to survive GC** — use it for performance (reduce allocations), not for persistent state

## Interview Questions

1. **When would you use `sync.RWMutex` instead of `sync.Mutex`?**
   → When reads heavily outnumber writes. `RWMutex` allows multiple concurrent readers (via `RLock`/`RUnlock`) but only one writer. This improves throughput for read-heavy workloads like caches. If write frequency is similar to reads, the overhead isn't worth it.

2. **What is `sync.Once` and what problem does it solve?**
   → `sync.Once.Do(f)` ensures `f` runs exactly once, even if called from many goroutines simultaneously. It solves the double-checked locking pattern — typically used for lazy singleton initialization (database connections, config loading).

3. **What is the zero value of `sync.Mutex` and do you need to initialize it?**
   → The zero value is an unlocked mutex — ready to use immediately. `var mu sync.Mutex` is valid. You never need `sync.NewMutex()`. Same applies to `RWMutex`, `WaitGroup`, `Once`.

4. **What is `sync.Pool` and how does it reduce GC pressure?**
   → `sync.Pool` is an object recycling pool. Instead of allocating a new object every time (which creates GC work), you `Get()` from the pool and `Put()` back when done. Common for byte buffers, `bytes.Buffer`, JSON encoders. Note: items may be cleared by GC at any time.
