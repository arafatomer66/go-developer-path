# Go 1.23 — Iterators & range over Functions

> Custom iterators with `iter.Seq` and `range` over function values — a new Go paradigm.

## What
Go 1.23 introduced the `iter` package and the ability to `range` over function values. This enables lazy sequences, custom collection types, and functional programming patterns without allocating intermediate slices.

## Why It Matters
Before iterators, custom collections had to either expose their internal slice (breaking encapsulation) or provide a `ForEach` callback (no break/continue). Iterators solve both: they look like regular range loops but work on any data source.

## Key Concepts
- `iter.Seq[V]` is `func(yield func(V) bool)` — call yield for each element, stop if yield returns false
- `iter.Seq2[K, V]` is the two-value form (like ranging over a map)
- `range` over a function calls it with a yield function
- `slices.All`, `slices.Values`, `maps.All` return iterators in Go 1.23
- Iterators are pull-based from the caller's perspective — lazy, no allocation

## Code Examples

```go
package main

import (
    "fmt"
    "iter"
    "maps"
    "slices"
)

// ── CONSUMING ITERATORS ───────────────────────────────────────────
func consuming() {
    // range over a slice as iterator (Go 1.23)
    for i, v := range slices.All([]int{10, 20, 30}) {
        fmt.Println(i, v) // 0 10, 1 20, 2 30
    }

    // Values only (no index)
    for v := range slices.Values([]string{"a", "b", "c"}) {
        fmt.Println(v)
    }

    // Map iterator (unordered)
    m := map[string]int{"x": 1, "y": 2}
    for k, v := range maps.All(m) {
        fmt.Println(k, v)
    }

    // Sorted map iteration
    for k, v := range maps.Sorted(m) {
        fmt.Println(k, v) // sorted by key
    }

    // Collect iterator into slice
    result := slices.Collect(slices.Values([]int{1, 2, 3}))
    fmt.Println(result)
}

// ── WRITING ITERATORS ─────────────────────────────────────────────
// iter.Seq[V] = func(yield func(V) bool)
// iter.Seq2[K,V] = func(yield func(K, V) bool)

// Infinite counter
func Counter(start, step int) iter.Seq[int] {
    return func(yield func(int) bool) {
        for i := start; ; i += step {
            if !yield(i) { // stop if caller breaks
                return
            }
        }
    }
}

// Range of integers
func Range(n int) iter.Seq[int] {
    return func(yield func(int) bool) {
        for i := range n {
            if !yield(i) {
                return
            }
        }
    }
}

// Fibonacci sequence
func Fibonacci() iter.Seq[int] {
    return func(yield func(int) bool) {
        a, b := 0, 1
        for {
            if !yield(a) {
                return
            }
            a, b = b, a+b
        }
    }
}

// Filter (lazy)
func Filter[V any](seq iter.Seq[V], keep func(V) bool) iter.Seq[V] {
    return func(yield func(V) bool) {
        for v := range seq {
            if keep(v) {
                if !yield(v) {
                    return
                }
            }
        }
    }
}

// Map transform (lazy)
func Map[In, Out any](seq iter.Seq[In], f func(In) Out) iter.Seq[Out] {
    return func(yield func(Out) bool) {
        for v := range seq {
            if !yield(f(v)) {
                return
            }
        }
    }
}

// Take first N elements
func Take[V any](seq iter.Seq[V], n int) iter.Seq[V] {
    return func(yield func(V) bool) {
        count := 0
        for v := range seq {
            if count >= n {
                return
            }
            if !yield(v) {
                return
            }
            count++
        }
    }
}

func iteratorExamples() {
    // First 10 even Fibonacci numbers
    fibs := Fibonacci()
    evens := Filter(fibs, func(n int) bool { return n%2 == 0 })
    first10 := Take(evens, 10)

    for n := range first10 {
        fmt.Print(n, " ")
    }
    fmt.Println()

    // Counter with break
    for n := range Counter(0, 2) {
        if n > 10 {
            break // iterator stops cleanly
        }
        fmt.Print(n, " ")
    }
    fmt.Println()

    // Collect to slice
    nums := slices.Collect(Take(Counter(1, 1), 5))
    fmt.Println(nums) // [1 2 3 4 5]
}

// ── CUSTOM COLLECTION WITH ITERATOR ──────────────────────────────
type Set[T comparable] struct {
    items map[T]struct{}
}

func NewSet[T comparable](vals ...T) *Set[T] {
    s := &Set[T]{items: make(map[T]struct{})}
    for _, v := range vals {
        s.items[v] = struct{}{}
    }
    return s
}

func (s *Set[T]) All() iter.Seq[T] {
    return func(yield func(T) bool) {
        for item := range s.items {
            if !yield(item) {
                return
            }
        }
    }
}

func (s *Set[T]) Add(v T)            { s.items[v] = struct{}{} }
func (s *Set[T]) Contains(v T) bool  { _, ok := s.items[v]; return ok }
func (s *Set[T]) Len() int           { return len(s.items) }

func setExample() {
    s := NewSet(1, 2, 3, 4, 5)
    for v := range s.All() {
        fmt.Println(v)
    }

    // Collect to sorted slice
    nums := slices.Sorted(s.All())
    fmt.Println(nums)
}

// ── TWO-VALUE ITERATOR (iter.Seq2) ────────────────────────────────
func IndexedValues[V any](s []V) iter.Seq2[int, V] {
    return func(yield func(int, V) bool) {
        for i, v := range s {
            if !yield(i, v) {
                return
            }
        }
    }
}

func seq2Example() {
    for i, v := range IndexedValues([]string{"a", "b", "c"}) {
        fmt.Printf("%d: %s\n", i, v)
    }
}
```

## Common Pitfalls

```go
// ✗ Ignoring the return value of yield — iterator won't stop on break
func BadIterator() iter.Seq[int] {
    return func(yield func(int) bool) {
        for i := 0; i < 10; i++ {
            yield(i) // ← ignoring return value!
            // caller's break is ignored — runs all 10
        }
    }
}

// ✓ Always check yield's return value
func GoodIterator() iter.Seq[int] {
    return func(yield func(int) bool) {
        for i := 0; i < 10; i++ {
            if !yield(i) { // ← stop when caller breaks
                return
            }
        }
    }
}

// ✗ Mutating a slice while iterating over its iterator
s := []int{1, 2, 3}
for v := range slices.Values(s) {
    s = append(s, v) // race! don't mutate during iteration
}
```

## Interview Questions

1. **What problem do Go 1.23 iterators solve that channels couldn't?**
   → Channel-based iterators have goroutine overhead and require cleanup to avoid leaks. Function iterators are synchronous, zero-allocation, and naturally support `break` (via the `yield` return value). They compose better: `Filter(Map(seq, f), pred)` chains lazily without spawning goroutines or allocating intermediate slices.

2. **What does `yield` returning `false` mean in an iterator?**
   → The caller has stopped iterating (via `break`, `return`, or `goto`). The iterator must stop calling `yield` and return. This is the mechanism that makes `break` inside a `range` over a function work correctly — it's Go's equivalent of iterator protocol `StopIteration` in Python.
