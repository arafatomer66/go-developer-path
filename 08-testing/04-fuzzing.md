# Fuzzing

> Let the computer find the inputs that break your code.

## What
Fuzzing (Go 1.18+) automatically generates random inputs to find bugs. You write a fuzz function with seed corpus entries; the fuzzer mutates them to find inputs that cause panics or assertion failures.

## Why It Matters
Fuzzing finds edge cases humans miss — off-by-one errors, integer overflows, malformed input handling, encoding bugs. It's especially valuable for parsing code (JSON, XML, binary protocols) and security-sensitive functions.

## Key Concepts
- Fuzz function: `func FuzzXxx(f *testing.F)`
- `f.Add(seed...)` — seed corpus entries (known good inputs)
- `f.Fuzz(func(t *testing.T, args...) {...})` — the target function
- `go test -fuzz=FuzzXxx` — start fuzzing (runs until failure or `-fuzztime`)
- Failed inputs are saved to `testdata/fuzz/FuzzXxx/` — replayed as unit tests
- Types supported: `string`, `[]byte`, `int`, `bool`, and their variants
- `go test` (without `-fuzz`) runs seeds as unit tests — no fuzzing

## Code Examples

```go
package parse_test

import (
    "testing"
    "unicode/utf8"
)

// ── FUNCTION UNDER TEST ────────────────────────────────────────────
// Parse a simple key=value format
func ParseKV(s string) (key, value string, err error) {
    for i, r := range s {
        if r == '=' {
            return s[:i], s[i+1:], nil
        }
    }
    return "", "", fmt.Errorf("invalid format: no '=' in %q", s)
}

// Reverse a string (must handle UTF-8 correctly)
func Reverse(s string) string {
    runes := []rune(s)
    for i, j := 0, len(runes)-1; i < j; i, j = i+1, j-1 {
        runes[i], runes[j] = runes[j], runes[i]
    }
    return string(runes)
}

// ── BASIC FUZZ TEST ───────────────────────────────────────────────
func FuzzParseKV(f *testing.F) {
    // Seed corpus — known interesting inputs
    f.Add("key=value")
    f.Add("x=1")
    f.Add("=empty_key")
    f.Add("empty_value=")
    f.Add("no_equals")

    f.Fuzz(func(t *testing.T, s string) {
        key, value, err := ParseKV(s)
        if err != nil {
            return // invalid input — that's fine
        }
        // If parsing succeeded, key + "=" + value must round-trip
        if key+"="+value != s {
            t.Errorf("round-trip failed: input=%q key=%q value=%q", s, key, value)
        }
    })
}

// ── FUZZ REVERSE ──────────────────────────────────────────────────
func FuzzReverse(f *testing.F) {
    f.Add("Hello, World!")
    f.Add("Go")
    f.Add("")
    f.Add("a")
    f.Add("racecar") // palindrome

    f.Fuzz(func(t *testing.T, s string) {
        // Invariant: reversing twice gives original
        rev := Reverse(s)
        doubleRev := Reverse(rev)
        if doubleRev != s {
            t.Errorf("double reverse: got %q, want %q", doubleRev, s)
        }

        // Invariant: reversed string has same rune count
        if utf8.RuneCountInString(rev) != utf8.RuneCountInString(s) {
            t.Errorf("rune count changed: original=%q reversed=%q", s, rev)
        }

        // Invariant: reversed is valid UTF-8
        if !utf8.ValidString(rev) {
            t.Errorf("reversed string is invalid UTF-8: %q", rev)
        }
    })
}

// ── FUZZ JSON PARSING ─────────────────────────────────────────────
func FuzzJSONRoundTrip(f *testing.F) {
    f.Add(`{"name":"Alice","age":30}`)
    f.Add(`{}`)
    f.Add(`{"key":null}`)

    f.Fuzz(func(t *testing.T, data []byte) {
        var v map[string]any
        if err := json.Unmarshal(data, &v); err != nil {
            return // invalid JSON — expected
        }

        // If unmarshal succeeds, marshal should also succeed
        out, err := json.Marshal(v)
        if err != nil {
            t.Errorf("marshal failed after successful unmarshal: %v", err)
        }
        _ = out
    })
}

// ── MULTIPLE FUZZ ARGS ────────────────────────────────────────────
func FuzzAdd(f *testing.F) {
    f.Add(0, 0)
    f.Add(1, -1)
    f.Add(100, -100)

    f.Fuzz(func(t *testing.T, a, b int) {
        result := Add(a, b)
        // Commutativity invariant
        if Add(b, a) != result {
            t.Errorf("Add(%d,%d) != Add(%d,%d)", a, b, b, a)
        }
        // Addition doesn't decrease both inputs
        if a >= 0 && b >= 0 && result < a {
            t.Errorf("Add(%d,%d) = %d, expected >= %d", a, b, result, a)
        }
    })
}
```

**Running fuzzing:**
```bash
# Run seeds as unit tests (no fuzzing)
go test -run FuzzReverse

# Start fuzzing (runs indefinitely until failure or interrupt)
go test -fuzz=FuzzReverse

# Fuzz for 30 seconds
go test -fuzz=FuzzReverse -fuzztime=30s

# After a failure is found, reproduce it
go test -run FuzzReverse/testdata/fuzz/FuzzReverse/abc123

# See corpus
ls testdata/fuzz/FuzzReverse/
```

**What happens when fuzzer finds a bug:**
```
--- FAIL: FuzzReverse (0.52s)
    --- FAIL: FuzzReverse/seed#2 (0.00s)
        fuzz_test.go:38: rune count changed: original="Hello" reversed="..."
Failing input written to testdata/fuzz/FuzzReverse/deadbeef
```
The failing input is saved. Re-run `go test` to replay it as a regression test.

## Common Pitfalls

- **Fuzzing non-deterministic code** — if your function depends on time or random state, assertions will be flaky; isolate or inject the non-determinism
- **Overly strict invariants** — if your function legitimately returns different results for similar inputs, the fuzzer will "find bugs" that aren't real; assert only true invariants
- **Not seeding with edge cases** — `f.Add("")`, `f.Add(0)`, `f.Add(math.MaxInt64)` are good seeds for the fuzzer to mutate from

## Interview Questions

1. **What is fuzzing and how does it differ from unit tests?**
   → Unit tests use fixed, human-chosen inputs. Fuzzing automatically generates random mutations of seed inputs, exploring the input space to find crashes and assertion violations. Fuzzing finds edge cases humans don't think of.

2. **What happens when Go's fuzzer finds a failing input?**
   → The failing input is written to `testdata/fuzz/FuzzXxx/<hash>`. Subsequent `go test` runs replay it as a regular (non-fuzz) test, making it a permanent regression test. The file is committed to source control.

3. **What makes a good fuzz invariant?**
   → Something that must always be true regardless of input: round-trip encoding/decoding, `reverse(reverse(s)) == s`, `len(sorted) == len(input)`, no panic on any valid UTF-8 input, output is always valid JSON. Avoid asserting specific values — assert properties.
