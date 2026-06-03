# bufio — Buffered I/O

> Wrap any io.Reader/Writer with buffering for efficient line-by-line and token-based I/O.

## What
`bufio` wraps `io.Reader` and `io.Writer` to add buffering. Raw I/O does a syscall per read/write; buffered I/O batches them. Also provides Scanner for line-by-line reading and Writer for efficient output.

## Why It Matters
Without buffering, reading a file line by line makes a syscall per byte. `bufio.Scanner` reads in chunks and splits them efficiently — critical for processing large files, log parsing, and network protocols.

## Key Concepts
- `bufio.Scanner` is the idiomatic way to read line-by-line (not `bufio.Reader.ReadLine`)
- Default scanner buffer is 64KB — increase with `scanner.Buffer()` for long lines
- `bufio.Writer` buffers writes — must call `Flush()` or data stays in buffer
- `bufio.ReadWriter` wraps both for bidirectional I/O (network connections)

## Code Examples

```go
package main

import (
    "bufio"
    "fmt"
    "io"
    "os"
    "strings"
)

// ── SCANNER: LINE BY LINE ─────────────────────────────────────────
func scanLines() {
    f, err := os.Open("data.txt")
    if err != nil {
        panic(err)
    }
    defer f.Close()

    scanner := bufio.NewScanner(f)
    lineNum := 0
    for scanner.Scan() {
        lineNum++
        line := scanner.Text() // current line (no trailing \n)
        fmt.Printf("%d: %s\n", lineNum, line)
    }
    if err := scanner.Err(); err != nil {
        // Note: io.EOF is NOT returned here — scanner handles it
        panic(err)
    }
}

// ── SCANNER: WORDS / CUSTOM SPLIT ────────────────────────────────
func scannerSplitFunctions() {
    text := "one two three four"
    scanner := bufio.NewScanner(strings.NewReader(text))

    // Split by words
    scanner.Split(bufio.ScanWords)
    for scanner.Scan() {
        fmt.Println(scanner.Text()) // one, two, three, four
    }

    // Split by bytes
    scanner2 := bufio.NewScanner(strings.NewReader("hello"))
    scanner2.Split(bufio.ScanBytes)
    for scanner2.Scan() {
        fmt.Printf("%q ", scanner2.Text()) // "h" "e" "l" "l" "o"
    }

    // Split by runes
    scanner3 := bufio.NewScanner(strings.NewReader("héllo"))
    scanner3.Split(bufio.ScanRunes)
    for scanner3.Scan() {
        fmt.Printf("%q ", scanner3.Text())
    }
}

// ── CUSTOM SPLIT FUNCTION ────────────────────────────────────────
func customSplit() {
    // Split on comma
    splitComma := func(data []byte, atEOF bool) (advance int, token []byte, err error) {
        for i := 0; i < len(data); i++ {
            if data[i] == ',' {
                return i + 1, data[:i], nil
            }
        }
        if atEOF && len(data) > 0 {
            return len(data), data, nil
        }
        return 0, nil, nil // request more data
    }

    scanner := bufio.NewScanner(strings.NewReader("a,b,c,d"))
    scanner.Split(splitComma)
    for scanner.Scan() {
        fmt.Println(scanner.Text())
    }
}

// ── LARGE LINE BUFFER ─────────────────────────────────────────────
func largeLines() {
    scanner := bufio.NewScanner(os.Stdin)
    // Default is 64KB. Increase for long lines:
    const maxCapacity = 1024 * 1024 // 1MB
    buf := make([]byte, maxCapacity)
    scanner.Buffer(buf, maxCapacity)

    for scanner.Scan() {
        process(scanner.Text())
    }
}

func process(line string) { fmt.Println(line) }

// ── BUFFERED READER ───────────────────────────────────────────────
func bufferedReader() {
    f, _ := os.Open("data.txt")
    defer f.Close()

    r := bufio.NewReader(f)

    // Read until delimiter
    line, err := r.ReadString('\n')
    if err != nil && err != io.EOF {
        panic(err)
    }
    fmt.Print(line)

    // Peek without consuming
    prefix, err := r.Peek(4)
    if err == nil {
        fmt.Printf("next 4 bytes: %q\n", prefix)
    }

    // Read a single byte
    b, err := r.ReadByte()
    if err == nil {
        fmt.Printf("byte: %c\n", b)
        r.UnreadByte() // put it back
    }

    // Read a rune
    ch, size, err := r.ReadRune()
    if err == nil {
        fmt.Printf("rune: %c (size: %d)\n", ch, size)
    }
}

// ── BUFFERED WRITER ───────────────────────────────────────────────
func bufferedWriter() {
    f, _ := os.Create("output.txt")
    defer f.Close()

    w := bufio.NewWriter(f)         // default 4096-byte buffer
    // w := bufio.NewWriterSize(f, 64*1024) // 64KB buffer

    for i := 0; i < 1000; i++ {
        fmt.Fprintf(w, "line %d\n", i) // buffered — no syscall per line
    }

    // MUST flush — buffered data not written until here
    if err := w.Flush(); err != nil {
        panic(err)
    }
}

// ── READWRITER FOR NETWORK I/O ────────────────────────────────────
func networkIO() {
    // conn, _ := net.Dial("tcp", "localhost:8080")
    // rw := bufio.NewReadWriter(
    //     bufio.NewReader(conn),
    //     bufio.NewWriter(conn),
    // )
    //
    // rw.WriteString("GET / HTTP/1.0\r\n\r\n")
    // rw.Flush()
    //
    // response, _ := rw.ReadString('\n')
    _ = 0 // placeholder
}
```

## Common Pitfalls

```go
// ✗ Forgetting to check scanner.Err() after loop
scanner := bufio.NewScanner(f)
for scanner.Scan() { ... }
// Missing: if err := scanner.Err(); err != nil { ... }
// io.EOF is swallowed — other errors silently lost

// ✗ Forgetting to Flush bufio.Writer
w := bufio.NewWriter(f)
w.WriteString("data")
f.Close() // data still in buffer! lost!

// ✓ Always flush before close
w.Flush()
f.Close()

// Or: use defer in correct order
defer func() {
    w.Flush() // flush first
    f.Close() // then close
}()

// ✗ Reading beyond the buffer size without increasing it
scanner := bufio.NewScanner(f)
// If any line > 64KB: "bufio.Scanner: token too long"

// ✓ Increase buffer for long lines
buf := make([]byte, 512*1024) // 512KB
scanner.Buffer(buf, len(buf))

// ✗ bufio.Reader.ReadLine — complicated, returns partial lines
// line, isPrefix, err := reader.ReadLine()
// Must handle isPrefix=true for long lines

// ✓ Use Scanner.Scan() which handles line assembly
```

## Interview Questions

1. **Why use `bufio.Scanner` instead of reading from `os.File` directly?**
   → Direct `file.Read(buf)` reads raw bytes and makes a syscall each time. `bufio.Scanner` reads in large chunks (default 4096 bytes) and splits them into tokens (lines, words, etc.) in memory — far fewer syscalls. For a 10MB log file, buffered scanning might use 2500 syscalls vs. millions for unbuffered byte-by-byte reading.

2. **What happens if you don't call `Flush()` on a `bufio.Writer`?**
   → The data remains in the in-memory buffer and is never written to the underlying writer. This is silent data loss — no error is returned. Always call `Flush()` before closing the underlying writer, or defer a `Flush()` call right after creating the `bufio.Writer`.
