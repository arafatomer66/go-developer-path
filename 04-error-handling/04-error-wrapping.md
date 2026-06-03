# Error Wrapping

> Add context to errors as they travel up the call stack — without losing the original.

## What
Error wrapping lets you annotate an error with additional context while preserving the original error for inspection. `fmt.Errorf("context: %w", err)` wraps an error; `errors.Unwrap`, `errors.Is`, and `errors.As` traverse the chain.

## Why It Matters
In production systems, errors travel through many layers (DB → repository → service → handler). Without wrapping, you see "record not found" with no idea where it came from. With wrapping, you see "handleRequest: getUser: queryDB: record not found" — a full trace.

## Key Concepts
- `%w` in `fmt.Errorf` wraps an error (Go 1.13+)
- `%v` in `fmt.Errorf` embeds the error message but does NOT wrap (no chain traversal)
- `errors.Unwrap(err)` returns the wrapped error (one level)
- `errors.Is(err, target)` traverses the entire chain for identity match
- `errors.As(err, &target)` traverses the chain for type match
- `errors.Join(errs...)` combines multiple errors (Go 1.20+)
- Implement `Unwrap() error` on custom errors to support chain traversal

## Code Examples

```go
package main

import (
    "errors"
    "fmt"
)

// ── SENTINEL FOR CHAIN DEMO ───────────────────────────────────────
var ErrNotFound = errors.New("not found")

// ── WRAPPING WITH %w ──────────────────────────────────────────────
func queryDB(id int) error {
    // Simulate DB miss
    return ErrNotFound
}

func getUser(id int) error {
    if err := queryDB(id); err != nil {
        return fmt.Errorf("getUser(%d): %w", id, err) // wrap with context
    }
    return nil
}

func handleRequest(id int) error {
    if err := getUser(id); err != nil {
        return fmt.Errorf("handleRequest: %w", err) // wrap again
    }
    return nil
}

// ── CUSTOM ERROR WITH UNWRAP ───────────────────────────────────────
type RequestError struct {
    Method string
    URL    string
    Err    error // wrapped error
}

func (e *RequestError) Error() string {
    return fmt.Sprintf("request %s %s: %v", e.Method, e.URL, e.Err)
}

func (e *RequestError) Unwrap() error { return e.Err } // enables errors.Is/As

// ── ERRORS.JOIN (Go 1.20+) ────────────────────────────────────────
type MultiError struct {
    Errors []error
}

func (m *MultiError) Error() string {
    msgs := make([]string, len(m.Errors))
    for i, e := range m.Errors {
        msgs[i] = e.Error()
    }
    return fmt.Sprintf("%d errors: %v", len(m.Errors), msgs)
}

func (m *MultiError) Unwrap() []error { return m.Errors } // Go 1.20+: multiple unwrap

func validateForm(name, email string) error {
    var errs []error
    if name == "" {
        errs = append(errs, fmt.Errorf("name: %w", ErrNotFound))
    }
    if email == "" {
        errs = append(errs, fmt.Errorf("email: %w", ErrNotFound))
    }
    if len(errs) > 0 {
        return errors.Join(errs...) // Go 1.20+
    }
    return nil
}

func main() {
    // ── CHAIN TRAVERSAL ───────────────────────────────────────────
    err := handleRequest(99)
    fmt.Println(err)
    // handleRequest: getUser(99): not found

    // errors.Is traverses the entire chain
    fmt.Println(errors.Is(err, ErrNotFound)) // true

    // errors.Unwrap — one level at a time
    unwrapped := errors.Unwrap(err)
    fmt.Println(unwrapped)                        // getUser(99): not found
    fmt.Println(errors.Unwrap(unwrapped))         // not found
    fmt.Println(errors.Unwrap(errors.Unwrap(unwrapped))) // <nil>

    // ── %v vs %w ──────────────────────────────────────────────────
    base := errors.New("base error")
    wrapped := fmt.Errorf("wrapped: %w", base)   // chain preserved
    embedded := fmt.Errorf("embedded: %v", base) // chain NOT preserved

    fmt.Println(errors.Is(wrapped, base))   // true
    fmt.Println(errors.Is(embedded, base))  // false — %v breaks chain

    // ── CUSTOM ERROR WITH UNWRAP ───────────────────────────────────
    reqErr := &RequestError{
        Method: "GET",
        URL:    "/api/users/99",
        Err:    ErrNotFound,
    }
    fmt.Println(errors.Is(reqErr, ErrNotFound)) // true — via Unwrap()
    fmt.Println(reqErr)
    // request GET /api/users/99: not found

    // ── ERRORS.JOIN ────────────────────────────────────────────────
    err2 := validateForm("", "")
    if err2 != nil {
        fmt.Println(err2)
        fmt.Println(errors.Is(err2, ErrNotFound)) // true — both wrapped errors contain it
    }

    err3 := validateForm("Alice", "alice@example.com")
    fmt.Println(err3) // <nil>

    // ── PRINTING ERROR CHAIN ───────────────────────────────────────
    err4 := fmt.Errorf("L3: %w", fmt.Errorf("L2: %w", fmt.Errorf("L1: %w", errors.New("root"))))
    for e := err4; e != nil; e = errors.Unwrap(e) {
        fmt.Println(e)
    }
    // L3: L2: L1: root
    // L2: L1: root
    // L1: root
    // root
}
```

**Wrapping best practices:**
```go
// Pattern: "functionName: %w" — adds function context to the chain
func openFile(path string) error {
    f, err := os.Open(path)
    if err != nil {
        return fmt.Errorf("openFile: %w", err) // %w, not %v
    }
    defer f.Close()
    return nil
}

// DON'T double-wrap unnecessarily
// BAD: return fmt.Errorf("outer: %w", fmt.Errorf("inner: %v", err))
// GOOD: return fmt.Errorf("outer.inner: %w", err)

// DON'T add "error" to error messages — it's redundant
// BAD: return fmt.Errorf("error opening file: %w", err)
// GOOD: return fmt.Errorf("openFile %q: %w", path, err)
```

## Common Pitfalls

- **Using `%v` instead of `%w`** — the error message is included but the chain is broken; `errors.Is` won't find the original
- **Wrapping errors at every layer** adds context but can make messages very long — find the right balance (one wrap per meaningful boundary, not every function)
- **Not implementing `Unwrap`** on custom error types — breaks `errors.Is` and `errors.As` traversal
- **`errors.Unwrap` only unwraps one level** — for full chain traversal, use `errors.Is`/`errors.As`

## Interview Questions

1. **What's the difference between `%w` and `%v` in `fmt.Errorf`?**
   → `%w` wraps the error, preserving the chain for `errors.Is`/`errors.As` traversal. `%v` formats the error's message as a string but breaks the chain — the original error cannot be retrieved programmatically.

2. **How does `errors.Is` traverse an error chain?**
   → It calls `Unwrap()` on the error and compares each unwrapped error with the target using `==`. If an error implements a custom `Is(target error) bool` method, that's used instead. It continues until a match is found or `Unwrap()` returns nil.

3. **How do you add context to an error without creating a new type?**
   → Use `fmt.Errorf("context: %w", err)`. This creates a new error with the added message while wrapping the original. `errors.Is(wrappedErr, originalErr)` still returns true.

4. **What is `errors.Join` and when would you use it?**
   → `errors.Join(errs...)` (Go 1.20+) combines multiple errors into one. The result's `Unwrap() []error` returns all errors, allowing `errors.Is`/`errors.As` to search all of them. Use it when validating multiple fields or running multiple operations where all failures should be reported.
