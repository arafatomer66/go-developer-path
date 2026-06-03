# REST API Patterns

> Production-quality request/response patterns for Go APIs.

## What
Building consistent, well-structured REST APIs involves: request validation, standardized error responses, pagination, versioning, and proper HTTP status codes. These patterns make your API predictable and maintainable.

## Code Examples

```go
package main

import (
    "encoding/json"
    "net/http"
    "strconv"
)

// ── STANDARD RESPONSE ENVELOPE ────────────────────────────────────
type Response struct {
    Data    any    `json:"data,omitempty"`
    Error   string `json:"error,omitempty"`
    Message string `json:"message,omitempty"`
}

type PaginatedResponse struct {
    Data       any  `json:"data"`
    Page       int  `json:"page"`
    Limit      int  `json:"limit"`
    Total      int  `json:"total"`
    TotalPages int  `json:"total_pages"`
    HasNext    bool `json:"has_next"`
}

// ── RESPONSE HELPERS ──────────────────────────────────────────────
func writeJSON(w http.ResponseWriter, status int, data any) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(data)
}

func writeError(w http.ResponseWriter, status int, msg string) {
    writeJSON(w, status, Response{Error: msg})
}

func writeSuccess(w http.ResponseWriter, data any) {
    writeJSON(w, http.StatusOK, Response{Data: data})
}

func writeCreated(w http.ResponseWriter, data any) {
    writeJSON(w, http.StatusCreated, Response{Data: data})
}

// ── REQUEST PARSING ───────────────────────────────────────────────
type CreateUserRequest struct {
    Name  string `json:"name"`
    Email string `json:"email"`
    Age   int    `json:"age"`
}

func (r *CreateUserRequest) Validate() error {
    if r.Name == "" {
        return fmt.Errorf("name is required")
    }
    if r.Email == "" {
        return fmt.Errorf("email is required")
    }
    if r.Age < 0 || r.Age > 150 {
        return fmt.Errorf("age must be between 0 and 150")
    }
    return nil
}

func decodeJSON[T any](r *http.Request) (T, error) {
    var v T
    if err := json.NewDecoder(r.Body).Decode(&v); err != nil {
        return v, fmt.Errorf("invalid JSON: %w", err)
    }
    return v, nil
}

// ── PAGINATION ────────────────────────────────────────────────────
type PaginationParams struct {
    Page  int
    Limit int
}

func parsePagination(r *http.Request) PaginationParams {
    page, _ := strconv.Atoi(r.URL.Query().Get("page"))
    limit, _ := strconv.Atoi(r.URL.Query().Get("limit"))
    if page < 1 { page = 1 }
    if limit < 1 || limit > 100 { limit = 20 }
    return PaginationParams{Page: page, Limit: limit}
}

func (p PaginationParams) Offset() int {
    return (p.Page - 1) * p.Limit
}

// ── HANDLERS ──────────────────────────────────────────────────────
func listUsersHandler(w http.ResponseWriter, r *http.Request) {
    pg := parsePagination(r)
    // search := r.URL.Query().Get("q")
    // sort := r.URL.Query().Get("sort")

    users, total, err := getUsersFromDB(r.Context(), pg)
    if err != nil {
        writeError(w, http.StatusInternalServerError, "failed to fetch users")
        return
    }

    writeJSON(w, http.StatusOK, PaginatedResponse{
        Data:       users,
        Page:       pg.Page,
        Limit:      pg.Limit,
        Total:      total,
        TotalPages: (total + pg.Limit - 1) / pg.Limit,
        HasNext:    pg.Page*pg.Limit < total,
    })
}

func createUserHandler(w http.ResponseWriter, r *http.Request) {
    req, err := decodeJSON[CreateUserRequest](r)
    if err != nil {
        writeError(w, http.StatusBadRequest, err.Error())
        return
    }
    if err := req.Validate(); err != nil {
        writeError(w, http.StatusUnprocessableEntity, err.Error())
        return
    }

    user, err := createUserInDB(r.Context(), req)
    if err != nil {
        if errors.Is(err, ErrDuplicateEmail) {
            writeError(w, http.StatusConflict, "email already exists")
            return
        }
        writeError(w, http.StatusInternalServerError, "failed to create user")
        return
    }
    writeCreated(w, user)
}

// ── HTTP STATUS CODE GUIDE ────────────────────────────────────────
// 200 OK           — successful GET, PUT
// 201 Created      — successful POST that creates a resource
// 204 No Content   — successful DELETE (no body)
// 400 Bad Request  — malformed JSON, invalid format
// 401 Unauthorized — missing/invalid auth token
// 403 Forbidden    — valid token but insufficient permission
// 404 Not Found    — resource doesn't exist
// 409 Conflict     — duplicate resource (email exists)
// 422 Unprocessable Entity — validation failed (valid JSON, invalid data)
// 429 Too Many Requests    — rate limit exceeded
// 500 Internal Server Error — unexpected server error
// 503 Service Unavailable  — DB down, dependency unavailable

// ── API VERSIONING ────────────────────────────────────────────────
// URL versioning (most common):
// /api/v1/users
// /api/v2/users

// Header versioning (cleaner URLs, harder to test):
// Accept: application/vnd.myapi.v1+json

// Query param (avoid):
// /api/users?version=1
```

**Validation with multiple errors:**
```go
type ValidationErrors struct {
    Fields map[string]string `json:"fields"`
}

func (v *ValidationErrors) Error() string {
    return fmt.Sprintf("validation failed: %v", v.Fields)
}

func validateCreateUser(req CreateUserRequest) *ValidationErrors {
    errs := &ValidationErrors{Fields: make(map[string]string)}
    if req.Name == "" { errs.Fields["name"] = "required" }
    if req.Email == "" { errs.Fields["email"] = "required" }
    if len(req.Name) < 2 { errs.Fields["name"] = "minimum 2 characters" }
    if len(errs.Fields) > 0 { return errs }
    return nil
}

// In handler:
if errs := validateCreateUser(req); errs != nil {
    writeJSON(w, 422, Response{Error: "validation failed", Data: errs.Fields})
    return
}
```

## Interview Questions

1. **What's the difference between HTTP 400 and 422?**
   → 400 Bad Request: the request is syntactically invalid (malformed JSON, wrong Content-Type). 422 Unprocessable Entity: the request is syntactically valid JSON but semantically invalid (required field missing, email format wrong, value out of range).

2. **How do you implement pagination for a REST API?**
   → Accept `page` and `limit` query parameters. Calculate offset as `(page-1)*limit`. Return the current page, limit, total count, and total pages in the response. Include `has_next` for cursor-based consumers. Cap `limit` to a max (e.g., 100) to prevent abuse.
