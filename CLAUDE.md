# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**ccdashboard** is a bash script that manages observability dashboard stacks for collecting and visualizing Claude Code OpenTelemetry data.

## Stacks

### Grafana Stack (Default)
- **Components**: Grafana + Prometheus + OpenTelemetry Collector
- **Ports**: 3000 (Grafana), 9090 (Prometheus), 4317/4318 (OTLP)
- **Features**: Auto-provisioned dashboards, comprehensive metrics visualization

### Aspire Stack
- **Components**: .NET Aspire Dashboard
- **Ports**: 18888 (UI), 18889 (OTLP gRPC), 18890 (OTLP HTTP)
- **Features**: Lightweight, real-time telemetry viewer

## Usage

```bash
# Grafana (default)
./ccdashboard start                 # Start Grafana stack
./ccdashboard stop                  # Stop Grafana stack
./ccdashboard status                # Show Grafana status
eval "$(./ccdashboard env)"         # Enable telemetry

# Aspire
./ccdashboard aspire start          # Start Aspire dashboard
./ccdashboard aspire stop           # Stop Aspire dashboard
./ccdashboard aspire status         # Show Aspire status
eval "$(./ccdashboard aspire env)"  # Enable telemetry
```

## Architecture

### Grafana Stack
- **Network**: `ccdashboard-network` - isolated Docker/Podman network
- **Containers**:
  - `ccdashboard-otel-collector` - Receives OTLP from Claude Code
  - `ccdashboard-prometheus` - Scrapes metrics from OTel Collector
  - `ccdashboard-grafana` - Visualizes metrics with auto-provisioned dashboard
- **Configuration**: Files in `config/` directory
  - `config/otel-collector/otel-collector.yaml` - OTel pipeline config
  - `config/prometheus/prometheus.yml` - Prometheus scrape config
  - `config/grafana/datasources/prometheus.yml` - Datasource provisioning
  - `config/grafana/dashboards/` - Dashboard provisioning and JSON files

### Aspire Stack
- **Container**: `ccdashboard-aspire` - Standalone Aspire Dashboard
- **No network required**: Direct OTLP ingestion

### Script Structure
- **Common functions**: `container_exists()`, `container_running()`, `network_exists()`, `create_network()`, `wait_for_port()`, `wait_for_http()`
- **Stack-specific functions**: `grafana_start()`, `grafana_stop()`, `grafana_status()`, `grafana_env()`, `aspire_start()`, `aspire_stop()`, `aspire_status()`, `aspire_env()`
- **Command routing**: Parses `[stack] [action]` arguments and dispatches to appropriate functions
- **Runtime detection**: Auto-detects Podman (preferred) or Docker

## Key Configuration

### Grafana Stack

| Component | Port | Purpose |
|-----------|------|---------|
| Grafana | 3000 | Dashboard web interface |
| Prometheus | 9090 | Metrics storage and query |
| OTel Collector (gRPC) | 4317 | OpenTelemetry gRPC endpoint |
| OTel Collector (HTTP) | 4318 | OpenTelemetry HTTP endpoint |
| OTel Collector (Prometheus) | 8889 | Internal Prometheus exporter |

### Aspire Stack

| Component | Port | Purpose |
|-----------|------|---------|
| Aspire Dashboard | 18888 | Dashboard web interface |
| OTLP gRPC | 18889 | OpenTelemetry gRPC endpoint |
| OTLP HTTP | 18890 | OpenTelemetry HTTP endpoint |
