# Packages & Imports

> In Go, the package is the unit of code organization, compilation, and visibility.

## What
Every Go file belongs to a package. Packages group related functionality and control what is visible to other packages. An identifier starting with an uppercase letter is exported (public); lowercase is unexported (package-private).

## Why It Matters
Go's package system enforces clean boundaries: circular imports are a compile error, unused imports are a compile error, and visibility is enforced at compile time. This makes large codebases manageable.

## Key Concepts
- **Exported**: identifier starts with uppercase — visible outside the package
- **Unexported**: identifier starts with lowercase — only visible within the package
- `import "path/to/pkg"` — import path, not the package name
- Alias an import: `import myfmt "fmt"`
- Blank import for side effects: `import _ "net/http/pprof"`
- Dot import (avoid): `import . "fmt"` — imports all exported names into current namespace
- **`internal` packages** — can only be imported by code in the parent tree
- Package name ≠ directory name (though convention is they match)

## Code Examples

**Directory structure:**
```
myapp/
├── main.go
├── user/
│   ├── user.go      (package user)
│   └── validator.go (package user)
└── internal/
    └── db/
        └── db.go    (package db — only importable within myapp/)
```

```go
// user/user.go
package user

import "fmt"

// User is exported (uppercase)
type User struct {
    ID    int
    Name  string
    email string // unexported — not accessible outside this package
}

// New is exported — constructor pattern
func New(id int, name, email string) *User {
    return &User{ID: id, Name: name, email: email}
}

// GetEmail is exported — exposes unexported field via method
func (u *User) GetEmail() string {
    return u.email
}

// validate is unexported — internal helper
func validate(u *User) error {
    if u.Name == "" {
        return fmt.Errorf("name required")
    }
    return nil
}
```

```go
// main.go
package main

import (
    "fmt"

    // Standard library
    "os"
    "path/filepath"

    // Aliased import
    myfmt "fmt"

    // Third-party
    "github.com/someorg/somelib"

    // Blank import — side effect only (registers driver, pprof handler, etc.)
    _ "github.com/lib/pq"

    // Internal package — importable because main.go is inside myapp/
    "myapp/internal/db"

    // Your package
    "myapp/user"
)

func main() {
    u := user.New(1, "Alice", "alice@example.com")
    fmt.Println(u.Name)        // exported field — OK
    fmt.Println(u.GetEmail())  // exported method — OK
    // fmt.Println(u.email)   // COMPILE ERROR: unexported

    myfmt.Println("using aliased import")

    _ = os.Args
    _ = filepath.Join("a", "b")
    _ = somelib.Foo()
    _ = db.Connect()
}
```

**Package naming conventions:**
```go
// Package names are lowercase, single words
package user
package httputil
package strconv

// Use the package name like a noun: user.New(), http.Get()
// Bad: userutil, userhelper, userlib — too generic
// Bad: utils — means nothing

// Package path vs name can differ:
// import "golang.org/x/text/unicode/norm"
// used as: norm.NFC (package name is "norm")
```

**`internal` packages:**
```go
// myapp/internal/db/db.go — package db
// Can be imported by: myapp/* (anything under myapp/)
// CANNOT be imported by: otherpkg/* outside myapp/
// This enforces implementation hiding at the module boundary
```

**Init function for side effects:**
```go
// Registering a database driver
import _ "github.com/lib/pq" // calls pq's init() which registers "postgres" driver

// Registering pprof HTTP handlers
import _ "net/http/pprof" // registers /debug/pprof/* routes
```

## Common Pitfalls

- **Circular imports are a compile error** — `package a` imports `b`, `b` imports `a` → fails. Fix: extract shared types to a third package, or restructure
- **Import path ≠ package name**: `import "math/rand"` — the package name is `rand`, usage is `rand.Intn()`
- **Dot imports pollute namespace** — avoid in production code; fine in tests
- **`internal`** is enforced by the compiler, not by convention — you can't bypass it
- **Package-level `var` initialization order** within a file is dependency-based, not top-to-bottom

## Interview Questions

1. **What is the difference between exported and unexported identifiers in Go?**
   → Identifiers starting with an uppercase letter are exported (visible outside the package). Lowercase identifiers are package-private. Visibility is enforced at compile time — accessing an unexported identifier from another package is a compile error.

2. **Why does Go disallow circular imports?**
   → Circular imports would make compilation order ambiguous and create tightly coupled packages. Go's module system requires a DAG (directed acyclic graph) of dependencies. If two packages need to share a type, extract it to a third package.

3. **What is a blank import and when do you use it?**
   → `import _ "pkg"` imports a package solely for its side effects (its `init()` runs). Common uses: registering database drivers, HTTP handlers (pprof), image format decoders, etc.

4. **What is an `internal` package?**
   → A package in a directory named `internal` can only be imported by code rooted at the parent of the `internal` directory. It's a compiler-enforced way to hide implementation details while still splitting code across packages.
