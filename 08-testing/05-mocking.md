# Mocking

> Interfaces are Go's natural mocking boundary — no framework needed for the basics.

## What
Mocking in Go works through interfaces. Define the dependency as an interface; in tests, substitute a test double that implements the same interface. For complex scenarios, `testify/mock` or `gomock` generate mocks.

## Why It Matters
Good tests are fast, deterministic, and isolated. Mocking replaces slow, non-deterministic dependencies (databases, HTTP APIs, time) with controlled test doubles that behave exactly as needed.

## Key Concepts
- **Interface mocking**: manual struct implementing the interface — simplest and most readable
- **`httptest`**: test HTTP handlers without a real server
- **`testify/mock`**: generated/manual mocks with expectations and assertions
- **`gomock`**: generated mocks from interface definitions
- Avoid mocking too aggressively — integration tests with real components catch more bugs
- **Stub**: returns a fixed response; **Mock**: also verifies how it was called

## Code Examples

```go
package service_test

import (
    "context"
    "errors"
    "net/http"
    "net/http/httptest"
    "strings"
    "testing"
)

// ── INTERFACE DEFINITION ───────────────────────────────────────────
type UserRepository interface {
    GetByID(ctx context.Context, id int) (User, error)
    Create(ctx context.Context, name, email string) (User, error)
    Update(ctx context.Context, id int, name string) error
    Delete(ctx context.Context, id int) error
}

type EmailSender interface {
    Send(to, subject, body string) error
}

type User struct {
    ID    int
    Name  string
    Email string
}

// ── PRODUCTION SERVICE ─────────────────────────────────────────────
type UserService struct {
    repo  UserRepository
    email EmailSender
}

func NewUserService(repo UserRepository, email EmailSender) *UserService {
    return &UserService{repo: repo, email: email}
}

func (s *UserService) Register(ctx context.Context, name, email string) (User, error) {
    u, err := s.repo.Create(ctx, name, email)
    if err != nil {
        return User{}, fmt.Errorf("create user: %w", err)
    }
    if err := s.email.Send(email, "Welcome!", "Welcome to our service!"); err != nil {
        // Non-fatal: log but don't fail registration
        fmt.Printf("failed to send welcome email: %v\n", err)
    }
    return u, nil
}

// ── MANUAL MOCK — simplest approach ───────────────────────────────
type mockUserRepo struct {
    users  map[int]User
    nextID int

    // Track calls for verification
    createCalled bool
    createArgs   struct{ name, email string }
    createErr    error
}

func newMockRepo() *mockUserRepo {
    return &mockUserRepo{users: make(map[int]User), nextID: 1}
}

func (m *mockUserRepo) GetByID(_ context.Context, id int) (User, error) {
    u, ok := m.users[id]
    if !ok {
        return User{}, errors.New("not found")
    }
    return u, nil
}

func (m *mockUserRepo) Create(_ context.Context, name, email string) (User, error) {
    m.createCalled = true
    m.createArgs.name = name
    m.createArgs.email = email
    if m.createErr != nil {
        return User{}, m.createErr
    }
    u := User{ID: m.nextID, Name: name, Email: email}
    m.users[m.nextID] = u
    m.nextID++
    return u, nil
}

func (m *mockUserRepo) Update(_ context.Context, id int, name string) error { return nil }
func (m *mockUserRepo) Delete(_ context.Context, id int) error              { return nil }

// ── MOCK EMAIL SENDER ──────────────────────────────────────────────
type mockEmailSender struct {
    sent []struct{ to, subject, body string }
    err  error
}

func (m *mockEmailSender) Send(to, subject, body string) error {
    if m.err != nil {
        return m.err
    }
    m.sent = append(m.sent, struct{ to, subject, body string }{to, subject, body})
    return nil
}

// ── TESTS ─────────────────────────────────────────────────────────
func TestUserService_Register(t *testing.T) {
    t.Run("success", func(t *testing.T) {
        repo := newMockRepo()
        emailer := &mockEmailSender{}
        svc := NewUserService(repo, emailer)

        u, err := svc.Register(context.Background(), "Alice", "alice@example.com")
        if err != nil {
            t.Fatalf("unexpected error: %v", err)
        }
        if u.Name != "Alice" {
            t.Errorf("name = %q, want %q", u.Name, "Alice")
        }
        if !repo.createCalled {
            t.Error("expected Create to be called")
        }
        if len(emailer.sent) != 1 {
            t.Errorf("expected 1 email sent, got %d", len(emailer.sent))
        }
        if emailer.sent[0].to != "alice@example.com" {
            t.Errorf("email sent to %q, want %q", emailer.sent[0].to, "alice@example.com")
        }
    })

    t.Run("repo error", func(t *testing.T) {
        repo := newMockRepo()
        repo.createErr = errors.New("db unavailable")
        emailer := &mockEmailSender{}
        svc := NewUserService(repo, emailer)

        _, err := svc.Register(context.Background(), "Bob", "bob@example.com")
        if err == nil {
            t.Fatal("expected error, got nil")
        }
        if len(emailer.sent) != 0 {
            t.Error("expected no email sent when registration fails")
        }
    })

    t.Run("email fails — registration still succeeds", func(t *testing.T) {
        repo := newMockRepo()
        emailer := &mockEmailSender{err: errors.New("SMTP down")}
        svc := NewUserService(repo, emailer)

        u, err := svc.Register(context.Background(), "Carol", "carol@example.com")
        if err != nil {
            t.Fatalf("registration should succeed even if email fails: %v", err)
        }
        if u.Name != "Carol" {
            t.Errorf("got %q, want %q", u.Name, "Carol")
        }
    })
}

// ── HTTPTEST — test HTTP handlers ─────────────────────────────────
func TestUsersHandler(t *testing.T) {
    repo := newMockRepo()
    repo.users[1] = User{ID: 1, Name: "Alice", Email: "alice@example.com"}

    handler := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // simplified handler
        w.Header().Set("Content-Type", "application/json")
        fmt.Fprint(w, `[{"id":1,"name":"Alice"}]`)
    })

    req := httptest.NewRequest(http.MethodGet, "/users", nil)
    w := httptest.NewRecorder()

    handler.ServeHTTP(w, req)

    if w.Code != http.StatusOK {
        t.Errorf("status = %d, want %d", w.Code, http.StatusOK)
    }
    if !strings.Contains(w.Body.String(), "Alice") {
        t.Errorf("body %q does not contain Alice", w.Body.String())
    }
}

// ── HTTPTEST — mock external API ───────────────────────────────────
func TestFetchUser_ExternalAPI(t *testing.T) {
    // Spin up a fake server
    server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if r.URL.Path == "/users/1" {
            w.Header().Set("Content-Type", "application/json")
            fmt.Fprint(w, `{"id":1,"name":"Alice"}`)
        } else {
            w.WriteHeader(http.StatusNotFound)
        }
    }))
    defer server.Close()

    // Use fake server URL in client
    client := &http.Client{}
    resp, err := client.Get(server.URL + "/users/1")
    if err != nil {
        t.Fatal(err)
    }
    defer resp.Body.Close()

    if resp.StatusCode != http.StatusOK {
        t.Errorf("status = %d, want 200", resp.StatusCode)
    }
}
```

**Using testify/mock:**
```go
import "github.com/stretchr/testify/mock"

type MockUserRepo struct {
    mock.Mock
}

func (m *MockUserRepo) GetByID(ctx context.Context, id int) (User, error) {
    args := m.Called(ctx, id)
    return args.Get(0).(User), args.Error(1)
}

// In test:
repo := new(MockUserRepo)
repo.On("GetByID", mock.Anything, 1).Return(User{ID: 1, Name: "Alice"}, nil)

u, err := repo.GetByID(ctx, 1)
repo.AssertExpectations(t) // verify all On() calls were made
```

## Common Pitfalls

- **Over-mocking** — mocking everything makes tests fragile and tests the mock, not behavior; integration tests with real components are more valuable for persistence logic
- **Mock expectations that never fail** — if you don't assert how many times a mock was called, you won't catch bugs where a function is called too many or too few times
- **Interface too large** — if you need to mock 10 methods to test one, the interface is too broad; accept small interfaces

## Interview Questions

1. **How does Go's interface system enable mocking without a framework?**
   → Since interfaces are satisfied implicitly, you can define an interface for any dependency and implement a test double that satisfies it. No codegen, no reflection — just a struct with the right methods.

2. **When would you use `httptest.NewServer` vs `httptest.NewRecorder`?**
   → `NewRecorder` tests handlers directly — no network involved, faster. `NewServer` creates a real TCP server — use when testing a client that makes real HTTP calls (to test URL parsing, client configuration, etc.).

3. **What's the difference between a stub and a mock?**
   → A stub returns fixed responses (no behavior verification). A mock additionally verifies that specific methods were called with specific arguments (e.g., `repo.AssertExpectations(t)`). Stubs are simpler; mocks add constraints that catch missing or extra calls.
