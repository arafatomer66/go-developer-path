# Routing

> From stdlib's improved mux to popular routers — choosing the right one.

## What
Routing maps HTTP method+path patterns to handler functions. Go 1.22 significantly improved `http.ServeMux` with method-based routing and path parameters. For complex needs, `chi` or `gorilla/mux` add more features.

## Code Examples

**stdlib ServeMux (Go 1.22+):**
```go
mux := http.NewServeMux()

// Method + path routing
mux.HandleFunc("GET /users", listUsers)
mux.HandleFunc("POST /users", createUser)
mux.HandleFunc("GET /users/{id}", getUser)         // path param
mux.HandleFunc("PUT /users/{id}", updateUser)
mux.HandleFunc("DELETE /users/{id}", deleteUser)
mux.HandleFunc("GET /users/{id}/posts", getUserPosts) // nested

// Wildcard
mux.HandleFunc("GET /static/{path...}", serveStatic) // path... matches rest

func getUser(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id") // "42" from /users/42
    // ...
}
```

**chi router (recommended for production):**
```go
import "github.com/go-chi/chi/v5"
import "github.com/go-chi/chi/v5/middleware"

r := chi.NewRouter()

// Global middleware
r.Use(middleware.Logger)
r.Use(middleware.Recoverer)
r.Use(middleware.Compress(5))

// Groups with middleware
r.Group(func(r chi.Router) {
    r.Use(authMiddleware)
    r.Get("/users", listUsers)
    r.Post("/users", createUser)
    r.Route("/users/{id}", func(r chi.Router) {
        r.Get("/", getUser)
        r.Put("/", updateUser)
        r.Delete("/", deleteUser)
        r.Get("/posts", getUserPosts)
    })
})

// Path parameters
func getUser(w http.ResponseWriter, r *http.Request) {
    id := chi.URLParam(r, "id") // "42"
}

http.ListenAndServe(":8080", r)
```

**URL parameter types with chi:**
```go
// Integer ID
r.Get("/items/{id:[0-9]+}", getItem)

// UUID
r.Get("/users/{uuid:[0-9a-f-]+}", getUser)

// Slug
r.Get("/posts/{slug:[a-z0-9-]+}", getPost)
```

## Interview Questions

1. **What did Go 1.22 add to `http.ServeMux`?**
   → Method-based routing (`GET /path`), path parameters (`{id}`), and wildcard patterns (`{path...}`). Before 1.22, ServeMux only matched by path prefix, requiring manual method checks inside handlers.

2. **When should you use a third-party router instead of stdlib?**
   → For: complex middleware composition, route groups, parameter type constraints (regex), sub-routers, or when you need features like request ID injection, CORS handling, or rate limiting built into the router. `chi` is popular because it's stdlib-compatible and composable.
