# math & math/rand

> Numeric operations, rounding, and random number generation.

## Code Examples

```go
package main

import (
    "fmt"
    "math"
    "math/rand/v2" // Go 1.22+ — preferred over math/rand
)

// ── MATH PACKAGE ──────────────────────────────────────────────────
func mathPackage() {
    // Rounding
    fmt.Println(math.Round(3.5))   // 4  (rounds half away from zero)
    fmt.Println(math.Floor(3.7))   // 3
    fmt.Println(math.Ceil(3.2))    // 4
    fmt.Println(math.Trunc(3.9))   // 3  (truncate toward zero)

    // Abs / Min / Max
    fmt.Println(math.Abs(-5.5))    // 5.5
    fmt.Println(math.Min(3, 5))    // 3
    fmt.Println(math.Max(3, 5))    // 5

    // Power / Sqrt / Log
    fmt.Println(math.Pow(2, 10))   // 1024
    fmt.Println(math.Sqrt(144))    // 12
    fmt.Println(math.Log(math.E))  // 1 (natural log)
    fmt.Println(math.Log2(1024))   // 10
    fmt.Println(math.Log10(1000))  // 3

    // Trig
    fmt.Println(math.Sin(math.Pi / 2)) // 1
    fmt.Println(math.Cos(0))           // 1

    // Constants
    fmt.Println(math.Pi)       // 3.141592653589793
    fmt.Println(math.E)        // 2.718281828459045
    fmt.Println(math.MaxInt64) // 9223372036854775807
    fmt.Println(math.MaxFloat64)

    // Special values
    fmt.Println(math.IsNaN(math.NaN()))   // true
    fmt.Println(math.IsInf(math.Inf(1), 1)) // true

    // Integer min/max (Go doesn't have generics min/max until 1.21)
    // Use the built-in min/max for integers (Go 1.21+)
    // fmt.Println(min(3, 5)) // 3
    // fmt.Println(max(3, 5)) // 5
}

// ── PRACTICAL MATH PATTERNS ───────────────────────────────────────
func practical() {
    // Percentage
    percentage := func(part, total float64) float64 {
        return math.Round(part/total*100*100) / 100 // 2 decimal places
    }
    fmt.Println(percentage(1, 3)) // 33.33

    // Clamp value to range
    clamp := func(val, min, max float64) float64 {
        return math.Max(min, math.Min(max, val))
    }
    fmt.Println(clamp(150, 0, 100)) // 100

    // Haversine distance (km between two GPS coordinates)
    haversine := func(lat1, lon1, lat2, lon2 float64) float64 {
        R := 6371.0
        dLat := (lat2 - lat1) * math.Pi / 180
        dLon := (lon2 - lon1) * math.Pi / 180
        a := math.Sin(dLat/2)*math.Sin(dLat/2) +
            math.Cos(lat1*math.Pi/180)*math.Cos(lat2*math.Pi/180)*
                math.Sin(dLon/2)*math.Sin(dLon/2)
        c := 2 * math.Atan2(math.Sqrt(a), math.Sqrt(1-a))
        return R * c
    }
    fmt.Printf("%.2f km\n", haversine(40.7128, -74.0060, 51.5074, -0.1278))
}

// ── MATH/RAND/V2 (Go 1.22+) ──────────────────────────────────────
// Use this instead of math/rand for new code
func randV2() {
    // Random integer in [0, n)
    fmt.Println(rand.IntN(100)) // 0-99

    // Random float in [0.0, 1.0)
    fmt.Println(rand.Float64())

    // Random float in [min, max)
    randRange := func(min, max float64) float64 {
        return min + rand.Float64()*(max-min)
    }
    fmt.Printf("%.2f\n", randRange(1.5, 9.5))

    // Shuffle a slice
    s := []int{1, 2, 3, 4, 5}
    rand.Shuffle(len(s), func(i, j int) {
        s[i], s[j] = s[j], s[i]
    })
    fmt.Println(s)

    // Pick random element
    items := []string{"apple", "banana", "cherry"}
    picked := items[rand.IntN(len(items))]
    fmt.Println(picked)

    // Seeded source (reproducible — useful for tests)
    src := rand.NewPCG(42, 0)
    r := rand.New(src)
    fmt.Println(r.IntN(100)) // same every run with seed 42
}

// ── MATH/RAND (pre-1.22 pattern) ─────────────────────────────────
// For reference — prefer math/rand/v2 in new code
func randV1() {
    // In Go 1.20+, auto-seeded by default
    // import "math/rand"
    // n := rand.Intn(100)
    // rand.Float64()
    // rand.Shuffle(len(s), func(i, j int) { s[i], s[j] = s[j], s[i] })
}
```

## Common Pitfalls

```go
// ✗ Using math/rand without seeding (pre-Go 1.20)
// n := rand.Intn(100) // always same sequence!
// rand.Seed(time.Now().UnixNano()) // needed pre-1.20

// ✓ In Go 1.20+, math/rand is auto-seeded
// ✓ In Go 1.22+, use math/rand/v2 — cleaner API

// ✗ math.Round on financial calculations — float precision issues
price := 1.005
rounded := math.Round(price*100) / 100 // might not be 1.01

// ✓ For financial: use integer cents or the shopspring/decimal package
cents := int64(price * 100) // work in cents

// ✗ Using math.Rand for security tokens
// rand.Read(b) // NOT cryptographically secure

// ✓ crypto/rand for security
// import "crypto/rand"
// rand.Read(b)

// Note: Go 1.21+ added built-in min/max for ordered types
// min(1, 2) // 1 — no need for math.Min for integers
// max(1, 2) // 2
```

## Interview Questions

1. **What changed in `math/rand` in Go 1.20 and then Go 1.22?**
   → Go 1.20: top-level functions in `math/rand` became automatically seeded — no more `rand.Seed(time.Now().UnixNano())` required. Go 1.22: introduced `math/rand/v2` with a cleaner API (`IntN` instead of `Intn`, removed deprecated functions, uses ChaCha8 source by default). The old `math/rand` still exists for backwards compatibility.

2. **How do you generate a random float in a specific range?**
   → `min + rand.Float64()*(max-min)` where `rand.Float64()` returns [0.0, 1.0). For example, a random float in [1.5, 9.5): `1.5 + rand.Float64() * 8.0`.
