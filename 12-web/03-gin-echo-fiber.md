# Web Frameworks: Gin, Echo, Fiber

> The three most popular Go web frameworks — when to use which.

## Overview

| Framework | Stars | Philosophy | Best For |
|-----------|-------|------------|----------|
| **Gin** | ~79k | Minimal, fast, stable | APIs, standard middleware |
| **Echo** | ~30k | Clean API, good docs | APIs, REST, WebSocket |
| **Fiber** | ~34k | Express.js style, Fasthttp | Extreme throughput |
| **chi** | ~18k | stdlib-compatible | Composable, no lock-in |

## Gin

```go
import "github.com/gin-gonic/gin"

func main() {
    r := gin.Default() // includes Logger + Recovery middleware

    // Route groups
    v1 := r.Group("/api/v1")
    {
        users := v1.Group("/users")
        users.GET("", listUsers)
        users.POST("", createUser)
        users.GET("/:id", getUser)
        users.PUT("/:id", updateUser)
        users.DELETE("/:id", deleteUser)
    }

    // Middleware on group
    auth := r.Group("/admin")
    auth.Use(authMiddleware())
    auth.GET("/stats", getStats)

    r.Run(":8080") // blocks
}

func createUser(c *gin.Context) {
    var req CreateUserRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    // validate, create...
    c.JSON(http.StatusCreated, gin.H{"id": 1, "name": req.Name})
}

func getUser(c *gin.Context) {
    id := c.Param("id")                         // path param
    name := c.Query("name")                      // query param
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    token := c.GetHeader("Authorization")
    _ = id; _ = name; _ = page; _ = token

    c.JSON(http.StatusOK, gin.H{"id": id})
}

// Binding with validation
type CreateUserRequest struct {
    Name  string `json:"name" binding:"required,min=2"`
    Email string `json:"email" binding:"required,email"`
    Age   int    `json:"age" binding:"gte=0,lte=150"`
}

func authMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        token := c.GetHeader("Authorization")
        if token == "" {
            c.AbortWithStatusJSON(401, gin.H{"error": "unauthorized"})
            return
        }
        c.Set("userID", 42) // set context value
        c.Next()
    }
}
```

## Echo

```go
import (
    "github.com/labstack/echo/v4"
    "github.com/labstack/echo/v4/middleware"
)

func main() {
    e := echo.New()
    e.HidePort = true

    // Middleware
    e.Use(middleware.Logger())
    e.Use(middleware.Recover())
    e.Use(middleware.CORS())

    // Routes
    e.GET("/users", listUsers)
    e.POST("/users", createUser)
    e.GET("/users/:id", getUser)

    // Groups
    api := e.Group("/api")
    api.Use(middleware.JWT([]byte("secret")))
    api.GET("/profile", getProfile)

    e.Logger.Fatal(e.Start(":8080"))
}

func createUser(c echo.Context) error {
    var req CreateUserRequest
    if err := c.Bind(&req); err != nil {
        return echo.NewHTTPError(http.StatusBadRequest, err.Error())
    }
    if err := c.Validate(req); err != nil {
        return err
    }
    return c.JSON(http.StatusCreated, User{ID: 1, Name: req.Name})
}

func getUser(c echo.Context) error {
    id := c.Param("id")
    return c.JSON(http.StatusOK, map[string]string{"id": id})
}
```

## Fiber (Fasthttp-based)

```go
import "github.com/gofiber/fiber/v2"

func main() {
    app := fiber.New(fiber.Config{
        ReadTimeout:  5 * time.Second,
        WriteTimeout: 10 * time.Second,
    })

    // Middleware
    app.Use(logger.New())
    app.Use(recover.New())

    // Routes
    api := app.Group("/api")
    api.Get("/users", listUsers)
    api.Post("/users", createUser)
    api.Get("/users/:id", getUser)

    app.Listen(":8080")
}

func getUser(c *fiber.Ctx) error {
    id := c.Params("id")
    return c.JSON(fiber.Map{"id": id})
}
```

## Comparison

```
Gin:   Mature, huge ecosystem, slightly more verbose binding
Echo:  Cleaner API, built-in validator support, good for complex APIs
Fiber: Fastest (Fasthttp), but NOT net/http compatible (no middleware reuse)
chi:   stdlib-compatible, no magic, best for library authors

Choose Gin or Echo for APIs. Choose Fiber only if benchmarks prove you need it.
```

## Interview Questions

1. **What's the main difference between Fiber and Gin/Echo?**
   → Fiber uses `fasthttp` instead of `net/http`, making it faster at the cost of net/http incompatibility. You can't use standard middleware or libraries written for net/http. Gin and Echo are net/http-based — fully compatible with the standard library ecosystem.

2. **How does Gin's binding differ from manual JSON decoding?**
   → `c.ShouldBindJSON(&req)` decodes JSON AND validates struct tags (using `binding:"required,email"` from `go-playground/validator`). Manual `json.Decode` only decodes — you need separate validation. Gin's binding is convenient but couples routing to validation.
