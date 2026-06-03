# sqlx & pgx

> More power than database/sql, less magic than GORM.

## What
`sqlx` extends `database/sql` with struct scanning, named queries, and `In` queries. `pgx` is the native PostgreSQL driver with prepared statement caching, COPY, and listen/notify support.

## Code Examples

**sqlx:**
```go
import "github.com/jmoiron/sqlx"
import _ "github.com/lib/pq"

type User struct {
    ID    int    `db:"id"`
    Name  string `db:"name"`
    Email string `db:"email"`
}

db := sqlx.MustConnect("postgres", "postgres://user:pass@localhost/mydb?sslmode=disable")
defer db.Close()

// Scan directly into struct
var user User
db.GetContext(ctx, &user, "SELECT * FROM users WHERE id = $1", 1)

// Scan into slice of structs
var users []User
db.SelectContext(ctx, &users, "SELECT * FROM users WHERE age > $1", 25)

// Named queries
user = User{Name: "Alice", Email: "alice@example.com"}
_, err := db.NamedExecContext(ctx,
    "INSERT INTO users (name, email) VALUES (:name, :email)",
    user,
)

// In queries
ids := []int{1, 2, 3}
query, args, _ := sqlx.In("SELECT * FROM users WHERE id IN (?)", ids)
query = db.Rebind(query) // convert ? to $1,$2,$3 for postgres
db.SelectContext(ctx, &users, query, args...)

// Transaction
tx, _ := db.BeginTxx(ctx, nil)
defer tx.Rollback()
tx.NamedExecContext(ctx, "INSERT INTO users ...", user)
tx.Commit()
```

**pgx native pool:**
```go
import (
    "github.com/jackc/pgx/v5"
    "github.com/jackc/pgx/v5/pgxpool"
)

pool, _ := pgxpool.New(ctx, "postgres://user:pass@localhost/mydb")
defer pool.Close()

// Query with row scanning
var name string
pool.QueryRow(ctx, "SELECT name FROM users WHERE id = $1", 1).Scan(&name)

// Collect rows into slice (pgx v5)
rows, _ := pool.Query(ctx, "SELECT id, name FROM users")
users, _ := pgx.CollectRows(rows, pgx.RowToStructByName[User])

// Batch queries
batch := &pgx.Batch{}
batch.Queue("INSERT INTO logs (msg) VALUES ($1)", "event1")
batch.Queue("INSERT INTO logs (msg) VALUES ($1)", "event2")
results := pool.SendBatch(ctx, batch)
defer results.Close()

// COPY for bulk inserts (fastest)
_, err := pool.CopyFrom(
    ctx,
    pgx.Identifier{"users"},
    []string{"name", "email"},
    pgx.CopyFromRows([][]any{
        {"Alice", "alice@example.com"},
        {"Bob", "bob@example.com"},
    }),
)

// Listen/Notify (PostgreSQL pub/sub)
conn, _ := pgx.Connect(ctx, "postgres://user:pass@localhost/mydb")
conn.Exec(ctx, "LISTEN user_events")
notification, _ := conn.WaitForNotification(ctx)
fmt.Println("received:", notification.Payload)
```

## Interview Questions

1. **When would you use sqlx over database/sql?**
   → When you want to scan query results directly into structs without manual `Scan` calls for each column. `sqlx.Get/Select` reduce boilerplate significantly. Use it when you want more than raw `database/sql` but less ORM magic than GORM.

2. **What is pgx's COPY and when should you use it?**
   → PostgreSQL's COPY protocol is the fastest way to bulk-insert data — bypasses individual INSERT overhead (10-100x faster for large datasets). Use for batch imports, data migrations, and seeding large datasets.
