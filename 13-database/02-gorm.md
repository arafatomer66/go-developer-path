# GORM

> Go's most popular ORM — convention over configuration.

## What
GORM is a full-featured ORM for Go with model definition, CRUD, associations, hooks, migrations, and transaction support. It generates SQL from Go struct operations.

## Code Examples

```go
package main

import (
    "gorm.io/driver/postgres"
    "gorm.io/gorm"
    "gorm.io/gorm/logger"
)

// ── MODEL DEFINITION ──────────────────────────────────────────────
type User struct {
    gorm.Model               // embeds ID, CreatedAt, UpdatedAt, DeletedAt
    Name      string         `gorm:"not null;size:100"`
    Email     string         `gorm:"uniqueIndex;not null"`
    Age       int
    Posts     []Post         `gorm:"foreignKey:UserID"`
    Profile   Profile        `gorm:"constraint:OnDelete:CASCADE"`
}

type Post struct {
    gorm.Model
    Title   string `gorm:"not null"`
    Body    string
    UserID  uint
    User    User
    Tags    []Tag  `gorm:"many2many:post_tags;"`
}

type Profile struct {
    gorm.Model
    Bio    string
    UserID uint
}

type Tag struct {
    gorm.Model
    Name  string `gorm:"uniqueIndex"`
    Posts []Post `gorm:"many2many:post_tags;"`
}

// ── CONNECT ───────────────────────────────────────────────────────
func connect() *gorm.DB {
    dsn := "host=localhost user=myuser password=mypass dbname=mydb sslmode=disable"
    db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{
        Logger: logger.Default.LogMode(logger.Info), // log all SQL
    })
    if err != nil { panic(err) }
    return db
}

// ── AUTO MIGRATE ──────────────────────────────────────────────────
func migrate(db *gorm.DB) {
    db.AutoMigrate(&User{}, &Post{}, &Profile{}, &Tag{})
}

func main() {
    db := connect()
    migrate(db)

    // ── CREATE ────────────────────────────────────────────────────
    user := User{Name: "Alice", Email: "alice@example.com", Age: 30}
    result := db.Create(&user) // user.ID is set after create
    if result.Error != nil { panic(result.Error) }
    fmt.Println("created user:", user.ID)

    // Batch create
    users := []User{
        {Name: "Bob", Email: "bob@example.com"},
        {Name: "Carol", Email: "carol@example.com"},
    }
    db.CreateInBatches(users, 100)

    // ── READ ──────────────────────────────────────────────────────
    var u User
    db.First(&u, 1)                    // by primary key
    db.First(&u, "email = ?", "alice@example.com")
    db.Where("age > ?", 25).Find(&users) // multiple

    // Conditions
    db.Where("name LIKE ?", "%ali%").Where("age >= ?", 18).Find(&users)
    db.Where(&User{Name: "Alice"}).Find(&users) // struct conditions

    // Select specific fields
    db.Select("name", "email").Find(&users)

    // Order, Limit, Offset
    db.Order("created_at DESC").Limit(10).Offset(0).Find(&users)

    // ── PRELOAD (avoid N+1) ───────────────────────────────────────
    db.Preload("Posts").Find(&users)
    db.Preload("Posts.Tags").Find(&users)
    db.Preload("Posts", "title LIKE ?", "%go%").Find(&users)

    // Joins
    db.Joins("Profile").Find(&users)

    // ── UPDATE ────────────────────────────────────────────────────
    db.Save(&user)                                    // save all fields
    db.Model(&user).Update("name", "Alice Updated")  // single field
    db.Model(&user).Updates(User{Name: "Alice", Age: 31}) // struct (ignores zero)
    db.Model(&user).Updates(map[string]any{           // map (includes zero)
        "name": "Alice", "age": 0,
    })

    // ── DELETE ────────────────────────────────────────────────────
    db.Delete(&user)          // soft delete (sets DeletedAt) because gorm.Model
    db.Unscoped().Delete(&user) // hard delete

    // ── TRANSACTIONS ──────────────────────────────────────────────
    err := db.Transaction(func(tx *gorm.DB) error {
        if err := tx.Create(&User{Name: "Dave", Email: "dave@example.com"}).Error; err != nil {
            return err // rollback
        }
        if err := tx.Create(&Post{Title: "Dave's first post"}).Error; err != nil {
            return err // rollback
        }
        return nil // commit
    })

    // ── RAW SQL ───────────────────────────────────────────────────
    var count int64
    db.Raw("SELECT COUNT(*) FROM users WHERE age > ?", 25).Scan(&count)
    db.Exec("UPDATE users SET age = age + 1 WHERE id = ?", 1)

    // ── HOOKS ─────────────────────────────────────────────────────
    // func (u *User) BeforeCreate(tx *gorm.DB) error { ... }
    // func (u *User) AfterCreate(tx *gorm.DB) error { ... }
    // BeforeSave, AfterSave, BeforeUpdate, AfterDelete, etc.

    // ── SCOPES ────────────────────────────────────────────────────
    activeUsers := func(db *gorm.DB) *gorm.DB {
        return db.Where("active = ?", true)
    }
    var actives []User
    db.Scopes(activeUsers).Find(&actives)
}
```

**GORM with context (always use for production):**
```go
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

db.WithContext(ctx).Find(&users) // cancels if context expires
```

## Common Pitfalls

- **N+1 queries** — accessing `user.Posts` in a loop without `Preload` fires one query per user; always `Preload`
- **AutoMigrate is not production-ready** — use proper migration tools (golang-migrate, goose) for prod; AutoMigrate can't drop columns or change column types
- **Zero-value struct updates** — `db.Updates(User{Age: 0})` ignores `Age` (zero value); use `map[string]any` to update zero values

## Interview Questions

1. **What is the N+1 problem in GORM and how do you fix it?**
   → Accessing an association without preloading fires one query per parent record (N extra queries). Fix: `db.Preload("Posts").Find(&users)` — loads all posts in one query. For nested: `db.Preload("Posts.Tags").Find(&users)`.

2. **How does `gorm.Model` affect delete behavior?**
   → It includes `DeletedAt *time.Time` (soft delete). `db.Delete(&user)` sets `DeletedAt` instead of deleting the row. Subsequent queries automatically filter `WHERE deleted_at IS NULL`. Use `db.Unscoped().Delete` for a real DELETE.
