# Generic Patterns

> Real-world generic data structures and utilities in Go.

## What
Generic patterns are reusable, type-safe implementations of common data structures (stacks, queues, sets, maps) and functional utilities (Map, Filter, Reduce, Must) that work across types without losing type information.

## Why It Matters
Before Go 1.18, these required either duplicating code for each type or using `interface{}` with runtime type assertions. Generics enable clean, efficient, type-safe implementations that the compiler verifies at instantiation.

## Key Concepts
- Generic types need type parameters on both the type and its methods: `func (s *Stack[T])`
- Instantiation happens at compile time — no runtime overhead from generics
- Zero value of type parameter: `var zero T`
- Slice operations on generic types work naturally
- Generic constraint combinations unlock more operations

## Code Examples

```go
package main

import (
    "cmp"
    "fmt"
    "sort"
)

// ── STACK ─────────────────────────────────────────────────────────
type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(v T)            { s.items = append(s.items, v) }
func (s *Stack[T]) Pop() (T, bool) {
    if len(s.items) == 0 { var z T; return z, false }
    top := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return top, true
}
func (s *Stack[T]) Peek() (T, bool) {
    if len(s.items) == 0 { var z T; return z, false }
    return s.items[len(s.items)-1], true
}
func (s *Stack[T]) Empty() bool { return len(s.items) == 0 }
func (s *Stack[T]) Len() int    { return len(s.items) }

// ── QUEUE ─────────────────────────────────────────────────────────
type Queue[T any] struct {
    items []T
}

func (q *Queue[T]) Enqueue(v T)    { q.items = append(q.items, v) }
func (q *Queue[T]) Dequeue() (T, bool) {
    if len(q.items) == 0 { var z T; return z, false }
    front := q.items[0]
    q.items = q.items[1:]
    return front, true
}
func (q *Queue[T]) Peek() (T, bool) {
    if len(q.items) == 0 { var z T; return z, false }
    return q.items[0], true
}
func (q *Queue[T]) Len() int { return len(q.items) }

// ── SET ───────────────────────────────────────────────────────────
type Set[T comparable] map[T]struct{}

func NewSet[T comparable](items ...T) Set[T] {
    s := make(Set[T])
    for _, item := range items {
        s[item] = struct{}{}
    }
    return s
}

func (s Set[T]) Add(item T)            { s[item] = struct{}{} }
func (s Set[T]) Remove(item T)         { delete(s, item) }
func (s Set[T]) Contains(item T) bool  { _, ok := s[item]; return ok }
func (s Set[T]) Len() int              { return len(s) }

func (s Set[T]) Union(other Set[T]) Set[T] {
    result := make(Set[T])
    for k := range s     { result[k] = struct{}{} }
    for k := range other { result[k] = struct{}{} }
    return result
}

func (s Set[T]) Intersection(other Set[T]) Set[T] {
    result := make(Set[T])
    for k := range s {
        if other.Contains(k) { result[k] = struct{}{} }
    }
    return result
}

// ── ORDERED MAP (sorted keys) ─────────────────────────────────────
type OrderedMap[K cmp.Ordered, V any] struct {
    keys   []K
    values map[K]V
}

func NewOrderedMap[K cmp.Ordered, V any]() *OrderedMap[K, V] {
    return &OrderedMap[K, V]{values: make(map[K]V)}
}

func (m *OrderedMap[K, V]) Set(k K, v V) {
    if _, exists := m.values[k]; !exists {
        m.keys = append(m.keys, k)
        sort.Slice(m.keys, func(i, j int) bool { return m.keys[i] < m.keys[j] })
    }
    m.values[k] = v
}

func (m *OrderedMap[K, V]) Get(k K) (V, bool) {
    v, ok := m.values[k]
    return v, ok
}

func (m *OrderedMap[K, V]) Keys() []K { return m.keys }

// ── FUNCTIONAL UTILITIES ──────────────────────────────────────────
func Map[T, U any](s []T, fn func(T) U) []U {
    out := make([]U, len(s))
    for i, v := range s { out[i] = fn(v) }
    return out
}

func Filter[T any](s []T, fn func(T) bool) []T {
    var out []T
    for _, v := range s { if fn(v) { out = append(out, v) } }
    return out
}

func Reduce[T, U any](s []T, init U, fn func(U, T) U) U {
    acc := init
    for _, v := range s { acc = fn(acc, v) }
    return acc
}

func GroupBy[T any, K comparable](s []T, key func(T) K) map[K][]T {
    result := make(map[K][]T)
    for _, v := range s { result[key(v)] = append(result[key(v)], v) }
    return result
}

func Zip[T, U any](a []T, b []U) []struct{ First T; Second U } {
    n := min(len(a), len(b))
    out := make([]struct{ First T; Second U }, n)
    for i := 0; i < n; i++ { out[i] = struct{ First T; Second U }{a[i], b[i]} }
    return out
}

func min(a, b int) int { if a < b { return a }; return b }

// ── MUST HELPER ───────────────────────────────────────────────────
func Must[T any](v T, err error) T {
    if err != nil { panic(err) }
    return v
}

// ── OPTIONAL ──────────────────────────────────────────────────────
type Optional[T any] struct {
    value T
    valid bool
}

func Some[T any](v T) Optional[T]  { return Optional[T]{v, true} }
func None[T any]() Optional[T]     { return Optional[T]{} }
func (o Optional[T]) IsPresent() bool { return o.valid }
func (o Optional[T]) Get() (T, bool)  { return o.value, o.valid }
func (o Optional[T]) OrDefault(d T) T {
    if o.valid { return o.value }
    return d
}

func main() {
    // Stack
    var s Stack[int]
    s.Push(1); s.Push(2); s.Push(3)
    for !s.Empty() {
        v, _ := s.Pop()
        fmt.Print(v, " ") // 3 2 1
    }
    fmt.Println()

    // Queue
    var q Queue[string]
    q.Enqueue("first"); q.Enqueue("second"); q.Enqueue("third")
    for q.Len() > 0 {
        v, _ := q.Dequeue()
        fmt.Print(v, " ") // first second third
    }
    fmt.Println()

    // Set
    a := NewSet(1, 2, 3, 4)
    b := NewSet(3, 4, 5, 6)
    fmt.Println("union:", a.Union(b))
    fmt.Println("intersection:", a.Intersection(b))

    // Functional
    nums := []int{1, 2, 3, 4, 5}
    fmt.Println(Map(nums, func(n int) int { return n * n })) // [1 4 9 16 25]
    fmt.Println(Filter(nums, func(n int) bool { return n > 2 })) // [3 4 5]
    fmt.Println(Reduce(nums, 0, func(a, b int) int { return a + b })) // 15

    type Person struct { Name string; Age int }
    people := []Person{{"Alice", 30}, {"Bob", 25}, {"Carol", 30}}
    byAge := GroupBy(people, func(p Person) int { return p.Age })
    fmt.Println(byAge[30]) // [{Alice 30} {Carol 30}]

    // Must
    // n := Must(strconv.Atoi("42")) // 42
    // Must(strconv.Atoi("bad"))     // panics

    // Optional
    o1 := Some(42)
    o2 := None[int]()
    fmt.Println(o1.OrDefault(0)) // 42
    fmt.Println(o2.OrDefault(0)) // 0
    if v, ok := o1.Get(); ok { fmt.Println("got:", v) }
}
```

## Common Pitfalls

- **Generic method on non-generic type** — methods cannot introduce new type parameters; only the type can: `func (s MyStruct) Method[T any]()` is illegal — put T on the struct or make it a standalone function
- **Interface as both constraint and variable type** — interfaces with type elements (union, `~T`) cannot be used as regular variable types; they're constraint-only
- **Over-genericizing** — if you only have one concrete type, generics add noise. Write concrete first, generalize when you have ≥2 types

## Interview Questions

1. **How do you get the zero value of a type parameter T?**
   → `var zero T` declares a zero-value T. Since T could be any type, you can't use a literal. This is idiomatic for returning "nothing" from generic functions: `if empty { var zero T; return zero, false }`.

2. **Can you define a method with a new type parameter on a generic type?**
   → No. Methods cannot introduce their own type parameters — only the type declaration can. To add generic behavior, define a standalone function: `func Transform[T, U any](s Stack[T], fn func(T) U) []U`.

3. **What is the overhead of using generics in Go?**
   → Minimal. Go uses GC shapes — types with the same shape (e.g., all pointer types) share the same machine code. Instantiation happens at compile time. For most uses, there's no runtime overhead compared to type-specific code.
