# crypto — Hashing, HMAC & Passwords

> Secure hashing, message authentication, and password storage in Go.

## What
Go's `crypto` standard library covers hash functions (SHA-256, SHA-512, MD5), HMAC for message authentication, and `crypto/rand` for secure random numbers. For password hashing, use `golang.org/x/crypto/bcrypt`.

## Why It Matters
Every production app needs: password storage (bcrypt/argon2), API request signing (HMAC-SHA256), token generation (crypto/rand), and data integrity checks (SHA-256).

## Key Concepts
- Never store plaintext passwords — always bcrypt or argon2id
- MD5/SHA-1 are broken for security — use SHA-256 or SHA-512
- HMAC provides authentication (verifying sender) on top of hashing (integrity)
- `crypto/rand` for security-sensitive random; `math/rand` for non-security (simulations, shuffles)
- bcrypt automatically salts — never add your own salt

## Code Examples

```go
package main

import (
    "crypto/hmac"
    "crypto/md5"
    "crypto/rand"
    "crypto/sha256"
    "crypto/sha512"
    "encoding/hex"
    "fmt"
    "io"
    "os"

    "golang.org/x/crypto/bcrypt"
)

// ── SHA-256 HASHING ───────────────────────────────────────────────
func sha256Hash() {
    data := []byte("hello, Go")

    // Single-shot
    hash := sha256.Sum256(data)
    fmt.Printf("SHA-256: %x\n", hash) // hex string

    // Streaming (for large data)
    h := sha256.New()
    h.Write([]byte("hello, "))
    h.Write([]byte("Go"))
    fmt.Printf("SHA-256: %x\n", h.Sum(nil))

    // File hash
    f, _ := os.Open("file.txt")
    defer f.Close()
    fh := sha256.New()
    io.Copy(fh, f)
    fmt.Printf("file SHA-256: %x\n", fh.Sum(nil))
}

// ── SHA-512 ───────────────────────────────────────────────────────
func sha512Hash() {
    hash := sha512.Sum512([]byte("data"))
    fmt.Printf("SHA-512: %x\n", hash)
}

// ── MD5 (only for non-security checksums) ─────────────────────────
func md5Hash() {
    // Use ONLY for file checksums / cache keys — NOT security
    hash := md5.Sum([]byte("data"))
    fmt.Printf("MD5: %x\n", hash)
}

// ── HMAC (Message Authentication Code) ───────────────────────────
func hmacExample() {
    key := []byte("super-secret-key")
    message := []byte(`{"user":"alice","action":"transfer","amount":100}`)

    // Sign
    mac := hmac.New(sha256.New, key)
    mac.Write(message)
    signature := mac.Sum(nil)
    sigHex := hex.EncodeToString(signature)
    fmt.Printf("HMAC-SHA256: %s\n", sigHex)

    // Verify — use hmac.Equal (constant time, prevents timing attacks)
    mac2 := hmac.New(sha256.New, key)
    mac2.Write(message)
    expected := mac2.Sum(nil)

    if hmac.Equal(signature, expected) {
        fmt.Println("valid signature")
    }
}

// ── API REQUEST SIGNING (webhook pattern) ────────────────────────
func verifyWebhook(body []byte, signatureHeader, secret string) bool {
    mac := hmac.New(sha256.New, []byte(secret))
    mac.Write(body)
    expected := "sha256=" + hex.EncodeToString(mac.Sum(nil))
    // Constant-time comparison to prevent timing attacks
    return hmac.Equal([]byte(expected), []byte(signatureHeader))
}

// ── CRYPTO/RAND — Secure Random ───────────────────────────────────
func secureRandom() {
    // Random bytes
    b := make([]byte, 32)
    if _, err := rand.Read(b); err != nil {
        panic(err)
    }
    fmt.Printf("random bytes: %x\n", b)

    // Random token (URL-safe base64)
    // import "encoding/base64"
    // token := base64.URLEncoding.EncodeToString(b)

    // Random hex string (32 bytes = 64 hex chars)
    token := hex.EncodeToString(b)
    fmt.Printf("token: %s\n", token)

    // Random int in range [0, max)
    // import "math/big"
    // n, _ := rand.Int(rand.Reader, big.NewInt(100))
}

// ── BCRYPT PASSWORD HASHING ───────────────────────────────────────
func passwordHashing() {
    password := []byte("user-password-123")

    // Hash password (cost=12 is recommended minimum)
    hash, err := bcrypt.GenerateFromPassword(password, 12)
    if err != nil {
        panic(err)
    }
    fmt.Printf("bcrypt hash: %s\n", hash)

    // Verify password (returns nil on match)
    err = bcrypt.CompareHashAndPassword(hash, password)
    if err != nil {
        fmt.Println("invalid password")
    } else {
        fmt.Println("password correct")
    }

    // Get cost of existing hash
    cost, _ := bcrypt.Cost(hash)
    fmt.Printf("cost: %d\n", cost)
}

// ── PASSWORD RESET TOKEN (crypto/rand) ────────────────────────────
func generateToken() string {
    b := make([]byte, 32)
    rand.Read(b)
    return hex.EncodeToString(b) // 64-char hex token
}

// ── JWT-LIKE HMAC TOKEN (simplified) ─────────────────────────────
func signPayload(payload, key string) string {
    mac := hmac.New(sha256.New, []byte(key))
    mac.Write([]byte(payload))
    return hex.EncodeToString(mac.Sum(nil))
}

func verifyPayload(payload, signature, key string) bool {
    expected := signPayload(payload, key)
    return hmac.Equal([]byte(signature), []byte(expected))
}
```

## Common Pitfalls

```go
// ✗ Using math/rand for security tokens
import "math/rand"
token := fmt.Sprintf("%d", rand.Int63()) // predictable!

// ✓ Always crypto/rand for security
import "crypto/rand"
b := make([]byte, 32)
rand.Read(b)

// ✗ Comparing HMAC with == (timing attack vulnerable)
if signature == expected { ... }

// ✓ Use hmac.Equal (constant-time)
if hmac.Equal(sigBytes, expectedBytes) { ... }

// ✗ Rolling your own salted hash
hash := sha256.Sum256(append(salt, password...)) // don't do this

// ✓ Use bcrypt — it handles salting, iteration, and encoding
hash, _ := bcrypt.GenerateFromPassword(password, bcrypt.DefaultCost)

// ✗ MD5 for passwords or security — it's broken
md5.Sum(password) // never for passwords

// ✓ bcrypt/argon2 for passwords, SHA-256+ for data integrity
```

## Interview Questions

1. **Why is bcrypt preferred over SHA-256 for password storage?**
   → bcrypt is intentionally slow (configurable cost factor), making brute-force attacks expensive. SHA-256 is designed to be fast — it can be computed billions of times per second on GPUs. bcrypt also automatically generates and stores a unique salt per password, preventing rainbow table attacks. SHA-256 without proper salting and iteration is cryptographically weak for passwords.

2. **What is HMAC and when do you use it?**
   → HMAC (Hash-based Message Authentication Code) combines a hash function with a secret key to produce a signature. It provides both integrity (data wasn't modified) and authenticity (sender knows the secret key). Common uses: webhook signature verification, signed cookies, JWT validation, and API request signing. Unlike plain hashing, an attacker without the key cannot forge valid HMACs.

3. **When should you use `crypto/rand` vs `math/rand`?**
   → `crypto/rand` for anything security-sensitive: tokens, session IDs, password reset links, CSRF tokens, API keys. `math/rand` for non-security randomness: simulations, shuffles, load balancing, test data generation. `math/rand` is seeded and predictable; `crypto/rand` reads from the OS's cryptographic RNG.
