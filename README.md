# forge

A reusable Go framework for building microservices and CLI tools. Provides shared utilities, configuration management, and common patterns extracted from production services.

## Overview

Building Go services involves a lot of boilerplate: config loading, logging setup, database connections, HTTP server lifecycle, graceful shutdown. Forge bundles these into a modular framework so you can focus on business logic.

## Structure

```
fw/          - Framework core: server, config, logging, middleware
cmd/         - Example service entrypoints
tool/        - Standalone CLI utilities
example/     - Usage examples
doc/         - Documentation
scripts/     - Build and CI scripts
```

## Features

- **Modular architecture** — enable only the components you need
- **Configuration** — load from YAML, env vars, or secrets managers
- **HTTP server** — graceful shutdown, health checks, request logging
- **Database helpers** — connection pooling, migrations, transactions
- **CLI scaffolding** — generate service skeletons from templates
- **Observability** — structured logging, metrics, tracing hooks

## Getting Started

```bash
go get github.com/daniel-mekuria/forge
```

### Build a service

```go
import "github.com/daniel-mekuria/forge/fw"

app := fw.New("my-service")
app.WithConfig("config.yaml")
app.WithHTTP(":8080")
app.Run()
```

### Build a CLI tool

```go
import "github.com/daniel-mekuria/forge/tool"

cli := tool.New("mycli")
cli.AddCommand("serve", serveCmd)
cli.Execute()
```

See `example/` for complete examples.

## Docker

```bash
docker build -f Dockerfile-test -t forge-test .
docker build -f Dockerfile-coverage -t forge-coverage .
```

## License

MIT
