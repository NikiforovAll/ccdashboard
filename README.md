# ccdashboard

![ccdashboard banner](assets/cover.png)

A CLI tool to manage the .NET Aspire Dashboard for Claude Code telemetry visualization.

## Prerequisites

- **Container runtime**: Either [Podman](https://podman.io/) or [Docker](https://www.docker.com/)
- **Bash**: Works on Linux, macOS, and Windows (via Git Bash/WSL)

## Installation

```bash
# Clone or download the script
chmod +x ccdashboard

# Optionally add to PATH
ln -s $(pwd)/ccdashboard ~/.local/bin/ccdashboard
```

## Usage

```bash
# Start the dashboard
./ccdashboard start

# Enable Claude Code telemetry in current shell
eval "$(./ccdashboard env)"

# Check status
./ccdashboard status

# Stop the dashboard
./ccdashboard stop
```

## Endpoints

| Port  | Endpoint |
|-------|----------|
| 18888 | Dashboard UI |
| 18889 | OTLP gRPC |
| 18890 | OTLP HTTP |

## How It Works

1. Starts the [Aspire Dashboard](https://learn.microsoft.com/en-us/dotnet/aspire/fundamentals/dashboard/overview) container
2. Waits for the dashboard to be ready and prints the login URL
3. Exports OpenTelemetry environment variables that Claude Code reads

## Environment Variables

When you run `eval "$(./ccdashboard env)"`, it sets:

```bash
CLAUDE_CODE_ENABLE_TELEMETRY=1
OTEL_METRICS_EXPORTER=otlp
OTEL_LOGS_EXPORTER=otlp
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:18889
OTEL_METRIC_EXPORT_INTERVAL=10000
OTEL_LOGS_EXPORT_INTERVAL=5000
```

## License

MIT
