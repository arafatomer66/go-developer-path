# Constraints

> Constraints define the set of types a type parameter can be — the type system for generics.

## What
A constraint is an interface that restricts which types can be used as a type argument. Constraints can include method requirements, specific types, and type sets using `~T` (underlying type) syntax.

## Why It Matters
Constraints are what make generics safe — they let the compiler know which operations (arithmetic, comparison, methods) are valid on a type parameter. Without constraints, you can only do things valid for all types.

## Key Concepts
- Any interface can be a constraint: `[T fmt.Stringer]`
- `~T` — all types whose **underlying type** is T (includes named types like `type Celsius float64`)
- Union elements: `int | float64` — T must be one of these
- `golang.org/x/exp/constraints` — standard helper constraints (Number, Ordered, Float, etc.)
- Go 1.21+: `cmp` package has `Ordered` constraint
- Inline constraints: `[T interface{ ~int | ~string }]`
- Constraint unions can only contain types that share operations you want to use

## Code Examples

```go
package main

import (
    "cmp"    // Go 1.21+
    "fmt"
    "math"
)

// ── BUILT-IN CONSTRAINTS ──────────────────────────────────────────
// any = interface{} — no constraints
func Identity[T any](v T) T { return v }

// comparable — supports == and !=
func Equal[T comparable](a, b T) bool { return a == b }

// ── CUSTOM NUMERIC CONSTRAINT ──────────────────────────────────────
type Number interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
        ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 |
        ~float32 | ~float64
}

func Sum[T Number](nums []T) T {
    var total T
    for _, n := range nums {
        total += n
    }
    return total
}

func Abs[T Number](n T) T {
    if n < 0 {
        return -n
    }
    return n
}

// ── ORDERED — for comparison operations ───────────────────────────
// cmp.Ordered (Go 1.21+) = all numeric types + string
func Min[T cmp.Ordered](a, b T) T {
    if a < b {
        return a
    }
    return b
}

func Max[T cmp.Ordered](a, b T) T {
    if a > b {
        return a
    }
    return b
}

func Clamp[T cmp.Ordered](v, lo, hi T) T {
    return Max(lo, Min(v, hi))
}

// ── ~T TILDE SYNTAX — underlying type ─────────────────────────────
// Without ~: only exact int satisfies
type OnlyInt interface{ int }

// With ~: int and any named type with underlying int
type IntLike interface{ ~int }

type MyInt int       // underlying type is int
type Celsius float64 // underlying type is float64

// Celsius satisfies ~float64
type FloatLike interface{ ~float32 | ~float64 }

func ToFloat[T FloatLike](v T) float64 { return float64(v) }

// ── METHOD CONSTRAINTS ────────────────────────────────────────────
type Stringer interface {
    String() string
}

func Print[T Stringer](v T) {
    fmt.Println(v.String())
}

// Combining method + type constraints
type StringerNumber interface {
    Number
    String() string
}

// ── INLINE CONSTRAINT ─────────────────────────────────────────────
func Scale[T interface{ ~int | ~float64 }](n T, factor float64) float64 {
    return float64(n) * factor
}

// ── REAL-WORLD: SORTABLE GENERIC ──────────────────────────────────
func Sort[T cmp.Ordered](s []T) []T {
    result := make([]T, len(s))
    copy(result, s)
    // simple insertion sort for demo
    for i := 1; i < len(result); i++ {
        key := result[i]
        j := i - 1
        for j >= 0 && result[j] > key {
            result[j+1] = result[j]
            j--
        }
        result[j+1] = key
    }
    return result
}

// ── CONSTRAINT WITH POINTER ────────────────────────────────────────
// Tricky pattern: require both T and *T to satisfy something
type Resetter interface {
    Reset()
}

func ResetAll[T any, PT interface {
    *T
    Resetter
}](items []T) {
    for i := range items {
        PT(&items[i]).Reset()
    }
}

type Counter struct{ n int }

func (c *Counter) Reset() { c.n = 0 }
func (c Counter) Value() int { return c.n }

func main() {
    // Number constraint
    ints := []int{1, 2, 3, 4, 5}
    fmt.Println(Sum(ints)) // 15

    floats := []float64{1.1, 2.2, 3.3}
    fmt.Println(Sum(floats)) // 6.6

    fmt.Println(Abs(-42))   // 42
    fmt.Println(Abs(-3.14)) // 3.14

    // Ordered
    fmt.Println(Min(3, 5))       // 3
    fmt.Println(Min(3.14, 2.71)) // 2.71
    fmt.Println(Min("a", "b"))   // a

    fmt.Println(Clamp(150, 0, 100)) // 100
    fmt.Println(Clamp(-5, 0, 100))  // 0

    // Named types with ~
    temp := Celsius(100.0)
    fmt.Printf("%.1f°C in float64: %.1f\n", temp, ToFloat(temp))

    // Sort
    unsorted := []int{5, 2, 8, 1, 9}
    fmt.Println(Sort(unsorted)) // [1 2 5 8 9]

    words := []string{"banana", "apple", "cherry"}
    fmt.Println(Sort(words)) // [apple banana cherry]

    // Scale
    fmt.Println(Scale(100, 1.5))  // 150
    fmt.Println(Scale(3.14, 2.0)) // 6.28

    // Reset
    counters := []Counter{{n: 1}, {n: 2}, {n: 3}}
    ResetAll(counters)
    for _, c := range counters {
        fmt.Println(c.Value()) // 0 0 0
    }
}
```

## Common Pitfalls

- **Forgetting `~`** — `type Number interface { int }` only matches exact `int`, not `type MyInt int`. Add `~` to match underlying types: `~int`
- **Union types can't have methods** — `interface { int | string; String() string }` is a compile error; you can't mix type sets and methods in a union
- **Not all interfaces are valid constraints** — interfaces with only method sets work as constraints AND as regular interfaces. Interfaces with type elements (unions, `~T`) can only be used as constraints
- **Type parameters can't be type-asserted** — you can't do `v.(int)` when v is of type parameter T; use type switches or design with specific constraints

## Interview Questions

1. **What does `~T` mean in a constraint?**
   → `~T` means "any type whose underlying type is T." For example, `~int` matches `int`, `type MyInt int`, `type Age int`, etc. Without `~`, only the exact type matches. Use `~` to allow named type aliases to satisfy numeric constraints.

2. **What's the difference between a method constraint and a type constraint?**
   → A method constraint (`interface { String() string }`) says the type must have certain methods. A type constraint (`interface { ~int | ~float64 }`) says the type must be one of a specific set of underlying types. Method constraints work for both generic and regular interfaces; type constraints (with union elements) can only be used as generic constraints.

3. **Can you use a constraint like `fmt.Stringer` for a type parameter?**
   → Yes. Any interface can be a constraint. `[T fmt.Stringer]` means T must have a `String() string` method. This is how you write generics that work with any type that has specific behavior.

4. **Where can you get pre-built constraints for common types?**
   → Go 1.21+: `cmp.Ordered` for all ordered types (all numerics + string). `cmp.Ordered` replaces the old `golang.org/x/exp/constraints.Ordered`. For `Integer`, `Float`, `Signed`, `Unsigned` you still need `golang.org/x/exp/constraints` or define your own.
