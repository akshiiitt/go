# Lesson 40: Writing Production-Grade Go

## Concept Goal

By the end of this lesson, you should understand:
- Production code best practices
- Error handling in production
- Logging and observability
- Configuration management

---

## Production Code Principles

1. **Handle all errors** — never ignore
2. **Log meaningfully** — structured, leveled
3. **Configure externally** — no hardcoded values
4. **Graceful shutdown** — handle signals
5. **Observability** — metrics, tracing
6. **Resource limits** — timeouts, pools

---

## Error Handling

### Wrap with Context

```go
func loadConfig(path string) (*Config, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, fmt.Errorf("loadConfig: read file %s: %w", path, err)
    }
    
    var cfg Config
    if err := json.Unmarshal(data, &cfg); err != nil {
        return nil, fmt.Errorf("loadConfig: parse json: %w", err)
    }
    
    return &cfg, nil
}
```

### Custom Error Types

```go
type NotFoundError struct {
    Resource string
    ID       string
}

func (e *NotFoundError) Error() string {
    return fmt.Sprintf("%s with id %s not found", e.Resource, e.ID)
}

// Usage
if errors.As(err, &NotFoundError{}) {
    return http.StatusNotFound
}
```

### Don't Log and Return

```go
// Bad
if err != nil {
    log.Printf("error: %v", err)
    return err  // Now logged twice when caller logs too
}

// Good: Return with context
if err != nil {
    return fmt.Errorf("operation failed: %w", err)
}
```

---

## Structured Logging

### Using log/slog (Go 1.21+)

```go
import "log/slog"

logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))

logger.Info("request processed",
    "method", r.Method,
    "path", r.URL.Path,
    "duration", time.Since(start),
)
```

Output:
```json
{"time":"2024-01-15T10:30:00Z","level":"INFO","msg":"request processed","method":"GET","path":"/api/users","duration":"1.234ms"}
```

### Log Levels

```go
logger.Debug("detailed info")
logger.Info("normal operation")
logger.Warn("something unusual")
logger.Error("error occurred", "error", err)
```

---

## Configuration

### Environment Variables

```go
type Config struct {
    Port        string
    DatabaseURL string
    Debug       bool
}

func LoadConfig() *Config {
    return &Config{
        Port:        getEnv("PORT", "8080"),
        DatabaseURL: mustGetEnv("DATABASE_URL"),
        Debug:       getEnvBool("DEBUG", false),
    }
}

func getEnv(key, defaultValue string) string {
    if value := os.Getenv(key); value != "" {
        return value
    }
    return defaultValue
}

func mustGetEnv(key string) string {
    value := os.Getenv(key)
    if value == "" {
        log.Fatalf("required env var %s not set", key)
    }
    return value
}
```

### Config File

```go
type Config struct {
    Server   ServerConfig   `yaml:"server"`
    Database DatabaseConfig `yaml:"database"`
}

func LoadConfig(path string) (*Config, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, err
    }
    
    var cfg Config
    if err := yaml.Unmarshal(data, &cfg); err != nil {
        return nil, err
    }
    
    return &cfg, nil
}
```

---

## Graceful Shutdown

```go
func main() {
    server := &http.Server{
        Addr:    ":8080",
        Handler: router,
    }

    // Start server
    go func() {
        if err := server.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatalf("server error: %v", err)
        }
    }()

    // Wait for interrupt signal
    stop := make(chan os.Signal, 1)
    signal.Notify(stop, syscall.SIGINT, syscall.SIGTERM)
    <-stop

    // Graceful shutdown with timeout
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    
    log.Println("shutting down...")
    if err := server.Shutdown(ctx); err != nil {
        log.Printf("shutdown error: %v", err)
    }
    log.Println("shutdown complete")
}
```

---

## HTTP Server Best Practices

```go
server := &http.Server{
    Addr:         ":8080",
    Handler:      router,
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  120 * time.Second,
}
```

### Middleware

```go
func logging(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
    })
}

func recovery(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if err := recover(); err != nil {
                log.Printf("panic: %v\n%s", err, debug.Stack())
                http.Error(w, "Internal Server Error", 500)
            }
        }()
        next.ServeHTTP(w, r)
    })
}

// Apply
handler := recovery(logging(router))
```

---

## Resource Management

### Connection Pools

```go
db, err := sql.Open("postgres", dsn)
db.SetMaxOpenConns(25)
db.SetMaxIdleConns(5)
db.SetConnMaxLifetime(5 * time.Minute)
```

### HTTP Client

```go
client := &http.Client{
    Timeout: 10 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:        100,
        MaxIdleConnsPerHost: 10,
        IdleConnTimeout:     90 * time.Second,
    },
}
```

---

## Health Checks

```go
http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
    // Check dependencies
    if err := db.Ping(); err != nil {
        http.Error(w, "database unhealthy", http.StatusServiceUnavailable)
        return
    }
    
    w.WriteHeader(http.StatusOK)
    fmt.Fprintln(w, "OK")
})

http.HandleFunc("/ready", func(w http.ResponseWriter, r *http.Request) {
    if !isReady {
        http.Error(w, "not ready", http.StatusServiceUnavailable)
        return
    }
    w.WriteHeader(http.StatusOK)
})
```

---

## Build for Production

```bash
# Optimized build
CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o app

# With version info
go build -ldflags="-s -w -X main.version=1.0.0 -X main.commit=$(git rev-parse HEAD)" -o app
```

```go
var (
    version string
    commit  string
)

func main() {
    log.Printf("starting app version=%s commit=%s", version, commit)
    // ...
}
```

---

## Key Takeaways

1. **Wrap errors with context** — traceable error chains
2. **Use structured logging** — slog or similar
3. **External configuration** — env vars or config files
4. **Graceful shutdown** — handle SIGTERM
5. **Set timeouts** — on servers and clients
6. **Connection pools** — limit resources
7. **Health checks** — /health and /ready endpoints

---

## Phase 8 Complete!

You've finished **Tooling & Real-World Go**.

**Phase 9: Mastery** begins with the final lessons:
- Reading large codebases
- Refactoring JS thinking
- Idiomatic Go checklist
- Interview-level reasoning
- Final mental model summary

---

**When you're ready, say "continue" to begin Phase 9 — the final phase!**
