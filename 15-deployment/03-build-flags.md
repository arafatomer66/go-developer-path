# Build Flags & Binary Optimization

> Control the build process to produce smaller, faster, more informative binaries.

## Code Examples

```bash
# ── VERSION INJECTION ──────────────────────────────────────────────
# Inject build metadata at link time
go build \
  -ldflags "-X main.Version=$(git describe --tags --always) \
            -X main.BuildTime=$(date -u +%Y-%m-%dT%H:%M:%SZ) \
            -X main.GitCommit=$(git rev-parse --short HEAD) \
            -X main.GoVersion=$(go version | awk '{print $3}')" \
  -o bin/server ./cmd/server

# Access in code:
// var (
//     Version   = "dev"
//     BuildTime = "unknown"
//     GitCommit = "unknown"
// )

# ── BINARY SIZE REDUCTION ─────────────────────────────────────────
# Strip debug info and symbol table
go build -ldflags="-s -w" -o bin/server ./cmd/server
# -s: omit symbol table and debug info
# -w: omit DWARF symbol table

# Remove local file paths (reproducible builds, privacy)
go build -trimpath -o bin/server ./cmd/server

# Combined production build
CGO_ENABLED=0 go build \
  -ldflags="-s -w" \
  -trimpath \
  -o bin/server ./cmd/server

# Further reduce with upx (UPX compression — optional)
upx --best bin/server

# ── SIZE COMPARISON ───────────────────────────────────────────────
# go build                    → 12MB
# go build -ldflags="-s -w"  →  8MB
# + -trimpath                 →  8MB (mainly helps reproducibility)
# + upx --best                →  3MB (decompresses on first run)

# ── RACE DETECTOR ─────────────────────────────────────────────────
go build -race ./...
go test -race ./...

# ── GCFLAGS ───────────────────────────────────────────────────────
# Escape analysis output
go build -gcflags="-m" ./...

# Disable inlining (for debugging)
go build -gcflags="-l" ./...

# All optimizations disabled (for debugging)
go build -gcflags="-N -l" ./...
# -N: disable optimizations
# -l: disable inlining

# ── ASMFLAGS ──────────────────────────────────────────────────────
# Generate assembly output
go build -gcflags=-S ./pkg/... 2>&1 | less

# ── INSTALLSUFFIX ─────────────────────────────────────────────────
# Build with race detector and keep separately from normal build
go build -race -installsuffix race ./...
```

**Version info pattern:**
```go
// cmd/server/main.go
package main

import (
    "fmt"
    "os"
)

// Set by ldflags at build time
var (
    Version   = "dev"
    BuildTime = "unknown"
    GitCommit = "unknown"
)

func main() {
    // Handle -version flag
    if len(os.Args) > 1 && os.Args[1] == "-version" {
        fmt.Printf("Version:   %s\n", Version)
        fmt.Printf("Commit:    %s\n", GitCommit)
        fmt.Printf("BuildTime: %s\n", BuildTime)
        os.Exit(0)
    }
    // ... rest of main
}
```

## Interview Questions

1. **What do `-ldflags="-s -w"` do?**
   → `-s` strips the symbol table and debug info from the binary. `-w` strips the DWARF debugging information. Together they reduce binary size by 20-30%. The tradeoff: panic stack traces show less information, and you can't use `delve` to debug the stripped binary.

2. **How do you inject the Git commit hash into a Go binary?**
   → Declare a package-level `var GitCommit = "unknown"` and use `-ldflags "-X main.GitCommit=$(git rev-parse --short HEAD)"` at build time. The linker replaces the variable's initial value. Access it at runtime via the variable.
