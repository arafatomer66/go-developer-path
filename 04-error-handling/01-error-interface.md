# The Error Interface

> In Go, errors are values — and that changes everything about how you handle them.

## What
The `error` interface has one method: `Error() string`. Any type implementing this method is an error. Go functions signal failure by returning an `error` as the last return value — the caller is responsible for handling it.

## Why It Matters
Go's error model is explicit: every function that can fail says so in its signature. There's no hidden control flow (unlike exceptions). This makes error paths visible, forces callers to think about failures, and makes code easier to reason about.

## Key Concepts
- `error` is a built-in interface: `type error interface { Error() string }`
- Return `nil` to signal success; return an error value to signal failure
- `errors.New("message")` creates a simple error
- `fmt.Errorf("context: %v", err)` creates a formatted error
- Always handle errors — ignoring with `_` is almost always wrong
- Sentinel pattern: `var ErrNotFound = errors.New("not found")` for comparing errors
- Check errors with `==` (for sentinels) or `errors.Is` (for wrapped errors)

## Code Examples

```go
package main

import (
    "errors"
    "fmt"
    "strconv"
)

// ── BASIC ERROR RETURN ────────────────────────────────────────────
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

// ── SENTINEL ERRORS ───────────────────────────────────────────────
var (
    ErrNotFound   = errors.New("not found")
    ErrUnauthorized = errors.New("unauthorized")
    ErrInvalidInput = errors.New("invalid input")
)

type UserStore struct {
    users map[int]string
}

func (s *UserStore) GetUser(id int) (string, error) {
    name, ok := s.users[id]
    if !ok {
        return "", ErrNotFound
    }
    return name, nil
}

// ── FMT.ERRORF ────────────────────────────────────────────────────
func parseAge(s string) (int, error) {
    age, err := strconv.Atoi(s)
    if err != nil {
        return 0, fmt.Errorf("parseAge: invalid value %q: %v", s, err)
    }
    if age < 0 || age > 150 {
        return 0, fmt.Errorf("parseAge: age %d out of range [0, 150]", age)
    }
    return age, nil
}

// ── COMMON ERROR HANDLING PATTERNS ───────────────────────────────
func processUser(id int, store *UserStore) error {
    name, err := store.GetUser(id)
    if err != nil {
        return fmt.Errorf("processUser: %v", err) // add context
    }
    fmt.Println("processing:", name)
    return nil
}

func main() {
    // ── BASIC USAGE ───────────────────────────────────────────────
    result, err := divide(10, 2)
    if err != nil {
        fmt.Println("Error:", err)
        return
    }
    fmt.Println(result) // 5

    _, err = divide(10, 0)
    if err != nil {
        fmt.Println("Error:", err) // division by zero
    }

    // ── SENTINEL COMPARISON ────────────────────────────────────────
    store := &UserStore{users: map[int]string{1: "Alice"}}

    name, err := store.GetUser(1)
    if err != nil {
        fmt.Println(err)
    } else {
        fmt.Println(name) // Alice
    }

    _, err = store.GetUser(99)
    if errors.Is(err, ErrNotFound) { // use errors.Is for sentinel comparison
        fmt.Println("user not found — show 404")
    }
    if err == ErrNotFound { // also works for direct sentinel (not wrapped)
        fmt.Println("also works")
    }

    // ── PARSE WITH CONTEXT ─────────────────────────────────────────
    age, err := parseAge("abc")
    if err != nil {
        fmt.Println(err) // parseAge: invalid value "abc": strconv.Atoi: ...
    }

    age, err = parseAge("25")
    if err == nil {
        fmt.Println("age:", age) // 25
    }

    // ── MULTIPLE ERROR CHECKS ──────────────────────────────────────
    // Avoid deeply nested ifs — use early return
    err = processUser(1, store)
    if err != nil {
        fmt.Println("process error:", err)
    }

    // ── ERROR AS VALUE ─────────────────────────────────────────────
    // You can store errors, pass them around, compare them
    errs := []error{ErrNotFound, ErrUnauthorized, nil}
    for _, e := range errs {
        if e != nil {
            fmt.Println("Error:", e)
        }
    }
}
```

**Formatting errors with context (idiom):**
```go
// Each layer adds context without losing the original
func readConfig(path string) error {
    data, err := os.ReadFile(path)
    if err != nil {
        return fmt.Errorf("readConfig: %v", err) // add context
    }
    // parse...
    return nil
}

func startServer() error {
    if err := readConfig("/etc/app/config.json"); err != nil {
        return fmt.Errorf("startServer: %v", err)
    }
    return nil
}

// Error message: "startServer: readConfig: open /etc/app/config.json: no such file"
// Clear chain of context
```

**Checking the error string (bad pattern):**
```go
// BAD — brittle, breaks if error message changes
if err.Error() == "not found" { ... }

// GOOD — use sentinel errors or errors.Is
if errors.Is(err, ErrNotFound) { ... }
```

## Common Pitfalls

- **Ignoring errors with `_`** — almost always wrong unless you have a specific reason
- **Shadowing `err`** in multi-step logic — use a new variable or explicit check each time
- **Comparing wrapped errors with `==`** — use `errors.Is(err, target)` to handle wrapping
- **Empty error message** — `errors.New("")` is valid but confusing; always write meaningful messages
- **Returning a typed nil** — `return (*MyError)(nil)` returns a non-nil interface; always `return nil` from interface-returning functions

## Interview Questions

1. **What is the `error` interface in Go?**
   → It's a built-in interface with one method: `Error() string`. Any type implementing this method can be used as an error. This makes errors first-class values rather than special language constructs.

2. **Why does Go use explicit error returns instead of exceptions?**
   → Explicit errors make failure paths visible in code — callers can't accidentally ignore an error. Exceptions create hidden control flow that's hard to reason about. Go's model is more verbose but easier to understand, maintain, and test.

3. **What's the difference between `errors.New` and `fmt.Errorf`?**
   → `errors.New("msg")` creates a simple error with no formatting. `fmt.Errorf("context: %v", err)` supports format verbs and can wrap errors with `%w`. Use `errors.New` for static sentinel errors; use `fmt.Errorf` when you need to add context.

4. **When should you use `errors.Is` instead of `==` for error comparison?**
   → Use `errors.Is` when errors might be wrapped. `errors.Is(err, target)` traverses the error chain. Direct `==` only matches the top-level error. Since errors are often wrapped with context, `errors.Is` is the safe default.
