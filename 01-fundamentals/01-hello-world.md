# Hello World & Program Structure

> Every Go program starts with a package and a main function.

## What
A Go program is a collection of packages. The entry point is `func main()` inside `package main`. Everything — variables, types, logic — lives inside packages.

## Why It Matters
Understanding the program structure tells you how Go organizes code, how the compiler works, and why Go is so fast to compile (no circular imports, explicit dependencies).

## Key Concepts
- Every `.go` file must start with a `package` declaration
- `package main` is special — it produces an executable binary
- `import` brings in other packages (standard library or third-party)
- `func main()` is the entry point, takes no arguments, returns nothing
- Go uses `gofmt` for formatting — the style is non-negotiable
- Comments: `//` single line, `/* */` multi-line

## Code Examples

```go
// hello.go
package main

import (
    "fmt"
    "os"
)

func main() {
    fmt.Println("Hello, World!")

    // Print to stderr
    fmt.Fprintln(os.Stderr, "This goes to stderr")

    // Print with formatting
    name := "Go"
    fmt.Printf("Hello, %s!\n", name)
}
```

**Run it:**
```bash
go run hello.go

# Build a binary
go build -o hello hello.go
./hello

# Build for Linux from macOS
GOOS=linux GOARCH=amd64 go build -o hello-linux hello.go
```

**Multiple files in same package:**
```go
// greet.go
package main

func greet(name string) string {
    return "Hello, " + name + "!"
}

// main.go
package main

import "fmt"

func main() {
    fmt.Println(greet("World")) // greet() is in same package
}
```

**Package-level variables and init:**
```go
package main

import "fmt"

var version = "1.0.0" // package-level variable

func init() {
    // runs before main(), used for setup
    fmt.Println("init called, version:", version)
}

func main() {
    fmt.Println("main called")
}
// Output:
// init called, version: 1.0.0
// main called
```

## Common Pitfalls
- **Unused imports** cause a compile error — Go is strict about this
- **Unused variables** (inside functions) also cause compile errors
- `main` must be in `package main` — using any other package name won't produce a binary
- `init()` runs before `main()` even across imported packages — don't rely on init order across packages
- You can have multiple `init()` functions in a file; they all run in order

## Interview Questions

1. **What is the difference between `go run` and `go build`?**
   → `go run` compiles and immediately executes, leaving no binary. `go build` produces a binary on disk. Use `go build` for production artifacts.

2. **Can you have multiple `main` packages in a module?**
   → Yes. Each subdirectory with `package main` and a `main()` function is a separate executable. Common pattern: `cmd/server/main.go`, `cmd/cli/main.go`.

3. **What does `go fmt` do and why is it enforced?**
   → `go fmt` (via `gofmt`) formats code to the canonical Go style. It eliminates style debates and makes all Go code look consistent across projects.

4. **What happens if you import a package but don't use it?**
   → Compile error: `"pkg" imported and not used`. Use `_` (blank import) for side-effects only: `import _ "database/driver"`.
