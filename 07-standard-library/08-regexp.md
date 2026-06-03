# regexp Package

> Regular expressions in Go — RE2 syntax, pre-compile for performance.

## What
The `regexp` package implements RE2 syntax regular expressions — a restricted but safe subset that guarantees linear-time matching (no catastrophic backtracking). Always pre-compile patterns.

## Why It Matters
Regex is essential for validation, parsing, and text extraction. Go's RE2 choice means patterns are safe in servers (no ReDoS vulnerabilities). Pre-compiling at init time and reusing the compiled regex is critical for performance.

## Key Concepts
- `regexp.Compile(pattern)` — returns `(*Regexp, error)` — use at init/setup
- `regexp.MustCompile(pattern)` — panics on invalid pattern — use for package-level vars
- RE2 syntax (no lookaheads, no backreferences)
- `re.MatchString(s)` — bool match
- `re.FindString(s)` — first match
- `re.FindAllString(s, n)` — all matches (n=-1 for all)
- `re.FindStringSubmatch(s)` — match + capture groups
- `re.ReplaceAllString(s, repl)` — replace matches
- `re.Split(s, n)` — split by regex

## Code Examples

```go
package main

import (
    "fmt"
    "regexp"
)

// Pre-compile at package level — shared, reusable
var (
    emailRegex = regexp.MustCompile(`^[a-zA-Z0-9._%+\-]+@[a-zA-Z0-9.\-]+\.[a-zA-Z]{2,}$`)
    phoneRegex = regexp.MustCompile(`^\+?[0-9\s\-]{7,15}$`)
    urlRegex   = regexp.MustCompile(`https?://[^\s]+`)
    digitRegex = regexp.MustCompile(`[0-9]+`)
    wordRegex  = regexp.MustCompile(`\b\w+\b`)
)

func main() {
    // ── MATCH ─────────────────────────────────────────────────────
    fmt.Println(emailRegex.MatchString("alice@example.com")) // true
    fmt.Println(emailRegex.MatchString("not-an-email"))      // false
    fmt.Println(phoneRegex.MatchString("+880 1234 567890"))  // true

    // ── FIND FIRST ────────────────────────────────────────────────
    s := "call us at 123-456-7890 or 098-765-4321"
    phoneNum := regexp.MustCompile(`\d{3}-\d{3}-\d{4}`)
    fmt.Println(phoneNum.FindString(s)) // 123-456-7890

    // ── FIND ALL ──────────────────────────────────────────────────
    all := phoneNum.FindAllString(s, -1) // -1 = all matches
    fmt.Println(all) // [123-456-7890 098-765-4321]

    // FindAllString with n=2: first 2 matches
    first2 := digitRegex.FindAllString("1a2b3c4d", 2)
    fmt.Println(first2) // [1 2]

    // ── CAPTURE GROUPS ────────────────────────────────────────────
    dateRegex := regexp.MustCompile(`(\d{4})-(\d{2})-(\d{2})`)
    match := dateRegex.FindStringSubmatch("today is 2026-06-03")
    if match != nil {
        fmt.Println("full:", match[0]) // 2026-06-03
        fmt.Println("year:", match[1]) // 2026
        fmt.Println("month:", match[2]) // 06
        fmt.Println("day:", match[3])   // 03
    }

    // All submatch occurrences
    all2 := dateRegex.FindAllStringSubmatch("2026-06-03 and 2025-12-25", -1)
    for _, m := range all2 {
        fmt.Printf("date=%s year=%s\n", m[0], m[1])
    }

    // Named groups
    namedRegex := regexp.MustCompile(`(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})`)
    match2 := namedRegex.FindStringSubmatch("2026-06-03")
    for i, name := range namedRegex.SubexpNames() {
        if i != 0 && name != "" {
            fmt.Printf("%s: %s\n", name, match2[i])
        }
    }

    // ── REPLACE ───────────────────────────────────────────────────
    // ReplaceAllString
    result := regexp.MustCompile(`\s+`).ReplaceAllString("hello   world  go", " ")
    fmt.Println(result) // hello world go

    // Replace with function
    result2 := digitRegex.ReplaceAllStringFunc("a1b2c3", func(s string) string {
        return "[" + s + "]"
    })
    fmt.Println(result2) // a[1]b[2]c[3]

    // ── SPLIT ─────────────────────────────────────────────────────
    parts := regexp.MustCompile(`[,\s]+`).Split("a, b,c  d", -1)
    fmt.Println(parts) // [a b c d]

    // ── FIND INDEX ────────────────────────────────────────────────
    idx := urlRegex.FindStringIndex("visit https://example.com now")
    if idx != nil {
        fmt.Println("URL at:", idx[0], "-", idx[1])
        fmt.Println(s[idx[0]:idx[1]]) // wait, s is different here
    }

    // ── VALIDATION FUNCTIONS ──────────────────────────────────────
    fmt.Println(isValidEmail("user@example.com")) // true
    fmt.Println(isValidEmail("bad-email"))        // false
}

func isValidEmail(s string) bool {
    return emailRegex.MatchString(s)
}

// ── COMPILE WITH OPTIONS ──────────────────────────────────────────
var (
    // Case-insensitive matching
    caseInsensitive = regexp.MustCompile(`(?i)hello`)
    // Multiline ^ and $ match line boundaries
    multiLine = regexp.MustCompile(`(?m)^item`)
    // Dot matches newline
    dotAll = regexp.MustCompile(`(?s).+`)
)
```

**Extract key-value pairs:**
```go
kvRegex := regexp.MustCompile(`(\w+)=(\w+)`)
text := "name=Alice age=30 city=Dhaka"
matches := kvRegex.FindAllStringSubmatch(text, -1)
for _, m := range matches {
    fmt.Printf("%s → %s\n", m[1], m[2])
}
// name → Alice
// age → 30
// city → Dhaka
```

## Common Pitfalls

- **Compiling regex in a loop** — each `regexp.Compile` call allocates; pre-compile at package level with `MustCompile`
- **Using `FindString` when no match** — returns `""` (empty string); use `MatchString` first or check length
- **RE2 doesn't support lookaheads** — `(?=...)`, `(?!...)` are not valid; restructure your pattern
- **`^` and `$` match string boundaries by default** — for line boundaries, use `(?m)` flag

## Interview Questions

1. **What's the difference between `regexp.Compile` and `regexp.MustCompile`?**
   → `Compile` returns `(*Regexp, error)` — use when the pattern comes from user input. `MustCompile` panics on invalid pattern — use for package-level variables with literal patterns (verified at development time, not runtime).

2. **Why does Go use RE2 instead of PCRE?**
   → RE2 guarantees linear-time matching regardless of input — no catastrophic backtracking (ReDoS). PCRE's backreferences and lookaheads can take exponential time on crafted inputs, which is a security risk in servers. The tradeoff: no backreferences or lookaheads in Go regex.

3. **How do capture groups work with `FindStringSubmatch`?**
   → Returns a `[]string` where index 0 is the full match and indices 1+ are capture groups in order. Named groups use `SubexpNames()` to map index to name.
