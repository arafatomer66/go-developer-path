# sort, slices & maps Packages

> Sorting, searching, and collection utilities — the classic way and the Go 1.21+ way.

## What
Go provides sorting via the `sort` package (pre-1.21 style) and the newer `slices` and `maps` packages (Go 1.21+) which are generic and often simpler to use.

## Why It Matters
Sorting and collection operations are ubiquitous. The `slices` and `maps` packages reduce boilerplate significantly compared to the `sort` package.

## Key Concepts
- `sort.Slice` takes a less function — modify in-place
- `sort.Search` is binary search — requires sorted input
- `slices.Sort` (Go 1.21+) works on any `cmp.Ordered` type generically
- `maps.Keys` / `maps.Values` return unordered results — sort if order matters
- `slices.Contains`, `slices.Index`, `slices.Compact` — common operations without loops

## Code Examples

```go
package main

import (
    "cmp"      // Go 1.21+
    "fmt"
    "maps"     // Go 1.21+
    "slices"   // Go 1.21+
    "sort"
)

// ── SORT PACKAGE (classic) ────────────────────────────────────────
func sortPackage() {
    // Primitives
    nums := []int{5, 2, 4, 1, 3}
    sort.Ints(nums)
    fmt.Println(nums) // [1 2 3 4 5]

    words := []string{"banana", "apple", "cherry"}
    sort.Strings(words)
    fmt.Println(words) // [apple banana cherry]

    // Custom struct sorting
    type Person struct {
        Name string
        Age  int
    }

    people := []Person{
        {"Alice", 30},
        {"Bob", 25},
        {"Charlie", 35},
    }

    // Sort by age
    sort.Slice(people, func(i, j int) bool {
        return people[i].Age < people[j].Age
    })

    // Stable sort (preserves original order for equal elements)
    sort.SliceStable(people, func(i, j int) bool {
        return people[i].Name < people[j].Name
    })

    // Check if sorted
    isSorted := sort.IntsAreSorted(nums) // true

    // Reverse sort
    sort.Sort(sort.Reverse(sort.IntSlice(nums)))
}

// ── SORT.SEARCH (binary search) ───────────────────────────────────
func binarySearch() {
    sorted := []int{1, 3, 5, 7, 9, 11}

    // Find first index where sorted[i] >= target
    target := 7
    i := sort.SearchInts(sorted, target)
    if i < len(sorted) && sorted[i] == target {
        fmt.Printf("found %d at index %d\n", target, i)
    }

    // Generic sort.Search
    idx := sort.Search(len(sorted), func(i int) bool {
        return sorted[i] >= 7
    })
    fmt.Println(idx) // 3
}

// ── IMPLEMENTING sort.Interface ───────────────────────────────────
type ByLength []string

func (b ByLength) Len() int           { return len(b) }
func (b ByLength) Less(i, j int) bool { return len(b[i]) < len(b[j]) }
func (b ByLength) Swap(i, j int)      { b[i], b[j] = b[j], b[i] }

func interfaceSort() {
    fruits := ByLength{"peach", "kiwi", "pineapple"}
    sort.Sort(fruits)
    fmt.Println(fruits) // [kiwi peach pineapple]
}

// ── SLICES PACKAGE (Go 1.21+) ─────────────────────────────────────
func slicesPackage() {
    nums := []int{5, 2, 4, 1, 3}

    // Sort any ordered type — no boilerplate
    slices.Sort(nums)
    fmt.Println(nums) // [1 2 3 4 5]

    // Sort descending
    slices.SortFunc(nums, func(a, b int) int {
        return cmp.Compare(b, a) // reverse: b before a
    })

    // Sort structs
    type Person struct{ Name string; Age int }
    people := []Person{{"Bob", 25}, {"Alice", 30}}
    slices.SortFunc(people, func(a, b Person) int {
        return cmp.Compare(a.Age, b.Age)
    })

    // Multi-key sort
    slices.SortFunc(people, func(a, b Person) int {
        if n := cmp.Compare(a.Age, b.Age); n != 0 {
            return n
        }
        return cmp.Compare(a.Name, b.Name)
    })

    // Search (binary search on sorted slice)
    idx, found := slices.BinarySearch(nums, 3)
    fmt.Println(idx, found)

    // Contains
    has := slices.Contains(nums, 3) // true

    // Index (first occurrence)
    i := slices.Index(nums, 3) // -1 if not found

    // Max / Min
    max := slices.Max(nums)
    min := slices.Min(nums)
    fmt.Println(max, min)

    // Reverse in-place
    slices.Reverse(nums)

    // Remove duplicates from sorted slice
    nums = slices.Compact(nums)

    // Clone
    clone := slices.Clone(nums)
    _ = clone

    // Delete element at index i
    nums = slices.Delete(nums, 1, 2) // delete index 1

    // Equal
    a := []int{1, 2, 3}
    b := []int{1, 2, 3}
    fmt.Println(slices.Equal(a, b)) // true

    // Collect (Go 1.23+, from iter.Seq)
    // all := slices.Collect(someIterator)
}

// ── MAPS PACKAGE (Go 1.21+) ───────────────────────────────────────
func mapsPackage() {
    m := map[string]int{"a": 1, "b": 2, "c": 3}

    // Keys and values (unordered!)
    keys := maps.Keys(m)
    vals := maps.Values(m)
    slices.Sort(keys) // sort for determinism
    fmt.Println(keys, vals)

    // Clone
    clone := maps.Clone(m)

    // Delete multiple keys
    maps.DeleteFunc(m, func(k string, v int) bool {
        return v < 2 // delete entries with value < 2
    })

    // Equal
    m2 := map[string]int{"b": 2, "c": 3}
    fmt.Println(maps.Equal(m, m2)) // true (after DeleteFunc)

    // Copy into existing map
    maps.Copy(clone, m)

    _ = vals
}

// ── CMP PACKAGE (Go 1.21+) ────────────────────────────────────────
func cmpPackage() {
    // cmp.Compare returns -1, 0, or 1
    fmt.Println(cmp.Compare(1, 2))   // -1
    fmt.Println(cmp.Compare(2, 2))   //  0
    fmt.Println(cmp.Compare(3, 2))   //  1

    // cmp.Or returns first non-zero value (like ?? in other languages)
    name := cmp.Or("", "", "alice") // "alice"
    fmt.Println(name)
}
```

## Common Pitfalls

```go
// ✗ Assuming maps.Keys order is stable
keys := maps.Keys(m) // random order every run
// use them in a join/set operation

// ✓ Sort keys when order matters
keys := maps.Keys(m)
slices.Sort(keys)

// ✗ sort.Slice on empty or single-element slice — fine actually, but
// sort.Search returns n (len) when not found — always check bounds
i := sort.SearchInts(sorted, target)
if i < len(sorted) && sorted[i] == target { // must check both conditions
    // found
}

// ✗ Using old sort API when slices package is available (Go 1.21+)
sort.Slice(nums, func(i, j int) bool { return nums[i] < nums[j] })

// ✓ Cleaner with slices
slices.Sort(nums)
```

## Interview Questions

1. **What is the difference between `sort.Slice` and `slices.Sort`?**
   → `sort.Slice` uses a `less(i, j int) bool` function with index parameters and relies on reflection-based swapping. `slices.Sort` (Go 1.21+) is generic, takes a slice of any `cmp.Ordered` type, and is type-safe with no reflection. `slices.SortFunc` takes a comparison function returning `int` (-1/0/1) rather than a bool, enabling stable multi-key sorts.

2. **How do you sort a slice of structs by multiple fields?**
   → Use `slices.SortFunc` with a comparison function that checks fields in priority order, using `cmp.Compare` and returning early on non-zero results: `if n := cmp.Compare(a.LastName, b.LastName); n != 0 { return n }; return cmp.Compare(a.FirstName, b.FirstName)`.

3. **What does `sort.Search` return when the element is not found?**
   → It returns `len(a)` — the first index beyond the slice. Always check `i < len(a) && a[i] == target` before using the returned index.
