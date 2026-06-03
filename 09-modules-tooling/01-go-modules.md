# Go Modules

> Go's dependency management system — reproducible builds, versioned dependencies.

## What
Go modules (introduced Go 1.11, default since 1.16) manage dependencies using `go.mod` and `go.sum`. A module is a collection of related Go packages versioned together. `go.mod` declares the module path and dependencies; `go.sum` verifies their integrity.

## Why It Matters
Modules ensure reproducible builds — everyone gets the exact same dependency versions. They replaced `GOPATH`-based development and enable semantic versioning, private modules, and multi-module workspaces.

## Key Concepts
- `go mod init <module-path>` — create a new module
- `go.mod` — module name + Go version + dependencies
- `go.sum` — cryptographic hashes for verification
- `go get pkg@version` — add or update a dependency
- `go mod tidy` — add missing, remove unused modules
- `go mod vendor` — copy dependencies into `vendor/`
- Semantic versioning: `v1.2.3`, pre-release: `v1.0.0-beta.1`
- Major version >= v2 must be in the module path: `module github.com/foo/bar/v2`

## Code Examples

**go.mod file:**
```
module github.com/arafatomer66/myapp

go 1.22

require (
    github.com/gin-gonic/gin v1.9.1
    github.com/lib/pq v1.10.9
    golang.org/x/sync v0.6.0
)

require (
    // indirect dependencies (added by go mod tidy)
    github.com/bytedance/sonic v1.10.2 // indirect
)

// Replace a dependency with a local version
replace github.com/someorg/somepkg => ../somepkg

// Exclude a specific version
exclude github.com/badpkg v1.2.3
```

**go.sum file (auto-managed):**
```
github.com/gin-gonic/gin v1.9.1 h1:4idEAncQnU5cB7BeOkPtxjfCSye0AAm1R0RVIqJ+Jmg=
github.com/gin-gonic/gin v1.9.1/go.mod h1:hPrL7YrpYKXt5NLklCVijLg=
```

**Common module commands:**
```bash
# Initialize a new module
go mod init github.com/yourname/myproject

# Add a dependency (latest)
go get github.com/gin-gonic/gin

# Add a specific version
go get github.com/gin-gonic/gin@v1.9.1

# Upgrade to latest minor/patch
go get github.com/gin-gonic/gin@latest

# Remove unused, add missing dependencies
go mod tidy

# View dependency graph
go mod graph

# Download dependencies to cache
go mod download

# Verify checksums
go mod verify

# Copy deps to vendor/ (useful for reproducible CI builds)
go mod vendor
go build -mod=vendor ./...

# List all dependencies
go list -m all

# Show why a dependency is needed
go mod why github.com/some/pkg

# Show available versions
go list -m -versions github.com/gin-gonic/gin
```

**Multi-version (v2+):**
```go
// v2+ module must update go.mod
module github.com/myorg/mylib/v2

go 1.22

// And import paths in code:
import "github.com/myorg/mylib/v2/pkg"
```

**Private modules:**
```bash
# Tell go to fetch private modules from your VCS, not proxy
GONOSUMCHECK=github.com/myorg/* \
GOFLAGS=-mod=mod \
GONOSUMDB=github.com/myorg/* \
GOPRIVATE=github.com/myorg/* \
go get github.com/myorg/privaterepo
```

**Replace directive — local development:**
```
// go.mod — use local version during development
replace github.com/myorg/mylib => ../mylib
```

**Minimal version selection (MVS):**
```
Your app requires: A@v1.1, B@v1.0
A@v1.1 requires: C@v1.2
B@v1.0 requires: C@v1.1
→ Go selects C@v1.2 (minimum version that satisfies all requirements)
```
Go uses the minimum version that satisfies all requirements — not the latest. This makes builds reproducible and conservative.

## Common Pitfalls

- **Forgetting `go mod tidy`** after adding imports — `go.mod` won't reflect new dependencies; CI will fail
- **Committing `go.sum` changes without `go.mod` changes** — always commit both together
- **Not using `replace` for local development** — instead of `go get` on in-progress packages, use `replace` in go.mod to point to local directory
- **Major version not in import path** — if you release v2, you must update the module path in go.mod AND update all internal imports

## Interview Questions

1. **What is the purpose of `go.sum`?**
   → `go.sum` contains cryptographic hashes (SHA-256) of each module version's content. It ensures the dependencies you download are exactly what was used when the project was developed — detecting tampering or corruption. Both `go.mod` and `go.sum` should be committed.

2. **What does `go mod tidy` do?**
   → Ensures `go.mod` accurately reflects the imports in your code: adds missing modules and removes unused ones. Also updates `go.sum`. Run it after adding or removing imports and before committing.

3. **How does Go's minimum version selection (MVS) work?**
   → Instead of resolving to the latest compatible version, Go selects the minimum version that satisfies all requirements. This makes builds more predictable — upgrading a dependency only affects your build if you explicitly ask for it.

4. **How do you handle a dependency that has released a v2 (breaking change)?**
   → Import the v2 version using the major version suffix in the path: `import "github.com/foo/bar/v2"`. Update `go.mod` to require `github.com/foo/bar/v2 v2.x.y`. You can have both v1 and v2 imported in the same project if needed.
