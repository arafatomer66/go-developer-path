# database/sql Drivers

> Choosing and configuring the right PostgreSQL/MySQL driver.

## What
Go's `database/sql` is driver-agnostic. Drivers register themselves via `init()`. For PostgreSQL: `lib/pq` (pure Go, stable) or `pgx` (native, faster). For MySQL: `go-sql-driver/mysql`. For SQLite: `mattn/go-sqlite3` (requires CGO).

## Code Examples

**PostgreSQL with lib/pq:**
```go
import (
    "database/sql"
    _ "github.com/lib/pq"
)

func connectPQ() *sql.DB {
    dsn := "postgres://user:pass@localhost:5432/mydb?sslmode=disable"
    // or: "host=localhost port=5432 user=myuser password=mypass dbname=mydb sslmode=disable"
    db, err := sql.Open("postgres", dsn)
    if err != nil { panic(err) }
    return db
}
```

**PostgreSQL with pgx (recommended):**
```go
import (
    "github.com/jackc/pgx/v5/pgxpool"
    "github.com/jackc/pgx/v5/stdlib" // for database/sql compatibility
)

// Native pgx pool (fastest)
func connectPGX(ctx context.Context) (*pgxpool.Pool, error) {
    pool, err := pgxpool.New(ctx, "postgres://user:pass@localhost/mydb")
    if err != nil { return nil, err }
    pool.Config().MaxConns = 25
    return pool, nil
}

// database/sql compatible (use existing code)
func connectPGXAsSQL() *sql.DB {
    config, _ := pgx.ParseConfig("postgres://user:pass@localhost/mydb")
    db := stdlib.OpenDB(*config)
    return db
}
```

**MySQL:**
```go
import _ "github.com/go-sql-driver/mysql"

func connectMySQL() *sql.DB {
    db, _ := sql.Open("mysql", "user:pass@tcp(localhost:3306)/mydb?parseTime=true")
    return db
}
```

**Pool configuration best practices:**
```go
func openDB(dsn string) (*sql.DB, error) {
    db, err := sql.Open("postgres", dsn)
    if err != nil { return nil, err }

    // Maximum open connections (including idle)
    // Set to (maxDB_connections / number_of_replicas) * 0.8
    db.SetMaxOpenConns(25)

    // Keep alive for reuse; should be <= MaxOpenConns
    db.SetMaxIdleConns(25)

    // Recycle connections — prevents stale connections
    db.SetConnMaxLifetime(5 * time.Minute)

    // Close idle connections
    db.SetConnMaxIdleTime(1 * time.Minute)

    // Verify connection
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    if err := db.PingContext(ctx); err != nil {
        return nil, fmt.Errorf("ping: %w", err)
    }

    return db, nil
}
```

**Parameterized queries — prevent SQL injection:**
```go
// NEVER do this:
query := fmt.Sprintf("SELECT * FROM users WHERE name = '%s'", userInput)

// Always do this:
rows, err := db.QueryContext(ctx, "SELECT * FROM users WHERE name = $1", userInput)

// MySQL uses ? instead of $1
rows, err := db.QueryContext(ctx, "SELECT * FROM users WHERE name = ?", userInput)
```

## Interview Questions

1. **What's the difference between `lib/pq` and `pgx`?**
   → Both are PostgreSQL drivers. `lib/pq` is the classic, stable, pure-Go driver — works with `database/sql`. `pgx` is a more feature-rich native driver (binary protocol, prepared statement cache, COPY support, listen/notify) that's significantly faster. `pgx` also has a `database/sql` compatibility layer.

2. **What does `SetMaxOpenConns` control and how do you choose the value?**
   → The maximum number of open connections to the database. Too high: you exceed the DB's `max_connections` limit. Too low: connection wait causes latency. Rule of thumb: `(postgres_max_connections / app_replicas) * 0.8`. Default is unlimited — always set this.
