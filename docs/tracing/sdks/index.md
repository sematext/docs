title: OpenTelemetry SDKs for Sematext Tracing
description: Overview of supported OpenTelemetry SDKs and language-specific instrumentation for Sematext Tracing

## OpenTelemetry SDKs for Sematext Tracing

Sematext Tracing uses OpenTelemetry, the vendor-neutral observability standard, to collect traces from your applications. This section provides comprehensive guides for instrumenting applications in various programming languages.

!!! info "Where does your telemetry get sent?"
    Independently of which SDK you pick, you choose one of two shipping flows: the [**managed OTLP endpoint**](/docs/guide/managed-otlp-endpoint/) (directly to Sematext, fastest setup) or the [**Sematext Agent**](/docs/agents/sematext-agent/opentelemetry/) (local agent that also enables infrastructure monitoring). The SDK init code is the same in both flows — only the endpoint URL and auth headers differ.

!!! tip "Using an AI coding agent?"
    Load the [sematext-otel skill](/docs/guide/ai-powered-otel-onboarding/) into [Claude Code](https://docs.claude.com/en/docs/claude-code) (or any agent that can read a markdown URL) and it will walk you through both the agent-based flow described here and the managed-OTLP-endpoint alternative, producing the exact env-var block for your language and deployment.

<div class="mdl-tabs__panel is-active" markdown>

**Looking for working examples?** Check out our **[Sematext OpenTelemetry Onboarding Repository](https://github.com/sematext/sematext-otel-onboarding)** for complete, ready-to-run examples with auto and manual instrumentation for Baremetal, Docker, and Kubernetes environments.

| Language | Framework | Examples |
|----------|-----------|----------|
| Java | Spring Boot | [java/](https://github.com/sematext/sematext-otel-onboarding/tree/main/java) |
| Python | Flask | [python/](https://github.com/sematext/sematext-otel-onboarding/tree/main/python) |
| Node.js | Express | [nodejs/](https://github.com/sematext/sematext-otel-onboarding/tree/main/nodejs) |
| .NET | ASP.NET Core | [dotnet/](https://github.com/sematext/sematext-otel-onboarding/tree/main/dotnet) |
| PHP | Laravel | [php/](https://github.com/sematext/sematext-otel-onboarding/tree/main/php) |

</div>

## How It Works

```
Your Application → OpenTelemetry SDK → Sematext Agent → Sematext Cloud
```

1. **Your Application**: Instrumented with OpenTelemetry SDK using one of two approaches:

    - **Auto-Instrumentation**: Automatic trace capture with zero or minimal code changes - only configuration needed
    - **Manual Instrumentation**: Explicit code changes to create spans and add trace context

2. **OpenTelemetry SDK**: Captures traces from your application and sends them via OTLP protocol

3. **Sematext Agent**: Receives traces via OTLP receiver and securely forwards them to Sematext Cloud

4. **Sematext Cloud**: Stores, analyzes, and visualizes your traces

### Instrumentation Approaches

**Auto-Instrumentation** (Recommended for most use cases):

- Zero to minimal code changes required
- Automatic detection and instrumentation of popular frameworks and libraries
- Only configuration changes needed (environment variables, agent setup)
- Best for: Getting started quickly, standard application stacks

**Manual Instrumentation** (Advanced use cases):

- Explicit code changes to create custom spans
- Fine-grained control over trace data and span attributes
- Required for custom business logic tracing
- Best for: Complex applications, custom frameworks, detailed business metrics

> **Important**: The Sematext Agent with OTLP support is required for all SDK configurations. The agent acts as a local collector that receives traces from your application and securely forwards them to Sematext Cloud.

## Supported Languages

### Auto-Instrumentation Recommended

These languages have excellent auto-instrumentation support, making them ideal for getting started quickly. Manual instrumentation is also available for advanced use cases:

##### [Java](java.md)
- Auto-instrumentation: Java agent with zero code changes
- Frameworks: Spring Boot, Tomcat, Jetty, and more
- Libraries: JDBC, HTTP clients, messaging systems
- Kotlin Support: Full compatibility with Kotlin applications

##### [Python](python.md)
- Auto-instrumentation: One-command setup with `opentelemetry-instrument`
- Frameworks: Django, Flask, FastAPI, Tornado
- Libraries: SQLAlchemy, Redis, PostgreSQL, MySQL, requests
- Async Support: Full async/await compatibility

##### [Node.js](nodejs.md)
- Auto-instrumentation: Automatic framework detection
- Frameworks: Express, Koa, Fastify, HTTP/HTTPS
- Libraries: MongoDB, PostgreSQL, Redis, HTTP clients
- TypeScript: Full TypeScript support with type definitions

##### [.NET](dotnet.md)
- Auto-instrumentation: .NET automatic instrumentation
- Frameworks: ASP.NET Core, console apps, worker services
- Libraries: Entity Framework, HTTP clients, SQL Server
- Platforms: .NET Core, .NET Framework, .NET 5+

##### [Browser JavaScript](javascript-browser.md)
- Auto-instrumentation: Automatic web instrumentation with `getWebAutoInstrumentations()`
- Frameworks: React, Vue.js, Angular, vanilla JavaScript
- TypeScript: First-class support — official `@types/*` packages and code samples in TypeScript throughout the guide
- Features: User interaction tracking, API call tracing, fetch/XHR instrumentation
- Deployment: Direct to the managed OTLP endpoint

##### [Android](android.md)
- Auto-instrumentation: OkHttp, Retrofit, Room database via OpenTelemetry Android agent
- Languages: Java and Kotlin
- Features: Activity lifecycle tracking, network requests, user interactions
- Platform: Android 5.0+ (API level 21+)
- Ships directly to the managed OTLP endpoint

##### [PHP](php.md)
- Auto-instrumentation: Requires the OpenTelemetry PHP extension (`ext-opentelemetry`) plus framework packages
- Frameworks: Laravel, Symfony, Slim, vanilla PHP
- Libraries: PDO, Guzzle HTTP, MySQL, Redis (via per-package instrumentations)
- Platform: PHP 8.2+

### Manual Instrumentation Focused

These languages typically require manual instrumentation, though some limited auto-instrumentation may be available:

##### [iOS/Swift](ios-swift.md)
- Manual instrumentation: Swift SDK with explicit span creation
- Frameworks: SwiftUI and UIKit support
- Features: View lifecycle tracking, URLSession instrumentation, user interactions
- Platform: iOS 13.0+, macOS 10.15+, tvOS 13.0+, watchOS 6.0+
- Ships directly to the managed OTLP endpoint

##### [Go](go.md)
- Manual instrumentation: Easy-to-use instrumentation libraries
- Frameworks: Gin, Echo, HTTP server/client
- Libraries: SQL databases, Redis, gRPC
- Performance: Minimal overhead with excellent performance

##### [Ruby](ruby.md)
- Framework Support: Rails, Sinatra with some auto-instrumentation
- Libraries: ActiveRecord, Redis, HTTP clients, background jobs
- Flexibility: Fine-grained control over span creation

### Other Languages

Don't see your language? OpenTelemetry supports many more languages:

- Rust: Growing ecosystem with basic instrumentation
- C++: Core OpenTelemetry C++ SDK
- Erlang/Elixir: Community-driven instrumentations

For languages not covered in detail, you can:

1. Use the [OpenTelemetry documentation](https://opentelemetry.io/docs/instrumentation/) for your language
2. Configure OTLP trace export to `http://localhost:4338/v1/traces` (HTTP) or `http://localhost:4337` (gRPC). Metrics and logs go to their own ports, listed under [OTLP Endpoints](#otlp-endpoints)
3. Contact [support@sematext.com](mailto:support@sematext.com) for guidance

## Quick Setup Overview

All SDK configurations follow a similar pattern:

### 1. Install OpenTelemetry Dependencies
Each language has its own package manager and dependencies:

```bash
# Java
wget opentelemetry-javaagent.jar

# Python  
pip install opentelemetry-distro[otlp]

# Node.js
npm install @opentelemetry/auto-instrumentations-node

# Go
go get go.opentelemetry.io/otel

# .NET
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol

# Ruby
gem install opentelemetry-sdk opentelemetry-exporter-otlp
```

### 2. Configure OTLP Export
Point your application to the Sematext Agent:
```bash
export OTEL_SERVICE_NAME=your-service-name
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4338/v1/traces
export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://localhost:4318/v1/metrics
export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://localhost:4328/v1/logs
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
```

### 3. Run Your Application
Execute with tracing enabled:
```bash
# Java
java -javaagent:opentelemetry-javaagent.jar -jar app.jar

# Python
opentelemetry-instrument python app.py

# Node.js  
node -r ./tracing.js app.js

# Others: varies by language
```

## Agent Requirement

**Critical**: All applications require the [Sematext Agent](/docs/agents/sematext-agent/opentelemetry/) to be running with OpenTelemetry support enabled.

The agent provides:

- OTLP Receiver: Accepts traces from your applications
- Security: Secure communication to Sematext Cloud
- Reliability: Buffering and retry logic
- Performance: Local collection reduces application overhead

## Example Applications

Complete working examples for all supported languages are available in our public repository:

**🔗 [Sematext OpenTelemetry Examples](https://github.com/sematext/sematext-otel-onboarding)**

The repository includes:

- Ready-to-run applications for each language
- Configuration examples for different frameworks
- Best practices and common patterns
- Integration examples with databases, message queues, and HTTP clients

## Common Configuration

### OTLP Endpoints
- Traces: `http://localhost:4338/v1/traces` (HTTP, recommended) or `http://localhost:4337` (gRPC)
- Metrics: `http://localhost:4318/v1/metrics` (HTTP) or `http://localhost:4317` (gRPC)
- Logs: `http://localhost:4328/v1/logs` (HTTP) or `http://localhost:4327` (gRPC)
- Set them with `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`, `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` and `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT`. The HTTP values include the path because per-signal endpoints are used as written. A single `OTEL_EXPORTER_OTLP_ENDPOINT` would send every signal to the traces port
- Protocol: `http/protobuf` for HTTP, `grpc` for gRPC

### Service Configuration
```bash
# Required
export OTEL_SERVICE_NAME=your-service-name

# Optional but recommended
export OTEL_SERVICE_VERSION=1.0.0
export OTEL_RESOURCE_ATTRIBUTES=environment=production,team=backend
```

### Sampling Configuration
```bash
# Sample all traces (development)
export OTEL_TRACES_SAMPLER=always_on

# Sample 10% of traces (production)
export OTEL_TRACES_SAMPLER=traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1
```

## Feature Comparison

| Language | Auto-Instrumentation | Manual Spans | Async Support | Framework Coverage | Performance |
|----------|---------------------|--------------|---------------|-------------------|-------------|
| Java     | ✅ Excellent        | ✅ Full      | ✅ Yes        | ✅ Comprehensive  | ⚡ Excellent |
| Python   | ✅ Excellent        | ✅ Full      | ✅ Yes        | ✅ Comprehensive  | ⚡ Good     |
| Node.js  | ✅ Excellent        | ✅ Full      | ✅ Native     | ✅ Comprehensive  | ⚡ Excellent |
| .NET     | ✅ Good             | ✅ Full      | ✅ Yes        | ✅ Good           | ⚡ Excellent |
| PHP      | ✅ Good             | ✅ Full      | ✅ Partial    | ⚡ Good           | ⚡ Good     |
| Go       | ⚠️ Manual          | ✅ Full      | ✅ Yes        | ⚡ Growing       | ⚡ Excellent |
| Ruby     | ⚠️ Limited         | ✅ Full      | ✅ Partial    | ⚡ Good          | ⚡ Good     |

## Best Practices

### Service Naming
- Use descriptive, consistent names
- Include environment: `api-prod`, `worker-staging`
- Follow your organization's naming conventions

### Sampling Strategy
- Development: Use `always_on` for complete visibility
- Production: Use `traceidratio` (typically 0.01-0.1)
- High-traffic services: Lower sampling rates (0.001-0.01)

### Resource Attributes
Always include:
```bash
export OTEL_RESOURCE_ATTRIBUTES=\
environment=${ENV},\
service.version=${VERSION},\
deployment.environment=${ENVIRONMENT}
```

### Error Handling
- Always record exceptions in spans
- Set appropriate span status codes
- Include relevant error context as attributes

## Getting Help

### Documentation
- Language-specific guides in this section
- [OpenTelemetry official documentation](https://opentelemetry.io/docs/)
- [Sematext Agent OpenTelemetry setup](/docs/agents/sematext-agent/opentelemetry/)

### Examples and Code
- [Sematext OpenTelemetry Examples Repository](https://github.com/sematext/sematext-otel-onboarding)
- Working applications for all supported languages
- Docker Compose configurations
- Production-ready examples

### Support
- Documentation Issues: Check the [Troubleshooting Guide](/docs/tracing/troubleshooting/)
- Technical Support: Contact [support@sematext.com](mailto:support@sematext.com)
- Community: OpenTelemetry community resources

## Next Steps

1. Choose Your Language: Select your programming language from the list above
2. Install Sematext Agent: Set up the [agent with OpenTelemetry support](/docs/agents/sematext-agent/opentelemetry/)
3. Follow SDK Guide: Complete the language-specific instrumentation guide
4. Explore Examples: Check out the [examples repository](https://github.com/sematext/sematext-otel-onboarding)
5. View Your Traces: Start analyzing traces in [Sematext Cloud](/docs/tracing/reports/explorer/)

The OpenTelemetry-based approach provides excellent performance, broad language support, and vendor-neutral instrumentation that works with any observability platform.
