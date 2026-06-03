# Unit Tests

> Go's testing is built in — no third-party framework needed for the basics.

## What
Go's `testing` package provides a minimal, clean testing framework. Test files end in `_test.go`, test functions start with `Test`, and `go test` runs them. Tests live alongside the code they test.

## Why It Matters
Tests in Go are first-class — the toolchain understands them, the race detector integrates with them, benchmarks are the same file, and test coverage is built in. Writing good tests is a professional expectation.

## Key Concepts
- Test file: `foo_test.go` (same package or `package foo_test` for black-box)
- Test function: `func TestXxx(t *testing.T)`
- `t.Error(...)` / `t.Errorf(...)` — mark failed, continue
- `t.Fatal(...)` / `t.Fatalf(...)` — mark failed, stop test immediately
- `t.Log(...)` / `t.Logf(...)` — output (only shown on failure unless `-v`)
- `t.Helper()` — mark as helper so error points to caller
- `t.Skip(...)` — skip test (not a failure)
- `t.Run(name, fn)` — subtests
- `t.Parallel()` — run test in parallel with others

## Code Examples

```go
// math/math.go
package math

func Add(a, b int) int { return a + b }
func Divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a / b, nil
}

func Abs(n int) int {
    if n < 0 { return -n }
    return n
}
```

```go
// math/math_test.go
package math

import (
    "errors"
    "testing"
)

// ── BASIC TEST ────────────────────────────────────────────────────
func TestAdd(t *testing.T) {
    result := Add(2, 3)
    if result != 5 {
        t.Errorf("Add(2, 3) = %d, want 5", result)
    }
}

// ── MULTIPLE ASSERTIONS ───────────────────────────────────────────
func TestDivide(t *testing.T) {
    // Success case
    result, err := Divide(10, 2)
    if err != nil {
        t.Fatalf("unexpected error: %v", err) // stop immediately
    }
    if result != 5.0 {
        t.Errorf("Divide(10, 2) = %f, want 5.0", result)
    }

    // Error case
    _, err = Divide(10, 0)
    if err == nil {
        t.Error("expected error for division by zero, got nil")
    }
}

// ── HELPER FUNCTION ───────────────────────────────────────────────
func assertEqual(t *testing.T, got, want int) {
    t.Helper() // makes error point to the caller, not this function
    if got != want {
        t.Errorf("got %d, want %d", got, want)
    }
}

func TestAbs(t *testing.T) {
    assertEqual(t, Abs(-5), 5)
    assertEqual(t, Abs(5), 5)
    assertEqual(t, Abs(0), 0)
}

// ── SUBTESTS ──────────────────────────────────────────────────────
func TestAddSubtests(t *testing.T) {
    t.Run("positive numbers", func(t *testing.T) {
        assertEqual(t, Add(2, 3), 5)
    })

    t.Run("negative numbers", func(t *testing.T) {
        assertEqual(t, Add(-2, -3), -5)
    })

    t.Run("zero", func(t *testing.T) {
        assertEqual(t, Add(0, 0), 0)
    })
}

// ── SKIP ──────────────────────────────────────────────────────────
func TestExpensive(t *testing.T) {
    if testing.Short() { // go test -short
        t.Skip("skipping slow test in short mode")
    }
    // ... slow test ...
}

// ── PARALLEL ──────────────────────────────────────────────────────
func TestParallel(t *testing.T) {
    t.Parallel() // run concurrently with other parallel tests

    result := Add(1, 1)
    if result != 2 {
        t.Errorf("got %d, want 2", result)
    }
}

// ── CLEANUP ───────────────────────────────────────────────────────
func TestWithCleanup(t *testing.T) {
    // Setup
    tmpDir := t.TempDir() // automatically cleaned up
    t.Cleanup(func() {
        // runs after test (and subtests) complete
        // t.TempDir() handles this, but custom resources need explicit cleanup
    })
    _ = tmpDir
}
```

**Black-box testing (package foo_test):**
```go
// user/user_test.go
package user_test // note: user_test, not user — tests only exported API

import (
    "testing"
    "myapp/user"
)

func TestNewUser(t *testing.T) {
    u, err := user.New("Alice", "alice@example.com")
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
    if u.Name != "Alice" {
        t.Errorf("name = %q, want %q", u.Name, "Alice")
    }
}
```

**Test main — setup and teardown:**
```go
func TestMain(m *testing.M) {
    // Setup before all tests in this package
    setupDB()

    code := m.Run() // run all tests

    // Teardown
    teardownDB()
    os.Exit(code)
}
```

**Running tests:**
```bash
go test ./...              # all packages
go test ./math/...         # specific package tree
go test -v ./...           # verbose (show all output)
go test -run TestAdd       # only TestAdd
go test -run TestAdd/zero  # only "zero" subtest
go test -short ./...       # skip tests that call t.Skip in short mode
go test -count=1 ./...     # disable test caching
go test -race ./...        # enable race detector
go test -cover ./...       # show coverage
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out  # view coverage in browser
```

## Common Pitfalls

- **Not using `t.Helper()`** in helper functions — error messages point to wrong line
- **Using `t.Fatal` in goroutines** — only the goroutine that called `testing.T` methods can use `t.Fatal`; use channels to communicate errors back
- **Global state in tests** — tests can run in any order and in parallel; avoid package-level state that persists between tests
- **Not resetting state** — if you mutate a shared resource, clean it up in `t.Cleanup` or restore it

## Interview Questions

1. **What's the difference between `t.Error` and `t.Fatal`?**
   → `t.Error` marks the test as failed but continues execution. `t.Fatal` marks as failed and stops the test immediately (calls `runtime.Goexit`). Use `t.Fatal` when subsequent steps depend on the failed assertion (e.g., can't dereference nil).

2. **How do subtests (`t.Run`) improve testing?**
   → Subtests let you group related test cases with descriptive names, run them independently (`go test -run TestAdd/zero`), and run them in parallel within a test. They give better failure messages and enable cleaner table-driven tests.

3. **What is a black-box test in Go?**
   → A test file using `package foo_test` instead of `package foo`. It can only access exported symbols, so it tests the public API as a user would. This ensures the public API is sufficient and prevents tests from relying on internal implementation details.
