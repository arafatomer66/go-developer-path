# Static Binaries

> One binary, copy it anywhere — no runtime dependencies needed.

## What
Go produces statically-linked binaries by default (with `CGO_ENABLED=0`). The binary includes all dependencies — no shared libraries, no runtime installation, no "works on my machine." Copy the binary and run it.

## Why It Matters
Static binaries simplify deployment enormously: copy to a server, set executable bit, run. No need for package managers, virtual environments, runtime versions, or dependency management on the target machine.

## Code Examples

```bash
# ── PRODUCE STATIC BINARY ─────────────────────────────────────────
CGO_ENABLED=0 go build -o server ./cmd/server

# Verify it's static (Linux)
ldd server
# → not a dynamic executable   ← fully static!

# CGO binary (dynamic):
go build -o server ./cmd/server
ldd server
# → linux-vdso.so.1 (...)      ← has dynamic deps

# ── DEPLOY VIA SCP ────────────────────────────────────────────────
scp bin/server user@prod-server:/opt/myapp/server
ssh user@prod-server '/opt/myapp/server &'

# ── DEPLOY WITH SYSTEMD ────────────────────────────────────────────
# /etc/systemd/system/myapp.service
[Unit]
Description=My Go App
After=network.target

[Service]
ExecStart=/opt/myapp/server
WorkingDirectory=/opt/myapp
User=myapp
Restart=always
RestartSec=5
Environment=PORT=8080
Environment=DB_URL=postgres://...

[Install]
WantedBy=multi-user.target

# systemctl enable myapp && systemctl start myapp

# ── WHY CGO BREAKS STATIC LINKING ─────────────────────────────────
# If your code imports a package that uses CGO (e.g., net package on some
# systems, sqlite3), you need:
CGO_ENABLED=0 go build -tags netgo ./...
# -tags netgo: use pure-Go net package instead of system resolver

# ── MUSL vs GLIBC ────────────────────────────────────────────────
# If you must use CGO, link against musl for portability:
# (Alpine Linux uses musl, ubuntu uses glibc — incompatible)
# Build on Alpine to get musl binary:
docker run --rm -v $(pwd):/app -w /app golang:1.22-alpine \
  go build -o server ./cmd/server

# ── VERIFY BINARY ────────────────────────────────────────────────
file server
# server: ELF 64-bit LSB executable, x86-64, statically linked

# Size
du -sh server
# 8.4M server (typical for a simple API server)

# Run on any Linux x86-64:
./server
```

**Static binary benefits:**
```
✓ Zero runtime dependencies — copy and run
✓ Trivial Docker images — copy to scratch/distroless
✓ Faster startup — no dynamic linker resolution
✓ Simpler security — no shared library vulnerabilities
✓ Reliable — no "library not found" errors
✓ Easy horizontal scaling — identical binary on every instance
```

**When you can't avoid CGO (and thus dynamic linking):**
```
- C libraries without Go ports (some specialized hardware SDKs)
- SQLite (mattn/go-sqlite3 requires CGO; use modernc/sqlite for pure Go)
- Some database drivers (pgx is pure Go ✓, lib/pq is pure Go ✓)
- System calls not exposed by Go (rare)
```

## Interview Questions

1. **Why is Go's static binary model ideal for cloud-native deployments?**
   → No dependency management on target servers, trivial Docker images (copy binary to scratch), reproducible deployments (same binary = same behavior), and fast container startup. Contrast with Python/Node which need interpreters and `pip install` / `npm install` steps.

2. **What breaks static linking in Go?**
   → CGO. Any package that calls C code (even indirectly) creates dynamic dependencies. Solve with `CGO_ENABLED=0` (disables all CGO, uses pure-Go alternatives) or use pure-Go alternatives for CGO packages (e.g., `modernc.org/sqlite` instead of `mattn/go-sqlite3`).
