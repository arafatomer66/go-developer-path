# text/template & html/template

> Go's built-in templating engine — safe, composable, and production-ready.

## What
`text/template` renders text output from data + template strings. `html/template` wraps it with automatic HTML escaping to prevent XSS — always use `html/template` for web output.

## Why It Matters
Every Go web app that renders HTML uses `html/template`. It's also used for code generation (`go generate`), config file rendering, email bodies, and CLI output formatting.

## Key Concepts
- Templates are parsed once, executed many times — parse at startup, not per-request
- `{{.}}` is the dot — the current data value passed to the template
- `html/template` auto-escapes all values — XSS-safe by default
- Pipelines: `{{.Name | html}}` chains functions
- Template sets: define sub-templates with `{{define}}`, call with `{{template}}`

## Code Examples

```go
package main

import (
    "html/template"
    "os"
    "strings"
)

// ── BASIC TEMPLATE ─────────────────────────────────────────────────
const tmpl = `Hello, {{.Name}}! You have {{.Count}} messages.`

type Data struct {
    Name  string
    Count int
}

func basic() {
    t := template.Must(template.New("greeting").Parse(tmpl))
    t.Execute(os.Stdout, Data{Name: "Alice", Count: 5})
    // → Hello, Alice! You have 5 messages.
}

// ── HTML TEMPLATE (XSS safe) ───────────────────────────────────────
const htmlTmpl = `
<!DOCTYPE html>
<html>
<body>
  <h1>{{.Title}}</h1>
  {{range .Items}}
    <p>{{.}}</p>
  {{end}}
</body>
</html>
`

func htmlExample() {
    t := template.Must(template.New("page").Parse(htmlTmpl))
    t.Execute(os.Stdout, map[string]any{
        "Title": "<script>alert('xss')</script>",  // auto-escaped!
        "Items": []string{"Go", "Rust", "Zig"},
    })
    // Title renders as: &lt;script&gt;alert(&#39;xss&#39;)&lt;/script&gt;
}

// ── TEMPLATE ACTIONS ──────────────────────────────────────────────
const actionsTmpl = `
{{/* comment */}}

{{if .IsAdmin}}
  <a>Admin Panel</a>
{{else if .IsUser}}
  <a>Dashboard</a>
{{else}}
  <a>Login</a>
{{end}}

{{range .Users}}
  <li>{{.Name}} — {{.Email}}</li>
{{else}}
  <li>No users found.</li>
{{end}}

{{with .Profile}}
  Bio: {{.Bio}}
{{end}}

Index: {{index .Items 0}}
`

// ── TEMPLATE FUNCTIONS ────────────────────────────────────────────
func withFuncs() {
    funcs := template.FuncMap{
        "upper":    strings.ToUpper,
        "truncate": func(s string, n int) string {
            if len(s) <= n {
                return s
            }
            return s[:n] + "..."
        },
    }

    t := template.Must(template.New("").Funcs(funcs).Parse(
        `{{.Name | upper}} — {{.Bio | truncate 50}}`,
    ))
    t.Execute(os.Stdout, map[string]string{
        "Name": "alice",
        "Bio":  "A long biography that might be truncated at some point",
    })
}

// ── TEMPLATE SETS (define + template) ────────────────────────────
const layoutTmpl = `
{{define "layout"}}
<!DOCTYPE html>
<html>
<head><title>{{template "title" .}}</title></head>
<body>
  {{template "content" .}}
</body>
</html>
{{end}}

{{define "title"}}My App{{end}}

{{define "content"}}
  <h1>Welcome, {{.Username}}!</h1>
{{end}}
`

func templateSet() {
    t := template.Must(template.New("").Parse(layoutTmpl))
    t.ExecuteTemplate(os.Stdout, "layout", map[string]string{
        "Username": "alice",
    })
}

// ── PARSING FROM FILES ────────────────────────────────────────────
func fromFiles() {
    // Parse all templates in directory
    t := template.Must(template.ParseGlob("templates/*.html"))
    // Or specific files:
    // t := template.Must(template.ParseFiles("templates/base.html", "templates/index.html"))

    t.ExecuteTemplate(os.Stdout, "index.html", nil)
}

// ── EMBED TEMPLATES (production pattern) ──────────────────────────
/*
//go:embed templates
var templatesFS embed.FS

func embeddedTemplates() {
    t := template.Must(template.ParseFS(templatesFS, "templates/*.html"))
    t.ExecuteTemplate(os.Stdout, "index.html", nil)
}
*/

// ── SAFE HTML VALUES ─────────────────────────────────────────────
func trustedHTML() {
    t := template.Must(template.New("").Parse(`<div>{{.Body}}</div>`))

    // This would be escaped by default:
    // t.Execute(os.Stdout, map[string]string{"Body": "<b>bold</b>"})
    // → <div>&lt;b&gt;bold&lt;/b&gt;</div>

    // To inject trusted HTML:
    t.Execute(os.Stdout, map[string]any{
        "Body": template.HTML("<b>bold</b>"), // mark as safe — only for trusted sources!
    })
    // → <div><b>bold</b></div>
}
```

## Common Pitfalls

```go
// ✗ Parsing template every request — slow
func handler(w http.ResponseWriter, r *http.Request) {
    t := template.Must(template.ParseFiles("index.html")) // parse each request
    t.Execute(w, data)
}

// ✓ Parse once at startup
var indexTmpl = template.Must(template.ParseFiles("index.html"))

func handler(w http.ResponseWriter, r *http.Request) {
    indexTmpl.Execute(w, data)
}

// ✗ Using text/template for HTML — XSS risk
import "text/template" // ← wrong for HTML

// ✓ Always use html/template for web output
import "html/template"

// ✗ Ignoring Execute error
t.Execute(w, data)

// ✓ Check for errors
if err := t.Execute(w, data); err != nil {
    log.Printf("template execute: %v", err)
}

// ✓ Buffer execution to handle errors before writing headers
var buf bytes.Buffer
if err := t.Execute(&buf, data); err != nil {
    http.Error(w, "template error", 500)
    return
}
w.Write(buf.Bytes())
```

## Interview Questions

1. **What is the difference between `text/template` and `html/template`?**
   → `html/template` wraps `text/template` and adds context-aware automatic escaping. It escapes values differently depending on where they appear: HTML body, attribute values, JavaScript, CSS, or URLs. Use `html/template` for any web output; `text/template` for non-HTML output (code generation, config files, emails).

2. **How do you prevent re-parsing templates on every request?**
   → Parse templates at application startup with `template.Must(template.ParseGlob(...))` and store as package-level or struct-level variables. Re-parse only when templates change (e.g., in development with a file watcher). `template.Must` panics on parse error, which is appropriate at startup.

3. **How do you pass a trusted HTML string without escaping it?**
   → Wrap the string in `template.HTML()`: `template.HTML("<b>safe</b>")`. Only do this for strings you fully control — never for user input. Similarly, `template.JS()`, `template.URL()`, and `template.CSS()` mark values as safe in those contexts.
