# CLI Patterns & Best Practices

> Output formatting, progress bars, interactive prompts, and exit codes.

## Code Examples

```go
package main

import (
    "encoding/json"
    "fmt"
    "io"
    "os"
    "strings"
    "text/tabwriter"
    "time"
)

// ── OUTPUT WRITER INJECTION ───────────────────────────────────────
// Never write directly to os.Stdout — inject the writer for testability

type CLI struct {
    stdout io.Writer
    stderr io.Writer
}

func NewCLI() *CLI {
    return &CLI{stdout: os.Stdout, stderr: os.Stderr}
}

func (c *CLI) Printf(format string, args ...any) {
    fmt.Fprintf(c.stdout, format, args...)
}

func (c *CLI) Errorf(format string, args ...any) {
    fmt.Fprintf(c.stderr, format, args...)
}

// ── TABULAR OUTPUT ────────────────────────────────────────────────
type User struct {
    ID    int
    Name  string
    Email string
    Role  string
}

func printTable(users []User, w io.Writer) {
    // tabwriter aligns columns
    tw := tabwriter.NewWriter(w, 0, 0, 2, ' ', 0)
    fmt.Fprintln(tw, "ID\tNAME\tEMAIL\tROLE")
    fmt.Fprintln(tw, "──\t────\t─────\t────")
    for _, u := range users {
        fmt.Fprintf(tw, "%d\t%s\t%s\t%s\n", u.ID, u.Name, u.Email, u.Role)
    }
    tw.Flush()
}

// ── MULTI-FORMAT OUTPUT ───────────────────────────────────────────
type OutputFormat string

const (
    FormatText OutputFormat = "text"
    FormatJSON OutputFormat = "json"
    FormatYAML OutputFormat = "yaml"
)

func outputUsers(users []User, format OutputFormat, w io.Writer) error {
    switch format {
    case FormatJSON:
        enc := json.NewEncoder(w)
        enc.SetIndent("", "  ")
        return enc.Encode(users)

    case FormatText:
        printTable(users, w)
        return nil

    default:
        return fmt.Errorf("unsupported format: %s", format)
    }
}

// ── PROGRESS SPINNER (simple) ─────────────────────────────────────
func spinner(done <-chan struct{}, msg string) {
    frames := []string{"⠋", "⠙", "⠹", "⠸", "⠼", "⠴", "⠦", "⠧", "⠇", "⠏"}
    i := 0
    for {
        select {
        case <-done:
            fmt.Printf("\r%s done!   \n", msg)
            return
        default:
            fmt.Printf("\r%s %s", frames[i%len(frames)], msg)
            time.Sleep(80 * time.Millisecond)
            i++
        }
    }
}

func withSpinner(msg string, fn func() error) error {
    done := make(chan struct{})
    go spinner(done, msg)
    err := fn()
    close(done)
    return err
}

// ── PROGRESS BAR (manual) ─────────────────────────────────────────
func progressBar(current, total int, width int) string {
    if total == 0 {
        return ""
    }
    pct := float64(current) / float64(total)
    filled := int(pct * float64(width))
    bar := strings.Repeat("█", filled) + strings.Repeat("░", width-filled)
    return fmt.Sprintf("[%s] %3.0f%% (%d/%d)", bar, pct*100, current, total)
}

func uploadFiles(files []string) {
    for i, f := range files {
        time.Sleep(100 * time.Millisecond) // simulate upload
        fmt.Printf("\r%s uploading: %s",
            progressBar(i+1, len(files), 30), f)
    }
    fmt.Println()
}

// ── CONFIRMATION PROMPT ───────────────────────────────────────────
func confirm(prompt string) bool {
    fmt.Printf("%s [y/N] ", prompt)
    var response string
    fmt.Scanln(&response)
    return strings.ToLower(strings.TrimSpace(response)) == "y"
}

func dangerousOperation(dryRun bool) error {
    if !dryRun {
        if !confirm("This will delete ALL data. Continue?") {
            fmt.Println("aborted")
            return nil
        }
    }
    fmt.Println("deleting...")
    return nil
}

// ── EXIT CODES ────────────────────────────────────────────────────
// Standard Unix exit codes:
const (
    ExitOK      = 0  // success
    ExitError   = 1  // general error
    ExitMisuse  = 2  // incorrect usage (wrong flags, missing args)
    ExitNotFound = 3 // resource not found (custom, for tooling)
)

type ExitError struct {
    Code    int
    Message string
}

func (e *ExitError) Error() string { return e.Message }

func runCLI() error {
    // ... do work ...
    return &ExitError{Code: ExitNotFound, Message: "user not found"}
}

func main() {
    if err := runCLI(); err != nil {
        var exitErr *ExitError
        if errors.As(err, &exitErr) {
            fmt.Fprintln(os.Stderr, exitErr.Message)
            os.Exit(exitErr.Code)
        }
        fmt.Fprintln(os.Stderr, err)
        os.Exit(ExitError)
    }
}

// ── STDIN PIPING ─────────────────────────────────────────────────
// Support both piped input and file arguments
func readInput(args []string) (io.Reader, error) {
    if len(args) == 0 {
        // Check if stdin is a pipe
        stat, err := os.Stdin.Stat()
        if err != nil {
            return nil, err
        }
        if (stat.Mode() & os.ModeCharDevice) == 0 {
            return os.Stdin, nil // stdin is piped
        }
        return nil, fmt.Errorf("no input: provide a file or pipe to stdin")
    }
    return os.Open(args[0])
}

// ── COLORED OUTPUT (simple, no deps) ─────────────────────────────
const (
    colorReset  = "\033[0m"
    colorRed    = "\033[31m"
    colorGreen  = "\033[32m"
    colorYellow = "\033[33m"
    colorBlue   = "\033[34m"
    colorBold   = "\033[1m"
)

func colorize(color, text string) string {
    // Only colorize if stdout is a terminal
    if fileInfo, _ := os.Stdout.Stat(); (fileInfo.Mode() & os.ModeCharDevice) != 0 {
        return color + text + colorReset
    }
    return text // no color when piped
}

func printStatus(ok bool, msg string) {
    if ok {
        fmt.Println(colorize(colorGreen, "✓"), msg)
    } else {
        fmt.Println(colorize(colorRed, "✗"), msg)
    }
}
```

## Interview Questions

1. **How do you make a CLI tool work correctly when its output is piped?**
   → Check if stdout is a terminal (`os.Stdout.Stat()` and test `mode & os.ModeCharDevice`) and disable colors/formatting when it's not. Accept input from both file arguments and stdin (checking `os.Stdin.Stat()` for pipe mode). Never use `\r` progress bars when piped — they corrupt the output. Use `--no-color` and `--quiet` flags for machine-readable output.

2. **What exit codes should a CLI tool use?**
   → 0 for success, 1 for general errors, 2 for usage errors (wrong flags, missing arguments). Many tools add custom codes for specific conditions (e.g., `grep` returns 1 when no match is found, not as an error). Document your exit codes in help text so scripts can rely on them.
