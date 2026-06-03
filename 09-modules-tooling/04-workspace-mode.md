# Workspace Mode

> Develop across multiple Go modules simultaneously without local `replace` directives.

## What
Go workspaces (Go 1.18+, `go work`) let you work with multiple modules together locally. Instead of adding `replace` directives to every module's `go.mod`, a `go.work` file at the root declares all local modules.

## Why It Matters
When developing a library and an app that uses it simultaneously, you need changes in the library to be immediately visible in the app without publishing. Workspaces solve this cleanly without polluting `go.mod`.

## Key Concepts
- `go.work` — workspace configuration file (do NOT commit to VCS)
- `go work init [dirs...]` — initialize workspace
- `go work use [dir]` — add a module to workspace
- `go work sync` — sync workspace builds
- `GOWORK=off` — disable workspace for a command
- `go.work` takes precedence over `replace` directives in `go.mod`

## Code Examples

**Directory structure:**
```
workspace/
├── go.work           ← workspace file
├── mylib/            ← library module
│   ├── go.mod
│   └── lib.go
└── myapp/            ← app using the library
    ├── go.mod
    └── main.go
```

**go.work:**
```
go 1.22

use (
    ./mylib
    ./myapp
)
```

**mylib/go.mod:**
```
module github.com/myorg/mylib

go 1.22
```

**myapp/go.mod:**
```
module github.com/myorg/myapp

go 1.22

require github.com/myorg/mylib v0.0.0-00010101000000-000000000000

replace github.com/myorg/mylib => ../mylib  // NOT needed with go.work
```

**Commands:**
```bash
# Initialize workspace at root
cd workspace
go work init ./mylib ./myapp

# Add a module later
go work use ./anothermodule

# Sync — updates go.sum in each module
go work sync

# Disable workspace temporarily
GOWORK=off go build ./...

# Verify workspace is active
go env GOWORK   # shows path to go.work, or "off" if disabled
```

**Workflow example:**
```bash
mkdir workspace && cd workspace
git clone github.com/myorg/mylib
git clone github.com/myorg/myapp
go work init ./mylib ./myapp

# Now edit mylib/lib.go...
# myapp immediately sees the changes
cd myapp
go build ./...  # uses local mylib, not published version
go test ./...   # tests use local mylib

# When done — push library, remove go.work before CI
# .gitignore:
echo "go.work" >> .gitignore
echo "go.work.sum" >> .gitignore
```

**go.work.sum:**
```
# Auto-generated, similar to go.sum
# Lists checksums for modules not in any module's go.sum
```

**vs. replace directive:**
```
# replace in go.mod — affects everyone who uses the module
replace github.com/myorg/mylib => ../mylib

# go.work — local only, doesn't affect go.mod
# Better: workspace is a developer tool, replace is a permanent directive
```

## Common Pitfalls

- **Committing `go.work`** — workspace files are for local development; add to `.gitignore`; CI should use published versions
- **Workspace not taking effect** — run `go env GOWORK` to verify; if empty, the workspace isn't initialized in the current directory tree
- **Modules outside the workspace** — modules not in `go.work` are fetched from the module proxy as usual, even if they exist locally

## Interview Questions

1. **What problem does workspace mode solve?**
   → Multi-module development — when you're working on a library and an app that imports it simultaneously. Without workspaces, you'd use `replace` directives that need to be added/removed from `go.mod` for every module in the graph. Workspaces provide a cleaner, non-invasive solution.

2. **Should `go.work` be committed to version control?**
   → No. It's a local developer tool. Add `go.work` and `go.work.sum` to `.gitignore`. CI should build using published module versions, not local workspace overrides.

3. **What's the difference between workspace mode and `replace` directives?**
   → `replace` in `go.mod` affects everyone who uses the module and must be removed before publishing. `go.work` is a local-only file that doesn't modify any module's `go.mod`. Workspaces are the preferred approach for multi-module development.
