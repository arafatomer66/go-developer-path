# net/url — URL Parsing & Construction

> Parse, construct, and manipulate URLs without string splitting.

## What
`net/url` parses URLs into structured components (scheme, host, path, query, fragment) and builds URLs safely. It's essential for HTTP clients, API integrations, and redirect handling.

## Code Examples

```go
package main

import (
    "fmt"
    "net/url"
)

// ── PARSING URLS ──────────────────────────────────────────────────
func parseURL() {
    u, err := url.Parse("https://user:pass@api.example.com:8080/v1/users?page=2&limit=50#section")
    if err != nil {
        panic(err)
    }

    fmt.Println(u.Scheme)              // https
    fmt.Println(u.Host)                // api.example.com:8080
    fmt.Println(u.Hostname())          // api.example.com (without port)
    fmt.Println(u.Port())              // 8080
    fmt.Println(u.Path)                // /v1/users
    fmt.Println(u.RawQuery)            // page=2&limit=50
    fmt.Println(u.Fragment)            // section
    fmt.Println(u.User.Username())     // user
    password, _ := u.User.Password()
    fmt.Println(password)              // pass
}

// ── QUERY PARAMETERS ─────────────────────────────────────────────
func queryParams() {
    u, _ := url.Parse("https://api.example.com/search?q=golang&page=1&tag=web&tag=api")

    // Parse query string into map
    params := u.Query() // url.Values = map[string][]string

    fmt.Println(params.Get("q"))        // golang (first value)
    fmt.Println(params["tag"])          // [web api] (all values)
    fmt.Println(params.Get("missing"))  // "" (empty string, no error)

    // Add / set params
    params.Set("q", "go 1.21")         // overwrite
    params.Add("tag", "generics")      // append
    params.Del("page")                 // delete

    // Encode back
    u.RawQuery = params.Encode()
    fmt.Println(u.String())
    // https://api.example.com/search?q=go+1.21&tag=web&tag=api&tag=generics
}

// ── BUILDING URLS ─────────────────────────────────────────────────
func buildURL() {
    // Method 1: url.Values for query params
    base := "https://api.github.com/search/repositories"
    params := url.Values{}
    params.Set("q", "language:go stars:>1000")
    params.Set("sort", "stars")
    params.Set("order", "desc")
    params.Set("per_page", "30")

    fullURL := base + "?" + params.Encode()
    fmt.Println(fullURL)
    // https://api.github.com/search/repositories?order=desc&per_page=30&q=language%3Ago+stars%3A%3E1000&sort=stars

    // Method 2: url.URL struct
    u := &url.URL{
        Scheme: "https",
        Host:   "api.example.com",
        Path:   "/v1/users/123/posts",
    }
    q := u.Query()
    q.Set("include", "comments")
    u.RawQuery = q.Encode()
    fmt.Println(u.String())
}

// ── RELATIVE URL RESOLUTION ───────────────────────────────────────
func resolveRelative() {
    base, _ := url.Parse("https://example.com/api/v1/")
    ref, _ := url.Parse("../v2/users")

    resolved := base.ResolveReference(ref)
    fmt.Println(resolved) // https://example.com/api/v2/users
}

// ── URL ENCODING ─────────────────────────────────────────────────
func encoding() {
    // Encode a path segment (escapes /, ?, etc.)
    encoded := url.PathEscape("hello world/foo")
    fmt.Println(encoded) // hello%20world%2Ffoo

    // Encode a query value (encodes space as +)
    qEncoded := url.QueryEscape("hello world & more")
    fmt.Println(qEncoded) // hello+world+%26+more

    // Decode
    decoded, _ := url.QueryUnescape("hello+world+%26+more")
    fmt.Println(decoded) // hello world & more
}

// ── VALIDATE URL ──────────────────────────────────────────────────
func validateURL(raw string) bool {
    u, err := url.ParseRequestURI(raw)
    if err != nil {
        return false
    }
    return u.Scheme != "" && u.Host != ""
}

// ── BUILD API CLIENT URL (practical pattern) ──────────────────────
type APIClient struct {
    baseURL *url.URL
}

func NewAPIClient(baseURL string) (*APIClient, error) {
    u, err := url.Parse(baseURL)
    if err != nil {
        return nil, err
    }
    return &APIClient{baseURL: u}, nil
}

func (c *APIClient) BuildURL(path string, params map[string]string) string {
    ref := &url.URL{Path: path}
    u := c.baseURL.ResolveReference(ref)

    if len(params) > 0 {
        q := u.Query()
        for k, v := range params {
            q.Set(k, v)
        }
        u.RawQuery = q.Encode()
    }

    return u.String()
}
```

## Common Pitfalls

```go
// ✗ Building query strings with string concatenation
url := "https://api.example.com/search?q=" + userQuery // spaces/& break it

// ✓ Always use url.Values.Encode()
params := url.Values{}
params.Set("q", userQuery)
url := "https://api.example.com/search?" + params.Encode()

// ✗ url.Parse doesn't validate — it's lenient
u, _ := url.Parse("not-a-url") // succeeds! u.Scheme="" u.Host=""

// ✓ For validation, use url.ParseRequestURI
_, err := url.ParseRequestURI(raw) // returns error for invalid URLs

// ✗ Mutating a url.URL that's shared
u.Path = "/new/path" // mutates the original

// ✓ Clone first
clone := *originalURL
clone.Path = "/new/path"
```

## Interview Questions

1. **How do you safely add query parameters to a URL in Go?**
   → Use `url.Values` to build the parameter map, then call `.Encode()` to get a properly escaped query string. Never build query strings with string concatenation — user input containing `&`, `=`, or spaces will break the URL or create injection vulnerabilities.

2. **What is the difference between `url.PathEscape` and `url.QueryEscape`?**
   → `url.PathEscape` encodes a path segment: encodes space as `%20`, but does not encode `/` (preserves path structure). `url.QueryEscape` encodes for query strings: encodes space as `+`, and encodes `&`, `=`, `+` since they have special meaning in query strings. Use `PathEscape` for path segments, `QueryEscape` (or `Values.Encode()`) for query parameters.
