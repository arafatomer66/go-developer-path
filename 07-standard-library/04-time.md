# time Package

> Working with time in Go — the reference time is Jan 2, 15:04:05 2006 MST.

## What
The `time` package provides time measurement, comparison, formatting, and scheduling. Go's unique formatting approach uses a reference time (`Mon Jan 2 15:04:05 MST 2006`) instead of strftime-style codes.

## Why It Matters
Time handling is error-prone — timezones, durations, formatting, and clock drift trip up developers. Go's time package is designed to be explicit about timezone handling and makes durations type-safe.

## Key Concepts
- `time.Time` — a point in time with nanosecond precision
- `time.Duration` — a span of time (nanoseconds as int64); `time.Second`, `time.Millisecond`, etc.
- **Reference time**: `Mon Jan 2 15:04:05 MST 2006` — format by example, not codes
- `time.Now()` — current local time
- `time.UTC()` — convert to UTC
- `time.Parse(layout, value)` — parse string using reference time
- `t.Format(layout)` — format time using reference time
- `time.Since(t)` — duration since t
- `time.After(d)` — channel that fires after duration (one-shot timer)
- `time.NewTicker(d)` — repeating timer

## Code Examples

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    // ── TIME.NOW ─────────────────────────────────────────────────
    now := time.Now()
    fmt.Println(now)        // 2026-06-03 14:30:00.123456789 +0600 BST
    fmt.Println(now.UTC())  // 2026-06-03 08:30:00.123456789 +0000 UTC
    fmt.Println(now.Unix()) // Unix timestamp (seconds since epoch)
    fmt.Println(now.UnixMilli()) // milliseconds
    fmt.Println(now.UnixNano())  // nanoseconds

    // Components
    fmt.Println(now.Year(), now.Month(), now.Day())
    fmt.Println(now.Hour(), now.Minute(), now.Second())
    fmt.Println(now.Weekday())  // Tuesday
    fmt.Println(now.YearDay())  // 154

    // ── FORMATTING — use reference time ──────────────────────────
    // Reference: Mon Jan 2 15:04:05 MST 2006
    // Replace each component with the actual component you want
    layouts := []string{
        "2006-01-02",                // 2026-06-03
        "2006-01-02 15:04:05",       // 2026-06-03 14:30:00
        "2006-01-02T15:04:05Z07:00", // RFC3339
        "01/02/2006",                // 06/03/2026 (US format)
        "02 Jan 2006",               // 03 Jun 2026
        "3:04 PM",                   // 2:30 PM
        "Mon, 02 Jan 2006 15:04:05 MST", // RFC1123
    }
    for _, layout := range layouts {
        fmt.Println(now.Format(layout))
    }

    // Built-in constants
    fmt.Println(now.Format(time.RFC3339))
    fmt.Println(now.Format(time.RFC822))
    fmt.Println(now.Format(time.Kitchen)) // 2:30PM

    // ── PARSING ───────────────────────────────────────────────────
    t, err := time.Parse("2006-01-02", "2026-06-03")
    if err != nil {
        fmt.Println("parse error:", err)
    }
    fmt.Println(t) // 2026-06-03 00:00:00 +0000 UTC

    // Parse with timezone
    t2, _ := time.Parse(time.RFC3339, "2026-06-03T14:30:00+06:00")
    fmt.Println(t2.UTC()) // 2026-06-03 08:30:00 +0000 UTC

    // Parse in specific location
    loc, _ := time.LoadLocation("Asia/Dhaka")
    t3, _ := time.ParseInLocation("2006-01-02 15:04:05", "2026-06-03 14:30:00", loc)
    fmt.Println(t3)

    // ── DURATION ──────────────────────────────────────────────────
    d := 5*time.Second + 300*time.Millisecond
    fmt.Println(d)              // 5.3s
    fmt.Println(d.Seconds())    // 5.3
    fmt.Println(d.Milliseconds()) // 5300

    // Duration arithmetic
    oneHour := time.Hour
    twoHours := 2 * time.Hour
    fmt.Println(oneHour + twoHours) // 3h0m0s

    // ── COMPARISON ────────────────────────────────────────────────
    t4 := time.Now()
    t5 := t4.Add(time.Hour)

    fmt.Println(t4.Before(t5))  // true
    fmt.Println(t4.After(t5))   // false
    fmt.Println(t4.Equal(t4))   // true
    fmt.Println(t5.Sub(t4))     // 1h0m0s

    // time.Since and time.Until
    start := time.Now()
    time.Sleep(10 * time.Millisecond)
    fmt.Println("elapsed:", time.Since(start)) // ~10ms

    deadline := time.Now().Add(1 * time.Hour)
    fmt.Println("time until deadline:", time.Until(deadline))

    // ── TIMER ─────────────────────────────────────────────────────
    timer := time.NewTimer(100 * time.Millisecond)
    <-timer.C // blocks until timer fires
    fmt.Println("timer fired")

    // time.After (convenience, but leaks if not drained)
    select {
    case <-time.After(50 * time.Millisecond):
        fmt.Println("after 50ms")
    }

    // ── TICKER (repeating) ────────────────────────────────────────
    ticker := time.NewTicker(100 * time.Millisecond)
    defer ticker.Stop() // ALWAYS stop ticker to avoid goroutine leak

    count := 0
    for t := range ticker.C {
        fmt.Println("tick:", t.Format("15:04:05.000"))
        count++
        if count == 3 {
            break
        }
    }

    // ── BENCHMARKING ──────────────────────────────────────────────
    start2 := time.Now()
    // ... work ...
    elapsed := time.Since(start2)
    fmt.Printf("operation took %v\n", elapsed)
}
```

**Timezone handling:**
```go
// Always prefer UTC for storage
t := time.Now().UTC()

// Convert for display
loc, _ := time.LoadLocation("America/New_York")
nyTime := t.In(loc)
fmt.Println(nyTime.Format("2006-01-02 15:04:05 MST"))

// Fixed offset timezone
dhaka := time.FixedZone("BST", 6*60*60) // UTC+6
dhakaTime := t.In(dhaka)
fmt.Println(dhakaTime)
```

## Common Pitfalls

- **Wrong reference time digits** — `2006` is the year, `01` is month, `02` is day, `15` is 24h hour, `04` is minute, `05` is second — these exact numbers are the reference; getting one wrong silently breaks formatting
- **`time.After` leaks** — `<-time.After(d)` creates a timer that's not garbage collected until it fires; use `time.NewTimer` + `timer.Stop()` in goroutines that might exit early
- **Not stopping tickers** — `time.NewTicker` runs a goroutine forever; always `defer ticker.Stop()`
- **Comparing times with `==`** — `t1 == t2` doesn't account for monotonic clock or location; use `t1.Equal(t2)`
- **Storing time as string** — store as `time.Time` (or Unix int64) in your app; only format for display/API output

## Interview Questions

1. **What is the reference time in Go's `time` package and why is it used?**
   → The reference time is `Mon Jan 2 15:04:05 MST 2006`. You format time by substituting real reference values (2006 = year, 01 = month, etc.) in your layout string. This is more readable than strftime codes (%Y, %m, %d) because you're writing an example of what you want.

2. **What is `time.Duration` and how do you express 1.5 hours?**
   → `time.Duration` is `int64` nanoseconds. Express as: `1*time.Hour + 30*time.Minute` or `90*time.Minute`. The type system prevents bugs like mixing seconds and milliseconds.

3. **Why should you use `t.Equal(other)` instead of `t == other` for time comparison?**
   → `time.Time` contains a monotonic clock reading in addition to wall clock. Two times representing the same instant may have different internal representations if obtained differently. `Equal` compares only the wall clock in the same location, ignoring monotonic drift.
