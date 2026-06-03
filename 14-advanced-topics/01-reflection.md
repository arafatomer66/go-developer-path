# Reflection

> Inspect and manipulate types and values at runtime — use sparingly.

## What
The `reflect` package lets you examine types and values at runtime. It powers JSON encoding, ORMs, validation libraries, and dependency injection frameworks. Direct use in application code is rare — prefer generics or interfaces.

## Key Concepts
- `reflect.TypeOf(v)` — returns `reflect.Type`
- `reflect.ValueOf(v)` — returns `reflect.Value`
- `reflect.Kind` — underlying category: Struct, Slice, Map, Ptr, etc.
- To modify a value via reflection, you need the pointer: `reflect.ValueOf(&v).Elem()`
- `reflect.Type.Field(i)` — get struct field including tags
- `v.CanSet()` — whether a value can be modified

## Code Examples

```go
package main

import (
    "fmt"
    "reflect"
)

type Person struct {
    Name  string `json:"name" validate:"required"`
    Email string `json:"email" validate:"email"`
    Age   int    `json:"age"`
}

func main() {
    p := Person{Name: "Alice", Email: "alice@example.com", Age: 30}

    // ── TYPE INSPECTION ───────────────────────────────────────────
    t := reflect.TypeOf(p)
    fmt.Println("Type:", t.Name())   // Person
    fmt.Println("Kind:", t.Kind())   // struct
    fmt.Println("Fields:", t.NumField())

    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        fmt.Printf("  %s %s json:%s validate:%s\n",
            field.Name,
            field.Type,
            field.Tag.Get("json"),
            field.Tag.Get("validate"),
        )
    }

    // ── VALUE INSPECTION ──────────────────────────────────────────
    v := reflect.ValueOf(p)
    for i := 0; i < v.NumField(); i++ {
        fmt.Printf("  %s = %v\n", t.Field(i).Name, v.Field(i).Interface())
    }

    // ── MODIFY VIA REFLECTION (needs pointer) ─────────────────────
    vp := reflect.ValueOf(&p).Elem()
    nameField := vp.FieldByName("Name")
    if nameField.IsValid() && nameField.CanSet() {
        nameField.SetString("Bob")
    }
    fmt.Println("Modified:", p.Name) // Bob

    // ── GENERIC PRINT FUNCTION ────────────────────────────────────
    printStruct(p)
    printStruct(struct{ X, Y int }{10, 20})

    // ── TYPE SWITCH (better than reflection for known types) ───────
    values := []any{42, "hello", true, 3.14, p}
    for _, v := range values {
        switch x := v.(type) {
        case int:    fmt.Printf("int: %d\n", x)
        case string: fmt.Printf("string: %q\n", x)
        case bool:   fmt.Printf("bool: %v\n", x)
        default:     fmt.Printf("unknown: %T\n", x)
        }
    }
}

func printStruct(v any) {
    rv := reflect.ValueOf(v)
    rt := reflect.TypeOf(v)
    if rt.Kind() != reflect.Struct {
        fmt.Println("not a struct")
        return
    }
    fmt.Printf("--- %s ---\n", rt.Name())
    for i := 0; i < rv.NumField(); i++ {
        fmt.Printf("  %s: %v\n", rt.Field(i).Name, rv.Field(i).Interface())
    }
}

// ── PRACTICAL: struct to map ───────────────────────────────────────
func structToMap(v any) map[string]any {
    result := make(map[string]any)
    rv := reflect.ValueOf(v)
    rt := reflect.TypeOf(v)

    if rv.Kind() == reflect.Ptr {
        rv = rv.Elem()
        rt = rt.Elem()
    }
    if rv.Kind() != reflect.Struct { return result }

    for i := 0; i < rv.NumField(); i++ {
        field := rt.Field(i)
        tag := field.Tag.Get("json")
        if tag == "-" { continue }
        name := field.Name
        if tag != "" { name = tag }
        result[name] = rv.Field(i).Interface()
    }
    return result
}
```

## Common Pitfalls

- **Reflection panics on unexported fields** — `v.Field(i).Interface()` panics on unexported fields; check `field.IsExported()`
- **Reflection is slow** — 10-100x slower than direct access; cache `reflect.Type` and avoid in hot paths
- **Prefer generics over reflection** for new code — generics give compile-time safety with similar flexibility

## Interview Questions

1. **What is `reflect.Kind` vs `reflect.Type`?**
   → `Kind` is the fundamental category (struct, int, slice, ptr...) — finite set. `Type` is the specific type (`Person`, `[]string`, `*int`) — unlimited. `Kind` tells you what operations are possible; `Type` tells you the specific Go type.

2. **When is reflection appropriate in production code?**
   → In frameworks and libraries that must work with arbitrary types: JSON encoding, ORM mapping, form validation, DI containers. In application code, prefer interfaces or generics — they're faster and catch errors at compile time.
