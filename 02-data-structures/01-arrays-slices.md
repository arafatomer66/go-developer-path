# Arrays & Slices

> Slices are Go's workhorse — dynamic, backed by arrays, and the source of many subtle bugs.

## What
An **array** is a fixed-length sequence of elements of the same type. A **slice** is a descriptor (pointer, length, capacity) into an underlying array — it is dynamic and the type you use 99% of the time.

## Why It Matters
Slices are everywhere in Go — function parameters, return values, JSON arrays, HTTP bodies. Understanding the slice header, `append` growth behavior, and sharing semantics prevents data corruption and memory leaks.

## Key Concepts
- Array: `[n]T` — fixed size, value type (copying an array copies all elements)
- Slice: `[]T` — reference to underlying array (ptr + len + cap)
- `make([]T, len, cap)` — allocate with known capacity to avoid reallocations
- `append` returns a new slice; if capacity exceeded, allocates a new array
- Slices of the same array **share memory** — mutations visible across all references
- `copy(dst, src)` copies `min(len(dst), len(src))` elements
- A nil slice (`var s []int`) is different from an empty slice (`s = []int{}`) but both have `len == 0`

## Code Examples

```go
package main

import "fmt"

func main() {
    // ── ARRAYS ───────────────────────────────────────────────────
    var a [3]int           // [0 0 0] — zero value
    b := [3]int{1, 2, 3}  // literal
    c := [...]int{4, 5, 6} // compiler counts length

    a[0] = 10
    fmt.Println(a, b, c) // [10 0 0] [1 2 3] [4 5 6]

    // Arrays are value types — copying duplicates data
    d := b
    d[0] = 99
    fmt.Println(b[0], d[0]) // 1 99 — b is unchanged

    // ── SLICES ───────────────────────────────────────────────────
    s := []int{1, 2, 3, 4, 5}
    fmt.Println(len(s), cap(s)) // 5 5

    // Slicing — shares underlying array
    t := s[1:3]  // [2 3], len=2, cap=4
    fmt.Println(t, len(t), cap(t))

    t[0] = 99
    fmt.Println(s) // [1 99 3 4 5] — s is affected!

    // make — pre-allocate capacity
    s2 := make([]int, 0, 10) // len=0, cap=10
    for i := 0; i < 10; i++ {
        s2 = append(s2, i) // no reallocation needed
    }

    // Append — may allocate new array
    var s3 []int             // nil slice — safe to append to
    s3 = append(s3, 1, 2, 3) // [1 2 3]
    s3 = append(s3, []int{4, 5}...) // spread: [1 2 3 4 5]
    fmt.Println(s3)

    // ── COPY ─────────────────────────────────────────────────────
    src := []int{1, 2, 3}
    dst := make([]int, len(src))
    n := copy(dst, src) // returns number of elements copied
    dst[0] = 99
    fmt.Println(src, dst, n) // [1 2 3] [99 2 3] 3 — independent

    // ── 2D SLICES ────────────────────────────────────────────────
    matrix := make([][]int, 3)
    for i := range matrix {
        matrix[i] = make([]int, 3)
    }
    matrix[1][2] = 7
    fmt.Println(matrix)

    // ── SLICE TRICKS ─────────────────────────────────────────────
    // Delete element at index i (order preserving)
    i := 2
    s4 := []int{1, 2, 3, 4, 5}
    s4 = append(s4[:i], s4[i+1:]...)
    fmt.Println(s4) // [1 2 4 5]

    // Delete element at index i (fast — order not preserved)
    s5 := []int{1, 2, 3, 4, 5}
    s5[i] = s5[len(s5)-1]
    s5 = s5[:len(s5)-1]
    fmt.Println(s5) // [1 2 5 4]

    // Filter in-place
    s6 := []int{1, 2, 3, 4, 5, 6}
    n2 := 0
    for _, v := range s6 {
        if v%2 == 0 {
            s6[n2] = v
            n2++
        }
    }
    s6 = s6[:n2]
    fmt.Println(s6) // [2 4 6]
}
```

**nil vs empty slice:**
```go
var nilSlice []int    // nil — no underlying array
emptySlice := []int{} // not nil — empty underlying array

fmt.Println(nilSlice == nil)   // true
fmt.Println(emptySlice == nil) // false
fmt.Println(len(nilSlice))     // 0
fmt.Println(len(emptySlice))   // 0

// Both marshal to [] in JSON (Go 1.x behavior)
// nil marshals to null — important for APIs
import "encoding/json"
b1, _ := json.Marshal(nilSlice)   // null
b2, _ := json.Marshal(emptySlice) // []
```

**Append growth — capacity doubles (roughly):**
```go
s := make([]int, 0)
for i := 0; i < 5; i++ {
    s = append(s, i)
    fmt.Printf("len=%d cap=%d\n", len(s), cap(s))
}
// len=1 cap=1
// len=2 cap=2
// len=3 cap=4
// len=4 cap=4
// len=5 cap=8
```

## Common Pitfalls

- **Forgetting `append` returns a new slice** — `append(s, x)` does nothing if you don't assign the result
- **Slice sharing** — two slices from the same array share memory; modifying one affects the other
- **Memory leak via large slices** — keeping a small slice of a large array prevents GC of the whole array:
  ```go
  // LEAK: keeps large array alive
  func getData() []byte {
      big := readHugeFile()
      return big[:10] // underlying big array stays in memory!
  }
  // FIX: copy to new slice
  func getData() []byte {
      big := readHugeFile()
      result := make([]byte, 10)
      copy(result, big[:10])
      return result
  }
  ```
- **`nil` slice marshals to `null` in JSON** — use `make([]T, 0)` if you need `[]`
- **Out-of-bounds** panics at runtime, not compile time

## Interview Questions

1. **What is a slice header and what does it contain?**
   → A slice header is a struct with three fields: a pointer to the underlying array, the length (current number of elements), and the capacity (total allocated space). Passing a slice to a function passes the header by value, but the pointer still references the same underlying array.

2. **What happens when you `append` beyond a slice's capacity?**
   → Go allocates a new, larger underlying array (roughly 2x capacity for small slices), copies existing elements, and appends the new element. The old slice's pointer is unaffected — only the returned slice points to the new array.

3. **How do you safely clone a slice?**
   → `dst := make([]T, len(src)); copy(dst, src)`. Or `dst := append([]T{}, src...)`. Using a slice expression (`dst := src[:]`) does NOT clone — it shares the underlying array.

4. **What's the difference between `nil` slice and empty slice?**
   → `var s []int` is nil; `s = []int{}` is non-nil but empty. Both have `len == 0` and are safe to `append` to. The difference matters for JSON marshaling (`null` vs `[]`) and explicit nil checks.
