# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**ccdashboard** is a bash script that manages the .NET Aspire Dashboard container for collecting and visualizing Claude Code OpenTelemetry data.

## Usage

```bash
./ccdashboard start     # Start the dashboard (default)
./ccdashboard stop      # Stop the dashboard
./ccdashboard restart   # Restart the dashboard
./ccdashboard status    # Show dashboard status
./ccdashboard env       # Print environment variables for sourcing
```

To enable Claude Code telemetry after starting:
```bash
eval "$(./ccdashboard env)"
```

## Architecture

Single bash script that:
- Auto-detects container runtime (podman preferred, falls back to docker)
- Manages the `aspire-dashboard` container lifecycle
- Exposes UI on port 18888, OTLP gRPC on 18889, OTLP HTTP on 18890
- Generates OTEL environment variables for Claude Code integration

## Key Configuration

| Variable | Default | Purpose |
|----------|---------|---------|
| `CONTAINER_NAME` | aspire-dashboard | Container instance name |
| `IMAGE` | mcr.microsoft.com/dotnet/aspire-dashboard | Dashboard image |
| `UI_PORT` | 18888 | Dashboard web interface |
| `OTLP_GRPC_PORT` | 18889 | OpenTelemetry gRPC endpoint |
| `OTLP_HTTP_PORT` | 18890 | OpenTelemetry HTTP endpoint |
