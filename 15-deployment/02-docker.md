# Docker & Containerization

> Multi-stage builds produce tiny, secure Go containers.

## What
Go's static binaries are ideal for containers. Multi-stage Docker builds compile in a full Go environment and copy only the binary to a minimal base image (distroless or scratch), producing images as small as 5MB.

## Code Examples

**Multi-stage Dockerfile (recommended):**
```dockerfile
# Stage 1: Build
FROM golang:1.22-alpine AS builder

WORKDIR /app

# Download dependencies first (cached if go.mod/go.sum unchanged)
COPY go.mod go.sum ./
RUN go mod download

# Copy source and build
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build \
    -ldflags="-s -w" \
    -trimpath \
    -o /server ./cmd/server

# Stage 2: Run (distroless — no shell, no package manager)
FROM gcr.io/distroless/static-debian12:nonroot

COPY --from=builder /server /server

# Copy any needed files (migrations, certs, etc.)
# COPY --from=builder /app/migrations /migrations

EXPOSE 8080
USER nonroot:nonroot
ENTRYPOINT ["/server"]
```

**Scratch base (smallest possible — ~5MB):**
```dockerfile
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -trimpath -o /server ./cmd/server

FROM scratch
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

**Alpine base (for debugging tools):**
```dockerfile
FROM golang:1.22-alpine AS builder
# ... same build stage ...

FROM alpine:3.19
RUN apk --no-cache add ca-certificates tzdata
COPY --from=builder /server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

**docker-compose.yml:**
```yaml
version: '3.8'
services:
  server:
    build: .
    ports:
      - "8080:8080"
    environment:
      - DB_URL=postgres://user:pass@db/mydb
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user"]
      interval: 5s
      timeout: 5s
      retries: 5
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

**Build and run:**
```bash
docker build -t myapp:latest .
docker run -p 8080:8080 myapp:latest

# Check image size
docker images myapp

# Multi-architecture build
docker buildx build --platform linux/amd64,linux/arm64 -t myapp:latest --push .
```

## Interview Questions

1. **What is a multi-stage Docker build and why use it for Go?**
   → Multi-stage builds use multiple `FROM` instructions. The first stage compiles the binary in a full Go environment. The second stage starts fresh and only copies the binary. Result: a tiny production image without the Go toolchain, source code, or development dependencies.

2. **Why is `distroless` or `scratch` preferred over `ubuntu` for Go containers?**
   → Go produces static binaries with no runtime dependencies. `scratch` (0MB base) or `distroless` (~2MB, no shell) create the smallest, most secure images. No shell means no shell injection vulnerability. Smaller images mean faster pulls, less attack surface, and lower storage costs.
