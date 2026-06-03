# Type Parameters (Generics)

> Write one function that works for any type — without `interface{}` and type assertions.

## What
Generics (Go 1.18+) allow functions and types to be parameterized by type. Instead of writing separate `SumInt`, `SumFloat64` functions, you write one `Sum[T Number]` that works for any numeric type.

## Why It Matters
Before generics, Go developers used `interface{}` + type assertions (unsafe, verbose) or code generation. Generics enable type-safe, reusable data structures and utility functions without sacrificing performance or safety.

## Key Concepts
- Type parameter syntax: `func Name[T constraint](...)` — `T` is the type parameter, `constraint` limits valid types
- `any` constraint — accepts any type (same as `interface{}`)
- `comparable` — types that support `==` (all primitives, arrays, structs of comparable fields)
- Type inference — compiler infers type parameters from arguments (usually no need to specify)
- Multiple type parameters: `func Map[T, U any](s []T, f func(T) U) []U`
- Generic types: `type Stack[T any] struct { ... }`
- Instantiation: `Stack[int]{}`, `Stack[string]{}`

## Code Examples

```go
package main

import "fmt"

// ── GENERIC FUNCTION ──────────────────────────────────────────────
// Without generics: func MinInt(a, b int) int, func MinFloat(a, b float64) float64...
// With generics: one function for all ordered types

func Min[T int | float64 | string](a, b T) T {
    if a < b {
        return a
    }
    return b
}

// ── GENERIC WITH COMPARABLE ───────────────────────────────────────
func Contains[T comparable](slice []T, item T) bool {
    for _, v := range slice {
        if v == item {
            return true
        }
    }
    return false
}

// ── MAP / FILTER / REDUCE ─────────────────────────────────────────
func Map[T, U any](s []T, fn func(T) U) []U {
    result := make([]U, len(s))
    for i, v := range s {
        result[i] = fn(v)
    }
    return result
}

func Filter[T any](s []T, fn func(T) bool) []T {
    var result []T
    for _, v := range s {
        if fn(v) {
            result = append(result, v)
        }
    }
    return result
}

func Reduce[T, U any](s []T, init U, fn func(U, T) U) U {
    result := init
    for _, v := range s {
        result = fn(result, v)
    }
    return result
}

// ── GENERIC TYPES ─────────────────────────────────────────────────
type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(item T) {
    s.items = append(s.items, item)
}

func (s *Stack[T]) Pop() (T, bool) {
    if len(s.items) == 0 {
        var zero T
        return zero, false
    }
    last := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return last, true
}

func (s *Stack[T]) Peek() (T, bool) {
    if len(s.items) == 0 {
        var zero T
        return zero, false
    }
    return s.items[len(s.items)-1], true
}

func (s *Stack[T]) Len() int { return len(s.items) }

// ── GENERIC MAP TYPE ──────────────────────────────────────────────
type Set[T comparable] struct {
    items map[T]struct{}
}

func NewSet[T comparable]() *Set[T] {
    return &Set[T]{items: make(map[T]struct{})}
}

func (s *Set[T]) Add(item T)          { s.items[item] = struct{}{} }
func (s *Set[T]) Remove(item T)       { delete(s.items, item) }
func (s *Set[T]) Contains(item T) bool { _, ok := s.items[item]; return ok }
func (s *Set[T]) Len() int            { return len(s.items) }

// ── TYPE INFERENCE ────────────────────────────────────────────────
// Compiler infers T — no need to specify explicitly
func Keys[K comparable, V any](m map[K]V) []K {
    keys := make([]K, 0, len(m))
    for k := range m {
        keys = append(keys, k)
    }
    return keys
}

func main() {
    // Type inference — compiler deduces types
    fmt.Println(Min(3, 5))           // int: 3
    fmt.Println(Min(3.14, 2.71))     // float64: 2.71
    fmt.Println(Min("apple", "banana")) // string: apple

    // Explicit type — when inference fails
    fmt.Println(Min[int](3, 5))

    // Contains
    fmt.Println(Contains([]int{1, 2, 3}, 2))       // true
    fmt.Println(Contains([]string{"a", "b"}, "c"))  // false

    // Map, Filter, Reduce
    nums := []int{1, 2, 3, 4, 5}
    doubled := Map(nums, func(n int) int { return n * 2 })
    fmt.Println(doubled) // [2 4 6 8 10]

    strs := Map(nums, func(n int) string { return fmt.Sprintf("item-%d", n) })
    fmt.Println(strs) // [item-1 item-2 ...]

    evens := Filter(nums, func(n int) bool { return n%2 == 0 })
    fmt.Println(evens) // [2 4]

    sum := Reduce(nums, 0, func(acc, n int) int { return acc + n })
    fmt.Println(sum) // 15

    // Stack[int]
    var s Stack[int]
    s.Push(1)
    s.Push(2)
    s.Push(3)
    if v, ok := s.Pop(); ok {
        fmt.Println("popped:", v) // 3
    }
    fmt.Println("len:", s.Len()) // 2

    // Stack[string]
    var ss Stack[string]
    ss.Push("hello")
    ss.Push("world")
    fmt.Println(ss.Peek()) // world true

    // Set
    set := NewSet[string]()
    set.Add("go")
    set.Add("rust")
    set.Add("go") // duplicate
    fmt.Println(set.Len())         // 2
    fmt.Println(set.Contains("go")) // true

    // Keys
    m := map[string]int{"a": 1, "b": 2, "c": 3}
    fmt.Println(Keys(m)) // [a b c] (random order)
}
```

## Common Pitfalls

- **Generic functions can't use operators on `any`** — if T is `any`, you can't do `a + b`; use a constraint like `~int | ~float64 | ~string`
- **Type inference doesn't always work** — for functions with no typed argument revealing T (e.g., return type only), specify explicitly: `Func[int]()`
- **Zero value of type parameter** — use `var zero T; return zero` to get the zero value for any T
- **Interfaces as type arguments** — not all interfaces can be type arguments (e.g., interfaces with type elements can't be used as regular interface values)
- **Generics add complexity** — don't reach for generics until you have concrete duplicate code; `any` with type assertions is sometimes simpler

## Interview Questions

1. **What problem do generics solve in Go?**
   → Before generics, Go developers wrote separate functions for each type (verbose) or used `interface{}` with type assertions (unsafe, loses type info at compile time). Generics allow one type-safe, reusable function or type that works across multiple types, checked at compile time.

2. **What is the difference between `any` and `comparable` constraints?**
   → `any` (= `interface{}`) accepts any type — no assumptions about operations. `comparable` additionally requires types that support `==` and `!=` — primitives, arrays, structs with comparable fields. Use `comparable` for map keys and equality checks.

3. **How does type inference work with generics?**
   → The compiler infers type parameters from the types of the actual arguments. `Min(3, 5)` → T is inferred as `int`. If inference is ambiguous or the type parameter only appears in the return type, specify it explicitly: `Make[[]int]()`.

4. **When should you NOT use generics?**
   → When code is not actually duplicated across types. When an interface covers the use case cleanly. When readability suffers. When you only need behavior (use an interface), not type parameterization. Go's philosophy: "a little duplication is better than premature abstraction."
