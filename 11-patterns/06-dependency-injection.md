# Dependency Injection

> Pass dependencies explicitly — no globals, no magic, easy to test.

## What
Dependency Injection (DI) means passing dependencies (database, emailer, logger) into a component rather than creating them inside. In Go, this is typically done via constructors that accept interfaces.

## Code Examples

```go
package main

import (
    "context"
    "fmt"
    "log"
)

// ── INTERFACES ────────────────────────────────────────────────────
type UserRepository interface {
    GetByID(ctx context.Context, id int) (User, error)
    Create(ctx context.Context, u User) (User, error)
}

type EmailService interface {
    SendWelcome(to, name string) error
}

type Logger interface {
    Info(msg string, args ...any)
    Error(msg string, args ...any)
}

type User struct {
    ID    int
    Name  string
    Email string
}

// ── SERVICE WITH INJECTED DEPENDENCIES ────────────────────────────
type UserService struct {
    repo   UserRepository
    email  EmailService
    logger Logger
}

// Constructor injection — all deps required
func NewUserService(repo UserRepository, email EmailService, logger Logger) *UserService {
    return &UserService{repo: repo, email: email, logger: logger}
}

func (s *UserService) Register(ctx context.Context, name, email string) (User, error) {
    user, err := s.repo.Create(ctx, User{Name: name, Email: email})
    if err != nil {
        s.logger.Error("failed to create user", "err", err)
        return User{}, fmt.Errorf("register: %w", err)
    }

    if err := s.email.SendWelcome(email, name); err != nil {
        s.logger.Error("failed to send welcome email", "err", err)
        // non-fatal — log and continue
    }

    s.logger.Info("user registered", "id", user.ID, "email", email)
    return user, nil
}

// ── WIRE UP IN MAIN ───────────────────────────────────────────────
func main() {
    // Production wiring
    db := postgresDB("postgres://localhost/mydb")
    repo := NewPostgresUserRepo(db)
    emailer := NewSMTPEmailService("smtp.example.com")
    logger := NewSlogLogger()

    svc := NewUserService(repo, emailer, logger)

    ctx := context.Background()
    user, err := svc.Register(ctx, "Alice", "alice@example.com")
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println("registered:", user.ID)
}

// ── TEST WIRING ───────────────────────────────────────────────────
func TestRegister(t *testing.T) {
    repo := &mockUserRepo{...}
    emailer := &mockEmailer{...}
    logger := &noopLogger{}

    svc := NewUserService(repo, emailer, logger)
    // test svc.Register(...)
}
```

**Wire tool (Google):**
```go
// wire.go — dependency declaration
//go:build wireinject

package main

import (
    "github.com/google/wire"
)

func InitializeUserService() *UserService {
    wire.Build(
        NewPostgresUserRepo,
        NewSMTPEmailService,
        NewSlogLogger,
        NewUserService,
    )
    return nil
}
```

```bash
go run github.com/google/wire/cmd/wire@latest  # generates wire_gen.go
```

## Interview Questions

1. **What is dependency injection and why use it in Go?**
   → DI means providing a component's dependencies externally rather than creating them internally. In Go: constructors accept interfaces. Benefits: testability (swap real DB for mock), flexibility (swap implementations without changing business logic), and explicit dependencies (no hidden global state).

2. **How does Go's interface system enable DI without a framework?**
   → Since interfaces are satisfied implicitly, you define the interface next to the consumer (not the implementation). Pass any struct that satisfies the interface. No DI container needed for most Go projects — constructor injection is sufficient and explicit.
