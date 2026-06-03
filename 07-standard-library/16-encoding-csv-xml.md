# encoding/csv & encoding/xml

> Read and write CSV files and XML documents with Go's standard library.

## Code Examples

```go
package main

import (
    "bytes"
    "encoding/csv"
    "encoding/xml"
    "fmt"
    "io"
    "os"
    "strings"
)

// ════════════════════════════════════════════
// CSV
// ════════════════════════════════════════════

// ── READING CSV ───────────────────────────────────────────────────
func readCSV() {
    input := `name,age,city
Alice,30,New York
Bob,25,San Francisco
Charlie,35,Chicago`

    r := csv.NewReader(strings.NewReader(input))

    // Read header
    header, err := r.Read()
    if err != nil {
        panic(err)
    }
    fmt.Println("header:", header)

    // Read remaining records
    for {
        record, err := r.Read()
        if err == io.EOF {
            break
        }
        if err != nil {
            panic(err)
        }
        fmt.Printf("name=%s age=%s city=%s\n", record[0], record[1], record[2])
    }
}

// ── READ ALL AT ONCE ─────────────────────────────────────────────
func readAllCSV() {
    r := csv.NewReader(strings.NewReader("a,b\n1,2\n3,4"))
    records, err := r.ReadAll()
    if err != nil {
        panic(err)
    }
    fmt.Println(records) // [[a b] [1 2] [3 4]]
}

// ── CUSTOM DELIMITER / OPTIONS ────────────────────────────────────
func customCSV() {
    r := csv.NewReader(strings.NewReader("a;b;c\n1;2;3"))
    r.Comma = ';'       // semicolon separator
    r.Comment = '#'     // lines starting with # are comments
    r.LazyQuotes = true // be lenient about quoting
    r.TrimLeadingSpace = true

    records, _ := r.ReadAll()
    fmt.Println(records)
}

// ── WRITING CSV ───────────────────────────────────────────────────
func writeCSV() {
    var buf bytes.Buffer
    w := csv.NewWriter(&buf)

    // Write header
    w.Write([]string{"name", "age", "city"})

    // Write records
    records := [][]string{
        {"Alice", "30", "New York"},
        {"Bob", "25", "San Francisco"},
    }
    w.WriteAll(records)

    // Flush — must call or data may be buffered
    w.Flush()
    if err := w.Error(); err != nil {
        panic(err)
    }

    fmt.Println(buf.String())
}

// ── CSV TO STRUCT (common pattern) ───────────────────────────────
type Employee struct {
    Name string
    Age  string
    Dept string
}

func csvToStructs() {
    f, _ := os.Open("employees.csv")
    defer f.Close()

    r := csv.NewReader(f)
    r.Read() // skip header

    var employees []Employee
    for {
        row, err := r.Read()
        if err == io.EOF {
            break
        }
        if err != nil || len(row) < 3 {
            continue
        }
        employees = append(employees, Employee{row[0], row[1], row[2]})
    }
    fmt.Println(employees)
}

// ════════════════════════════════════════════
// XML
// ════════════════════════════════════════════

// ── XML STRUCT TAGS ──────────────────────────────────────────────
type Person struct {
    XMLName xml.Name  `xml:"person"`
    Name    string    `xml:"name"`
    Age     int       `xml:"age"`
    Email   string    `xml:"email,omitempty"`
    Address *Address  `xml:"address"`
    Tags    []string  `xml:"tags>tag"` // nested: <tags><tag>...</tag></tags>
}

type Address struct {
    Street string `xml:"street,attr"` // as attribute: <address street="...">
    City   string `xml:"city"`
}

// ── MARSHAL (struct → XML) ────────────────────────────────────────
func marshalXML() {
    p := Person{
        Name:  "Alice",
        Age:   30,
        Email: "alice@example.com",
        Address: &Address{
            Street: "123 Main St",
            City:   "New York",
        },
        Tags: []string{"go", "developer"},
    }

    out, err := xml.MarshalIndent(p, "", "  ")
    if err != nil {
        panic(err)
    }

    // Add XML declaration
    fmt.Println(xml.Header + string(out))
}

// ── UNMARSHAL (XML → struct) ──────────────────────────────────────
func unmarshalXML() {
    data := `<?xml version="1.0"?>
<person>
  <name>Bob</name>
  <age>25</age>
  <address street="456 Oak Ave">
    <city>San Francisco</city>
  </address>
  <tags><tag>rust</tag><tag>wasm</tag></tags>
</person>`

    var p Person
    if err := xml.Unmarshal([]byte(data), &p); err != nil {
        panic(err)
    }
    fmt.Printf("%+v\n", p)
}

// ── STREAMING XML (large files) ───────────────────────────────────
func streamXML() {
    data := `<root><item>A</item><item>B</item><item>C</item></root>`
    decoder := xml.NewDecoder(strings.NewReader(data))

    for {
        token, err := decoder.Token()
        if err == io.EOF {
            break
        }
        if err != nil {
            panic(err)
        }

        switch t := token.(type) {
        case xml.StartElement:
            if t.Name.Local == "item" {
                var content string
                decoder.DecodeElement(&content, &t)
                fmt.Printf("item: %s\n", content)
            }
        }
    }
}
```

## Common Pitfalls

```go
// ✗ Forgetting to flush CSV writer
w := csv.NewWriter(buf)
w.Write(record)
// Missing w.Flush() — record may not be written!

// ✓ Always flush and check error
w.Flush()
if err := w.Error(); err != nil { ... }

// ✗ Reading CSV and assuming fixed column count
record, _ := r.Read()
val := record[5] // panic if row has fewer columns

// ✓ Check length
if len(record) > 5 {
    val := record[5]
}

// ✓ Or set FieldsPerRecord
r.FieldsPerRecord = 3 // returns error if row doesn't have exactly 3 fields
// r.FieldsPerRecord = -1 // variable number of fields

// ✗ Using xml.Marshal without XMLName — root element name is unpredictable
type MyStruct struct { Name string `xml:"name"` }
// Root element will be "<MyStruct>" not "<my-struct>"

// ✓ Add XMLName field to control root element name
type MyStruct struct {
    XMLName xml.Name `xml:"my-struct"`
    Name    string   `xml:"name"`
}
```

## Interview Questions

1. **How do you handle a CSV file with a different delimiter (e.g., semicolons)?**
   → Set `r.Comma = ';'` on the `csv.Reader` before reading. The field is a `rune`, so any single character works as a delimiter. For tab-separated values, use `r.Comma = '\t'`.

2. **What is the difference between `xml.Marshal` and streaming with `xml.Encoder`?**
   → `xml.Marshal` encodes the entire document into a byte slice at once — simpler but requires the full document in memory. `xml.Encoder` writes incrementally to an `io.Writer`, which is better for large documents or when writing directly to a network connection. Similarly, `xml.Decoder.Token()` reads XML token by token for efficient parsing of large XML files without loading the full document.
