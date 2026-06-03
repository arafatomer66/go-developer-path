# Methods

> Methods are functions with a receiver — Go's answer to object methods without classes.

## What
A method is a function with a special "receiver" argument that binds it to a type. You can define methods on any named type you own — not just structs. Receivers can be value types or pointer types.

## Why It Matters
Methods make your types self-describing and enable them to satisfy interfaces. The choice between value and pointer receivers has correctness and performance implications, and inconsistent choices break interface satisfaction.

## Key Concepts
- Receiver syntax: `func (r ReceiverType) MethodName(params) return`
- **Value receiver**: method gets a copy — cannot mutate original
- **Pointer receiver**: method gets address — can mutate original
- Go auto-takes the address: `t.Method()` works even if Method has pointer receiver (if t is addressable)
- Methods can be defined on any named type in the same package (not just structs)
- **Method sets**: which methods a type has determines interface satisfaction
- Consistency: if any method uses pointer receiver, all should (convention + interface correctness)

## Code Examples

```go
package main

import (
    "fmt"
    "math"
)

// ── METHOD ON STRUCT ──────────────────────────────────────────────
type Rectangle struct {
    Width, Height float64
}

// Value receiver — read-only
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func (r Rectangle) Perimeter() float64 {
    return 2 * (r.Width + r.Height)
}

// Pointer receiver — mutates
func (r *Rectangle) Scale(factor float64) {
    r.Width *= factor
    r.Height *= factor
}

func (r Rectangle) String() string { // implements fmt.Stringer
    return fmt.Sprintf("Rectangle(%.1f x %.1f)", r.Width, r.Height)
}

// ── METHOD ON NON-STRUCT TYPE ─────────────────────────────────────
type Celsius float64
type Fahrenheit float64

func (c Celsius) ToFahrenheit() Fahrenheit {
    return Fahrenheit(c*9/5 + 32)
}

func (f Fahrenheit) ToCelsius() Celsius {
    return Celsius((f - 32) * 5 / 9)
}

// ── METHOD ON SLICE TYPE ───────────────────────────────────────────
type IntSlice []int

func (s IntSlice) Sum() int {
    total := 0
    for _, v := range s {
        total += v
    }
    return total
}

func (s IntSlice) Max() int {
    if len(s) == 0 { return 0 }
    m := s[0]
    for _, v := range s[1:] {
        if v > m { m = v }
    }
    return m
}

// ── METHOD SETS ───────────────────────────────────────────────────
type Circle struct {
    Radius float64
}

// Both Rectangle and Circle satisfy the Shape interface
type Shape interface {
    Area() float64
}

func (c Circle) Area() float64 {
    return math.Pi * c.Radius * c.Radius
}

// ── POINTER RECEIVER — MUTATION ────────────────────────────────────
type BankAccount struct {
    Balance float64
}

func (a *BankAccount) Deposit(amount float64) {
    a.Balance += amount
}

func (a *BankAccount) Withdraw(amount float64) error {
    if amount > a.Balance {
        return fmt.Errorf("insufficient funds: have %.2f, need %.2f", a.Balance, amount)
    }
    a.Balance -= amount
    return nil
}

func (a BankAccount) String() string {
    return fmt.Sprintf("Account(balance=%.2f)", a.Balance)
}

func main() {
    r := Rectangle{Width: 3, Height: 4}

    // Value receiver — call on value or pointer
    fmt.Println(r.Area())      // 12
    fmt.Println(r.Perimeter()) // 14
    fmt.Println(r)             // Rectangle(3.0 x 4.0) — uses String()

    // Pointer receiver — Go auto-takes address
    r.Scale(2) // Go rewrites as: (&r).Scale(2)
    fmt.Println(r) // Rectangle(6.0 x 8.0)

    // Method on non-struct
    boiling := Celsius(100)
    fmt.Printf("%.1f°C = %.1f°F\n", boiling, boiling.ToFahrenheit())

    // Method on slice type
    nums := IntSlice{3, 1, 4, 1, 5, 9}
    fmt.Println(nums.Sum(), nums.Max()) // 23 9

    // Interface
    shapes := []Shape{
        Rectangle{3, 4},
        Circle{5},
    }
    for _, s := range shapes {
        fmt.Printf("Area: %.2f\n", s.Area())
    }

    // BankAccount
    acc := &BankAccount{Balance: 1000}
    acc.Deposit(500)
    if err := acc.Withdraw(200); err != nil {
        fmt.Println(err)
    }
    fmt.Println(acc)
}
```

**Method expressions — functions from methods:**
```go
// Method value — bound to a specific instance
r := Rectangle{3, 4}
areaFn := r.Area       // func() float64 — r is captured
fmt.Println(areaFn())  // 12

// Method expression — unbound, takes receiver as first arg
areaExpr := Rectangle.Area        // func(Rectangle) float64
fmt.Println(areaExpr(r))          // 12

scaleFn := (*Rectangle).Scale     // func(*Rectangle, float64)
scaleFn(&r, 2)
fmt.Println(r)
```

**Value vs pointer receiver — interface satisfaction:**
```go
type Stringer interface{ String() string }

type T struct{ name string }

// Value receiver — both T and *T satisfy Stringer
func (t T) String() string { return t.name }

// Pointer receiver — ONLY *T satisfies Stringer, not T
// func (t *T) String() string { return t.name }

var s Stringer = T{"alice"}   // OK if value receiver
// var s Stringer = T{"alice"} // COMPILE ERROR if pointer receiver
var s2 Stringer = &T{"alice"} // Always OK
```

## Common Pitfalls

- **Inconsistent receiver types** — mixing value and pointer receivers on the same type causes interface satisfaction issues
- **Value receiver doesn't mutate** — `func (t T) Mutate() { t.x = 1 }` does nothing to the original
- **Method on non-addressable value** — you can't call a pointer-receiver method on a value returned directly from a function (not stored in a variable) because it's not addressable
- **Calling methods on nil pointer** — valid if the method handles nil; panics if it doesn't:
  ```go
  var a *BankAccount
  a.Deposit(100) // PANIC: nil pointer dereference inside Deposit
  ```

## Interview Questions

1. **What's the difference between a value receiver and a pointer receiver?**
   → A value receiver gets a copy of the struct — changes don't affect the original. A pointer receiver gets the address — changes persist. Use pointer receivers when mutation is needed or when the struct is large.

2. **If a type has a pointer receiver method, can a value of that type satisfy the interface?**
   → No. `*T` has both pointer and value receiver methods in its method set. `T` only has value receiver methods. So if an interface method requires a pointer receiver, only `*T` satisfies it, not `T`.

3. **Can you define methods on built-in types like `int`?**
   → Not directly. You must define a named type: `type MyInt int`, then `func (m MyInt) Double() MyInt { return m * 2 }`.

4. **What does Go do when you call a pointer-receiver method on a value?**
   → If the value is addressable (stored in a variable), Go automatically takes its address: `v.Method()` becomes `(&v).Method()`. If the value is not addressable (e.g., map value, function return), it's a compile error.
