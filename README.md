# ccdashboard

![ccdashboard banner](assets/cover.png)

A CLI tool to manage observability dashboards for Claude Code telemetry visualization.

## Features

- **Grafana Stack** (default): Grafana + Prometheus + OpenTelemetry Collector with pre-configured dashboards
- **Aspire Dashboard**: Lightweight .NET Aspire Dashboard option
- Auto-detects Podman or Docker
- Both stacks can run simultaneously
- Auto-provisioned Grafana dashboards

## Prerequisites

- **Container runtime**: Either [Podman](https://podman.io/) or [Docker](https://www.docker.com/)
- **Bash**: Works on Linux, macOS, and Windows (via Git Bash/WSL)

## Installation

```bash
# Clone or download the repository
git clone <repo-url>
cd ccdashboard
chmod +x ccdashboard

# Optionally add to PATH
ln -s $(pwd)/ccdashboard ~/.local/bin/ccdashboard
```

## Quick Start

### Grafana Stack (Default)

```bash
# Start Grafana + Prometheus + OTel Collector
./ccdashboard start

# Enable Claude Code telemetry
eval "$(./ccdashboard env)"

# Open Grafana dashboard at http://localhost:3000 (admin/admin)
```

### Aspire Dashboard

```bash
# Start Aspire Dashboard
./ccdashboard aspire start

# Enable Claude Code telemetry
eval "$(./ccdashboard aspire env)"

# Dashboard URL will be printed in the logs
```

## Usage

### Command Structure

```bash
ccdashboard [stack] [command]
```

**Stacks:**
- `grafana` - Grafana + Prometheus + OTel Collector (default)
- `aspire` - .NET Aspire Dashboard

**Commands:**
- `start` - Start the dashboard (default)
- `stop` - Stop the dashboard
- `restart` - Restart the dashboard
- `status` - Show dashboard status
- `env` - Print environment variables for sourcing
- `help` - Show help message

### Examples

```bash
# Grafana (default)
./ccdashboard                        # Start Grafana stack
./ccdashboard grafana start          # Explicit Grafana start
./ccdashboard status                 # Check Grafana status
./ccdashboard stop                   # Stop Grafana stack
eval "$(./ccdashboard env)"          # Load Grafana telemetry vars

# Aspire
./ccdashboard aspire start           # Start Aspire dashboard
./ccdashboard aspire status          # Check Aspire status
./ccdashboard aspire stop            # Stop Aspire dashboard
eval "$(./ccdashboard aspire env)"   # Load Aspire telemetry vars

# Both stacks can run simultaneously
./ccdashboard start                  # Start Grafana
./ccdashboard aspire start           # Start Aspire (different ports)
```

## Endpoints

### Grafana Stack

| Port | Service | URL |
|------|---------|-----|
| 3000 | Grafana Dashboard | http://localhost:3000 (admin/admin) |
| 9090 | Prometheus | http://localhost:9090 |
| 4317 | OTLP gRPC | http://localhost:4317 |
| 4318 | OTLP HTTP | http://localhost:4318 |

### Aspire Stack

| Port  | Service |
|-------|---------|
| 18888 | Dashboard UI |
| 18889 | OTLP gRPC |
| 18890 | OTLP HTTP |

## Architecture

### Grafana Stack

The Grafana stack provides comprehensive observability with:

1. **OpenTelemetry Collector**: Receives telemetry from Claude Code via OTLP (gRPC/HTTP)
2. **Prometheus**: Stores metrics scraped from the OTel Collector
3. **Grafana**: Visualizes metrics with auto-provisioned dashboards
4. **Custom Dashboard**: Pre-configured Claude Code Metrics dashboard showing:
   - Token usage (input, output, cache)
   - Cost tracking and efficiency
   - Sessions and commits
   - Model distribution
   - Cache efficiency gauges

All containers run in an isolated `ccdashboard-network` for inter-service communication.

### Aspire Stack

A lightweight alternative using the [.NET Aspire Dashboard](https://learn.microsoft.com/en-us/dotnet/aspire/fundamentals/dashboard/overview) that directly receives OTLP telemetry and provides real-time visualization.

## Configuration Files

Configuration files are stored in `config/`:

```
config/
├── otel-collector/
│   └── otel-collector.yaml          # OTel Collector pipeline config
├── prometheus/
│   └── prometheus.yml               # Prometheus scrape config
└── grafana/
    ├── datasources/
    │   └── prometheus.yml           # Auto-provisioned Prometheus datasource
    └── dashboards/
        ├── dashboards.yml           # Dashboard provisioning config
        └── claude-code-metrics.json # Claude Code Metrics dashboard
```

You can customize these files to adjust scrape intervals, add additional dashboards, or modify the OTel pipeline.

## Environment Variables

### Grafana Stack

When you run `eval "$(./ccdashboard env)"`, it sets:

```bash
CLAUDE_CODE_ENABLE_TELEMETRY=1
OTEL_METRICS_EXPORTER=otlp
OTEL_LOGS_EXPORTER=otlp
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
OTEL_METRIC_EXPORT_INTERVAL=10000
OTEL_LOGS_EXPORT_INTERVAL=5000
```

### Aspire Stack

When you run `eval "$(./ccdashboard aspire env)"`, it sets:

```bash
CLAUDE_CODE_ENABLE_TELEMETRY=1
OTEL_METRICS_EXPORTER=otlp
OTEL_LOGS_EXPORTER=otlp
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:18889
OTEL_METRIC_EXPORT_INTERVAL=10000
OTEL_LOGS_EXPORT_INTERVAL=5000
```

## Troubleshooting

### Port Conflicts

If ports are already in use:

**Grafana Stack:**
- 3000 (Grafana)
- 9090 (Prometheus)
- 4317/4318 (OTel Collector)

**Aspire Stack:**
- 18888, 18889, 18890

Stop conflicting services or modify port mappings in the script.

### Container Runtime Not Found

Ensure either Podman or Docker is installed and accessible in your PATH.

### Configuration Files Not Found

Make sure you're running `ccdashboard` from the repository root, where the `config/` directory exists.

### Windows Symlink Limitation

On Windows (Git Bash/MSYS2), symbolic links created with `ln -s` are not true symlinks recognized by bash's `[ -h ]` test. This causes the script's symlink resolution logic to fail, resulting in incorrect paths for config file mounts.

**Workaround:** Run the script directly from the project directory instead:

```bash
# Instead of: ccdashboard start
/c/Users/YourUsername/path/to/ccdashboard/ccdashboard start

# Or add an alias to your ~/.bashrc
alias ccdashboard='/c/Users/YourUsername/path/to/ccdashboard/ccdashboard'
```

### Dashboard Not Loading

Wait 30-60 seconds for all services to fully start. Check status with:

```bash
./ccdashboard status         # Grafana stack
./ccdashboard aspire status  # Aspire stack
```

## License

MIT
