title: Getting Started with Sematext Tracing
description: Learn how to set up distributed tracing with OpenTelemetry and Sematext

## Getting Started with Sematext Tracing

Sematext Tracing helps you monitor and troubleshoot distributed applications by tracking requests as they flow through your services. Built on OpenTelemetry, it provides visibility into performance bottlenecks, error propagation, and service dependencies.

!!! info "Two ways to ship OTel telemetry to Sematext"
    [**Managed OTLP endpoint**](/docs/guide/managed-otlp-endpoint/) — your app ships directly to Sematext, fastest setup. Or the [**Sematext Agent**](/docs/agents/sematext-agent/opentelemetry/) — routes through a local agent and adds eBPF metrics, Network Map, and infrastructure monitoring. Both produce a single end-to-end trace.

!!! tip "Using an AI coding agent?"
    Load the [sematext-otel skill](/docs/guide/ai-powered-otel-onboarding/) into [Claude Code](https://docs.claude.com/en/docs/claude-code) (or any agent that can read a markdown URL) and it will walk you through OpenTelemetry instrumentation interactively, producing the env-var block and code changes for your stack.

## Prerequisites

Before you begin, ensure you have:

- A Sematext Cloud account ([sign up free](https://apps.sematext.com/ui/registration))
- Access to your application's deployment configuration (auto-instrumentation requires no code changes) or source code (for manual instrumentation)
- Ability to install the Sematext Agent on your infrastructure

## How It Works

Sematext Tracing works by:

1. Instrumenting Your Application: Configure OpenTelemetry libraries through deployment settings (environment variables, startup parameters, agent configs) or add custom instrumentation for advanced use cases
2. Collecting Traces: The Sematext Agent receives traces from your application via OTLP protocol
3. Forwarding to Cloud: The agent securely sends trace data to Sematext Cloud
4. Analysis & Visualization: View traces in the Sematext UI with powerful search and analysis tools
5. Alerting: Get notified of performance issues, errors, and anomalies automatically

```
Your App → OpenTelemetry SDK → Sematext Agent → Sematext Cloud
```

## Complete Setup Process

Setting up tracing involves creating a Tracing App and following the configuration wizard:

### 1. Create Your Tracing App
The wizard walks you through:

- App Creation: Name your App and choose a plan (Basic, Standard, or Pro)
- Infrastructure Setup: Select an existing Infra App or create a new one
- Agent Installation: Deploy the Sematext Agent using your preferred method
- Application Instrumentation: Follow the examples in our [OpenTelemetry Examples Repository](https://github.com/sematext/sematext-otel-onboarding) for your language and environment

**👉 [Complete Step-by-Step Guide](/docs/tracing/create-tracing-app/)**

The wizard guides you through each step and provides your tokens and OTLP endpoints for configuration.

### 2. What You'll Set Up

**Programming Languages Supported**:

- Java (including Kotlin), Python, Node.js, Go, .NET, Ruby, PHP, JavaScript
- See [OpenTelemetry Examples Repository](https://github.com/sematext/sematext-otel-onboarding) for working examples
- See [SDK documentation](/docs/tracing/sdks/) for detailed reference guides

**Agent Deployment Options**:

- Single Host: Install directly on individual servers (Linux, Windows, macOS)
- Server Fleet: Deploy across multiple servers using Ansible or Group Policy  
- Containerized: Run as containers in Docker, Swarm, Nomad, or AWS ECS
- Kubernetes: Deploy as DaemonSet on any Kubernetes distribution
- See complete [agent installation guide](/docs/agents/sematext-agent/installation/) and [OpenTelemetry configuration](/docs/agents/sematext-agent/opentelemetry/)

**Configuration Includes**:

- OpenTelemetry SDK setup with automatic instrumentation (zero code changes required)
- Service name configuration and multi-service support (see [Set service.name](/docs/integration/opentelemetry-traces/#set-servicename))
- OTLP endpoint configuration (gRPC port 4337, HTTP port 4338)
- Agent authentication and secure trace forwarding

## Quick Start Example

Here's what the process looks like for a Python application:

1. Create Tracing App in Sematext Cloud
2. Install OpenTelemetry:
   ```bash
   pip install opentelemetry-distro[otlp]
   opentelemetry-bootstrap -a install
   ```
3. Configure Environment:
   ```bash
   export OTEL_SERVICE_NAME=my-python-service
   export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4338/v1/traces
   export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://localhost:4318/v1/metrics
   export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://localhost:4328/v1/logs
   ```
4. Run with Instrumentation:
   ```bash
   opentelemetry-instrument python app.py
   ```

For complete working examples with Docker and Kubernetes deployments, see our [OpenTelemetry Examples Repository](https://github.com/sematext/sematext-otel-onboarding).

## What You'll See After Setup

Once everything is configured and running:

### Tracing Overview
- Key Metrics: Total traces, error rates, latency percentiles (P50, P95, P99)
- Service Health: Current status and performance trends for each service
- Recent Alerts: Any threshold violations or anomalies detected
- Error Analysis: Recent errors and their distribution across services
- Learn more: [Tracing Overview Dashboard](/docs/tracing/reports/overview/)

### Traces Explorer
- Search Capabilities: Find traces by service, duration, status, or custom attributes
- Timeline View: See trace volume and patterns over time
- Advanced Filtering: Filter by response codes, span errors, database operations
- Learn more: [Traces Explorer Guide](/docs/tracing/reports/explorer/)

### Individual Trace Analysis
- Waterfall View: Visual representation of the complete request flow
- Span Details: Examine individual operations with attributes, events, and errors
- Performance Insights: Identify slow operations and optimization opportunities
- Learn more: [Trace Details Analysis](/docs/tracing/reports/trace-details/)

## Common Use Cases

**Microservices Monitoring**
- Track requests across multiple services
- Identify service dependencies and communication patterns
- Monitor inter-service latency and error rates

**Performance Optimization**
- Find slow database queries and API calls
- Identify bottlenecks in request processing
- Understand resource usage patterns

**Error Debugging**
- Trace error propagation across services
- See complete context when errors occur
- Correlate errors with performance issues

**Capacity Planning**
- Monitor system behavior under different loads
- Identify scaling bottlenecks
- Plan infrastructure improvements

## Next Steps

After setting up your first Tracing App:

1. [Set Up Alerts](/docs/tracing/alerts/creating-alerts/): Get notified of performance issues
2. [Explore Advanced Features](/docs/tracing/reports/overview/): Learn about all dashboard components
3. [Add Custom Instrumentation](/docs/tracing/sdks/): Enhance trace details with manual instrumentation
4. [Configure Sampling](/docs/tracing/sampling/): Optimize costs and performance
5. [Cost Optimization](/docs/tracing/cost-optimization/): Advanced strategies to reduce tracing costs
6. [Connect Traces to Logs, Metrics, and Deployments](/docs/integration/opentelemetry-traces/#servicename-one-name-every-signal): Use one `service.name` across signals and pivot from a span to the rest of the service's telemetry

## Common Configuration

### OTLP Endpoints
- Traces: `http://localhost:4338/v1/traces` (HTTP, recommended) or `http://localhost:4337` (gRPC)
- Metrics: `http://localhost:4318/v1/metrics` (HTTP) or `http://localhost:4317` (gRPC)
- Logs: `http://localhost:4328/v1/logs` (HTTP) or `http://localhost:4327` (gRPC)
- Set each one with its per-signal variable (`OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` and so on). A single `OTEL_EXPORTER_OTLP_ENDPOINT` would send every signal to the traces port
- Protocol: `http/protobuf`

### Environment Variables
```bash
export OTEL_SERVICE_NAME=your-service-name
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4338/v1/traces
export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://localhost:4318/v1/metrics
export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://localhost:4328/v1/logs
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
```

## Need Help?

- Try working examples from [Sematext OpenTelemetry Examples](https://github.com/sematext/sematext-otel-onboarding)
- Check [SDK documentation](/docs/tracing/sdks/) for language-specific reference
- Review [Agent OpenTelemetry configuration](/docs/agents/sematext-agent/opentelemetry/)
- See the [Troubleshooting Guide](/docs/tracing/troubleshooting/)
- Contact [support@sematext.com](mailto:support@sematext.com)