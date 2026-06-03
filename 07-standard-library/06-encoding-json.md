# encoding/json Package

> Marshaling and unmarshaling JSON — with the struct tags that control everything.

## What
The `encoding/json` package serializes Go values to JSON (`Marshal`) and deserializes JSON to Go values (`Unmarshal`). The `Encoder`/`Decoder` types stream JSON for large data. Struct tags control field names, omission, and custom behavior.

## Why It Matters
JSON is the wire format for virtually every API. Understanding struct tags, handling unknown fields, custom marshaling, and streaming is essential for any Go backend developer.

## Key Concepts
- `json.Marshal(v)` → `[]byte, error`
- `json.Unmarshal(data, &v)` → `error`
- `json.NewEncoder(w).Encode(v)` — streaming to `io.Writer`
- `json.NewDecoder(r).Decode(&v)` — streaming from `io.Reader`
- Struct tags: `json:"name,omitempty"`, `json:"-"` (skip), `json:",string"` (number as string)
- `json.RawMessage` — defer decoding; preserve raw JSON
- Custom marshaling: implement `json.Marshaler`/`json.Unmarshaler`
- `any` (`interface{}`) / `map[string]any` — for dynamic JSON

## Code Examples

```go
package main

import (
    "encoding/json"
    "fmt"
    "strings"
    "time"
)

// ── STRUCT TAGS ───────────────────────────────────────────────────
type User struct {
    ID        int       `json:"id"`
    Name      string    `json:"name"`
    Email     string    `json:"email,omitempty"` // omit if zero value
    Password  string    `json:"-"`               // never marshal
    CreatedAt time.Time `json:"created_at"`
    Internal  string    `json:"-,"`              // key is literally "-"
}

// ── NESTED STRUCTS ────────────────────────────────────────────────
type Address struct {
    Street string `json:"street"`
    City   string `json:"city"`
    Zip    string `json:"zip"`
}

type Profile struct {
    User
    Address Address   `json:"address"`
    Tags    []string  `json:"tags"`
    Meta    map[string]any `json:"meta,omitempty"`
}

// ── CUSTOM MARSHALING ─────────────────────────────────────────────
type Duration time.Duration

func (d Duration) MarshalJSON() ([]byte, error) {
    return json.Marshal(time.Duration(d).String()) // "5s"
}

func (d *Duration) UnmarshalJSON(data []byte) error {
    var s string
    if err := json.Unmarshal(data, &s); err != nil {
        return err
    }
    td, err := time.ParseDuration(s)
    if err != nil {
        return err
    }
    *d = Duration(td)
    return nil
}

type Config struct {
    Timeout Duration `json:"timeout"`
    Retries int      `json:"retries"`
}

func main() {
    // ── MARSHAL ───────────────────────────────────────────────────
    u := User{
        ID:       1,
        Name:     "Alice",
        Email:    "alice@example.com",
        Password: "secret",
        CreatedAt: time.Now(),
    }

    data, err := json.Marshal(u)
    if err != nil {
        fmt.Println("marshal error:", err)
        return
    }
    fmt.Println(string(data))
    // {"id":1,"name":"Alice","email":"alice@example.com","created_at":"2026-06-03T..."}
    // Password is omitted (-), Email is included (not empty)

    // Pretty print
    pretty, _ := json.MarshalIndent(u, "", "  ")
    fmt.Println(string(pretty))

    // ── UNMARSHAL ─────────────────────────────────────────────────
    input := `{"id":2,"name":"Bob","email":"","created_at":"2026-06-03T10:00:00Z"}`
    var u2 User
    if err := json.Unmarshal([]byte(input), &u2); err != nil {
        fmt.Println("unmarshal error:", err)
        return
    }
    fmt.Printf("id=%d name=%s email=%q\n", u2.ID, u2.Name, u2.Email)

    // ── UNKNOWN FIELDS ────────────────────────────────────────────
    // By default, unknown fields are silently ignored
    input2 := `{"id":3,"name":"Carol","unknown_field":"value"}`
    var u3 User
    json.Unmarshal([]byte(input2), &u3) // no error

    // Strict: reject unknown fields
    dec := json.NewDecoder(strings.NewReader(input2))
    dec.DisallowUnknownFields()
    if err := dec.Decode(&u3); err != nil {
        fmt.Println("strict unmarshal error:", err) // json: unknown field "unknown_field"
    }

    // ── STREAMING ─────────────────────────────────────────────────
    // Encode to HTTP response writer (io.Writer)
    // json.NewEncoder(w).Encode(u)

    // Decode from HTTP request body (io.Reader)
    body := strings.NewReader(`{"id":4,"name":"Dave"}`)
    var u4 User
    if err := json.NewDecoder(body).Decode(&u4); err != nil {
        fmt.Println(err)
    }
    fmt.Println("decoded:", u4.Name)

    // ── RAWMESSAGE — defer decoding ────────────────────────────────
    type Event struct {
        Type    string          `json:"type"`
        Payload json.RawMessage `json:"payload"` // keep raw JSON
    }

    raw := `{"type":"user_created","payload":{"id":5,"name":"Eve"}}`
    var event Event
    json.Unmarshal([]byte(raw), &event)

    if event.Type == "user_created" {
        var u5 User
        json.Unmarshal(event.Payload, &u5)
        fmt.Println("user created:", u5.Name)
    }

    // ── DYNAMIC JSON (any / map) ───────────────────────────────────
    dynamic := `{"name":"test","count":42,"active":true,"nested":{"x":1}}`
    var m map[string]any
    json.Unmarshal([]byte(dynamic), &m)
    fmt.Println(m["name"])   // test
    fmt.Printf("%T\n", m["count"]) // float64 (all JSON numbers → float64)

    // Type-safe access
    if count, ok := m["count"].(float64); ok {
        fmt.Println("count:", int(count)) // 42
    }

    // ── CUSTOM MARSHALING ─────────────────────────────────────────
    cfg := Config{
        Timeout: Duration(5 * time.Second),
        Retries: 3,
    }
    b, _ := json.Marshal(cfg)
    fmt.Println(string(b)) // {"timeout":"5s","retries":3}

    var cfg2 Config
    json.Unmarshal(b, &cfg2)
    fmt.Println(time.Duration(cfg2.Timeout)) // 5s

    // ── NUMBER AS STRING ──────────────────────────────────────────
    type BigID struct {
        ID int64 `json:"id,string"` // marshal as "12345678901234567890"
    }
    bid := BigID{ID: 12345678901234567}
    b2, _ := json.Marshal(bid)
    fmt.Println(string(b2)) // {"id":"12345678901234567"}
}
```

## Common Pitfalls

- **All JSON numbers unmarshal to `float64`** when target is `any`/`interface{}` — cast to `int` as needed: `int(m["count"].(float64))`
- **Nil slice vs empty slice** — `nil` marshals to `null`, `[]T{}` marshals to `[]`; initialize slices if API consumers expect `[]`
- **json.Unmarshal needs pointer** — `json.Unmarshal(data, u)` silently does nothing; use `&u`
- **Time formatting** — `time.Time` marshals to RFC3339 by default; if you need a different format, implement `MarshalJSON`/`UnmarshalJSON`
- **Not closing decoder's body** — `json.NewDecoder(r.Body)` — still need `defer r.Body.Close()` on the request body

## Interview Questions

1. **What's the difference between `json.Marshal` and `json.NewEncoder(w).Encode`?**
   → `Marshal` returns `[]byte` in memory. `Encoder.Encode` streams directly to an `io.Writer` (HTTP response, file, network). Use `Encoder` for HTTP handlers — it avoids a full in-memory copy and is more efficient.

2. **What does `json:",omitempty"` do?**
   → Omits the field from the output if it has its zero value: `0`, `false`, `""`, `nil`, empty slice/map. Use it for optional fields you don't want cluttering the JSON when absent.

3. **How do you handle JSON with unknown structure?**
   → Unmarshal into `map[string]any` for fully dynamic JSON. Use `json.RawMessage` for fields whose type depends on another field's value (discriminated unions). Implement `json.Unmarshaler` for full control.

4. **Why do JSON numbers unmarshal to `float64` when the target is `interface{}`?**
   → JSON has no integer type — all numbers are floating-point per spec. Go's `encoding/json` uses `float64` (the widest float) for `interface{}` targets. Use `json.Number` (via `decoder.UseNumber()`) if you need the original string representation for large integers.
