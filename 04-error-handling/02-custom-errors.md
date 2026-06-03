# Custom Errors

> When your errors need to carry structured data, implement the error interface yourself.

## What
Custom errors are types that implement the `error` interface. They carry additional context — field names, status codes, retry info — that string-only errors can't express. Combined with `errors.Is` and `errors.As`, they enable precise error handling.

## Why It Matters
Real applications need to differentiate error types to give users meaningful messages, retry transient failures, return correct HTTP status codes, or log structured error data. Custom errors make this clean and type-safe.

## Key Concepts
- Any struct implementing `Error() string` is a valid error
- **Sentinel errors**: package-level `var Err... = errors.New(...)` for comparison
- **`errors.Is(err, target)`**: checks if any error in the chain matches target (using `==` or `Is()` method)
- **`errors.As(err, &target)`**: checks if any error in the chain is of target's type and unwraps into target
- Custom `Is()` method: implement on your error type for custom matching logic
- Pointer receivers on error types: `func (e *MyError) Error() string` — return `*MyError`, not `MyError`

## Code Examples

```go
package main

import (
    "errors"
    "fmt"
)

// ── SIMPLE CUSTOM ERROR ───────────────────────────────────────────
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation error: field=%s message=%s", e.Field, e.Message)
}

// ── ERROR WITH STATUS CODE ─────────────────────────────────────────
type HTTPError struct {
    StatusCode int
    Message    string
}

func (e *HTTPError) Error() string {
    return fmt.Sprintf("HTTP %d: %s", e.StatusCode, e.Message)
}

// Helpers
func NotFound(msg string) *HTTPError  { return &HTTPError{404, msg} }
func BadRequest(msg string) *HTTPError { return &HTTPError{400, msg} }

// ── SENTINEL ERRORS ───────────────────────────────────────────────
var (
    ErrNotFound   = errors.New("not found")
    ErrForbidden  = errors.New("forbidden")
    ErrTimeout    = errors.New("timeout")
)

// ── ERROR WITH CUSTOM IS() METHOD ─────────────────────────────────
type DBError struct {
    Code    int
    Message string
}

func (e *DBError) Error() string { return fmt.Sprintf("db error %d: %s", e.Code, e.Message) }

// Custom Is() — match by code rather than pointer equality
func (e *DBError) Is(target error) bool {
    if t, ok := target.(*DBError); ok {
        return e.Code == t.Code
    }
    return false
}

var ErrDBNotFound = &DBError{Code: 404, Message: "record not found"}
var ErrDBDuplicate = &DBError{Code: 409, Message: "duplicate key"}

// ── WRAPPING CUSTOM ERRORS ────────────────────────────────────────
func fetchUser(id int) error {
    if id <= 0 {
        return &ValidationError{Field: "id", Message: "must be positive"}
    }
    if id > 100 {
        return fmt.Errorf("fetchUser(%d): %w", id, ErrNotFound)
    }
    return nil
}

func processRequest(id int) error {
    if err := fetchUser(id); err != nil {
        return fmt.Errorf("processRequest: %w", err)
    }
    return nil
}

func main() {
    // ── errors.As — extract custom error type ─────────────────────
    err := processRequest(-1)
    if err != nil {
        var ve *ValidationError
        if errors.As(err, &ve) {
            // ve is populated with the ValidationError
            fmt.Printf("Field: %s, Issue: %s\n", ve.Field, ve.Message)
        }
    }

    // ── errors.Is — check sentinel through chain ───────────────────
    err = processRequest(999)
    if errors.Is(err, ErrNotFound) {
        fmt.Println("Resource not found — return 404") // prints
    }

    // Direct comparison (works for non-wrapped)
    _, httpErr := lookupItem(0)
    if errors.Is(httpErr, &HTTPError{StatusCode: 404}) {
        fmt.Println("404 error") // won't match — no custom Is()
    }

    var he *HTTPError
    if errors.As(httpErr, &he) {
        fmt.Printf("HTTP error: status=%d msg=%s\n", he.StatusCode, he.Message)
    }

    // ── Custom Is() — match by code ────────────────────────────────
    dbErr := fmt.Errorf("repo: %w", &DBError{Code: 404, Message: "user not found"})
    if errors.Is(dbErr, ErrDBNotFound) {
        fmt.Println("DB record not found (matched by code)") // prints
    }

    // ── Multiple error types ───────────────────────────────────────
    testErrors := []error{
        &ValidationError{Field: "email", Message: "invalid"},
        &HTTPError{StatusCode: 500, Message: "internal error"},
        ErrTimeout,
        nil,
    }

    for _, e := range testErrors {
        if e == nil {
            fmt.Println("success")
            continue
        }
        switch {
        case errors.Is(e, ErrTimeout):
            fmt.Println("timeout — retry")
        default:
            var ve *ValidationError
            var he *HTTPError
            switch {
            case errors.As(e, &ve):
                fmt.Println("validation:", ve.Field)
            case errors.As(e, &he):
                fmt.Printf("http %d\n", he.StatusCode)
            default:
                fmt.Println("unknown error:", e)
            }
        }
    }
}

func lookupItem(id int) (string, error) {
    if id == 0 {
        return "", NotFound("item not found")
    }
    return "item", nil
}
```

**errors.Join — combining multiple errors (Go 1.20+):**
```go
import "errors"

var errs []error
if err := validateName(""); err != nil    { errs = append(errs, err) }
if err := validateEmail("bad"); err != nil { errs = append(errs, err) }

if len(errs) > 0 {
    combined := errors.Join(errs...)
    fmt.Println(combined)
    // validation error: field=name message=required
    // validation error: field=email message=invalid
}
```

## Common Pitfalls

- **Returning concrete error type instead of `error`** — if you return `*MyError` instead of `error`, callers can't use standard error handling patterns; the nil check trap also applies
- **Using value receiver on error type** — if `Error()` uses a value receiver, both `T` and `*T` satisfy error, but `errors.As` typically looks for `*T`; use pointer receivers for consistency
- **`errors.As` requires a pointer to the target** — `errors.As(err, ve)` is wrong; use `errors.As(err, &ve)`
- **Don't embed `error` in your custom error** — it adds confusion; just implement `Error() string`

## Interview Questions

1. **How do you create a custom error type in Go?**
   → Define a struct and implement the `Error() string` method. Return the error as the `error` interface type. Use a pointer receiver so `errors.As` can match the concrete type.

2. **What's the difference between `errors.Is` and `errors.As`?**
   → `errors.Is` checks if any error in the chain matches a specific value (identity check, or custom `Is()` logic). `errors.As` checks if any error in the chain is of a specific type and populates a variable with that value. Use `Is` for sentinels, `As` for typed errors with data.

3. **When would you implement a custom `Is()` method on your error?**
   → When you want errors to match by semantic content rather than pointer identity. For example, a `DBError` where any error with the same code should match `errors.Is(err, ErrDBNotFound)` regardless of which pointer is used.

4. **Why should error types use pointer receivers?**
   → Pointer receivers ensure the type satisfies interfaces consistently. Also, `errors.As` typically looks for a `**MyError` when the target is `*MyError` — using pointer receivers ensures this works correctly.
