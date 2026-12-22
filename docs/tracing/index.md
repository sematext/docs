title: Sematext Tracing
description: Distributed tracing with OpenTelemetry in Sematext Cloud: how to send traces, a quick start, supported languages, limits, and where to go next

## What is Sematext Tracing?

Sematext Tracing collects distributed traces from your applications through OpenTelemetry (OTel), the vendor-neutral observability standard. A trace follows one request through every service it touches, so you can see where time is spent and where an error started. Traces use the same `service.name` as your logs, metrics and deployment events, which lets you pivot from a slow or failing span to the rest of that service's telemetry.

![Trace waterfall in Sematext Tracing](/docs/images/tracing/trace-details-01.png)

What you get:

- **OpenTelemetry native**: any OTel SDK or Collector that exports OTLP over HTTP or gRPC works. Zero-code auto-instrumentation exists for most languages.
- **Trace analysis**: latency percentiles (P50, P95, P99), error rate and throughput per service in the [Tracing Overview](/docs/tracing/reports/overview/), and a span waterfall for each trace in [Trace Details](/docs/tracing/reports/trace-details/).
- **Search and filtering**: the [Traces Explorer](/docs/tracing/reports/explorer/) filters by service, duration, status, database and messaging attributes, and custom span attributes.
- **Service Map**: the [Service Map](/docs/service-map/) shows which services call each other, live or replayed over a past time range.
- **Alerts**: [tracing alerts](/docs/tracing/alerts/creating-alerts/) on trace counts filtered by service, error status, duration or attributes, sent to any [notification channel](/docs/alerts/alert-notifications/).

## Choose How to Send Traces

Your application runs an OpenTelemetry SDK, which exports traces over OTLP in one of two ways:

```mermaid
graph LR
    A[Application<br/>with OTel SDK] -->|OTLP + token| C[Sematext Cloud]
    A -->|OTLP| B[Sematext Agent<br/>on the host or cluster]
    B -->|token added by agent| C
    C --> D[Tracing Overview, Explorer,<br/>Trace Details, Service Map]
```

| | [Managed OTLP endpoint](/docs/guide/managed-otlp-endpoint/) | [Sematext Agent](/docs/agents/sematext-agent/opentelemetry/) |
|---|---|---|
| How it works | The SDK sends directly to Sematext | The SDK sends to a local agent, which forwards to Sematext |
| Setup | A few environment variables, including the Tracing App token | Install the agent, then point the SDK at it |
| You also get | Traces only | eBPF metrics, [Network Map](/docs/network-map/), host and container monitoring |
| Token in application config | Yes | No: the agent holds the tokens and routes by `service.name` |
| Best for | Trying Sematext, serverless and PaaS, browser and mobile apps | Hosts, containers and Kubernetes you already monitor with the agent |

You can mix the two: services that ship different ways still produce one end-to-end trace, because trace context travels between services in W3C headers.

## Quick Start

This sends traces from a Python service to the managed OTLP endpoint. Other languages differ only in the install and run commands (see [Supported Languages](#supported-languages)).

!!! tip "Using an AI coding agent?"
    Load the [sematext-otel skill](/docs/guide/ai-powered-otel-onboarding/) into [Claude Code](https://docs.claude.com/en/docs/claude-code), or any agent that can read a markdown URL. It walks you through instrumentation for your stack and produces the env-var block and code changes.

**Before you start**: a Sematext Cloud account ([sign up free](https://apps.sematext.com/ui/registration)) and access to your application's start command or deployment config. Auto-instrumentation needs no code changes.

1. **Create a Tracing App.** In [Sematext Cloud](https://apps.sematext.com), create an App of type Tracing and choose **OTLP Endpoint** in the **Send Traces to Sematext** step. The wizard shows the env vars below with your token filled in. [Creating a Tracing App](/docs/tracing/create-tracing-app/) describes every step.

2. **Install the OpenTelemetry packages:**

    ```bash
    pip install "opentelemetry-distro[otlp]"
    opentelemetry-bootstrap -a install
    ```

3. **Point the exporter at Sematext:**

    ```bash
    export OTEL_SERVICE_NAME=checkout

    # US region; for EU use https://otlp-receiver.eu.sematext.com
    export OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-receiver.sematext.com
    export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
    export OTEL_EXPORTER_OTLP_TRACES_HEADERS=X-API-TOKEN=<tracing-app-token>

    # Traces only: turn off the signals you are not sending
    export OTEL_METRICS_EXPORTER=none
    export OTEL_LOGS_EXPORTER=none
    ```

    Sending through the Sematext Agent instead? Replace the endpoint and header lines with `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4338/v1/traces`. No token goes in the application config. See [Configure the Exporter](/docs/tracing/sdks/#configure-the-exporter).

4. **Run the application with auto-instrumentation:**

    ```bash
    opentelemetry-instrument python app.py
    ```

5. **Send a few requests and open the Tracing App.** Traces show up in the [Traces Explorer](/docs/tracing/reports/explorer/). If none appear, see [Troubleshooting](/docs/tracing/troubleshooting/).

## Supported Languages

| Language | Zero-code option | Guide |
|----------|------------------|-------|
| Java (and Kotlin) | Java agent (`-javaagent`) | [Java](/docs/tracing/sdks/java/) |
| Python | `opentelemetry-instrument` | [Python](/docs/tracing/sdks/python/) |
| Node.js | `@opentelemetry/auto-instrumentations-node/register` | [Node.js](/docs/tracing/sdks/nodejs/) |
| .NET | OpenTelemetry .NET Automatic Instrumentation | [.NET](/docs/tracing/sdks/dotnet/) |
| PHP | `ext-opentelemetry` plus per-framework packages | [PHP](/docs/tracing/sdks/php/) |
| Go | Compile-time (`otelc`) or eBPF (OBI) | [Go](/docs/tracing/sdks/go/) |
| Ruby | None; enable `opentelemetry-instrumentation-all` in code | [Ruby](/docs/tracing/sdks/ruby/) |
| Browser JavaScript | `getWebAutoInstrumentations()` | [Browser JavaScript](/docs/tracing/sdks/javascript-browser/) |
| Android | OpenTelemetry Android agent | [Android](/docs/tracing/sdks/android/) |
| iOS / Swift | None; enable instrumentation libraries in code | [iOS/Swift](/docs/tracing/sdks/ios-swift/) |

Any other SDK that exports OTLP works too. The [OpenTelemetry SDKs](/docs/tracing/sdks/) page covers what all languages share, and the [Sematext OpenTelemetry Examples](https://github.com/sematext/sematext-otel-onboarding) repository has runnable apps for bare metal, Docker and Kubernetes.

## Key Facts

| Topic | Summary | Details |
|---|---|---|
| Tokens | The managed endpoint needs the Tracing App token (**Tracing Token** in the wizard). With the agent, the application config has no token: the agent holds the tokens and routes by `service.name`. | [Authentication](/docs/guide/managed-otlp-endpoint/#authentication) |
| Endpoints and ports | Managed: `https://otlp-receiver.sematext.com` (US) or `https://otlp-receiver.eu.sematext.com` (EU). Agent: traces on port 4338 (HTTP) and 4337 (gRPC). | [Configure the Exporter](/docs/tracing/sdks/#configure-the-exporter) |
| `service.name` | Set it on every service, one stable name per logical service. It groups spans, draws the Service Map and links traces to logs and metrics. | [service.name rules](/docs/tracing/sdks/#servicename-the-key-to-everything) |
| Limits | For example 2,000 spans per trace and 64 attributes per span. Data over a limit is dropped, not truncated. | [Limits](/docs/tracing/tracing-limits/) |
| Sampling | The SDK default records every trace. `parentbased_traceidratio` keeps a fraction of traces without breaking them. | [Sampling](/docs/tracing/sampling/) |
| Plans and retention | Plans and their retention are listed on the pricing page. | [Pricing](https://sematext.com/pricing), [Cost Optimization](/docs/tracing/cost-optimization/) |

## Traces, Logs, Metrics and Infrastructure

- **Logs and metrics**: with the same `service.name` on all signals, you can go from a span to that service's logs, metrics and deployments. See [service.name: One Name, Every Signal](/docs/integration/opentelemetry-traces/#servicename-one-name-every-signal).
- **Infrastructure**: with the Sematext Agent, traces sit next to host and container metrics and the [Network Map](/docs/network-map/).
- **Synthetics**: a failed Synthetics run shows the traces of the failing request. See [Traces Correlation](/docs/synthetics/root-cause-discovery/traces-correlation/).

## Documentation Map

| I want to | Go to |
|---|---|
| Set up tracing step by step | [Creating a Tracing App](/docs/tracing/create-tracing-app/), [OpenTelemetry SDKs](/docs/tracing/sdks/) |
| Look at traces | [Tracing Overview](/docs/tracing/reports/overview/), [Traces Explorer](/docs/tracing/reports/explorer/), [Trace Details](/docs/tracing/reports/trace-details/), [Service Map](/docs/service-map/) |
| Get alerted | [Tracing Alerts](/docs/tracing/alerts/creating-alerts/) |
| Control volume and cost | [Sampling](/docs/tracing/sampling/), [Cost Optimization](/docs/tracing/cost-optimization/) |
| Move from another tool | [Migration](/docs/tracing/migration/): Jaeger, Zipkin, Datadog, New Relic, Dynatrace |
| Fix a problem | [Troubleshooting](/docs/tracing/troubleshooting/), [Limits](/docs/tracing/tracing-limits/) |

## Need Help?

- [Troubleshooting](/docs/tracing/troubleshooting/) covers missing traces, authentication errors and common error messages.
- Contact us via live chat in Sematext Cloud or at [support@sematext.com](mailto:support@sematext.com).
- Check [status.sematext.com](https://status.sematext.com) for service status.
