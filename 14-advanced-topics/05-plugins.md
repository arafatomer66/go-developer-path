# Plugins

> Dynamically loadable Go code — and why you probably shouldn't use it.

## What
The `plugin` package (Go 1.8+) loads `.so` files (shared objects) at runtime. A plugin is a Go module compiled as a shared library. You can load it and look up exported symbols.

## Key Concepts
- `plugin.Open(path)` — load a `.so` file
- `p.Lookup(symbol)` — find an exported symbol
- Plugins must be compiled with `go build -buildmode=plugin`
- Only supported on Linux, macOS, and FreeBSD — NOT Windows
- Plugins and the main program must use the exact same Go version and modules
- Almost all Go production code uses alternatives (interfaces, subprocess calls, scripting)

## Code Examples

```go
// plugin/greeter.go — compiled as plugin
package main

import "fmt"

// Greet is exported — accessible from Lookup
func Greet(name string) string {
    return fmt.Sprintf("Hello, %s!", name)
}

// Exported variable
var Version = "1.0.0"
```

```bash
# Compile as plugin
go build -buildmode=plugin -o greeter.so plugin/greeter.go
```

```go
// main.go — loads the plugin
package main

import (
    "fmt"
    "plugin"
)

func main() {
    // Load plugin
    p, err := plugin.Open("greeter.so")
    if err != nil {
        panic(err)
    }

    // Look up symbol
    sym, err := p.Lookup("Greet")
    if err != nil {
        panic(err)
    }

    // Type assert to function type
    greet, ok := sym.(func(string) string)
    if !ok {
        panic("unexpected type")
    }

    fmt.Println(greet("World")) // Hello, World!

    // Look up variable (returns pointer)
    ver, _ := p.Lookup("Version")
    fmt.Println(*ver.(*string)) // 1.0.0
}
```

**Alternatives to plugins (preferred):**
```
1. Interfaces — define an interface, ship multiple implementations, select at startup
2. subprocess — exec.Command to run a separate Go binary
3. WebAssembly — run WASM modules; cross-platform, sandboxed
4. Lua/Tengo scripting — embed a scripting language (tengo, gopher-lua)
5. gRPC/RPC — run capabilities in separate processes, communicate over network
6. go:generate — generate code from config at build time
```

## Interview Questions

1. **What are the limitations of Go's `plugin` package?**
   → Only supported on Linux, macOS, FreeBSD (not Windows). The plugin and main program must be compiled with the exact same Go toolchain version and module graph — any mismatch causes a load error. Plugins can't be unloaded once loaded. These constraints make plugins impractical for most use cases.

2. **What's the idiomatic Go alternative to plugins for extensibility?**
   → Define an interface for the extension point. Ship multiple implementations as packages. Select the implementation at startup via config or build tags. This approach is simpler, faster, cross-platform, and doesn't require runtime symbol lookup.
