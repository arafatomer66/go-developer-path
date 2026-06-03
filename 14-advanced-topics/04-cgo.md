# CGO — Calling C from Go

> When you absolutely need to use a C library from Go.

## What
CGO allows Go code to call C functions and use C types. It's used for interfacing with system libraries, existing C codebases, and performance-critical low-level operations. CGO has significant overhead — use sparingly.

## Key Concepts
- `import "C"` — the pseudo-package that enables CGO
- C code goes in a comment block immediately before `import "C"`
- `C.functionName()` — call a C function
- `C.CString(s)` / `C.GoString(cs)` — convert Go string ↔ C string
- `C.free(unsafe.Pointer(cs))` — must free C strings
- `CGO_ENABLED=0` — build without CGO (pure Go, cross-compile friendly)
- CGO has significant overhead: ~95ns per call vs ~1ns for Go calls

## Code Examples

```go
package main

/*
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>

// C function defined inline
int add(int a, int b) {
    return a + b;
}

double circle_area(double radius) {
    return 3.14159265358979 * radius * radius;
}

char* repeat(const char* s, int n) {
    int len = strlen(s);
    char* result = malloc(len * n + 1);
    result[0] = '\0';
    for (int i = 0; i < n; i++) {
        strcat(result, s);
    }
    return result;
}
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    // ── CALL C FUNCTIONS ──────────────────────────────────────────
    sum := C.add(3, 4)
    fmt.Println("C.add(3, 4) =", int(sum)) // 7

    area := C.circle_area(5.0)
    fmt.Printf("circle area: %.2f\n", float64(area)) // 78.54

    // ── STRING CONVERSION ──────────────────────────────────────────
    // Go string → C string (must free!)
    cs := C.CString("hello")
    defer C.free(unsafe.Pointer(cs))

    // Use cs in C function
    repeated := C.repeat(cs, C.int(3))
    defer C.free(unsafe.Pointer(repeated))

    // C string → Go string
    goStr := C.GoString(repeated)
    fmt.Println(goStr) // hellohellohello

    // ── C TYPES ───────────────────────────────────────────────────
    var x C.int = 42
    var y C.double = 3.14
    var z C.char = 'A'
    fmt.Println(int(x), float64(y), byte(z))
}
```

**When to use CGO:**
```
✓ Wrapping an established C library (SQLite, OpenSSL, libpng)
✓ Using OS-specific system calls not exposed by the Go stdlib
✓ Reusing existing C code that would be impractical to rewrite
✗ Performance optimization — CGO calls have ~95ns overhead
✗ Just because you know C — write it in Go
✗ Simplicity — CGO adds build complexity and disables easy cross-compilation
```

**Build constraints:**
```bash
# Build with CGO (default when C compiler available)
go build ./...

# Build without CGO (pure Go, cross-compile friendly)
CGO_ENABLED=0 go build ./...
CGO_ENABLED=0 GOOS=linux go build ./...  # cross-compile without CGO
```

## Interview Questions

1. **What is the overhead of a CGO call?**
   → Approximately 95 nanoseconds vs ~1ns for a Go function call. CGO must transition between Go and C runtimes, switch goroutine stacks, and handle scheduling. This makes CGO inappropriate for hot-path code that's called millions of times per second.

2. **Why does CGO break easy cross-compilation?**
   → CGO requires a C compiler for the target platform. `CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build` works without CGO. With CGO, you need a cross-compilation toolchain. Pure Go programs cross-compile trivially; CGO programs don't.

3. **Why must you `C.free` strings created with `C.CString`?**
   → `C.CString` allocates memory in C's heap using `malloc`. Go's garbage collector doesn't know about this memory — it will never be freed automatically. You must call `C.free(unsafe.Pointer(cs))` when done, or you leak memory. Always use `defer C.free(...)` immediately after `C.CString`.
