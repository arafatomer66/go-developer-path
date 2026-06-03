# flag Package — CLI Flags

> Parse command-line arguments cleanly without writing arg-parsing loops.

## What
The `flag` package provides POSIX/GNU-style flag parsing for command-line programs. For production CLIs with subcommands, `cobra` is the standard library.

## Why It Matters
Go produces single-binary tools that are commonly used as CLIs — devops tools, data processors, migration runners. `flag` handles basic use cases; `cobra` handles complex ones.

## Code Examples

```go
package main

import (
    "flag"
    "fmt"
    "os"
    "time"
)

// ── BASIC FLAGS ───────────────────────────────────────────────────
var (
    host    = flag.String("host", "localhost", "server hostname")
    port    = flag.Int("port", 8080, "server port")
    verbose = flag.Bool("verbose", false, "enable verbose logging")
    timeout = flag.Duration("timeout", 30*time.Second, "request timeout")
)

func basic() {
    flag.Parse()

    // Remaining non-flag arguments
    args := flag.Args()

    fmt.Printf("host=%s port=%d verbose=%v timeout=%v args=%v\n",
        *host, *port, *verbose, *timeout, args)
}

// Usage:
// ./app -host=api.example.com -port=9090 -verbose file1.txt file2.txt
// ./app --host api.example.com --port 9090    ← both - and -- work

// ── CUSTOM USAGE ─────────────────────────────────────────────────
func withCustomUsage() {
    flag.Usage = func() {
        fmt.Fprintf(os.Stderr, "Usage: %s [options] <input-file>\n\n", os.Args[0])
        fmt.Fprintf(os.Stderr, "Options:\n")
        flag.PrintDefaults()
    }
    flag.Parse()
}

// ── BIND TO EXISTING VAR ──────────────────────────────────────────
func bindVar() {
    var cfg struct {
        Host    string
        Port    int
        Verbose bool
    }

    flag.StringVar(&cfg.Host, "host", "localhost", "server hostname")
    flag.IntVar(&cfg.Port, "port", 8080, "server port")
    flag.BoolVar(&cfg.Verbose, "verbose", false, "verbose output")

    flag.Parse()
    fmt.Println(cfg)
}

// ── CUSTOM FLAG TYPE ─────────────────────────────────────────────
type stringSlice []string

func (s *stringSlice) String() string { return fmt.Sprint(*s) }
func (s *stringSlice) Set(v string) error {
    *s = append(*s, v)
    return nil
}

func customType() {
    var tags stringSlice
    flag.Var(&tags, "tag", "tag to apply (repeatable: -tag foo -tag bar)")
    flag.Parse()
    fmt.Println(tags) // [-tag foo -tag bar] → [foo bar]
}

// ── SUBCOMMANDS via FlagSet ───────────────────────────────────────
func withSubcommands() {
    if len(os.Args) < 2 {
        fmt.Println("usage: app <command> [options]")
        fmt.Println("commands: serve, migrate")
        os.Exit(1)
    }

    serveCmd := flag.NewFlagSet("serve", flag.ExitOnError)
    servePort := serveCmd.Int("port", 8080, "port to listen on")

    migrateCmd := flag.NewFlagSet("migrate", flag.ExitOnError)
    migrateDB := migrateCmd.String("db", "", "database URL")

    switch os.Args[1] {
    case "serve":
        serveCmd.Parse(os.Args[2:])
        fmt.Printf("serving on :%d\n", *servePort)

    case "migrate":
        migrateCmd.Parse(os.Args[2:])
        fmt.Printf("migrating db: %s\n", *migrateDB)

    default:
        fmt.Printf("unknown command: %s\n", os.Args[1])
        os.Exit(1)
    }
}
```

## Cobra — Production CLI Framework

```go
// go get github.com/spf13/cobra

package main

import (
    "fmt"
    "os"

    "github.com/spf13/cobra"
)

var rootCmd = &cobra.Command{
    Use:   "myapp",
    Short: "My CLI application",
    Long:  "A longer description of what this app does.",
}

var serveCmd = &cobra.Command{
    Use:   "serve",
    Short: "Start the HTTP server",
    RunE: func(cmd *cobra.Command, args []string) error {
        port, _ := cmd.Flags().GetInt("port")
        fmt.Printf("Starting server on port %d\n", port)
        return nil
    },
}

var migrateCmd = &cobra.Command{
    Use:   "migrate [up|down]",
    Short: "Run database migrations",
    Args:  cobra.ExactArgs(1),
    RunE: func(cmd *cobra.Command, args []string) error {
        direction := args[0]
        db, _ := cmd.Flags().GetString("db")
        fmt.Printf("Running migration %s on %s\n", direction, db)
        return nil
    },
}

func init() {
    serveCmd.Flags().IntP("port", "p", 8080, "port to listen on")
    migrateCmd.Flags().String("db", "", "database URL (required)")
    migrateCmd.MarkFlagRequired("db")

    rootCmd.AddCommand(serveCmd, migrateCmd)

    // Persistent flags (available to all subcommands)
    rootCmd.PersistentFlags().BoolP("verbose", "v", false, "verbose output")
}

func main() {
    if err := rootCmd.Execute(); err != nil {
        os.Exit(1)
    }
}

// Usage:
// myapp serve --port 9090
// myapp serve -p 9090          (shorthand)
// myapp migrate up --db postgres://...
// myapp --help
// myapp serve --help
```

## Common Pitfalls

```go
// ✗ Reading flag values before flag.Parse()
var port = flag.Int("port", 8080, "port")
fmt.Println(*port) // always prints 8080 — flags not parsed yet!

// ✓ Always call flag.Parse() in main before accessing values
func main() {
    flag.Parse()
    fmt.Println(*port) // now correct
}

// ✗ Forgetting that flag.Bool() requires -verbose=true, not just -verbose
// Actually: -verbose (no value) sets bool to true — this IS correct behavior
// But: -verbose false sets to true! Use -verbose=false to set false

// ✓ To explicitly disable a bool flag:
// ./app -verbose=false

// ✗ Not calling flag.Parse() at all
// ✓ Always parse in main() before any flag access
```

## Interview Questions

1. **What is the difference between `flag.String()` and `flag.StringVar()`?**
   → `flag.String()` returns a pointer to a string that will hold the flag value after parsing. `flag.StringVar()` binds the flag to an existing pointer/variable. Both work the same way; `StringVar` is more convenient when you have a struct field or existing variable to bind to.

2. **How do you implement subcommands with the standard `flag` package?**
   → Use `flag.NewFlagSet(name, flag.ExitOnError)` to create a separate flag set for each subcommand. Parse `os.Args[1]` to determine the subcommand, then call `subCmdFlags.Parse(os.Args[2:])` on the appropriate set. For complex CLIs with nested subcommands, auto-generated help, and persistent flags, use `cobra`.
