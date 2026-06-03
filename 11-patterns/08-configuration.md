# Configuration Management

> Load config from environment variables, files, and flags — with proper validation.

## What
Production Go apps need configuration from multiple sources: environment variables (12-factor), config files (YAML/TOML), and CLI flags. The standard pattern is env vars first, with Viper for complex needs.

## Why It Matters
Hard-coded config is a security risk and deployment blocker. Proper config management enables environment parity (dev/staging/prod), secret injection, and zero-downtime config changes.

## Key Concepts
- 12-factor apps: config in environment variables, not files
- Struct-based config with validation at startup — fail fast if required config is missing
- Never log secrets — mask them in debug output
- `os.Getenv` for simple needs; Viper for multi-source with file watching

## Code Examples

```go
package main

import (
    "fmt"
    "log"
    "os"
    "strconv"
    "time"
)

// ── SIMPLE ENV-BASED CONFIG ───────────────────────────────────────
type Config struct {
    // Server
    Host         string
    Port         int
    ReadTimeout  time.Duration
    WriteTimeout time.Duration

    // Database
    DatabaseURL  string
    MaxDBConns   int

    // Auth
    JWTSecret    string
    JWTExpiry    time.Duration

    // Feature flags
    EnableMetrics bool
    DebugMode     bool
}

func LoadConfig() (*Config, error) {
    cfg := &Config{
        // Defaults
        Host:          getEnvOrDefault("HOST", "0.0.0.0"),
        Port:          getEnvIntOrDefault("PORT", 8080),
        ReadTimeout:   getEnvDurationOrDefault("READ_TIMEOUT", 5*time.Second),
        WriteTimeout:  getEnvDurationOrDefault("WRITE_TIMEOUT", 10*time.Second),
        MaxDBConns:    getEnvIntOrDefault("DB_MAX_CONNS", 25),
        JWTExpiry:     getEnvDurationOrDefault("JWT_EXPIRY", 24*time.Hour),
        EnableMetrics: getEnvBoolOrDefault("ENABLE_METRICS", false),
        DebugMode:     getEnvBoolOrDefault("DEBUG", false),
    }

    // Required fields — fail fast if missing
    cfg.DatabaseURL = os.Getenv("DATABASE_URL")
    if cfg.DatabaseURL == "" {
        return nil, fmt.Errorf("DATABASE_URL is required")
    }

    cfg.JWTSecret = os.Getenv("JWT_SECRET")
    if cfg.JWTSecret == "" {
        return nil, fmt.Errorf("JWT_SECRET is required")
    }
    if len(cfg.JWTSecret) < 32 {
        return nil, fmt.Errorf("JWT_SECRET must be at least 32 characters")
    }

    return cfg, nil
}

// ── HELPER FUNCTIONS ──────────────────────────────────────────────
func getEnvOrDefault(key, fallback string) string {
    if v := os.Getenv(key); v != "" {
        return v
    }
    return fallback
}

func getEnvIntOrDefault(key string, fallback int) int {
    if v := os.Getenv(key); v != "" {
        n, err := strconv.Atoi(v)
        if err != nil {
            log.Fatalf("invalid value for %s: %v", key, err)
        }
        return n
    }
    return fallback
}

func getEnvDurationOrDefault(key string, fallback time.Duration) time.Duration {
    if v := os.Getenv(key); v != "" {
        d, err := time.ParseDuration(v)
        if err != nil {
            log.Fatalf("invalid duration for %s: %v", key, err)
        }
        return d
    }
    return fallback
}

func getEnvBoolOrDefault(key string, fallback bool) bool {
    if v := os.Getenv(key); v != "" {
        b, err := strconv.ParseBool(v)
        if err != nil {
            log.Fatalf("invalid bool for %s: %v", key, err)
        }
        return b
    }
    return fallback
}

// ── SAFE STRING REPRESENTATION (masks secrets) ────────────────────
func (c *Config) String() string {
    return fmt.Sprintf(
        "Config{Host:%s Port:%d DB:%s JWTSecret:[%d chars] Debug:%v}",
        c.Host, c.Port,
        maskSecret(c.DatabaseURL),
        len(c.JWTSecret),
        c.DebugMode,
    )
}

func maskSecret(s string) string {
    if len(s) <= 8 {
        return "***"
    }
    return s[:4] + "****" + s[len(s)-4:]
}

// ── DOTENV LOADING (development) ─────────────────────────────────
// go get github.com/joho/godotenv
/*
import "github.com/joho/godotenv"

func init() {
    // Load .env file if it exists (dev only — never in production)
    if err := godotenv.Load(); err != nil {
        // .env not found — that's fine in production
    }
}
*/

// ── VIPER (multi-source config) ───────────────────────────────────
// go get github.com/spf13/viper
/*
import "github.com/spf13/viper"

func loadWithViper() (*Config, error) {
    viper.SetConfigName("config")     // config.yaml / config.json / config.toml
    viper.SetConfigType("yaml")
    viper.AddConfigPath(".")
    viper.AddConfigPath("/etc/myapp/")

    // Env vars override config file
    viper.AutomaticEnv()              // PORT → viper.Get("port")
    viper.SetEnvKeyReplacer(strings.NewReplacer(".", "_")) // app.port → APP_PORT

    // Defaults
    viper.SetDefault("port", 8080)
    viper.SetDefault("db.max_conns", 25)

    if err := viper.ReadInConfig(); err != nil {
        if _, ok := err.(viper.ConfigFileNotFoundError); !ok {
            return nil, err // real error
        }
        // Config file not found — use env vars only
    }

    var cfg Config
    if err := viper.Unmarshal(&cfg); err != nil {
        return nil, err
    }
    return &cfg, nil
}
*/

func main() {
    cfg, err := LoadConfig()
    if err != nil {
        log.Fatalf("config error: %v", err)
    }
    log.Printf("loaded: %s", cfg)
}
```

## .env File Pattern (development)

```bash
# .env — never commit to git!
# Add .env to .gitignore

DATABASE_URL=postgres://user:pass@localhost:5432/mydb
JWT_SECRET=super-secret-key-at-least-32-characters-long
PORT=8080
DEBUG=true
ENABLE_METRICS=false
READ_TIMEOUT=5s
```

```yaml
# config.yaml (for non-secret config)
server:
  host: "0.0.0.0"
  port: 8080
  read_timeout: "5s"
  write_timeout: "10s"

database:
  max_conns: 25
  max_idle_conns: 5

features:
  enable_metrics: false
  debug: false
```

## Common Pitfalls

```go
// ✗ Hard-coded config
db, _ := sql.Open("postgres", "postgres://prod-server/mydb") // never!

// ✗ Logging secrets
log.Printf("config: db=%s jwt=%s", cfg.DatabaseURL, cfg.JWTSecret) // leaks!

// ✓ Mask secrets in logs
log.Printf("config: %s", cfg) // uses String() which masks secrets

// ✗ Not validating at startup
cfg := &Config{Port: getEnvIntOrDefault("PORT", 8080)} // no validation

// ✓ Validate required fields and constraints at startup
if cfg.JWTSecret == "" { log.Fatal("JWT_SECRET required") }
if len(cfg.JWTSecret) < 32 { log.Fatal("JWT_SECRET too short") }

// ✗ Committing .env to git
// git add .env && git commit -m "add config"

// ✓ .gitignore the .env file, commit .env.example with placeholder values
```

## Interview Questions

1. **What is the 12-factor app approach to configuration?**
   → Store config in environment variables — not in code, config files in the repo, or build artifacts. This enables the same codebase to run in dev/staging/prod with different configs via environment injection, and keeps secrets out of source control. The Go idiom is `os.Getenv("DATABASE_URL")` with validation at startup.

2. **How do you handle config that needs to change at runtime without restarting?**
   → Use `atomic.Value` to store the config struct, and reload it from a background goroutine on SIGHUP or a timer. Readers call `cfg.Load()` without blocking. For feature flags, use a dedicated service (LaunchDarkly, Unleash) or a database-backed config table queried periodically. Viper also supports file watching via `viper.WatchConfig()`.
