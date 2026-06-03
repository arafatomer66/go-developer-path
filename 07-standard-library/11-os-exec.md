# os/exec — Running Subprocesses

> Run external commands, capture output, and pipe data between processes.

## What
`os/exec` runs external programs as subprocesses. It provides control over stdin/stdout/stderr, environment, working directory, and process lifecycle — no shell injection risk because arguments are passed directly to the OS.

## Why It Matters
Go programs frequently need to shell out: running `git`, `ffmpeg`, `kubectl`, database CLI tools, or shell scripts. `os/exec` is how you do it safely.

## Key Concepts
- Never pass user input to `exec.Command("sh", "-c", userInput)` — shell injection risk
- `cmd.Run()` = wait for completion; `cmd.Start()` + `cmd.Wait()` = async
- `cmd.Output()` = captures stdout only; `cmd.CombinedOutput()` = stdout + stderr
- Commands can only be started once — create a new `exec.Command` each time
- Always set a context/timeout for external commands

## Code Examples

```go
package main

import (
    "bytes"
    "context"
    "fmt"
    "io"
    "log"
    "os"
    "os/exec"
    "strings"
    "time"
)

// ── BASIC: capture output ──────────────────────────────────────────
func captureOutput() {
    out, err := exec.Command("git", "rev-parse", "--short", "HEAD").Output()
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("commit: %s", out)
}

// ── COMBINED OUTPUT (stdout + stderr) ────────────────────────────
func combinedOutput() {
    out, err := exec.Command("go", "build", "./...").CombinedOutput()
    if err != nil {
        fmt.Fprintf(os.Stderr, "build failed:\n%s\n", out)
        os.Exit(1)
    }
}

// ── WITH TIMEOUT via context ──────────────────────────────────────
func withTimeout() {
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    cmd := exec.CommandContext(ctx, "curl", "-s", "https://api.example.com/data")
    out, err := cmd.Output()
    if err != nil {
        if ctx.Err() == context.DeadlineExceeded {
            log.Fatal("command timed out")
        }
        log.Fatalf("command failed: %v", err)
    }
    fmt.Println(string(out))
}

// ── ENVIRONMENT AND WORKING DIR ───────────────────────────────────
func withEnv() {
    cmd := exec.Command("make", "build")
    cmd.Dir = "/path/to/project"
    cmd.Env = append(os.Environ(),
        "GOOS=linux",
        "GOARCH=amd64",
        "CGO_ENABLED=0",
    )
    cmd.Stdout = os.Stdout
    cmd.Stderr = os.Stderr

    if err := cmd.Run(); err != nil {
        log.Fatal(err)
    }
}

// ── STDIN PIPE ────────────────────────────────────────────────────
func withStdin() {
    cmd := exec.Command("gzip", "-c")
    cmd.Stdin = strings.NewReader("data to compress")
    var out bytes.Buffer
    cmd.Stdout = &out

    if err := cmd.Run(); err != nil {
        log.Fatal(err)
    }
    fmt.Printf("compressed %d bytes\n", out.Len())
}

// ── STREAMING OUTPUT (long-running commands) ──────────────────────
func streaming() {
    cmd := exec.Command("tail", "-f", "/var/log/app.log")

    stdout, err := cmd.StdoutPipe()
    if err != nil {
        log.Fatal(err)
    }

    if err := cmd.Start(); err != nil {
        log.Fatal(err)
    }

    // Read line by line
    buf := make([]byte, 1024)
    for {
        n, err := stdout.Read(buf)
        if n > 0 {
            fmt.Print(string(buf[:n]))
        }
        if err == io.EOF {
            break
        }
        if err != nil {
            break
        }
    }

    cmd.Wait()
}

// ── PIPE BETWEEN COMMANDS (ps | grep go) ──────────────────────────
func pipeCommands() {
    ps := exec.Command("ps", "aux")
    grep := exec.Command("grep", "go")

    // Connect ps stdout → grep stdin
    pipe, _ := ps.StdoutPipe()
    grep.Stdin = pipe
    grep.Stdout = os.Stdout

    ps.Start()
    grep.Start()
    ps.Wait()
    grep.Wait()
}

// ── CHECK IF COMMAND EXISTS ───────────────────────────────────────
func checkExists() {
    path, err := exec.LookPath("docker")
    if err != nil {
        fmt.Println("docker not installed")
        return
    }
    fmt.Printf("docker found at: %s\n", path)
}

// ── EXIT CODE ────────────────────────────────────────────────────
func exitCode() {
    cmd := exec.Command("grep", "pattern", "file.txt")
    err := cmd.Run()
    if err != nil {
        var exitErr *exec.ExitError
        if errors.As(err, &exitErr) {
            fmt.Printf("exit code: %d\n", exitErr.ExitCode())
            // grep returns 1 when pattern not found — not necessarily an error
        }
    }
}
```

## Signal Handling — Graceful Shutdown

```go
package main

import (
    "context"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
)

func main() {
    srv := &http.Server{Addr: ":8080", Handler: http.DefaultServeMux}

    // Start server in background
    go func() {
        if err := srv.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatalf("server error: %v", err)
        }
    }()

    // Wait for interrupt signal
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit
    log.Println("shutting down server...")

    // Graceful shutdown — give 30 seconds for in-flight requests
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    if err := srv.Shutdown(ctx); err != nil {
        log.Fatalf("forced shutdown: %v", err)
    }
    log.Println("server stopped")
}

// ── SIGNAL RESET (re-raise for default behavior) ──────────────────
func withForceQuit() {
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)

    sig := <-quit
    log.Printf("received signal: %v, shutting down...", sig)

    // If shutdown takes too long, second Ctrl+C force-exits
    signal.Reset(sig)

    // ... cleanup code ...

    // Re-raise original signal for clean exit
    // process.Signal(sig)
}
```

## Common Pitfalls

```go
// ✗ Shell injection — NEVER do this with user input
userInput := "; rm -rf /"
exec.Command("sh", "-c", "ls " + userInput) // dangerous!

// ✓ Pass args separately — no shell involvement
exec.Command("ls", userInput) // userInput is a literal argument

// ✗ No timeout on external command
exec.Command("curl", url).Output() // hangs forever if server doesn't respond

// ✓ Always use context with timeout
ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
exec.CommandContext(ctx, "curl", url).Output()

// ✗ Reusing the same Cmd struct
cmd := exec.Command("ls")
cmd.Run()
cmd.Run() // panic: exec: already started

// ✓ Create new command each time
exec.Command("ls").Run()
exec.Command("ls").Run()
```

## Interview Questions

1. **How do you safely run an external command with user-provided input?**
   → Pass user input as separate arguments to `exec.Command`, never via shell interpolation. `exec.Command("grep", userPattern, filename)` is safe; `exec.Command("sh", "-c", "grep "+userPattern+" "+filename)` is vulnerable to shell injection.

2. **How do you gracefully shut down a Go HTTP server on SIGINT?**
   → Use `signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)` to capture the signal, then call `srv.Shutdown(ctx)` with a timeout context. This stops accepting new connections and waits for in-flight requests to complete before returning.
