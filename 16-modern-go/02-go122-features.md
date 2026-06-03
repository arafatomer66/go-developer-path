# Go 1.22 — Range over Integers & Enhanced ServeMux

> Loop over integers directly, and use method+path routing in the standard library.

## What
Go 1.22 brought two high-impact changes: (1) `for range n` to iterate over integers without dummy variables, and (2) a dramatically upgraded `net/http.ServeMux` with method-based routing and path parameters.

## Code Examples

```go
package main

import (
    "fmt"
    "net/http"
)

// ── RANGE OVER INTEGERS ───────────────────────────────────────────
func rangeIntegers() {
    // Before 1.22:
    for i := 0; i < 5; i++ {
        fmt.Println(i) // 0 1 2 3 4
    }

    // Go 1.22+:
    for i := range 5 {
        fmt.Println(i) // 0 1 2 3 4
    }

    // Discard the value (just run N times)
    for range 3 {
        fmt.Println("hello")
    }

    // Useful patterns
    times := func(n int, fn func()) {
        for range n {
            fn()
        }
    }
    times(3, func() { fmt.Print(".") })

    // Build a slice of N elements
    squares := make([]int, 10)
    for i := range 10 {
        squares[i] = i * i
    }
    fmt.Println(squares)

    // Works with any integer type
    var n int64 = 5
    for i := range n {
        fmt.Println(i)
    }
}

// ── LOOP VARIABLE FIX (Go 1.22) ──────────────────────────────────
// Before 1.22, loop variables were shared — the closure capture bug:
func closureCaptureBug() {
    // PRE-1.22 (BUG):
    // funcs := make([]func(), 3)
    // for i := 0; i < 3; i++ {
    //     funcs[i] = func() { fmt.Println(i) }
    // }
    // for _, f := range funcs {
    //     f() // printed 3 3 3 — all captured the SAME i
    // }

    // GO 1.22 (FIXED): each iteration gets its own variable
    funcs := make([]func(), 3)
    for i := range 3 {
        funcs[i] = func() { fmt.Println(i) }
    }
    for _, f := range funcs {
        f() // prints 0 1 2 — each closure has its own i
    }
}

// ── ENHANCED net/http.ServeMux (Go 1.22) ─────────────────────────
func modernMux() {
    mux := http.NewServeMux()

    // Method-based routing (new in 1.22)
    mux.HandleFunc("GET /users", listUsers)
    mux.HandleFunc("POST /users", createUser)
    mux.HandleFunc("GET /users/{id}", getUser)
    mux.HandleFunc("PUT /users/{id}", updateUser)
    mux.HandleFunc("DELETE /users/{id}", deleteUser)

    // Nested path parameters
    mux.HandleFunc("GET /orgs/{org}/repos/{repo}", getRepo)

    // Wildcard matching
    mux.HandleFunc("GET /files/{path...}", serveFiles) // matches /files/a/b/c

    // Exact match (trailing slash behavior)
    mux.HandleFunc("GET /api/", apiRouter)   // matches /api/anything
    mux.HandleFunc("GET /api/v1", exactAPI)  // only matches /api/v1

    http.ListenAndServe(":8080", mux)
}

func listUsers(w http.ResponseWriter, r *http.Request) {
    // List all users
    w.Write([]byte(`{"users":[]}`))
}

func createUser(w http.ResponseWriter, r *http.Request) {
    // Create user from request body
    w.WriteHeader(http.StatusCreated)
}

func getUser(w http.ResponseWriter, r *http.Request) {
    // Extract path parameter — Go 1.22+
    id := r.PathValue("id")
    fmt.Fprintf(w, `{"id":%q}`, id)
}

func updateUser(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")
    fmt.Fprintf(w, "updating user %s", id)
}

func deleteUser(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")
    fmt.Fprintf(w, "deleting user %s", id)
}

func getRepo(w http.ResponseWriter, r *http.Request) {
    org := r.PathValue("org")
    repo := r.PathValue("repo")
    fmt.Fprintf(w, "org=%s repo=%s", org, repo)
}

func serveFiles(w http.ResponseWriter, r *http.Request) {
    path := r.PathValue("path")
    fmt.Fprintf(w, "serving: %s", path)
}

func apiRouter(w http.ResponseWriter, r *http.Request) {}
func exactAPI(w http.ResponseWriter, r *http.Request)  {}

// ── FULL REST ROUTER (stdlib only, Go 1.22) ───────────────────────
type UserHandler struct {
    // db *sql.DB
}

func (h *UserHandler) Register(mux *http.ServeMux) {
    mux.HandleFunc("GET /api/v1/users", h.List)
    mux.HandleFunc("POST /api/v1/users", h.Create)
    mux.HandleFunc("GET /api/v1/users/{id}", h.Get)
    mux.HandleFunc("PATCH /api/v1/users/{id}", h.Update)
    mux.HandleFunc("DELETE /api/v1/users/{id}", h.Delete)
}

func (h *UserHandler) List(w http.ResponseWriter, r *http.Request)   {}
func (h *UserHandler) Create(w http.ResponseWriter, r *http.Request) {}
func (h *UserHandler) Get(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")
    _ = id
}
func (h *UserHandler) Update(w http.ResponseWriter, r *http.Request) {}
func (h *UserHandler) Delete(w http.ResponseWriter, r *http.Request) {}
```

## Before vs After

```go
// ── ROUTING: Before 1.22 ─────────────────────────────────────────
// Required a third-party router (chi, gorilla/mux) for:
// - Method-based routing
// - Path parameters

// With gorilla/mux:
r := mux.NewRouter()
r.HandleFunc("/users/{id}", getUser).Methods("GET")
id := mux.Vars(r)["id"]

// ── ROUTING: After 1.22 ──────────────────────────────────────────
// Standard library handles it:
mux.HandleFunc("GET /users/{id}", getUser)
id := r.PathValue("id")

// ── LOOP: Before 1.22 ────────────────────────────────────────────
for i := 0; i < n; i++ { ... }

// ── LOOP: After 1.22 ────────────────────────────────────────────
for i := range n { ... }
```

## Interview Questions

1. **How does the new `net/http.ServeMux` in Go 1.22 change HTTP routing?**
   → Go 1.22's ServeMux added method-based routing (`"GET /path"`), path parameters (`{id}`), wildcard segments (`{path...}`), and `r.PathValue()`. This covers ~80% of what third-party routers were needed for, making simple REST APIs achievable with zero dependencies. Complex needs (middleware trees, route groups) still favor routers like `chi`.

2. **What was the loop variable bug fixed in Go 1.22?**
   → Before 1.22, all iterations of a `for` loop shared the same loop variable — closures that captured it would all see the final value after the loop completed. This was Go's most common beginner mistake (`go func() { use(i) }()` inside a loop). Go 1.22 changed the semantics: each iteration gets its own copy of the loop variable, so closures capture distinct values correctly.
