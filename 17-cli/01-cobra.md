# Building CLIs with Cobra

> The standard library for production Go CLIs — used by kubectl, Hugo, GitHub CLI, and more.

## What
`cobra` is Go's de facto CLI framework. It provides subcommands, flags (persistent and local), auto-generated help, shell completion, and structured error handling. Built on top of `pflag` (POSIX-compatible flag parsing).

## Why It Matters
`kubectl`, `docker`, `gh`, `hugo`, and hundreds of other major tools are built with Cobra. Understanding it is essential for building developer tools, devops scripts, and data processing CLIs in Go.

## Code Examples

```go
// go get github.com/spf13/cobra
// go get github.com/spf13/viper  (for config integration)

package main

import (
    "fmt"
    "os"

    "github.com/spf13/cobra"
)

// ── ROOT COMMAND ──────────────────────────────────────────────────
var rootCmd = &cobra.Command{
    Use:   "myapp",
    Short: "My CLI application",
    Long: `A comprehensive CLI application built with Cobra.

Documentation: https://github.com/example/myapp`,
    // Run can be set to make the root command itself executable
    // PersistentPreRun and PersistentPostRun run for all subcommands
}

// ── GLOBAL FLAGS ──────────────────────────────────────────────────
var (
    cfgFile string
    verbose bool
    output  string
)

func init() {
    // Persistent flags — available to root AND all subcommands
    rootCmd.PersistentFlags().StringVar(&cfgFile, "config", "", "config file (default: ~/.myapp.yaml)")
    rootCmd.PersistentFlags().BoolVarP(&verbose, "verbose", "v", false, "verbose output")
    rootCmd.PersistentFlags().StringVarP(&output, "output", "o", "text", "output format: text|json|yaml")
}

// ── SUBCOMMAND ────────────────────────────────────────────────────
var serveCmd = &cobra.Command{
    Use:   "serve",
    Short: "Start the HTTP server",
    Long:  "Start the HTTP server and listen for connections.",
    Example: `  myapp serve --port 8080
  myapp serve --port 9090 --tls`,
    RunE: func(cmd *cobra.Command, args []string) error {
        port, _ := cmd.Flags().GetInt("port")
        tls, _ := cmd.Flags().GetBool("tls")
        fmt.Printf("starting server on port %d (tls=%v)\n", port, tls)
        return nil // returning error causes non-zero exit + prints error
    },
}

func init() {
    // Local flags — only for this command
    serveCmd.Flags().IntP("port", "p", 8080, "port to listen on")
    serveCmd.Flags().Bool("tls", false, "enable TLS")
    serveCmd.Flags().String("cert", "", "TLS certificate file")
    serveCmd.Flags().String("key", "", "TLS key file")

    // Mark flag as required
    // serveCmd.MarkFlagRequired("cert")

    // Mark flags as mutually exclusive
    // serveCmd.MarkFlagsMutuallyExclusive("flag1", "flag2")

    rootCmd.AddCommand(serveCmd)
}

// ── COMMAND WITH ARGS ─────────────────────────────────────────────
var getCmd = &cobra.Command{
    Use:   "get <resource> [name]",
    Short: "Get a resource",
    Args:  cobra.RangeArgs(1, 2), // 1 or 2 positional args

    // Aliases allow "myapp fetch" as well
    Aliases: []string{"fetch", "show"},

    ValidArgs: []string{"users", "posts", "comments"}, // for tab completion

    RunE: func(cmd *cobra.Command, args []string) error {
        resource := args[0]
        var name string
        if len(args) > 1 {
            name = args[1]
        }

        namespace, _ := cmd.Flags().GetString("namespace")

        if name != "" {
            fmt.Printf("getting %s/%s in %s\n", resource, name, namespace)
        } else {
            fmt.Printf("listing %s in %s\n", resource, namespace)
        }
        return nil
    },
}

func init() {
    getCmd.Flags().StringP("namespace", "n", "default", "namespace")
    rootCmd.AddCommand(getCmd)
}

// ── NESTED SUBCOMMANDS ────────────────────────────────────────────
var configCmd = &cobra.Command{
    Use:   "config",
    Short: "Manage configuration",
}

var configSetCmd = &cobra.Command{
    Use:   "set <key> <value>",
    Short: "Set a config value",
    Args:  cobra.ExactArgs(2),
    RunE: func(cmd *cobra.Command, args []string) error {
        fmt.Printf("setting %s = %s\n", args[0], args[1])
        return nil
    },
}

var configGetCmd = &cobra.Command{
    Use:   "get <key>",
    Short: "Get a config value",
    Args:  cobra.ExactArgs(1),
    RunE: func(cmd *cobra.Command, args []string) error {
        fmt.Printf("getting %s\n", args[0])
        return nil
    },
}

func init() {
    configCmd.AddCommand(configSetCmd, configGetCmd)
    rootCmd.AddCommand(configCmd)
}

// ── HOOKS (before/after run) ─────────────────────────────────────
var deployCmd = &cobra.Command{
    Use:   "deploy",
    Short: "Deploy the application",
    PersistentPreRunE: func(cmd *cobra.Command, args []string) error {
        // Runs before this command AND all its subcommands
        fmt.Println("checking credentials...")
        return nil
    },
    RunE: func(cmd *cobra.Command, args []string) error {
        fmt.Println("deploying...")
        return nil
    },
    PostRunE: func(cmd *cobra.Command, args []string) error {
        fmt.Println("deployment complete")
        return nil
    },
}

// ── SHELL COMPLETION ─────────────────────────────────────────────
// Auto-generated! Run:
// myapp completion bash > /etc/bash_completion.d/myapp
// myapp completion zsh > ~/.zsh/completions/_myapp
// myapp completion fish > ~/.config/fish/completions/myapp.fish

// ── MAIN ─────────────────────────────────────────────────────────
func main() {
    // Enable shell completion command automatically
    rootCmd.AddCommand(&cobra.Command{
        Use:   "completion [bash|zsh|fish|powershell]",
        Short: "Generate shell completion",
        RunE: func(cmd *cobra.Command, args []string) error {
            switch args[0] {
            case "bash":
                return rootCmd.GenBashCompletion(os.Stdout)
            case "zsh":
                return rootCmd.GenZshCompletion(os.Stdout)
            }
            return nil
        },
    })

    if err := rootCmd.Execute(); err != nil {
        os.Exit(1)
    }
}
```

## Project Structure

```
myapp/
├── cmd/
│   └── myapp/
│       └── main.go          # just calls Execute()
├── internal/
│   └── cli/
│       ├── root.go          # rootCmd + global flags
│       ├── serve.go         # serveCmd
│       ├── get.go           # getCmd
│       └── config.go        # configCmd + sub-commands
├── go.mod
└── go.sum
```

## Interview Questions

1. **What is the difference between persistent flags and local flags in Cobra?**
   → Persistent flags (`PersistentFlags()`) are available to the command they're defined on AND all of its subcommands. Use them for global options like `--verbose`, `--output`, `--config`. Local flags (`Flags()`) are only available to the specific command — use them for command-specific options like `--port` on `serve` or `--namespace` on `get`.

2. **How does `RunE` differ from `Run` in Cobra?**
   → `RunE` returns an `error`; `Run` returns nothing. Use `RunE` so that errors propagate correctly: Cobra prints the error message, shows usage if appropriate, and exits with code 1. With `Run`, you must handle errors and call `os.Exit` yourself. Always prefer `RunE` for commands that can fail.
