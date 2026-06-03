# database/sql Package

> Go's standard database abstraction layer — driver-agnostic, connection-pooling built in.

## What
`database/sql` provides a generic interface for SQL databases. Drivers (PostgreSQL, MySQL, SQLite) register themselves via `init()` and implement the `driver.Driver` interface. The package manages a connection pool automatically.

## Why It Matters
Most Go services talk to a database. `database/sql` gives you connection pooling, prepared statements, transactions, and context-aware queries out of the box. Understanding it well prevents connection leaks, N+1 queries, and unsafe SQL.

## Key Concepts
- `sql.Open(driver, dsn)` — returns `*sql.DB` (pool, not a connection)
- `db.QueryContext(ctx, query, args...)` — returns `*sql.Rows`
- `db.QueryRowContext(ctx, query, args...)` — single row
- `db.ExecContext(ctx, query, args...)` — INSERT/UPDATE/DELETE
- **Always use parameterized queries** — never `fmt.Sprintf` into SQL
- `rows.Scan(dest...)` — scan columns into Go variables
- `defer rows.Close()` — prevent resource leak
- `db.BeginTx(ctx, opts)` — start a transaction
- `sql.NullString`, `sql.NullInt64` — handle nullable columns

## Code Examples

```go
package main

import (
    "context"
    "database/sql"
    "fmt"
    "log"
    "time"

    _ "github.com/lib/pq" // PostgreSQL driver — side-effect import
)

type User struct {
    ID        int
    Name      string
    Email     string
    CreatedAt time.Time
}

type UserStore struct {
    db *sql.DB
}

func NewUserStore(dsn string) (*UserStore, error) {
    db, err := sql.Open("postgres", dsn)
    if err != nil {
        return nil, fmt.Errorf("open db: %w", err)
    }

    // Configure connection pool
    db.SetMaxOpenConns(25)
    db.SetMaxIdleConns(25)
    db.SetConnMaxLifetime(5 * time.Minute)
    db.SetConnMaxIdleTime(5 * time.Minute)

    // Verify connection
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    if err := db.PingContext(ctx); err != nil {
        return nil, fmt.Errorf("ping db: %w", err)
    }

    return &UserStore{db: db}, nil
}

// ── QUERY — multiple rows ─────────────────────────────────────────
func (s *UserStore) List(ctx context.Context) ([]User, error) {
    query := `SELECT id, name, email, created_at FROM users ORDER BY id`

    rows, err := s.db.QueryContext(ctx, query)
    if err != nil {
        return nil, fmt.Errorf("list users: %w", err)
    }
    defer rows.Close() // ALWAYS close rows

    var users []User
    for rows.Next() {
        var u User
        if err := rows.Scan(&u.ID, &u.Name, &u.Email, &u.CreatedAt); err != nil {
            return nil, fmt.Errorf("scan user: %w", err)
        }
        users = append(users, u)
    }
    if err := rows.Err(); err != nil { // check iteration error
        return nil, fmt.Errorf("rows error: %w", err)
    }
    return users, nil
}

// ── QUERY ROW — single result ──────────────────────────────────────
func (s *UserStore) GetByID(ctx context.Context, id int) (User, error) {
    query := `SELECT id, name, email, created_at FROM users WHERE id = $1`

    var u User
    err := s.db.QueryRowContext(ctx, query, id).Scan(
        &u.ID, &u.Name, &u.Email, &u.CreatedAt,
    )
    if err == sql.ErrNoRows {
        return User{}, fmt.Errorf("user %d: %w", id, ErrNotFound)
    }
    if err != nil {
        return User{}, fmt.Errorf("get user %d: %w", id, err)
    }
    return u, nil
}

// ── INSERT ────────────────────────────────────────────────────────
func (s *UserStore) Create(ctx context.Context, name, email string) (int, error) {
    query := `INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id`

    var id int
    err := s.db.QueryRowContext(ctx, query, name, email).Scan(&id)
    if err != nil {
        return 0, fmt.Errorf("create user: %w", err)
    }
    return id, nil
}

// ── UPDATE ────────────────────────────────────────────────────────
func (s *UserStore) Update(ctx context.Context, id int, name string) error {
    query := `UPDATE users SET name = $1 WHERE id = $2`

    result, err := s.db.ExecContext(ctx, query, name, id)
    if err != nil {
        return fmt.Errorf("update user %d: %w", id, err)
    }

    affected, _ := result.RowsAffected()
    if affected == 0 {
        return fmt.Errorf("user %d: %w", id, ErrNotFound)
    }
    return nil
}

// ── DELETE ────────────────────────────────────────────────────────
func (s *UserStore) Delete(ctx context.Context, id int) error {
    _, err := s.db.ExecContext(ctx, `DELETE FROM users WHERE id = $1`, id)
    if err != nil {
        return fmt.Errorf("delete user %d: %w", id, err)
    }
    return nil
}

// ── TRANSACTION ───────────────────────────────────────────────────
func (s *UserStore) Transfer(ctx context.Context, fromID, toID int, amount float64) error {
    tx, err := s.db.BeginTx(ctx, &sql.TxOptions{Isolation: sql.LevelSerializable})
    if err != nil {
        return fmt.Errorf("begin tx: %w", err)
    }
    defer tx.Rollback() // safe to call even after commit — no-op

    // Deduct from sender
    _, err = tx.ExecContext(ctx,
        `UPDATE accounts SET balance = balance - $1 WHERE id = $2`,
        amount, fromID,
    )
    if err != nil {
        return fmt.Errorf("deduct: %w", err)
    }

    // Add to receiver
    _, err = tx.ExecContext(ctx,
        `UPDATE accounts SET balance = balance + $1 WHERE id = $2`,
        amount, toID,
    )
    if err != nil {
        return fmt.Errorf("credit: %w", err)
    }

    return tx.Commit()
}

// ── NULLABLE COLUMNS ──────────────────────────────────────────────
type Product struct {
    ID          int
    Name        string
    Description sql.NullString // nullable VARCHAR
    Price       float64
    DeletedAt   sql.NullTime // nullable TIMESTAMP
}

func (s *UserStore) getProduct(ctx context.Context, id int) (Product, error) {
    var p Product
    err := s.db.QueryRowContext(ctx,
        `SELECT id, name, description, price, deleted_at FROM products WHERE id = $1`,
        id,
    ).Scan(&p.ID, &p.Name, &p.Description, &p.Price, &p.DeletedAt)
    if err != nil {
        return Product{}, err
    }

    if p.Description.Valid {
        fmt.Println("description:", p.Description.String)
    }
    return p, nil
}

// ── PREPARED STATEMENTS ───────────────────────────────────────────
func (s *UserStore) preparedDemo(ctx context.Context) {
    stmt, err := s.db.PrepareContext(ctx, `SELECT id FROM users WHERE email = $1`)
    if err != nil {
        log.Fatal(err)
    }
    defer stmt.Close()

    // Reuse prepared statement
    for _, email := range []string{"a@example.com", "b@example.com"} {
        var id int
        stmt.QueryRowContext(ctx, email).Scan(&id)
        fmt.Println(email, "->", id)
    }
}

var ErrNotFound = fmt.Errorf("not found")

func main() {
    dsn := "postgres://user:pass@localhost/mydb?sslmode=disable"
    store, err := NewUserStore(dsn)
    if err != nil {
        log.Fatal(err)
    }

    ctx := context.Background()

    id, err := store.Create(ctx, "Alice", "alice@example.com")
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println("created user:", id)
}
```

## Common Pitfalls

- **Not closing `rows`** — `defer rows.Close()` is mandatory; unclosed rows hold a connection from the pool
- **Not checking `rows.Err()`** — iteration errors are reported here, not from `rows.Next()`
- **SQL injection via string formatting** — NEVER `fmt.Sprintf("WHERE id = %d", id)` in queries; use `$1` placeholders
- **`sql.Open` doesn't connect** — it returns a pool without actually connecting; call `db.PingContext()` to verify
- **Forgetting `tx.Rollback()` on error** — use `defer tx.Rollback()` (it's a no-op after commit); without it, transactions leak until timeout

## Interview Questions

1. **What does `sql.Open` return and when does it actually connect?**
   → `sql.Open` returns a `*sql.DB` connection pool — it validates the driver name and DSN format but doesn't actually connect. The first real connection happens on the first query. Call `db.PingContext(ctx)` to verify connectivity at startup.

2. **How do you prevent SQL injection in database/sql?**
   → Use parameterized queries — pass values as arguments to `QueryContext`/`ExecContext`: `db.QueryContext(ctx, "WHERE id = $1", id)`. The driver handles escaping. Never concatenate user input into SQL strings.

3. **Why should you `defer tx.Rollback()` even when you plan to commit?**
   → Deferred `Rollback` is a safety net. If any error occurs before `Commit()`, the transaction rolls back automatically. After a successful `Commit()`, `Rollback` is a no-op. Without it, an early return on error leaves the transaction open until the DB times it out.

4. **How does `database/sql` manage connections?**
   → It maintains a pool of connections (`MaxOpenConns`, `MaxIdleConns`). When you call `QueryContext`, it borrows a connection from the pool (creating one if needed) and returns it when `rows.Close()` is called. Configure pool sizes based on your DB's max connections.
