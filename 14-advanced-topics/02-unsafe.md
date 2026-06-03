# unsafe Package

> Break Go's type safety with surgical precision — only when you must.

## What
The `unsafe` package bypasses Go's type system. It provides `Pointer` (convertible to any pointer), `Sizeof`, `Alignof`, and `Offsetof`. Used for zero-copy conversions, C interop, and memory layout control.

## Key Concepts
- `unsafe.Pointer` — a pointer that can be converted to any `*T`
- `uintptr` — integer representation of a pointer (must not be stored!)
- `unsafe.Sizeof(x)` — size of x in bytes at compile time
- `unsafe.Offsetof(x.field)` — byte offset of a struct field
- `unsafe.Alignof(x)` — alignment requirement
- Go 1.17+: `unsafe.Add(ptr, offset)` — pointer arithmetic
- Go 1.20+: `unsafe.Slice(ptr, len)` — create slice from pointer

## Code Examples

```go
package main

import (
    "fmt"
    "reflect"
    "unsafe"
)

type MyStruct struct {
    A bool    // 1 byte, but 7 bytes padding after on 64-bit
    B int64   // 8 bytes
    C bool    // 1 byte, 7 bytes padding after
    D int32   // 4 bytes
}

func main() {
    // ── SIZEOF AND ALIGNOF ────────────────────────────────────────
    fmt.Println(unsafe.Sizeof(int64(0)))   // 8
    fmt.Println(unsafe.Sizeof(int32(0)))   // 4
    fmt.Println(unsafe.Sizeof(bool(false))) // 1

    // Struct size depends on field order
    var s1 MyStruct
    fmt.Println(unsafe.Sizeof(s1)) // 32 (with padding: 1+7+8+1+7+4+4 padding)

    // Reorder fields to reduce size
    type OptimizedStruct struct {
        B int64 // 8 bytes
        D int32 // 4 bytes
        A bool  // 1 byte
        C bool  // 1 byte
        // 2 bytes padding for alignment
    }
    var s2 OptimizedStruct
    fmt.Println(unsafe.Sizeof(s2)) // 16 (much smaller)

    // ── OFFSETOF ─────────────────────────────────────────────────
    fmt.Println(unsafe.Offsetof(s1.A)) // 0
    fmt.Println(unsafe.Offsetof(s1.B)) // 8
    fmt.Println(unsafe.Offsetof(s1.C)) // 16

    // ── ZERO-COPY STRING ↔ []BYTE (Go 1.20+) ─────────────────────
    // Safe zero-copy for read-only []byte operations on strings
    s := "hello world"
    b := unsafe.Slice(unsafe.StringData(s), len(s))
    fmt.Println(b[0]) // 104 ('h')
    // DO NOT modify b — string is immutable!

    // Reverse (safe after Go 1.20):
    data := []byte("hello")
    str := unsafe.String(&data[0], len(data)) // zero-copy to string
    fmt.Println(str) // hello

    // ── TYPE PUNNING (rare) ───────────────────────────────────────
    // Reinterpret bytes — only valid when types have same underlying layout
    i := int64(42)
    p := (*[8]byte)(unsafe.Pointer(&i)) // int64 as [8]byte
    fmt.Println(*p) // [42 0 0 0 0 0 0 0] (little-endian)

    // ── POINTER ARITHMETIC (unsafe.Add, Go 1.17+) ─────────────────
    arr := [5]int{10, 20, 30, 40, 50}
    ptr := unsafe.Pointer(&arr[0])
    for i := 0; i < 5; i++ {
        elem := (*int)(unsafe.Add(ptr, i*int(unsafe.Sizeof(arr[0]))))
        fmt.Printf("arr[%d] = %d\n", i, *elem)
    }
}
```

**When unsafe is actually appropriate:**
```go
// 1. cgo interop — passing Go memory to C
// #include <string.h>
// import "C"
func callC(data []byte) {
    C.memcpy(C.CBytes(data), unsafe.Pointer(&data[0]), C.size_t(len(data)))
}

// 2. sync/atomic with 64-bit fields on 32-bit — alignment required
// Ensure int64 field is first in struct or use atomic.Int64

// 3. High-performance string↔bytes (read-only)
func bytesToString(b []byte) string {
    return unsafe.String(unsafe.SliceData(b), len(b)) // Go 1.20+
}
func stringToBytes(s string) []byte {
    return unsafe.Slice(unsafe.StringData(s), len(s)) // read-only!
}
```

## Common Pitfalls

- **Storing a `uintptr` as a variable** — GC can move objects; a `uintptr` doesn't keep the object alive and may become dangling. Convert `Pointer → uintptr → Pointer` in a single expression
- **Modifying a string via unsafe** — strings are immutable; modifying them via `unsafe` is undefined behavior
- **unsafe doesn't guarantee portability** — size/alignment varies by platform; test on all targets

## Interview Questions

1. **Why is `uintptr` dangerous when used with `unsafe.Pointer`?**
   → The GC can move objects on the heap. A `uintptr` holding an address is just an integer — the GC won't update it. The original object might be collected or moved, making the `uintptr` a dangling pointer. The conversion `unsafe.Pointer → uintptr → unsafe.Pointer` must happen in one expression, not stored in a variable.

2. **What is a valid use case for `unsafe` in production Go code?**
   → Zero-copy string/byte conversions for read-only operations (significant allocation savings in hot paths). CGO interop for calling C libraries. Atomic operations requiring specific memory layout. These should be isolated in well-documented helpers.
