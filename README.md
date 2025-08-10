# Learning Go Programming Language - My Journey 🚀

## 1. Title & Objective

**"Mastering Go Programming - From Zero to Production Ready"**

### What technology did I choose?
Go (Golang) - A statically typed, compiled programming language designed at Google.

### Why did I choose it?
- **Performance**: Compiled language with excellent performance characteristics
- **Concurrency**: Built-in goroutines and channels for concurrent programming
- **Simplicity**: Clean syntax and minimal learning curve
- **Industry Demand**: High demand in cloud computing, microservices, and backend development
- **Ecosystem**: Strong standard library and growing ecosystem

### What's my end goal?
Build a complete REST API with database integration, authentication, and deployment to demonstrate my proficiency in Go programming.

---

## 2. Quick Summary of the Technology

**What is Go?**
Go is an open-source programming language developed by Google in 2009. It combines the performance and security benefits of C++ with the simplicity and readability of Python.

**Where is it used?**
- Backend web services and APIs
- Cloud infrastructure (Kubernetes, Docker)
- Microservices architecture
- Network programming
- DevOps tools and utilities

**Real-world example:**
Docker, Kubernetes, Prometheus, and many other cloud-native tools are built with Go.

---

## 3. System Requirements

### Operating System Support:
- **Linux** (Ubuntu 20.04+ recommended)
- **macOS** (10.14+ recommended) 
- **Windows** (10+ recommended)

### Required Tools:
- **Go Compiler** (version 1.19 or later)
- **Code Editor**: VS Code with Go extension, GoLand, or Vim
- **Terminal/Command Line** access
- **Git** for version control

### Optional but Recommended:
- **Docker** for containerization practice
- **PostgreSQL/MySQL** for database integration
- **Postman** or **curl** for API testing

---

## 4. Installation & Setup Instructions

### Step 1: Install Go
```bash
# On Ubuntu/Debian
wget https://golang.org/dl/go1.21.0.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.21.0.linux-amd64.tar.gz

# On macOS (using Homebrew)
brew install go

# On Windows
# Download installer from https://golang.org/dl/
```

### Step 2: Set Environment Variables
```bash
# Add to ~/.bashrc or ~/.zshrc
export PATH=$PATH:/usr/local/go/bin
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin

# Reload shell configuration
source ~/.bashrc
```

### Step 3: Verify Installation
```bash
go version
# Expected output: go version go1.21.0 linux/amd64
```

### Step 4: Initialize First Project
```bash
mkdir hello-go
cd hello-go
go mod init hello-go
```

### Step 5: VS Code Setup (if using)
- Install Go extension by Google
- Install additional tools when prompted
```bash
# Install common Go tools
go install golang.org/x/tools/gopls@latest
go install github.com/go-delve/delve/cmd/dlv@latest
```

---

## 5. Minimal Working Example

### What this example does:
Creates a simple HTTP server that responds with "Hello, World!" and demonstrates basic Go syntax, package structure, and HTTP handling.

```go
// main.go
package main

import (
    "fmt"           // For formatted I/O
    "log"           // For logging errors
    "net/http"      // For HTTP server functionality
)

// Handler function for the root endpoint
func helloHandler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "Hello, World! Welcome to Go programming!")
}

// Handler function for a personalized greeting
func greetHandler(w http.ResponseWriter, r *http.Request) {
    name := r.URL.Query().Get("name")
    if name == "" {
        name = "Anonymous"
    }
    fmt.Fprintf(w, "Hello, %s! Nice to meet you!", name)
}

func main() {
    // Register route handlers
    http.HandleFunc("/", helloHandler)
    http.HandleFunc("/greet", greetHandler)
    
    // Start server on port 8080
    fmt.Println("Server starting on http://localhost:8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### Running the example:
```bash
go run main.go
```

### Expected output:
```
Server starting on http://localhost:8080
```

### Testing the server:
```bash
# Test basic endpoint
curl http://localhost:8080
# Output: Hello, World! Welcome to Go programming!

# Test with query parameter
curl "http://localhost:8080/greet?name=John"
# Output: Hello, John! Nice to meet you!
```

---

## 6. AI Prompt Journal

### Learning Session 1
**Prompt used:** 
"Explain Go's basic syntax, variables, and how to write my first Hello World program with proper package structure"

**AI's response summary:**
The AI provided a clear explanation of Go's package system, showed me how every Go program starts with `package main`, and explained the importance of the `main()` function as the entry point. It demonstrated variable declarations using both `var` keyword and short declaration operator `:=`. The response included a complete Hello World example with imports and proper formatting.

**My evaluation:**
Very helpful - the explanation was clear and comprehensive. The AI covered not just the syntax but also explained why certain conventions exist in Go, like the package system and import statements.

---

### Learning Session 2
**Prompt used:** 
"How do I work with slices and maps in Go? Show me practical examples of creating, modifying, and iterating over them"

**AI's response summary:**
The AI explained that slices are dynamic arrays and maps are key-value pairs. It showed me how to create slices using `make()` and slice literals, demonstrated append operations, and explained slice capacity vs length. For maps, it covered creation, adding/removing elements, and checking for key existence. The response included practical examples of iterating with range loops.

**My evaluation:**
Extremely helpful - the examples were practical and the AI explained the gotchas like zero values and slice growth. The comparison between arrays and slices was particularly useful for understanding when to use each.

---

### Learning Session 3
**Prompt used:** 
"Explain Go's error handling approach and show me how to create custom errors and handle them properly in a real function"

**AI's response summary:**
The AI explained Go's explicit error handling philosophy using the `error` interface. It showed me the common pattern of returning `(result, error)` from functions and checking `if err != nil`. The response included examples of creating custom errors with `errors.New()` and `fmt.Errorf()`, plus the `errors.Is()` and `errors.As()` functions for error checking and type assertions.

**My evaluation:**
Good but initially confusing - Go's error handling felt verbose compared to try-catch blocks. However, the AI's explanation of why explicit error handling leads to more reliable code was convincing. The custom error examples were very practical.

---

### Learning Session 4
**Prompt used:** 
"How do goroutines and channels work in Go? Give me a practical example of concurrent programming with proper synchronization"

**AI's response summary:**
The AI explained that goroutines are lightweight threads managed by Go's runtime, started with the `go` keyword. It showed me how channels are used for communication between goroutines, demonstrated both unbuffered and buffered channels, and explained the select statement for handling multiple channel operations. The response included a practical worker pool example with proper synchronization using sync.WaitGroup.

**My evaluation:**
Mind-blowing but complex - concurrency in Go is powerful but took time to understand. The AI's examples were excellent, especially the worker pool pattern. The explanation of "Don't communicate by sharing memory; share memory by communicating" finally clicked with the channel examples.

---

### Learning Session 5
**Prompt used:** 
"Show me how to build a REST API in Go with proper JSON handling, routing, and middleware for logging"

**AI's response summary:**
The AI demonstrated building a REST API using Go's standard library, showing JSON marshaling/unmarshaling with struct tags, creating multiple HTTP handlers for different endpoints, and implementing middleware functions. It included examples of handling different HTTP methods, parsing request bodies, and sending JSON responses with proper status codes.

**My evaluation:**
Very practical and applicable - this session tied together everything I learned previously. The middleware pattern was new to me, and the AI's explanation of how functions can return functions (higher-order functions) for middleware was enlightening. The JSON struct tags were also very useful.

---

### Learning Session 6
**Prompt used:** 
"What's the best folder structure for a Go web application? Also, what are the most essential packages and dependencies I should know about when building real Go applications?"

**AI's response summary:**
The AI explained the standard Go project layout with folders like `cmd/` for main applications, `internal/` for private packages, `pkg/` for public libraries, and `api/` for API definitions. It also covered essential packages: `gorilla/mux` for routing, `gorm` for ORM, `gin` for web framework, `logrus` for logging, `viper` for configuration, `jwt-go` for authentication, `testify` for testing, and `sqlx` for database operations. The response included examples of how to structure a medium-sized web application.

**My evaluation:**
Incredibly valuable - this filled a major gap in my understanding. The AI's explanation of when to use `internal/` vs `pkg/` was particularly helpful. Learning about these common packages early saves me from reinventing the wheel. The Gin framework looks much simpler than building everything with the standard library.

---

## 7. Common Issues & Fixes

### Issue 1: "go: command not found"
**Problem:** Go is not in the system PATH after installation
**Solution:** 
```bash
# Add Go to PATH in ~/.bashrc or ~/.zshrc
export PATH=$PATH:/usr/local/go/bin
source ~/.bashrc
```
**Reference:** [Go Installation Guide](https://golang.org/doc/install)

### Issue 2: Module import errors
**Problem:** Getting "package not found" errors when importing custom packages or external dependencies
**Solution:**
```bash
# Initialize module properly and download dependencies
go mod init project-name
go mod tidy
go get package-name  # for external packages
```
**Reference:** [Go Modules Documentation](https://golang.org/doc/modules/gomod-ref)

### Issue 3: Slice index out of range panic
**Problem:** Runtime panic when accessing slice elements without checking bounds
**Solution:**
```go
// Always check slice length before accessing
if len(mySlice) > index {
    value := mySlice[index]
}
// Or use range to iterate safely
for i, value := range mySlice {
    // Process value
}
```

### Issue 4: JSON marshaling issues with struct fields
**Problem:** JSON fields not appearing in output or not being parsed correctly
**Solution:**
```go
// Use proper struct tags and export fields (capitalize first letter)
type User struct {
    Name  string `json:"name"`
    Email string `json:"email"`
    Age   int    `json:"age,omitempty"`  // omit if zero value
}
```

### Issue 5: Infinite loop in HTTP server
**Problem:** Server doesn't start or crashes with "address already in use"
**Solution:**
```bash
# Kill process using the port
lsof -ti:8080 | xargs kill -9
# Or use a different port
log.Fatal(http.ListenAndServe(":8081", nil))
```

---

## 8. References

### Official Documentation
- [Go Official Documentation](https://golang.org/doc/)
- [Go Language Specification](https://golang.org/ref/spec)
- [Effective Go](https://golang.org/doc/effective_go.html)
- [Go Module Reference](https://golang.org/ref/mod)

### Learning Resources
- [A Tour of Go](https://tour.golang.org/) - Interactive tutorial
- [Go by Example](https://gobyexample.com/) - Practical examples
- [The Go Programming Language Book](https://www.gopl.io/)

### Helpful Blog Posts
- [Go's Declaration Syntax](https://blog.golang.org/declaration-syntax) - Understanding Go's type declarations
- [Concurrency is not Parallelism](https://blog.golang.org/waza-talk) - Rob Pike's explanation of Go's concurrency model
- [Error Handling in Go](https://blog.golang.org/error-handling-and-go) - Deep dive into Go's error handling philosophy
- [JSON and Go](https://blog.golang.org/json) - Working with JSON in Go applications
- [Go Slices: usage and internals](https://blog.golang.org/slices-intro) - Understanding slice mechanics
- [Organizing Go Code](https://blog.golang.org/organizing-go-code) - Project structure and package organization
- [The Go Memory Model](https://golang.org/ref/mem) - Understanding memory guarantees in concurrent programs
- [Practical Go: Real world advice](https://dave.cheney.net/practical-go) - Best practices from Dave Cheney

### Community Resources
- [r/golang](https://reddit.com/r/golang) - Reddit community
- [Gophers Slack](https://gophers.slack.com/) - Community chat
- [Stack Overflow Go Tag](https://stackoverflow.com/questions/tagged/go)
- [Go Forum](https://forum.golangbridge.org/) - Community discussions

---
