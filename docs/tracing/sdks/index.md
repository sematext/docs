title: OpenTelemetry SDKs for Sematext Tracing
description: Overview of supported OpenTelemetry SDKs and language-specific instrumentation for Sematext Tracing

## OpenTelemetry SDKs for Sematext Tracing

Sematext Tracing uses OpenTelemetry, the vendor-neutral observability standard, to collect traces from your applications. This section has a guide for each supported language. This page covers what is common to all of them: where the SDK sends data, the `service.name` attribute, and the environment variables every SDK reads.

!!! tip "Using an AI coding agent?"
    Load the [sematext-otel skill](/docs/guide/ai-powered-otel-onboarding/) into [Claude Code](https://docs.claude.com/en/docs/claude-code) (or any agent that can read a markdown URL). It walks you through both shipping flows and produces the exact env-var block for your language and deployment.

## How It Works

Your application runs an OpenTelemetry SDK, which exports traces over OTLP using one of two flows:

```
Managed OTLP endpoint:  Your Application → OpenTelemetry SDK → Sematext
```

or

```
Sematext Agent:         Your Application → OpenTelemetry SDK → Sematext Agent → Sematext
```

- [**Managed OTLP endpoint**](/docs/guide/managed-otlp-endpoint/): the SDK sends directly to Sematext. No agent to install. The fastest setup, and the flow the browser, Android and iOS guides use.
- [**Sematext Agent**](/docs/agents/sematext-agent/opentelemetry/): the SDK sends to a local agent, which forwards to Sematext. Pick this if you already run the agent for infrastructure monitoring, or want tokens kept out of application config.

The SDK setup is the same in both flows. Only the endpoint URLs and the auth headers differ (see [Configure the Exporter](#configure-the-exporter)).

Each language supports two instrumentation approaches, and you can combine them:

- **Auto-instrumentation** (zero-code): an agent, a launcher or a build step instruments popular frameworks and libraries. Configuration only.
- **Manual instrumentation**: you create spans and add attributes in code. Use it for business logic and for libraries auto-instrumentation does not cover.

## service.name: The Key to Everything

`service.name` is the resource attribute Sematext Tracing organizes everything by. Each distinct value is one service:

- **Services list, Service Map and Trace Explorer** group, filter and connect spans by service name. Every node in the Service Map is one `service.name`.
- **Correlation across signals**: the same `service.name` in traces, logs, metrics and [deployment events](/docs/events/correlation/#use-a-consistent-servicename) lets you pivot from a span to the rest of the service's telemetry. See [service.name: One Name, Every Signal](/docs/integration/opentelemetry-traces/#servicename-one-name-every-signal).
- **Sematext Agent routing**: the agent picks the Tracing App token by matching `service.name` exactly (case-sensitive) against its configured services. A name that is not listed falls back to the `all-services` token group, then to the agent's default token. See [Service Name Matching](/docs/agents/sematext-agent/opentelemetry/#service-name-matching).

Rules that follow from this:

1. **Always set it.** Without it, SDKs report `unknown_service` (some append the process name, e.g. `unknown_service:java`), and all your services collapse into one.
2. **One name per logical service, stable across deployments and environments.** Do not put the environment, version or host in the name (`checkout-prod`, `checkout-v2`): that splits one service into several nodes. Put those in `deployment.environment.name`, `service.version` and the host attributes the SDK adds.
3. **Every instance of the same service uses the same name.** Replicas, pods and hosts are told apart by resource attributes, not by name.
4. **Use the same name everywhere it appears**: in `OTEL_SERVICE_NAME` and in the agent's service list.

Set it with `OTEL_SERVICE_NAME`. It takes precedence over a `service.name` key in `OTEL_RESOURCE_ATTRIBUTES`:

```bash
export OTEL_SERVICE_NAME=checkout
export OTEL_RESOURCE_ATTRIBUTES=service.version=1.4.2,deployment.environment.name=production
```

There is no `OTEL_SERVICE_VERSION` variable in the OpenTelemetry specification: set `service.version` in `OTEL_RESOURCE_ATTRIBUTES`.

## Supported Languages

| Language | Zero-code option | Guide | Example app |
|----------|------------------|-------|-------------|
| Java (and Kotlin) | Java agent (`-javaagent`) | [Java](java.md) | [Spring Boot](https://github.com/sematext/sematext-otel-onboarding/tree/main/java) |
| Python | `opentelemetry-instrument` | [Python](python.md) | [Flask](https://github.com/sematext/sematext-otel-onboarding/tree/main/python) |
| Node.js | `@opentelemetry/auto-instrumentations-node/register` | [Node.js](nodejs.md) | [Express](https://github.com/sematext/sematext-otel-onboarding/tree/main/nodejs) |
| .NET | OpenTelemetry .NET Automatic Instrumentation | [.NET](dotnet.md) | [ASP.NET Core](https://github.com/sematext/sematext-otel-onboarding/tree/main/dotnet) |
| PHP | `ext-opentelemetry` plus per-framework packages | [PHP](php.md) | [Laravel](https://github.com/sematext/sematext-otel-onboarding/tree/main/php) |
| Go | Compile-time (`otelc`) or eBPF (OBI) | [Go](go.md) | [Gin](https://github.com/sematext/sematext-otel-onboarding/tree/main/go) |
| Ruby | None; `opentelemetry-instrumentation-all` enabled with a few lines (`c.use_all`) | [Ruby](ruby.md) | |
| Browser JavaScript | `getWebAutoInstrumentations()` | [Browser JavaScript](javascript-browser.md) | [React + Express](https://github.com/sematext/sematext-otel-onboarding/tree/main/e2e/react-express) |
| Android | OpenTelemetry Android agent | [Android](android.md) | |
| iOS / Swift | None; instrumentation libraries (e.g. `URLSession`) enabled in code | [iOS/Swift](ios-swift.md) | |

Each guide lists the supported runtime versions, the install and run commands, and the libraries covered. Browser, Android and iOS apps ship to the managed OTLP endpoint.

The examples come from the [Sematext OpenTelemetry Onboarding repository](https://github.com/sematext/sematext-otel-onboarding): runnable apps with auto and manual instrumentation for bare metal, Docker and Kubernetes. The React + Express example shows one distributed trace across the browser, the backend and a downstream service.

### Other Languages

OpenTelemetry also has SDKs for [C++](https://opentelemetry.io/docs/languages/cpp/), [Erlang/Elixir](https://opentelemetry.io/docs/languages/erlang/), [Rust](https://opentelemetry.io/docs/languages/rust/) and others (see the [full list](https://opentelemetry.io/docs/languages/)). Any SDK that exports OTLP works with Sematext: configure it with the endpoints below, and contact [support@sematext.com](mailto:support@sematext.com) for guidance.

## Configure the Exporter

All OpenTelemetry SDKs read the same environment variables. Use HTTP (`http/protobuf`) unless you have a reason to use gRPC.

### Managed OTLP endpoint

```bash
export OTEL_SERVICE_NAME=checkout
export OTEL_RESOURCE_ATTRIBUTES=service.version=1.4.2,deployment.environment.name=production

# US region; for EU use https://otlp-receiver.eu.sematext.com
export OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-receiver.sematext.com
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_TRACES_HEADERS=X-API-TOKEN=<tracing-app-token>

# Traces only: turn off the signals you are not sending
export OTEL_METRICS_EXPORTER=none
export OTEL_LOGS_EXPORTER=none
```

To also send metrics and logs, add `OTEL_EXPORTER_OTLP_METRICS_HEADERS` and `OTEL_EXPORTER_OTLP_LOGS_HEADERS` with the Monitoring and Logs App tokens instead of the two `none` lines. See [Managed OTLP endpoint](/docs/guide/managed-otlp-endpoint/) for the gRPC endpoints, `Authorization: Bearer` headers and the full block.

### Sematext Agent

The agent runs one OTLP receiver per signal, each on its own port:

| Signal | HTTP | gRPC |
|--------|------|------|
| Traces | 4338 | 4337 |
| Metrics | 4318 | 4317 |
| Logs | 4328 | 4327 |

Because the ports differ, use the per-signal endpoint variables, each with its `/v1/<signal>` path. Do not use `OTEL_EXPORTER_OTLP_ENDPOINT` here: it sends every signal to one port, and the traces receiver rejects metrics and logs.

```bash
export OTEL_SERVICE_NAME=checkout
export OTEL_RESOURCE_ATTRIBUTES=service.version=1.4.2,deployment.environment.name=production

export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4338/v1/traces

# Traces only: turn off the signals you are not sending
export OTEL_METRICS_EXPORTER=none
export OTEL_LOGS_EXPORTER=none
```

To also send metrics and logs through the agent, replace the two `none` lines with:

```bash
export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://localhost:4318/v1/metrics
export OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta
export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://localhost:4328/v1/logs
```

No token goes in the application config: the agent holds the tokens and routes by `service.name`. In Docker or Kubernetes, replace `localhost` with the agent's hostname or Service name.

### Sampling

The SDK default is `parentbased_always_on`: every trace is recorded, and services downstream follow the caller's decision. To keep a fraction of traces, keep the parent-based form so a trace is either complete or absent:

```bash
# Keep 10% of traces started by this service; follow the caller's decision otherwise
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1
```

Plain `traceidratio` ignores the caller's decision, so services with different ratios produce traces with missing spans. See [Sampling](/docs/tracing/sampling/) for strategies and cost trade-offs.

## Best Practices

- **Name services once, well**: follow the [service.name rules](#servicename-the-key-to-everything).
- **Set `service.version` and `deployment.environment.name`** on every service so you can compare releases and filter by environment.
- **Record errors on spans**: record the exception and set the span status to error. Auto-instrumentation does this for the libraries it covers; do it yourself in manual spans.
- **Start with auto-instrumentation**, then add manual spans for business operations it cannot see.

## Getting Help

- [Troubleshooting Guide](/docs/tracing/troubleshooting/)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [support@sematext.com](mailto:support@sematext.com)

## Next Steps

1. Choose a flow: [managed OTLP endpoint](/docs/guide/managed-otlp-endpoint/) or [Sematext Agent](/docs/agents/sematext-agent/opentelemetry/).
2. Follow the guide for your language from the [table above](#supported-languages).
3. Look at your traces in the [Trace Explorer](/docs/tracing/reports/explorer/).
