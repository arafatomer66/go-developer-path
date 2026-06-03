# strings & strconv Packages

> String manipulation and type conversions — two packages you'll use in every project.

## What
`strings` provides functions for searching, splitting, replacing, and transforming strings. `strconv` handles conversions between strings and primitive types (`int`, `float64`, `bool`). Together they cover all string-handling needs in Go.

## Why It Matters
Strings are immutable in Go — every transformation creates a new string. Knowing which `strings` function to use (and when to use `strings.Builder` for building) prevents unnecessary allocations. `strconv` is essential for parsing user input, config values, and API data.

## Key Concepts
- Strings in Go are immutable byte slices (UTF-8)
- `strings.Builder` — efficient string concatenation (avoid `+` in loops)
- `strings.NewReader` — use a string as an `io.Reader`
- `strconv.Atoi`/`Itoa` — int ↔ string (most common)
- `strconv.ParseBool`, `ParseFloat`, `ParseInt` — with error handling
- `strconv.FormatBool`, `FormatFloat`, `FormatInt` — type → string with options

## Code Examples

```go
package main

import (
    "fmt"
    "strings"
    "strconv"
    "unicode"
)

func main() {
    s := "Hello, World!"

    // ── SEARCHING ────────────────────────────────────────────────
    fmt.Println(strings.Contains(s, "World"))    // true
    fmt.Println(strings.ContainsAny(s, "aeiou")) // true (any vowel)
    fmt.Println(strings.HasPrefix(s, "Hello"))   // true
    fmt.Println(strings.HasSuffix(s, "!"))        // true
    fmt.Println(strings.Index(s, "World"))        // 7
    fmt.Println(strings.LastIndex(s, "l"))        // 10
    fmt.Println(strings.Count(s, "l"))            // 3

    // ── TRANSFORMING ──────────────────────────────────────────────
    fmt.Println(strings.ToUpper(s))              // HELLO, WORLD!
    fmt.Println(strings.ToLower(s))              // hello, world!
    fmt.Println(strings.Title("hello world"))     // Hello World (deprecated; use golang.org/x/text)
    fmt.Println(strings.TrimSpace("  hi  "))      // "hi"
    fmt.Println(strings.Trim("***hi***", "*"))    // "hi"
    fmt.Println(strings.TrimLeft("***hi***", "*")) // "hi***"
    fmt.Println(strings.TrimPrefix("file.go", "file.")) // "go"
    fmt.Println(strings.TrimSuffix("file.go", ".go"))   // "file"

    // ── SPLITTING ─────────────────────────────────────────────────
    parts := strings.Split("a,b,c", ",")
    fmt.Println(parts)           // [a b c]
    fmt.Println(len(parts))      // 3

    // SplitN — limit number of parts
    parts2 := strings.SplitN("a:b:c:d", ":", 2)
    fmt.Println(parts2) // [a b:c:d]

    // Fields — split by whitespace
    words := strings.Fields("  foo bar  baz   ")
    fmt.Println(words) // [foo bar baz]

    // ── JOINING ───────────────────────────────────────────────────
    joined := strings.Join([]string{"a", "b", "c"}, "-")
    fmt.Println(joined) // a-b-c

    // ── REPLACING ─────────────────────────────────────────────────
    fmt.Println(strings.Replace("foo foo foo", "foo", "bar", 1))  // bar foo foo
    fmt.Println(strings.ReplaceAll("foo foo foo", "foo", "bar"))   // bar bar bar

    // ── BUILDING STRINGS ──────────────────────────────────────────
    // BAD: string concat in loop — O(n²) allocations
    // result := ""
    // for i := 0; i < 1000; i++ { result += strconv.Itoa(i) }

    // GOOD: strings.Builder
    var b strings.Builder
    for i := 0; i < 5; i++ {
        fmt.Fprintf(&b, "item-%d ", i)
    }
    fmt.Println(b.String()) // item-0 item-1 item-2 item-3 item-4

    // ── CUT (Go 1.18+) ────────────────────────────────────────────
    before, after, found := strings.Cut("user@example.com", "@")
    fmt.Println(before, after, found) // user example.com true

    // ── MAP (transform each rune) ─────────────────────────────────
    rot13 := strings.Map(func(r rune) rune {
        switch {
        case r >= 'a' && r <= 'z':
            return 'a' + (r-'a'+13)%26
        case r >= 'A' && r <= 'Z':
            return 'A' + (r-'A'+13)%26
        }
        return r
    }, "Hello, World!")
    fmt.Println(rot13) // Uryyb, Jbeyq!

    // ── UNICODE / RUNE CHECKS ─────────────────────────────────────
    fmt.Println(unicode.IsLetter('A'))  // true
    fmt.Println(unicode.IsDigit('5'))   // true
    fmt.Println(unicode.IsSpace(' '))   // true
    fmt.Println(unicode.ToUpper('a'))   // 65 ('A')

    // ── STRCONV ───────────────────────────────────────────────────
    // int ↔ string
    n := 42
    s2 := strconv.Itoa(n)         // "42"
    n2, err := strconv.Atoi("99") // 99, nil
    fmt.Println(s2, n2, err)

    _, err = strconv.Atoi("bad")
    fmt.Println(err) // strconv.Atoi: parsing "bad": invalid syntax

    // ParseInt with base and bit size
    n3, _ := strconv.ParseInt("FF", 16, 64) // 255
    n4, _ := strconv.ParseInt("11", 2, 64)  // 3 (binary)
    fmt.Println(n3, n4)

    // float
    f, _ := strconv.ParseFloat("3.14", 64)
    s3 := strconv.FormatFloat(f, 'f', 2, 64) // "3.14"
    fmt.Println(f, s3)

    // bool
    b2, _ := strconv.ParseBool("true")
    b3, _ := strconv.ParseBool("1")
    b4, _ := strconv.ParseBool("T")
    fmt.Println(b2, b3, b4) // true true true
    fmt.Println(strconv.FormatBool(true)) // "true"

    // Quote / Unquote
    q := strconv.Quote("hello\tworld\n")
    fmt.Println(q) // "hello\tworld\n"
}
```

## Common Pitfalls

- **`strings.Split("", ",")` returns `[""]` not `[]`** — a single element slice with empty string; check for empty input first
- **Using `+` in a loop** — O(n²) allocations; always use `strings.Builder`
- **`strconv.Atoi` vs `strconv.ParseInt`** — `Atoi` is `ParseInt(s, 10, 0)` — only base-10, int size; use `ParseInt` for base or size control
- **`strings.Replace` vs `strings.ReplaceAll`** — `Replace` with `n=-1` equals `ReplaceAll`; use `ReplaceAll` for clarity

## Interview Questions

1. **How do you efficiently concatenate many strings in Go?**
   → Use `strings.Builder`. It implements `io.Writer`, so you can `fmt.Fprintf(&b, ...)`. Call `b.String()` for the result. For joining a known slice: `strings.Join(slice, sep)`. Avoid `+` in loops — each `+` allocates a new string.

2. **What's the difference between `strings.Split` and `strings.Fields`?**
   → `Split(s, sep)` splits by an exact separator and always returns at least one element. `Fields(s)` splits by any whitespace and ignores leading/trailing whitespace. Use `Fields` for parsing whitespace-separated input.

3. **How do you convert a string to an int safely in Go?**
   → `n, err := strconv.Atoi(s)` — check `err` before using `n`. It returns `*strconv.NumError` which includes the specific failure reason. For base 16: `strconv.ParseInt(s, 16, 64)`.
