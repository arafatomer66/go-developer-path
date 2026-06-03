# Build Tags

> Conditionally include or exclude files from compilation based on OS, architecture, or custom conditions.

## What
Build tags (build constraints) tell the Go compiler which files to include in a build. They select platform-specific implementations, enable/disable experimental features, and separate test-only code.

## Why It Matters
Real applications often need platform-specific code (Windows vs Linux file paths, Darwin-specific system calls). Build tags let you write clean, platform-specific implementations without `if runtime.GOOS == "windows"` scattered throughout.

## Key Concepts
- `//go:build` directive (Go 1.17+) at the top of a file — must be first non-blank line
- Old syntax: `// +build` still works but use new syntax
- `&&` = AND, `||` = OR, `!` = NOT in constraint expressions
- File name conventions: `_linux.go`, `_windows.go`, `_amd64.go` — implicit tags
- `GOOS`, `GOARCH`, `go1.21` (version), `cgo`, custom tags
- Run with: `go build -tags "mytag" ./...`

## Code Examples

**File name conventions (no explicit tags needed):**
```
file_linux.go       → only on Linux
file_darwin.go      → only on macOS
file_windows.go     → only on Windows
file_amd64.go       → only on AMD64
file_linux_amd64.go → Linux AND AMD64
file_test.go        → test builds only
```

**Explicit build constraints:**
```go
//go:build linux || darwin

// The above includes this file on Linux or macOS only
package platform

func TempDir() string {
    return "/tmp"
}
```

```go
//go:build windows

package platform

import "os"

func TempDir() string {
    return os.Getenv("TEMP")
}
```

**Custom tags:**
```go
//go:build integration

// integration_test.go
package service_test

import "testing"

func TestDatabaseIntegration(t *testing.T) {
    // Only runs with: go test -tags integration ./...
    // Excluded from normal: go test ./...
}
```

**Feature flags:**
```go
//go:build experimental

package feature

func NewFeature() *Feature {
    return &Feature{enabled: true}
}
```

```bash
# Normal build — experimental excluded
go build ./...

# With experimental
go build -tags experimental ./...

# Integration tests
go test -tags integration ./...

# Debug build with extra logging
go build -tags debug ./...
```

**Version constraints:**
```go
//go:build go1.21

// This file only compiles with Go 1.21+
package main

import "log/slog"

func setupLogging() {
    slog.SetDefault(slog.New(slog.NewJSONHandler(os.Stdout, nil)))
}
```

**Combining constraints:**
```go
//go:build (linux || darwin) && amd64

// This file compiles on Linux/macOS AMD64 only

//go:build !cgo

// This file compiles when CGO is disabled

//go:build integration && !short

// Runs only when integration tag set AND -short not used
```

**Checking tags in code:**
```go
package main

import (
    "fmt"
    "runtime"
)

func main() {
    // Runtime check (different from build tags)
    switch runtime.GOOS {
    case "linux":
        fmt.Println("Linux")
    case "darwin":
        fmt.Println("macOS")
    case "windows":
        fmt.Println("Windows")
    }
    // GOOS/GOARCH set at compile time but accessible at runtime
}
```

**Platform abstraction pattern:**
```
pkg/
├── fs.go           // common interface
├── fs_unix.go      //go:build linux || darwin
└── fs_windows.go   //go:build windows
```

```go
// fs.go — common interface, no build tag
package fs

type FileSystem interface {
    TempDir() string
    UserHomeDir() (string, error)
}
```

```go
//go:build linux || darwin

package fs

import "os"

type unixFS struct{}

func New() FileSystem { return &unixFS{} }

func (u *unixFS) TempDir() string {
    return "/tmp"
}

func (u *unixFS) UserHomeDir() (string, error) {
    return os.UserHomeDir()
}
```

## Common Pitfalls

- **Build tag must be before `package` declaration** with a blank line between — `//go:build` on line 1, blank line, `package` statement
- **Old `// +build` and new `//go:build`** — use new syntax; `gofmt` adds the old format automatically for compatibility; don't write both manually
- **Forgetting the blank line** — `//go:build linux` followed immediately by `package main` without blank line is treated as a comment, not a constraint
- **Custom tags don't auto-propagate** — `go test ./...` doesn't include `-tags integration`; you must explicitly add it in CI

## Interview Questions

1. **How do build tags differ from `runtime.GOOS` checks?**
   → Build tags happen at compile time — tagged files are completely excluded from the binary. `runtime.GOOS` is a runtime check — the code for all platforms is compiled in, and the right branch runs. Build tags produce smaller, cleaner binaries; runtime checks are needed for dynamic decisions.

2. **How do you write a build tag that applies only to Go 1.21 and later?**
   → `//go:build go1.21` — the Go toolchain understands version constraints. Code in that file is excluded when built with Go < 1.21.

3. **What is the file name convention for platform-specific files?**
   → Suffix with `_GOOS.go`, `_GOARCH.go`, or `_GOOS_GOARCH.go` before `.go`. Examples: `file_linux.go`, `file_amd64.go`, `file_linux_amd64.go`. The Go build system applies the implicit constraint without any explicit tag.
