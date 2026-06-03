# Go Developer Path

> Everything a developer needs to learn Go — from zero to production-ready.

```
   ____
  / ___| ___
 | |  _ / _ \
 | |_| | (_) |
  \____|\___/   Developer Path
```

Go is simple by design but deep in practice. This repo covers every concept you'll encounter — from writing your first `Hello, World!` to profiling goroutine leaks, implementing generics, and deploying static binaries. Every topic includes real, annotated code examples and interview angles.

---

## Learning Path

```
BEGINNER                    INTERMEDIATE                 ADVANCED
─────────────────           ─────────────────────────    ──────────────────────────
01 Fundamentals         →   03 Methods & Interfaces   →  06 Generics
02 Data Structures      →   04 Error Handling         →  10 Performance
09 Modules & Tooling    →   05 Concurrency (start)    →  05 Concurrency (patterns)
07 Standard Library     →   08 Testing                →  14 Advanced Topics
                            12 Web                       11 Patterns
                            13 Database                  15 Deployment
```

---

## Categories

| # | Category | Level | Files | What You'll Learn |
|---|----------|-------|-------|-------------------|
| 01 | [Fundamentals](./01-fundamentals/) | Beginner | 6 | Variables, types, control flow, functions, packages |
| 02 | [Data Structures](./02-data-structures/) | Beginner–Mid | 4 | Slices, maps, structs, pointers |
| 03 | [Methods & Interfaces](./03-methods-interfaces/) | Intermediate | 4 | Methods, interfaces, embedding, type assertions |
| 04 | [Error Handling](./04-error-handling/) | Intermediate | 4 | error interface, custom errors, panic/recover, wrapping |
| 05 | [Concurrency](./05-concurrency/) | Intermediate–Adv | 7 | Goroutines, channels, select, sync, context, atomic, patterns |
| 06 | [Generics](./06-generics/) | Advanced | 3 | Type parameters, constraints, generic data structures |
| 07 | [Standard Library](./07-standard-library/) | All Levels | 9 | fmt, os/io, strings, time, net/http, json, sql, regexp, slog |
| 08 | [Testing](./08-testing/) | Intermediate | 5 | Unit tests, table-driven, benchmarks, fuzzing, mocking |
| 09 | [Modules & Tooling](./09-modules-tooling/) | Beginner–Mid | 4 | go modules, toolchain, build tags, workspaces |
| 10 | [Performance](./10-performance/) | Advanced | 4 | pprof, escape analysis, string/slice opts, GC tuning |
| 11 | [Patterns](./11-patterns/) | Intermediate–Adv | 6 | Functional options, middleware, worker pool, pipeline, DI |
| 12 | [Web](./12-web/) | Intermediate–Adv | 5 | HTTP server, routing, Gin/Echo/Fiber, REST, WebSockets/gRPC |
| 13 | [Database](./13-database/) | Intermediate–Adv | 4 | database/sql, GORM, sqlx/pgx, migrations |
| 14 | [Advanced Topics](./14-advanced-topics/) | Advanced | 6 | Reflection, unsafe, go:embed, CGO, plugins, memory model |
| 15 | [Deployment](./15-deployment/) | Intermediate | 4 | Cross-compilation, Docker, build flags, static binaries |

**Total: 75 concept files across 15 categories**

---

## File Format

Every file follows this structure:

```
## What        — concise definition
## Why         — real-world relevance
## Key Concepts — bulleted list of critical points
## Code Examples — annotated, runnable Go code
## Common Pitfalls — what trips up developers
## Interview Questions — Q + answer hint
```

---

## Quick Reference

| Task | Go way |
|------|--------|
| Declare variable | `x := 42` or `var x int = 42` |
| Multiple return | `func f() (int, error)` |
| Goroutine | `go func() { ... }()` |
| Channel send/recv | `ch <- v` / `v := <-ch` |
| Handle error | `if err != nil { return err }` |
| Interface check | `var _ io.Reader = (*MyType)(nil)` |
| Defer | `defer file.Close()` |
| Type assert | `v, ok := x.(string)` |
| Generics | `func Map[T, U any](s []T, f func(T) U) []U` |
| Embed file | `//go:embed static/` |

---

## Prerequisites

- Any programming background (Go is a great first systems language too)
- Go installed: https://go.dev/dl/
- Basic terminal usage

---

*Built as a reference — not a course. Jump to what you need.*
