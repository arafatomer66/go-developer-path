# go:embed

> Bundle static files, templates, and migrations directly into your binary.

## What
`//go:embed` (Go 1.16+) embeds files and directories into the binary at compile time. The embedded data is part of the binary — no external files needed at runtime. Essential for single-binary deployments.

## Key Concepts
- `//go:embed filename` — embed a single file into a string or `[]byte`
- `//go:embed dir/*` — embed all files in a directory into `embed.FS`
- `embed.FS` — a read-only filesystem for embedded files
- Glob patterns: `//go:embed static/**`
- Hidden files (`.hidden`) are excluded by default; use `all:` prefix to include them
- Embedded data is read-only at runtime

## Code Examples

```go
package main

import (
    "embed"
    "fmt"
    "io/fs"
    "net/http"
    "text/template"
)

// ── EMBED A STRING ────────────────────────────────────────────────
//go:embed config/default.yml
var defaultConfig string

// ── EMBED AS BYTES ────────────────────────────────────────────────
//go:embed static/logo.png
var logo []byte

// ── EMBED A DIRECTORY ──────────────────────────────────────────────
//go:embed static
var staticFiles embed.FS

//go:embed templates
var templateFiles embed.FS

//go:embed migrations
var migrationFiles embed.FS

// ── EMBED MULTIPLE ────────────────────────────────────────────────
//go:embed version.txt build.txt
var versionInfo string

// ── EMBED WITH ALL: (include hidden files) ────────────────────────
//go:embed all:config
var configDir embed.FS

func main() {
    // ── USE STRING EMBED ──────────────────────────────────────────
    fmt.Println(defaultConfig)

    // ── USE FS ────────────────────────────────────────────────────
    data, err := staticFiles.ReadFile("static/style.css")
    if err != nil {
        fmt.Println("error:", err)
    }
    fmt.Println("CSS size:", len(data))

    // ── SERVE EMBEDDED STATIC FILES ───────────────────────────────
    // Strip the "static/" prefix before serving
    subFS, _ := fs.Sub(staticFiles, "static")
    http.Handle("/static/", http.StripPrefix("/static/", http.FileServer(http.FS(subFS))))

    // ── TEMPLATES ─────────────────────────────────────────────────
    tmpl, err := template.ParseFS(templateFiles, "templates/*.html")
    if err != nil {
        panic(err)
    }
    tmpl.ExecuteTemplate(os.Stdout, "index.html", map[string]string{
        "Title": "Hello",
    })

    // ── WALK EMBEDDED FS ──────────────────────────────────────────
    fs.WalkDir(staticFiles, ".", func(path string, d fs.DirEntry, err error) error {
        if err != nil { return err }
        if !d.IsDir() {
            info, _ := d.Info()
            fmt.Printf("%s (%d bytes)\n", path, info.Size())
        }
        return nil
    })

    // ── MIGRATIONS ───────────────────────────────────────────────
    // Read migration files from embedded FS
    entries, _ := migrationFiles.ReadDir("migrations")
    for _, e := range entries {
        fmt.Println("migration:", e.Name())
    }
}
```

**Using embedded FS with golang-migrate:**
```go
import (
    "embed"
    "github.com/golang-migrate/migrate/v4"
    "github.com/golang-migrate/migrate/v4/source/iofs"
)

//go:embed migrations
var migrationsFS embed.FS

func runMigrations(dsn string) error {
    d, err := iofs.New(migrationsFS, "migrations")
    if err != nil { return err }
    m, err := migrate.NewWithSourceInstance("iofs", d, dsn)
    if err != nil { return err }
    return m.Up()
}
```

**Single-binary deployment:**
```bash
# Build single binary with all assets embedded
go build -o app ./cmd/server

# No external files needed:
./app  # serves HTML, CSS, JS, runs migrations — all from binary
```

## Common Pitfalls

- **Embed directive must be in same package** — the `//go:embed` directive must be in the same package as the variable it annotates
- **Embed directive must be directly above the var** — no blank lines between `//go:embed` and `var`
- **Hidden files excluded by default** — files starting with `.` or `_` are excluded; use `//go:embed all:dir` to include them
- **No dynamic embedding** — the path in `//go:embed` must be a string literal; you can't compute it at runtime

## Interview Questions

1. **What is `embed.FS` and how does it differ from `os.DirFS`?**
   → `embed.FS` is a read-only virtual filesystem with embedded content built into the binary. `os.DirFS` reads from the real filesystem at runtime. `embed.FS` enables single-binary deployments without external file dependencies.

2. **How do you serve embedded static files in a Go HTTP server?**
   → Get a sub-filesystem with `fs.Sub(embeddedFS, "static")` to strip the directory prefix, then use `http.FileServer(http.FS(subFS))` as the handler. Without `fs.Sub`, the path would be `/static/static/file.css`.
