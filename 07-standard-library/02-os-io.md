# os & io Packages

> File I/O, streams, and the foundational interfaces that make Go's I/O composable.

## What
The `os` package provides OS functions: file operations, environment variables, process info. The `io` package defines the `Reader`/`Writer` interfaces that everything in Go I/O is built around. `bufio` adds buffering for performance.

## Why It Matters
`io.Reader` and `io.Writer` are Go's universal I/O interfaces — HTTP bodies, files, network connections, and buffers all implement them. Understanding them lets you write I/O code that composes with anything.

## Key Concepts
- `io.Reader` — `Read(p []byte) (n int, err error)`
- `io.Writer` — `Write(p []byte) (n int, err error)`
- `io.EOF` — signals end of stream (not an error — handle it explicitly)
- `io.ReadAll(r)` — read entire reader into `[]byte`
- `io.Copy(dst, src)` — stream from reader to writer efficiently
- `bufio.Scanner` — line-by-line or token reading
- `bufio.Writer` / `bufio.Reader` — buffered I/O for performance
- `os.File` implements both `io.Reader` and `io.Writer`
- Always `defer file.Close()` after `os.Open`

## Code Examples

```go
package main

import (
    "bufio"
    "fmt"
    "io"
    "os"
    "path/filepath"
    "strings"
)

func main() {
    // ── FILE WRITE ────────────────────────────────────────────────
    f, err := os.Create("example.txt")
    if err != nil {
        fmt.Println("create:", err)
        return
    }
    defer f.Close()

    f.WriteString("Hello, World!\n")
    f.WriteString("Second line\n")
    fmt.Fprintf(f, "Formatted: %d\n", 42) // os.File implements io.Writer

    // ── FILE READ — io.ReadAll ────────────────────────────────────
    f2, err := os.Open("example.txt")
    if err != nil {
        fmt.Println("open:", err)
        return
    }
    defer f2.Close()

    data, err := io.ReadAll(f2) // reads entire file
    if err != nil {
        fmt.Println("read:", err)
        return
    }
    fmt.Println(string(data))

    // ── FILE READ — line by line ───────────────────────────────────
    f3, _ := os.Open("example.txt")
    defer f3.Close()

    scanner := bufio.NewScanner(f3)
    lineNum := 0
    for scanner.Scan() {
        lineNum++
        fmt.Printf("%d: %s\n", lineNum, scanner.Text())
    }
    if err := scanner.Err(); err != nil {
        fmt.Println("scanner error:", err)
    }

    // ── IO.COPY ───────────────────────────────────────────────────
    src, _ := os.Open("example.txt")
    dst, _ := os.Create("copy.txt")
    defer src.Close()
    defer dst.Close()

    n, err := io.Copy(dst, src) // efficient: no full read into memory
    fmt.Printf("copied %d bytes, err=%v\n", n, err)

    // ── READING FROM STRING ───────────────────────────────────────
    r := strings.NewReader("hello from string")
    buf := make([]byte, 5)
    for {
        n, err := r.Read(buf)
        if err == io.EOF {
            break
        }
        fmt.Printf("read %d bytes: %q\n", n, buf[:n])
    }

    // ── BUFIO.WRITER ──────────────────────────────────────────────
    f4, _ := os.Create("buffered.txt")
    defer f4.Close()
    bw := bufio.NewWriterSize(f4, 4096)
    for i := 0; i < 100; i++ {
        fmt.Fprintf(bw, "line %d\n", i) // writes to buffer
    }
    bw.Flush() // flush buffer to disk

    // ── OS OPERATIONS ─────────────────────────────────────────────
    // Environment
    home := os.Getenv("HOME")
    fmt.Println("HOME:", home)

    os.Setenv("MY_VAR", "hello")
    fmt.Println("MY_VAR:", os.Getenv("MY_VAR"))

    // Args
    fmt.Println("program:", os.Args[0])

    // File info
    info, err := os.Stat("example.txt")
    if err == nil {
        fmt.Printf("size=%d mod=%s\n", info.Size(), info.ModTime())
    }

    // Directory
    os.MkdirAll("tmp/subdir", 0755)
    os.Remove("tmp/subdir")
    os.RemoveAll("tmp")

    // Path
    path := filepath.Join("home", "user", "file.txt")
    fmt.Println(path)  // home/user/file.txt
    fmt.Println(filepath.Dir(path))  // home/user
    fmt.Println(filepath.Base(path)) // file.txt
    fmt.Println(filepath.Ext(path))  // .txt
}
```

**Custom io.Reader:**
```go
// Implement io.Reader to create a composable data source
type UpperReader struct {
    r io.Reader
}

func (u *UpperReader) Read(p []byte) (n int, err error) {
    n, err = u.r.Read(p)
    for i := 0; i < n; i++ {
        if p[i] >= 'a' && p[i] <= 'z' {
            p[i] -= 32 // to uppercase
        }
    }
    return
}

// Usage: wraps any io.Reader
r := &UpperReader{r: strings.NewReader("hello world")}
data, _ := io.ReadAll(r)
fmt.Println(string(data)) // HELLO WORLD
```

**TeeReader — read and copy simultaneously:**
```go
src := strings.NewReader("data to process")
var buf bytes.Buffer
tee := io.TeeReader(src, &buf) // writes to buf as you read from tee

data, _ := io.ReadAll(tee)
fmt.Println(string(data))      // data to process
fmt.Println(buf.String())      // data to process (same, buffered)
```

**filepath.Walk:**
```go
filepath.Walk(".", func(path string, info os.FileInfo, err error) error {
    if err != nil { return err }
    if !info.IsDir() {
        fmt.Println(path)
    }
    return nil
})
```

## Common Pitfalls

- **Not closing files** — always `defer f.Close()` immediately after successful open
- **Ignoring `scanner.Err()`** — `Scan()` returns false on EOF AND error; check `scanner.Err()` after the loop
- **Not flushing `bufio.Writer`** — buffered writes are lost if you don't call `Flush()` (or defer it)
- **`io.EOF` is not an error** — when `Read` returns `(n, io.EOF)`, you have `n` valid bytes AND end of stream; process them both
- **`os.ReadFile` vs `os.Open` + `io.ReadAll`** — `os.ReadFile` is simpler for full file reads; `os.Open` + streaming is better for large files

## Interview Questions

1. **What are `io.Reader` and `io.Writer` and why are they important?**
   → They're interfaces with one method each: `Read([]byte) (int, error)` and `Write([]byte) (int, error)`. They're the foundation of all I/O in Go. Files, HTTP bodies, network connections, and in-memory buffers all implement them, enabling composable pipelines.

2. **How do you read a file line by line efficiently in Go?**
   → Use `bufio.Scanner`: open the file, create `bufio.NewScanner(f)`, then `for scanner.Scan() { line := scanner.Text() }`. Check `scanner.Err()` after the loop. Don't use `io.ReadAll` for large files — it loads everything into memory.

3. **What is `io.EOF` and how should you handle it?**
   → `io.EOF` is a sentinel error value in the `io` package signaling end of stream. When `Read` returns `(n, io.EOF)`, you have `n` valid bytes to process. After that, no more data. It's not an error — check for it explicitly and handle separately from real errors.
