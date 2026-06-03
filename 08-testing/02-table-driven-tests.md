# Table-Driven Tests

> The idiomatic Go way to test many cases without code duplication.

## What
Table-driven tests define a slice of test cases (inputs + expected outputs), then range over them calling the function under test. This is the dominant pattern in Go's own standard library.

## Why It Matters
Table-driven tests make adding new cases trivial (one line), give consistent error messages, enable running specific cases by name, and keep test logic separate from test data. They're the expected style in code reviews.

## Key Concepts
- Define `[]struct{ name, input, expected... }` — each entry is a test case
- Range and call `t.Run(tc.name, func(t *testing.T) {...})` for named subtests
- Use `t.Parallel()` inside subtests for concurrent execution (careful with closure capture!)
- Anonymous struct fields should be self-documenting: `name`, `input`, `want`, `wantErr`
- Test naming: `TestFunctionName_Scenario` or use table `name` field

## Code Examples

```go
package math_test

import (
    "errors"
    "fmt"
    "strings"
    "testing"
)

// ── FUNCTION UNDER TEST ────────────────────────────────────────────
func Divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a / b, nil
}

func ToUpperFirst(s string) string {
    if s == "" { return "" }
    return strings.ToUpper(s[:1]) + s[1:]
}

func ParseAge(s string) (int, error) {
    // ... implementation
    return 0, nil
}

// ── BASIC TABLE-DRIVEN TEST ────────────────────────────────────────
func TestDivide(t *testing.T) {
    tests := []struct {
        name    string
        a, b    float64
        want    float64
        wantErr bool
    }{
        {name: "positive", a: 10, b: 2, want: 5},
        {name: "negative dividend", a: -10, b: 2, want: -5},
        {name: "fractional", a: 1, b: 3, want: 0.3333},
        {name: "divide by zero", a: 10, b: 0, wantErr: true},
        {name: "zero dividend", a: 0, b: 5, want: 0},
    }

    for _, tc := range tests {
        tc := tc // capture range var (required pre Go 1.22)
        t.Run(tc.name, func(t *testing.T) {
            t.Parallel() // run subtests concurrently

            got, err := Divide(tc.a, tc.b)

            if tc.wantErr {
                if err == nil {
                    t.Errorf("expected error, got nil")
                }
                return
            }
            if err != nil {
                t.Fatalf("unexpected error: %v", err)
            }
            // For floats, use tolerance
            if abs(got-tc.want) > 0.001 {
                t.Errorf("Divide(%.1f, %.1f) = %.4f, want %.4f",
                    tc.a, tc.b, got, tc.want)
            }
        })
    }
}

func abs(x float64) float64 {
    if x < 0 { return -x }
    return x
}

// ── WITH SPECIFIC ERROR CHECKING ───────────────────────────────────
var ErrInvalidAge = errors.New("invalid age")

func TestParseAge(t *testing.T) {
    tests := []struct {
        name    string
        input   string
        want    int
        wantErr error // specific error to check with errors.Is
    }{
        {name: "valid", input: "25", want: 25},
        {name: "zero", input: "0", want: 0},
        {name: "negative", input: "-5", wantErr: ErrInvalidAge},
        {name: "too old", input: "200", wantErr: ErrInvalidAge},
        {name: "not a number", input: "abc", wantErr: ErrInvalidAge},
        {name: "empty", input: "", wantErr: ErrInvalidAge},
    }

    for _, tc := range tests {
        t.Run(tc.name, func(t *testing.T) {
            got, err := ParseAge(tc.input)

            if tc.wantErr != nil {
                if !errors.Is(err, tc.wantErr) {
                    t.Errorf("error = %v, wantErr %v", err, tc.wantErr)
                }
                return
            }
            if err != nil {
                t.Fatalf("unexpected error: %v", err)
            }
            if got != tc.want {
                t.Errorf("ParseAge(%q) = %d, want %d", tc.input, got, tc.want)
            }
        })
    }
}

// ── STRING TRANSFORMATION TEST ────────────────────────────────────
func TestToUpperFirst(t *testing.T) {
    tests := []struct {
        input string
        want  string
    }{
        {"hello", "Hello"},
        {"WORLD", "WORLD"},
        {"a", "A"},
        {"", ""},
        {"already Capital", "Already Capital"},
        {"123", "123"}, // non-letter first char
    }

    for _, tc := range tests {
        t.Run(fmt.Sprintf("input=%q", tc.input), func(t *testing.T) {
            got := ToUpperFirst(tc.input)
            if got != tc.want {
                t.Errorf("ToUpperFirst(%q) = %q, want %q", tc.input, got, tc.want)
            }
        })
    }
}

// ── MAP-BASED TABLE (alternative style) ───────────────────────────
func TestToUpperFirst_MapStyle(t *testing.T) {
    cases := map[string]struct {
        input, want string
    }{
        "lowercase word": {"hello", "Hello"},
        "empty string":   {"", ""},
        "single char":    {"x", "X"},
    }

    for name, tc := range cases {
        tc := tc
        t.Run(name, func(t *testing.T) {
            if got := ToUpperFirst(tc.input); got != tc.want {
                t.Errorf("got %q, want %q", got, tc.want)
            }
        })
    }
}
```

**Running specific cases:**
```bash
go test -run TestDivide                   # all Divide tests
go test -run TestDivide/positive          # only "positive" case
go test -run TestDivide/divide_by_zero    # spaces become _ in -run
go test -v -run TestDivide                # verbose output
```

**Table-driven with HTTP handler:**
```go
func TestUserHandler(t *testing.T) {
    tests := []struct {
        name       string
        method     string
        body       string
        wantStatus int
        wantBody   string
    }{
        {
            name:       "valid GET",
            method:     "GET",
            wantStatus: 200,
            wantBody:   `"name":"Alice"`,
        },
        {
            name:       "method not allowed",
            method:     "DELETE",
            wantStatus: 405,
        },
    }

    for _, tc := range tests {
        t.Run(tc.name, func(t *testing.T) {
            req := httptest.NewRequest(tc.method, "/users", strings.NewReader(tc.body))
            w := httptest.NewRecorder()

            userHandler(w, req)

            if w.Code != tc.wantStatus {
                t.Errorf("status = %d, want %d", w.Code, tc.wantStatus)
            }
            if tc.wantBody != "" && !strings.Contains(w.Body.String(), tc.wantBody) {
                t.Errorf("body %q does not contain %q", w.Body.String(), tc.wantBody)
            }
        })
    }
}
```

## Common Pitfalls

- **Loop variable capture in subtests (pre Go 1.22)** — `tc := tc` inside the loop before `t.Run` to capture each iteration's value when using `t.Parallel()`. In Go 1.22+, loop variables have per-iteration scope.
- **Table case name with spaces** — `go test -run` uses regex; spaces in names become `_` in `-run` patterns
- **Over-testing edge cases** — one table captures all; don't split into multiple functions when a table handles it cleanly
- **Not naming test cases** — unnamed cases give `#00`, `#01` in output; use meaningful names

## Interview Questions

1. **Why is the table-driven test pattern idiomatic in Go?**
   → It's used throughout Go's standard library, eliminates copy-paste between similar tests, makes adding new cases trivial (one struct literal), and produces clear, subtest-named failure messages. It separates test logic from test data cleanly.

2. **How do you run only one test case from a table?**
   → Use `go test -run TestName/case_name`. Subtest names use `/` as separator. Spaces in case names become `_`. This lets you debug one failing case without running all others.

3. **What's the `tc := tc` pattern and why was it needed?**
   → Before Go 1.22, loop variables were shared across iterations — all goroutines spawned in the loop captured the same `tc` pointer, so they all saw the last iteration's value. `tc := tc` creates a new variable per iteration. In Go 1.22+, loop variables have per-iteration semantics, making this unnecessary.
