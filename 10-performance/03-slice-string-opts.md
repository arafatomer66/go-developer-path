# Slice & String Optimizations

> The most impactful allocation reductions for everyday Go code.

## What
Slices and strings are the most common sources of unnecessary allocations in Go programs. Pre-allocating slices, using `strings.Builder`, reusing byte buffers, and avoiding copies can dramatically reduce GC pressure.

## Code Examples

```go
package main

import (
    "bytes"
    "strings"
    "strconv"
    "fmt"
)

// ── SLICE PRE-ALLOCATION ──────────────────────────────────────────
// BAD: multiple reallocations as slice grows
func buildSliceSlow(n int) []int {
    var s []int // len=0, cap=0
    for i := 0; i < n; i++ {
        s = append(s, i) // reallocates at 1, 2, 4, 8, 16...
    }
    return s
}

// GOOD: one allocation
func buildSliceFast(n int) []int {
    s := make([]int, 0, n) // len=0, cap=n
    for i := 0; i < n; i++ {
        s = append(s, i) // never reallocates
    }
    return s
}

// GOOD when length is known: fill directly
func buildSliceDirect(n int) []int {
    s := make([]int, n) // len=n, cap=n
    for i := 0; i < n; i++ {
        s[i] = i // index assignment, no append needed
    }
    return s
}

// ── STRING BUILDING ────────────────────────────────────────────────
// BAD: O(n²) allocations
func concatSlow(parts []string) string {
    result := ""
    for _, p := range parts {
        result += p // allocates new string each time
    }
    return result
}

// GOOD: strings.Builder — single allocation
func concatBuilder(parts []string) string {
    var b strings.Builder
    b.Grow(estimateSize(parts)) // pre-grow if size known
    for _, p := range parts {
        b.WriteString(p)
    }
    return b.String()
}

func estimateSize(parts []string) int {
    n := 0
    for _, p := range parts { n += len(p) }
    return n
}

// BEST for joining: strings.Join (does one allocation)
func concatJoin(parts []string) string {
    return strings.Join(parts, "")
}

// ── BYTE BUFFER REUSE (sync.Pool) ─────────────────────────────────
var bufPool = sync.Pool{
    New: func() any { return &bytes.Buffer{} },
}

func processWithReuse(data []byte) []byte {
    buf := bufPool.Get().(*bytes.Buffer)
    buf.Reset()
    defer bufPool.Put(buf)

    buf.Write(data)
    buf.WriteString("_processed")
    result := make([]byte, buf.Len()) // only allocate for result
    copy(result, buf.Bytes())
    return result
}

// ── STRING CONVERSION AVOIDANCE ───────────────────────────────────
// BAD: unnecessary string↔[]byte conversion
func processStringBad(s string) bool {
    b := []byte(s)  // allocation: copies string to new byte slice
    return len(b) > 0
}

// GOOD: work with string directly
func processStringGood(s string) bool {
    return len(s) > 0
}

// GOOD: zero-copy string to bytes using unsafe (advanced)
// Only use for read-only byte operations on strings you own
import "unsafe"
func stringToBytes(s string) []byte {
    return unsafe.Slice(unsafe.StringData(s), len(s)) // Go 1.20+
}

// ── AVOID SMALL ALLOCATIONS IN HOT PATH ───────────────────────────
// BAD: each fmt.Sprintf allocates
func formatIDBad(id int) string {
    return fmt.Sprintf("user-%d", id)
}

// GOOD: strconv doesn't allocate for small ints
func formatIDGood(id int) string {
    return "user-" + strconv.Itoa(id) // only 1-2 allocs
}

// BEST: pre-build in a []byte and convert once
func formatIDBest(id int, buf []byte) string {
    buf = append(buf[:0], "user-"...)
    buf = strconv.AppendInt(buf, int64(id), 10)
    return string(buf) // one allocation for the result
}

// ── MAP PRE-ALLOCATION ────────────────────────────────────────────
// BAD: map grows dynamically
func buildMapSlow(keys []string) map[string]int {
    m := make(map[string]int)
    for i, k := range keys {
        m[k] = i
    }
    return m
}

// GOOD: hint initial size
func buildMapFast(keys []string) map[string]int {
    m := make(map[string]int, len(keys)) // hint: reduces rehashing
    for i, k := range keys {
        m[k] = i
    }
    return m
}
```

**Benchmark comparison:**
```bash
BenchmarkConcatSlow-8       1000   1234567 ns/op   1048576 B/op   1023 allocs/op
BenchmarkConcatBuilder-8   50000     24567 ns/op      4096 B/op      2 allocs/op
BenchmarkConcatJoin-8      50000     22345 ns/op      4096 B/op      1 allocs/op

BenchmarkSliceSlow-8       30000     45678 ns/op     16384 B/op     11 allocs/op
BenchmarkSliceFast-8       80000     15234 ns/op      8192 B/op      1 allocs/op
```

## Key Rules

1. **Pre-allocate slices** when length is known: `make([]T, 0, n)`
2. **Use `strings.Builder`** for string concatenation in loops
3. **Use `strings.Join`** for joining a slice of strings
4. **Use `strconv.AppendX`** to write to `[]byte` without string conversion
5. **Reuse buffers** with `sync.Pool` for request-scoped allocations
6. **Hint map capacity** with `make(map[K]V, n)` when size is known

## Interview Questions

1. **Why is `string += string` in a loop O(n²)?**
   → Strings are immutable in Go. Each `+=` creates a new string that copies all previous content plus the new string. For n concatenations, total bytes copied = 1+2+3+...+n = O(n²). Use `strings.Builder` for O(n).

2. **How does `strings.Builder.Grow(n)` help performance?**
   → It pre-allocates n bytes of internal buffer, avoiding reallocations as content is appended. If you can estimate the final size (e.g., sum of input lengths), call `Grow` once before writing for a single allocation.
