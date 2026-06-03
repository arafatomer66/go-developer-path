# Database Migrations

> Version-controlled, repeatable schema changes.

## What
Migrations are versioned SQL files (or Go functions) that evolve your database schema. Tools like `golang-migrate` and `goose` apply them in order and track which have run.

## Code Examples

**golang-migrate (most popular):**
```bash
# Install
go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@latest

# Create migration
migrate create -ext sql -dir migrations -seq create_users_table

# Run migrations
migrate -path migrations -database "postgres://user:pass@localhost/mydb?sslmode=disable" up

# Rollback one
migrate -path migrations -database "..." down 1

# Status
migrate -path migrations -database "..." version
```

```sql
-- migrations/000001_create_users_table.up.sql
CREATE TABLE users (
    id         SERIAL PRIMARY KEY,
    name       VARCHAR(100) NOT NULL,
    email      VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    deleted_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX idx_users_email ON users(email);
```

```sql
-- migrations/000001_create_users_table.down.sql
DROP TABLE IF EXISTS users;
```

**Run migrations in Go code:**
```go
import (
    "github.com/golang-migrate/migrate/v4"
    _ "github.com/golang-migrate/migrate/v4/database/postgres"
    _ "github.com/golang-migrate/migrate/v4/source/file"
    "github.com/golang-migrate/migrate/v4/source/iofs"
    "embed"
)

//go:embed migrations
var migrationsFS embed.FS

func runMigrations(dsn string) error {
    d, err := iofs.New(migrationsFS, "migrations")
    if err != nil { return err }

    m, err := migrate.NewWithSourceInstance("iofs", d, dsn)
    if err != nil { return err }
    defer m.Close()

    if err := m.Up(); err != nil && err != migrate.ErrNoChange {
        return fmt.Errorf("migrate up: %w", err)
    }
    return nil
}
```

**Goose (alternative, supports Go migrations):**
```go
import "github.com/pressly/goose/v3"

// SQL migration file: 20260603000001_create_users.sql
// Go migration file: 20260603000002_seed_data.go

// In Go:
goose.SetDialect("postgres")
if err := goose.Up(db, "migrations"); err != nil {
    log.Fatal(err)
}

// Go migration:
func init() {
    goose.AddMigration(upSeedData, downSeedData)
}
func upSeedData(tx *sql.Tx) error {
    _, err := tx.Exec("INSERT INTO roles (name) VALUES ('admin'), ('user')")
    return err
}
func downSeedData(tx *sql.Tx) error {
    _, err := tx.Exec("DELETE FROM roles")
    return err
}
```

**Migration best practices:**
```sql
-- Always idempotent:
CREATE TABLE IF NOT EXISTS users (...);
ALTER TABLE users ADD COLUMN IF NOT EXISTS bio TEXT;

-- Add column with default (safe for large tables):
ALTER TABLE users ADD COLUMN status VARCHAR(20) DEFAULT 'active';
-- Then remove default after backfill:
ALTER TABLE users ALTER COLUMN status DROP DEFAULT;

-- Never in production:
-- DROP COLUMN without first removing all references
-- Rename a column (add new, copy, remove old — 3-step deploy)
-- Change column type without compatibility check
```

## Interview Questions

1. **Why should migrations be in version control?**
   → Migrations define your schema changes as code — reproducible across environments (dev, staging, prod), reviewable in PRs, and auditable. Without version-controlled migrations, it's impossible to reliably recreate a database from scratch.

2. **What's the difference between golang-migrate and goose?**
   → Both version and apply migrations. `golang-migrate` is driver-agnostic and supports many database sources. `goose` supports Go-code migrations (not just SQL), making complex data migrations (with business logic) possible. `goose` is newer and more actively maintained.
