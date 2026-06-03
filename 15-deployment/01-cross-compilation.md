# Cross-Compilation

> Build a Linux binary from your Mac — one command, no tools installed.

## What
Go compiles natively for any target OS/architecture without installing a cross-compiler. Set `GOOS` and `GOARCH` environment variables and `go build` produces the correct binary.

## Supported Targets

```bash
# List all supported GOOS/GOARCH combinations
go tool dist list

# Common targets:
# linux/amd64    — most servers, cloud VMs
# linux/arm64    — AWS Graviton, Raspberry Pi 4, Apple M1 cloud
# darwin/amd64   — Intel Mac
# darwin/arm64   — Apple Silicon Mac
# windows/amd64  — Windows 64-bit
# windows/arm64  — Windows on ARM
```

## Code Examples

```bash
# ── CROSS-COMPILE ──────────────────────────────────────────────────
# Linux AMD64 (most common for servers)
GOOS=linux GOARCH=amd64 go build -o bin/server-linux-amd64 ./cmd/server

# Linux ARM64 (AWS Graviton, cheaper)
GOOS=linux GOARCH=arm64 go build -o bin/server-linux-arm64 ./cmd/server

# macOS (both architectures)
GOOS=darwin GOARCH=amd64 go build -o bin/server-mac-intel ./cmd/server
GOOS=darwin GOARCH=arm64 go build -o bin/server-mac-m1 ./cmd/server

# Windows
GOOS=windows GOARCH=amd64 go build -o bin/server.exe ./cmd/server

# Disable CGO for truly static binaries (required for many cross-compile scenarios)
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o bin/server ./cmd/server

# ── BUILD MATRIX (CI/CD) ───────────────────────────────────────────
# Makefile:
platforms:
	GOOS=linux GOARCH=amd64 go build -o dist/server-linux-amd64 ./cmd/server
	GOOS=linux GOARCH=arm64 go build -o dist/server-linux-arm64 ./cmd/server
	GOOS=darwin GOARCH=arm64 go build -o dist/server-darwin-arm64 ./cmd/server
	GOOS=windows GOARCH=amd64 go build -o dist/server-windows-amd64.exe ./cmd/server

# ── PRODUCTION BUILD FLAGS ────────────────────────────────────────
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
  go build \
  -ldflags "-s -w -X main.Version=$(git describe --tags --always)" \
  -trimpath \
  -o bin/server \
  ./cmd/server

# -s: strip symbol table
# -w: strip DWARF debug info
# -trimpath: remove local file paths from binary (reproducibility + privacy)
# -X: inject version string
```

**GitHub Actions matrix:**
```yaml
jobs:
  build:
    strategy:
      matrix:
        goos: [linux, darwin, windows]
        goarch: [amd64, arm64]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: '1.22' }
      - name: Build
        env:
          GOOS: ${{ matrix.goos }}
          GOARCH: ${{ matrix.goarch }}
          CGO_ENABLED: 0
        run: |
          go build -o dist/server-${{ matrix.goos }}-${{ matrix.goarch }} ./cmd/server
```

## Interview Questions

1. **How does Go cross-compile without a cross-compiler toolchain?**
   → Go's compiler is written in Go and generates code for any target directly. Set `GOOS` and `GOARCH`, and `go build` produces the correct machine code. No external cross-compiler (like gcc-aarch64-linux-gnu) is needed — unless you use CGO.

2. **Why does `CGO_ENABLED=0` matter for cross-compilation?**
   → CGO requires a C compiler for the target architecture. Pure Go (`CGO_ENABLED=0`) needs only the Go toolchain and produces fully static binaries that work on any compatible OS/arch without needing shared libraries installed.
