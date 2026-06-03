<div align="center">

```
  ██████╗  ██████╗     ██████╗ ███████╗██╗   ██╗
 ██╔════╝ ██╔═══██╗    ██╔══██╗██╔════╝██║   ██║
 ██║  ███╗██║   ██║    ██║  ██║█████╗  ██║   ██║
 ██║   ██║██║   ██║    ██║  ██║██╔══╝  ╚██╗ ██╔╝
 ╚██████╔╝╚██████╔╝    ██████╔╝███████╗ ╚████╔╝
  ╚═════╝  ╚═════╝     ╚═════╝ ╚══════╝  ╚═══╝
```

# Go Developer Path

**Everything a developer needs to learn Go — from zero to production-ready.**

[![Go Version](https://img.shields.io/badge/Go-1.22+-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev)
[![Topics](https://img.shields.io/badge/Topics-95-6F42C1?style=flat-square)](.)
[![Categories](https://img.shields.io/badge/Categories-17-0075CA?style=flat-square)](.)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

*Real code. Real pitfalls. Real interview questions.*

</div>

---

## Why This Repo?

Go is simple by design but deep in practice. Most resources teach syntax — this repo teaches **how Go actually works**: why slices share memory, how the scheduler multiplexes goroutines, what escape analysis does to your allocations, and why the nil interface trap bites everyone once.

Every topic includes:
- **Annotated, runnable code examples** — not snippets, full working programs
- **Common pitfalls** — what trips up developers coming from other languages
- **Interview Q&As** — what teams actually ask at Go interviews

---

## Learning Path

```
  BEGINNER                 INTERMEDIATE              ADVANCED
  ─────────────────────    ──────────────────────    ────────────────────────
  01 · Fundamentals    →   03 · Interfaces       →   06 · Generics
  02 · Data Structures →   04 · Error Handling   →   10 · Performance
  09 · Modules         →   05 · Concurrency ①    →   05 · Concurrency ②
  07 · Std Library     →   08 · Testing          →   14 · Advanced Topics
                           12 · Web              →   11 · Patterns
                           13 · Database         →   15 · Deployment
                           17 · CLI              →   16 · Modern Go (1.21–1.24)
```

---

## Categories

<table>
<tr>
<th>#</th>
<th>Category</th>
<th>Level</th>
<th>Files</th>
<th>What You'll Learn</th>
</tr>

<tr>
<td><strong>01</strong></td>
<td><a href="./01-fundamentals/">Fundamentals</a></td>
<td>🟢 Beginner</td>
<td>6</td>
<td>Variables, types, control flow, functions, packages, init()</td>
</tr>

<tr>
<td><strong>02</strong></td>
<td><a href="./02-data-structures/">Data Structures</a></td>
<td>🟢 Beginner</td>
<td>4</td>
<td>Slice header, map concurrency, struct tags, pointer semantics</td>
</tr>

<tr>
<td><strong>03</strong></td>
<td><a href="./03-methods-interfaces/">Methods & Interfaces</a></td>
<td>🟡 Intermediate</td>
<td>4</td>
<td>Value vs pointer receivers, implicit satisfaction, embedding, type assertions</td>
</tr>

<tr>
<td><strong>04</strong></td>
<td><a href="./04-error-handling/">Error Handling</a></td>
<td>🟡 Intermediate</td>
<td>4</td>
<td>error interface, custom errors, panic/recover, error wrapping chains</td>
</tr>

<tr>
<td><strong>05</strong></td>
<td><a href="./05-concurrency/">Concurrency</a></td>
<td>🔴 Intermediate–Adv</td>
<td>8</td>
<td>Goroutines, channels, select, sync primitives, sync.Cond, context, atomic, patterns</td>
</tr>

<tr>
<td><strong>06</strong></td>
<td><a href="./06-generics/">Generics</a></td>
<td>🔴 Advanced</td>
<td>3</td>
<td>Type parameters, constraints, ~T tilde syntax, generic data structures</td>
</tr>

<tr>
<td><strong>07</strong></td>
<td><a href="./07-standard-library/">Standard Library</a></td>
<td>🟢 All Levels</td>
<td>18</td>
<td>fmt, os/io, strings, time, net/http, JSON, database/sql, regexp, slog, template, os/exec, sort/slices/maps, flag, crypto, net/url, csv/xml, math/rand, bufio</td>
</tr>

<tr>
<td><strong>08</strong></td>
<td><a href="./08-testing/">Testing</a></td>
<td>🟡 Intermediate</td>
<td>5</td>
<td>Unit tests, table-driven, benchmarks, fuzzing, mocking patterns</td>
</tr>

<tr>
<td><strong>09</strong></td>
<td><a href="./09-modules-tooling/">Modules & Tooling</a></td>
<td>🟢 Beginner</td>
<td>4</td>
<td>go modules, toolchain, build tags, workspace mode</td>
</tr>

<tr>
<td><strong>10</strong></td>
<td><a href="./10-performance/">Performance</a></td>
<td>🔴 Advanced</td>
<td>4</td>
<td>pprof profiling, escape analysis, slice/string optimization, GC tuning</td>
</tr>

<tr>
<td><strong>11</strong></td>
<td><a href="./11-patterns/">Patterns</a></td>
<td>🔴 Intermediate–Adv</td>
<td>9</td>
<td>Functional options, middleware, worker pool, pipeline, fan-out, DI, rate limiting, config management, observability</td>
</tr>

<tr>
<td><strong>12</strong></td>
<td><a href="./12-web/">Web</a></td>
<td>🟡 Intermediate</td>
<td>5</td>
<td>HTTP server, routing, Gin/Echo/Fiber, REST patterns, WebSockets & gRPC</td>
</tr>

<tr>
<td><strong>13</strong></td>
<td><a href="./13-database/">Database</a></td>
<td>🟡 Intermediate</td>
<td>4</td>
<td>database/sql, GORM, sqlx/pgx, migrations</td>
</tr>

<tr>
<td><strong>14</strong></td>
<td><a href="./14-advanced-topics/">Advanced Topics</a></td>
<td>🔴 Advanced</td>
<td>7</td>
<td>Reflection, unsafe, go:embed, CGO, plugins, memory model, runtime package</td>
</tr>

<tr>
<td><strong>15</strong></td>
<td><a href="./15-deployment/">Deployment</a></td>
<td>🟡 Intermediate</td>
<td>4</td>
<td>Cross-compilation, Docker, build flags, static binaries</td>
</tr>


<tr>
<td><strong>16</strong></td>
<td><a href="./16-modern-go/">Modern Go</a></td>
<td>🔴 Advanced</td>
<td>4</td>
<td>Go 1.21 slices/maps/cmp, Go 1.22 range integers + ServeMux, Go 1.23 iterators, Go 1.24</td>
</tr>

<tr>
<td><strong>17</strong></td>
<td><a href="./17-cli/">CLI Development</a></td>
<td>🟡 Intermediate</td>
<td>2</td>
<td>Cobra framework, CLI patterns (output formatting, progress, exit codes)</td>
</tr>

</table>

**Total: 95 files · 17 categories · ~17,000 lines**

---

## File Format

Every file follows this exact structure — consistent across all 76 topics:

```
## What          — concise definition, 2-3 sentences
## Why It Matters — real-world relevance and use cases
## Key Concepts   — bulleted list of critical points to internalize
## Code Examples  — annotated, runnable Go code with comments
## Common Pitfalls — what trips up developers (especially from other languages)
## Interview Questions — Q + answer hint (what teams actually ask)
```

---

## Quick Reference

| Need | Go Syntax |
|------|-----------|
| Declare variable | `x := 42` or `var x int = 42` |
| Multiple return | `func f() (int, error)` |
| Launch goroutine | `go func() { ... }()` |
| Channel send/recv | `ch <- v` / `v := <-ch` |
| Handle error | `if err != nil { return err }` |
| Interface check | `var _ io.Reader = (*MyType)(nil)` |
| Defer cleanup | `defer file.Close()` |
| Type assert safe | `v, ok := x.(string)` |
| Generic function | `func Min[T cmp.Ordered](a, b T) T` |
| Embed file | `//go:embed static/` |
| Atomic counter | `atomic.AddInt64(&n, 1)` |
| Context timeout | `ctx, cancel := context.WithTimeout(ctx, 5*time.Second)` |
| Struct JSON tag | `` `json:"name,omitempty"` `` |
| Buffered channel | `ch := make(chan T, n)` |
| Close channel | `close(ch)` — only sender closes |

---

## What's Covered (Zero → Advanced)

<details>
<summary><strong>🟢 Beginner — Start here</strong></summary>

- Hello World, program structure, `go run` vs `go build`
- Variables, constants, `iota`, zero values
- All primitive types: int variants, float, bool, string, byte, rune
- Control flow: if/else, all `for` variants, `switch`, `defer`
- Functions: multiple returns, named returns, variadic, closures, `init()`
- Packages, exported vs unexported, blank imports, `internal`
- Arrays vs slices: the slice header, `append`, `copy`, slice tricks
- Maps: comma-ok idiom, concurrent safety, sets
- Structs: embedding, struct tags, zero values
- Pointers: `&`, `*`, `new()`, nil pointer, when to use
- Go modules: `go.mod`, `go.sum`, `go mod tidy`
- The toolchain: `go build`, `go test`, `go fmt`, `go vet`

</details>

<details>
<summary><strong>🟡 Intermediate — Build real programs</strong></summary>

- Methods on any type, value vs pointer receivers, method sets
- Interfaces: implicit satisfaction, composition, nil interface trap
- Embedding: composition over inheritance, promoted methods
- Type assertions, type switches, `errors.As`/`errors.Is`
- The `error` interface, sentinel errors, custom error types, wrapping with `%w`
- `panic` and `recover`, the Must pattern
- Goroutines: lifecycle, `sync.WaitGroup`, goroutine leaks
- Channels: buffered vs unbuffered, close, range, directional
- `select`: timeouts, done pattern, non-blocking with `default`
- `sync`: Mutex, RWMutex, WaitGroup, Once, Pool
- `context`: WithCancel, WithTimeout, WithValue, propagation
- Standard library deep dives: `fmt`, `io`, `strings`, `time`, `net/http`, `encoding/json`
- `database/sql`: parameterized queries, transactions, connection pooling
- Testing: table-driven tests, subtests, `t.Helper`, `httptest`
- Build tags, workspace mode, cross-compilation basics
- CLI tools: `flag` package, Cobra subcommands, output formatting
- Standard library extras: `text/template`, `os/exec`, `net/url`, `encoding/csv`, `bufio`
- Signal handling: graceful shutdown with `os/signal`, `SIGINT`/`SIGTERM`

</details>

<details>
<summary><strong>🔴 Advanced — Production-grade Go</strong></summary>

- Generics: type parameters, constraints, `~T`, generic data structures
- `sync/atomic`: Add, CAS, `atomic.Value`, `atomic.Int64`
- Concurrency patterns: worker pool, pipeline, fan-out/fan-in, singleflight, errgroup
- Performance profiling: `pprof`, CPU/heap/goroutine profiles, flamegraphs
- Escape analysis: stack vs heap, `go build -gcflags="-m"`, reducing allocations
- GC tuning: `GOGC`, `GOMEMLIMIT`, `runtime.MemStats`
- Slice/string optimizations: `strings.Builder`, pre-allocation, `sync.Pool`
- Functional options, middleware chaining, dependency injection
- gRPC: proto definitions, streaming, interceptors
- Reflection: `reflect.Type`, `reflect.Value`, struct field inspection
- `unsafe`: `Pointer`, `Sizeof`, `Offsetof`, zero-copy string/byte conversions
- `go:embed`: single files, directories, `embed.FS`, serving embedded assets
- CGO: calling C from Go, type conversions, `C.free`, cross-compilation tradeoffs
- Go Memory Model: happens-before, data races, `-race` detector
- GORM: associations, N+1 prevention with Preload, hooks, soft delete
- Database migrations: golang-migrate, embedded migrations, goose
- Docker multi-stage builds: scratch/distroless images, 5MB binaries
- Build flags: `-ldflags`, version injection, `-trimpath`, binary size reduction
- Rate limiting: token bucket, `golang.org/x/time/rate`, per-client limiters
- Configuration management: env vars, `godotenv`, Viper, fail-fast validation
- Observability: Prometheus metrics, health/liveness/readiness endpoints
- `sync.Cond`: condition variables, bounded queues, broadcast patterns
- `runtime` package: goroutine count, memory stats, stack traces, `debug.Stack()`
- `crypto`: SHA-256/HMAC, bcrypt passwords, `crypto/rand` tokens
- `sort`/`slices`/`maps` packages: classic and Go 1.21+ generic APIs
- `math`/`math/rand/v2`: numeric operations, secure and non-secure RNG
- Modern Go 1.21–1.24: built-in `min`/`max`/`clear`, generic type aliases, weak pointers
- Go 1.22: range over integers, loop variable fix, enhanced `ServeMux`
- Go 1.23: `iter.Seq` iterators, `range` over functions, lazy sequences
- Cobra CLI framework: subcommands, flags, shell completion, hooks

</details>

---

## Prerequisites

- Any programming background — Go is a great first systems language too
- Go installed: [go.dev/dl](https://go.dev/dl/)
- Basic terminal comfort

---

## Getting Started

```bash
# Clone
git clone https://github.com/arafatomer66/go-developer-path.git
cd go-developer-path

# Start reading based on your level:
# Beginner:      01-fundamentals/01-hello-world.md
# Intermediate:  05-concurrency/01-goroutines.md
# Advanced:      10-performance/01-profiling-pprof.md
```

---

<div align="center">

*Built as a reference — not a course. Jump to what you need.*

**[⭐ Star this repo](https://github.com/arafatomer66/go-developer-path)** if it helps you learn Go.

</div>
