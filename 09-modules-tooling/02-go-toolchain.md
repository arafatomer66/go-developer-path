# Go Toolchain

> The commands and tools that make up the Go developer experience.

## What
The Go toolchain (`go` command) handles compilation, testing, formatting, documentation, and more. Third-party tools like `golangci-lint` and `dlv` (debugger) extend the ecosystem.

## Why It Matters
Knowing the toolchain makes you faster. `go vet` catches bugs before runtime, `go generate` automates code generation, and profiling tools expose performance bottlenecks.

## Key Concepts
- `go build` — compile
- `go run` — compile and run
- `go test` — run tests
- `go fmt` / `goimports` — format code
- `go vet` — static analysis
- `go generate` — run code generators
- `go doc` — read documentation
- `go install` — install a binary
- `golangci-lint` — linting aggregator (essential for CI)
- `dlv` — Delve debugger

## Code Examples

```bash
# ── BUILD ────────────────────────────────────────────────────────
go build ./...                    # build all packages (no output for libraries)
go build -o bin/server ./cmd/server  # build specific binary
go build -v ./...                 # verbose: show packages being compiled

# Build with flags
go build -ldflags "-X main.Version=1.0.0 -s -w" -o bin/server ./cmd/server
# -s: strip debug info, -w: strip DWARF tables (smaller binary)
# -X: set a variable value at link time

# Cross-compile
GOOS=linux GOARCH=amd64 go build -o bin/server-linux ./cmd/server
GOOS=darwin GOARCH=arm64 go build -o bin/server-mac ./cmd/server
GOOS=windows GOARCH=amd64 go build -o bin/server.exe ./cmd/server

# ── RUN ──────────────────────────────────────────────────────────
go run main.go
go run ./cmd/server
go run ./...  # (usually not used — builds multiple mains)

# ── TEST ─────────────────────────────────────────────────────────
go test ./...                    # all packages
go test -v ./...                 # verbose
go test -race ./...              # race detector
go test -cover ./...             # coverage summary
go test -coverprofile=cov.out ./...
go tool cover -html=cov.out      # open coverage in browser
go test -bench=. -benchmem ./...  # benchmarks
go test -fuzz=FuzzMyFunc ./pkg/  # fuzzing

# ── FORMAT ───────────────────────────────────────────────────────
go fmt ./...                     # format all .go files
gofmt -w -l .                    # format and list changed files
goimports -w .                   # format AND fix imports (preferred)

# ── VET ──────────────────────────────────────────────────────────
go vet ./...                     # catch common mistakes:
# - wrong Printf format verbs
# - unreachable code
# - suspicious mutex usage
# - struct copies with locks
# - and more

# ── LINT (golangci-lint) ─────────────────────────────────────────
golangci-lint run ./...
golangci-lint run --fix          # auto-fix where possible
golangci-lint run --enable=gocritic,exhaustive

# .golangci.yml configuration:
# linters:
#   enable:
#     - errcheck
#     - staticcheck
#     - unused
#     - govet
#     - revive

# ── DOCUMENTATION ────────────────────────────────────────────────
go doc fmt.Printf                # show doc for Printf
go doc -all fmt                  # all docs in fmt package
go doc ./pkg/user                # docs for your package
godoc -http=:6060                # serve docs locally at localhost:6060

# ── GENERATE ─────────────────────────────────────────────────────
# In code:
//go:generate stringer -type=Direction
//go:generate mockgen -source=interfaces.go -destination=mocks/mock.go

go generate ./...                # run all generate directives

# ── INSTALL ──────────────────────────────────────────────────────
go install github.com/some/tool@latest  # install binary to $GOPATH/bin
go install ./cmd/server                 # install local binary

# ── MODULE GRAPH / DEPS ───────────────────────────────────────────
go list -m all                   # list all modules
go mod graph | head -20          # dependency graph
go mod why github.com/pkg/errors # why is this dep needed?

# ── ENVIRONMENT ──────────────────────────────────────────────────
go env                           # all Go environment variables
go env GOPATH GOROOT GOMODCACHE
go env -w GONOSUMDB=github.com/myorg/*

# ── CLEAN ────────────────────────────────────────────────────────
go clean -cache                  # remove build cache
go clean -testcache              # remove test cache (forces re-run)
go clean -modcache               # remove module cache
```

**Embed version info at build time:**
```go
// main.go
package main

import "fmt"

var (
    Version   = "dev"
    BuildTime = "unknown"
    GitCommit = "unknown"
)

func main() {
    fmt.Printf("version=%s built=%s commit=%s\n", Version, BuildTime, GitCommit)
}
```
```bash
go build \
  -ldflags "-X main.Version=$(git describe --tags) \
            -X main.BuildTime=$(date -u +%Y-%m-%dT%H:%M:%SZ) \
            -X main.GitCommit=$(git rev-parse --short HEAD)" \
  -o bin/server .
```

**`//go:generate` examples:**
```go
// Generate Stringer for an enum:
//go:generate stringer -type=Status

// Generate mocks:
//go:generate go run github.com/golang/mock/mockgen -source=repo.go -destination=mock_repo.go

// Run a custom script:
//go:generate bash generate.sh
```

## Interview Questions

1. **What does `go vet` check for?**
   → Common mistakes: wrong format verbs in `Printf` calls, copying mutexes, unreachable code, misuse of `sync.WaitGroup`, using `os.Exit` in tests, and more. It's static analysis that catches bugs the compiler doesn't.

2. **How do you inject version info into a Go binary at build time?**
   → Use `-ldflags "-X pkg.Variable=value"` at build time. The variable must be declared at package level as a `var` (not `const`). Common pattern: `var Version = "dev"` in `main.go`, overridden by CI: `-X main.Version=$(git describe --tags)`.

3. **What is `go generate` and how is it used?**
   → `go generate` scans Go source files for `//go:generate command` directives and runs them. It's used for code generation — creating string methods for enums (`stringer`), generating mocks, serialization code, etc. It's not run automatically by `go build` — you run it manually or in CI.
