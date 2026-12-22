title: Managed OTLP Endpoint
description: Ship OpenTelemetry traces, metrics, and logs directly to Sematext Cloud using the managed OTLP endpoint — endpoints, regions, authentication, and per-signal env vars.

Sematext Cloud has two ways to receive OpenTelemetry telemetry from your applications:

- **Managed OTLP endpoint** — your app ships OTLP directly to Sematext's hosted receiver. Recommended for new setups: no extra agent infrastructure, simplest configuration, works from any environment with outbound HTTPS.
- **Sematext Agent as a local OTLP receiver** — your app ships to a local agent which forwards to Sematext. Use this when you also want infrastructure monitoring (eBPF metrics, Network Map, container/host resource collection) — see [Sematext Agent OpenTelemetry](/docs/agents/sematext-agent/opentelemetry/).

This page documents the **managed OTLP endpoint** flow.

## When to pick which flow

| You want | Pick |
|---|---|
| Fastest setup, no extra software to install on your hosts | **Managed OTLP endpoint** |
| One env-var block per service, works in any deployment environment | **Managed OTLP endpoint** |
| Also collecting host/container metrics via eBPF, Network Map, infra dashboards | **Sematext Agent** |
| Telemetry credentials kept off application hosts | **Sematext Agent** |
| Local buffering and batching across many app instances | **Sematext Agent** |

The two flows can also be mixed — different services in your stack can use different flows and still produce a single distributed trace, since trace context propagates through W3C headers regardless of how each service ships its spans.

## Endpoints

| Region | Protocol | `OTEL_EXPORTER_OTLP_ENDPOINT` | `OTEL_EXPORTER_OTLP_PROTOCOL` |
|---|---|---|---|
| US | HTTP (default) | `https://otlp-receiver.sematext.com` | `http/protobuf` |
| US | gRPC | `https://otlp-grpc-receiver.sematext.com:443` | `grpc` |
| EU | HTTP (default) | `https://otlp-receiver.eu.sematext.com` | `http/protobuf` |
| EU | gRPC | `https://otlp-grpc-receiver.eu.sematext.com:443` | `grpc` |

Default to HTTP unless you have a specific reason for gRPC (lower per-payload overhead at high volume, etc.). The OpenTelemetry SDKs support both transparently — just pair the right endpoint URL with the matching `OTEL_EXPORTER_OTLP_PROTOCOL` value.

!!! warning "Region matters"
    Tokens are region-bound. The other region's endpoint does not know your token and rejects every export with HTTP `400` (`receiver rejected the payload`), which the SDK logs as a failed export. Pick the endpoint that matches the region of the Sematext Cloud account that owns your Apps.

## Authentication

The managed OTLP endpoint accepts your App token in either of two headers. `X-API-TOKEN` is the recommended form and is what the rest of this page uses. The OpenTelemetry SDKs let you pass arbitrary headers via the per-signal headers environment variables, which is the recommended path — works uniformly across all language SDKs.

```bash
export OTEL_EXPORTER_OTLP_TRACES_HEADERS=X-API-TOKEN=<tracing-app-token>
export OTEL_EXPORTER_OTLP_LOGS_HEADERS=X-API-TOKEN=<logs-app-token>
export OTEL_EXPORTER_OTLP_METRICS_HEADERS=X-API-TOKEN=<monitoring-app-token>
```

The standard `Authorization: Bearer <token>` header works too, which is useful when a tool or SDK only exposes a generic bearer-token setting:

```bash
export OTEL_EXPORTER_OTLP_TRACES_HEADERS=Authorization=Bearer%20<tracing-app-token>
```

Header values in `OTEL_EXPORTER_OTLP_*_HEADERS` are URL-decoded, so `%20` is the safest way to write the space after `Bearer` — it survives shells and config files that would otherwise split on whitespace.

The `Bearer ` prefix itself is required and case-sensitive: a raw token in `Authorization`, or a lowercase `bearer`, is ignored and the request is rejected as unauthenticated. If both headers are present, `X-API-TOKEN` takes precedence.

## One token per App

A Tracing App, a Logs App, and a Monitoring App in Sematext Cloud are three separate Apps, each with its own token. The OpenTelemetry HTTP exporter uses **per-signal headers** (`TRACES_HEADERS`, `LOGS_HEADERS`, `METRICS_HEADERS`), so you map each signal to the right App's token.

Leaving out the header for a signal does **not** stop the SDK from exporting it: by default `OTEL_TRACES_EXPORTER`, `OTEL_METRICS_EXPORTER` and `OTEL_LOGS_EXPORTER` are all `otlp`, and the receiver rejects the unauthenticated exports with HTTP `401`. To skip a signal, turn its exporter off:

```bash
export OTEL_METRICS_EXPORTER=none
export OTEL_LOGS_EXPORTER=none
```

## Full env-var block

A complete, ready-to-paste configuration for an EU account shipping all three signals to managed OTLP over HTTP:

```bash
# Endpoint + protocol — pick one row from the matrix above
export OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-receiver.eu.sematext.com
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf

# Per-signal token headers. For a signal you're not shipping, replace its line
# with OTEL_<SIGNAL>_EXPORTER=none (e.g. OTEL_LOGS_EXPORTER=none).
export OTEL_EXPORTER_OTLP_TRACES_HEADERS=X-API-TOKEN=<tracing-app-token>
export OTEL_EXPORTER_OTLP_LOGS_HEADERS=X-API-TOKEN=<logs-app-token>
export OTEL_EXPORTER_OTLP_METRICS_HEADERS=X-API-TOKEN=<monitoring-app-token>

# Service identity — service.name is what you'll see in the UI.
export OTEL_SERVICE_NAME=my-service
# There is no OTEL_SERVICE_VERSION variable: set service.version here
export OTEL_RESOURCE_ATTRIBUTES=service.version=1.0.0,deployment.environment.name=production
```

With auto-instrumentation, this env block plus the SDK's auto-instrumentation hook is all you need to start producing traces and metrics. Most language SDKs need manual setup for logs (the Java agent is an exception: it captures Logback and Log4j records automatically). See the per-language pages under [OpenTelemetry SDKs](/docs/tracing/sdks/).

## Compression

The managed OTLP receiver accepts `gzip` and `zstd` on both endpoints: the HTTP endpoint reads the `Content-Encoding` header, and the gRPC endpoint reads the `grpc-encoding` header the exporter sends. At low telemetry volume the savings don't matter much, but for high-volume shipping compression typically reduces payload size 5–10× — meaningful for both bandwidth and receiver throughput.

Enable via the standard OpenTelemetry env var:

```bash
export OTEL_EXPORTER_OTLP_COMPRESSION=gzip
# or
export OTEL_EXPORTER_OTLP_COMPRESSION=zstd
```

`gzip` is supported by every OpenTelemetry SDK and is the safe default. `zstd` produces smaller payloads, but few SDKs ship it: the Go exporters support only `gzip`, and Java needs the separate `io.opentelemetry.contrib:opentelemetry-compressor-zstd` artifact on the classpath. Check your language SDK's documentation before picking it.

The OpenTelemetry Collector's `otlp` (gRPC) and `otlphttp` exporters send `gzip` by default. Set `compression: zstd` on the exporter to use `zstd` instead.

## Request size limits

| Endpoint | Limit | Applies to |
|---|---|---|
| HTTP | 20 MiB | The request body as sent, compressed or not |
| HTTP | 64 MiB | The request body after decompression |
| gRPC | 20 MiB | Each export message after decompression |
| HTTP and gRPC, logs | 1 MiB | One log record, converted to the JSON document sent to your Logs App |

A request over a size limit is answered with HTTP `413` or gRPC `RESOURCE_EXHAUSTED`, and the batch is lost: no exporter retries a `413`, and the SDKs that retry `RESOURCE_EXHAUSTED` (Java's gRPC exporter, for one) get the same answer again. A log record over 1 MiB is dropped on its own while the rest of the batch is stored, and the export still reports success.

The SDKs' span and log record batch processors export at most 512 spans or log records per request by default, which stays far below these limits. Metric exports are not capped by count.

### OpenTelemetry Collector batching

Collector exporters can batch on their own with `sending_queue.batch`, which the Collector now recommends over the deprecated `batch` processor. Cap the serialized batch size below the 20 MiB limit:

```yaml
exporters:
  otlphttp:
    sending_queue:
      batch:
        sizer: bytes
        min_size: 1048576   # 1 MiB
        max_size: 16777216  # 16 MiB
```

On a Collector that predates exporter-level batching, the `batch` processor does the same job. Its `send_batch_size` (default 8192) is the count of spans, metric data points or log records that triggers a send, not a cap; with `send_batch_max_size` unset (the default) batches have no upper bound. Set both:

```yaml
processors:
  batch:
    send_batch_size: 8192
    send_batch_max_size: 8192
```

If export errors still report the size limit, lower `max_size`, or with the `batch` processor lower both values, for example to `2048`.

If a large logs export fails partway and the exporter retries it, records from the part that succeeded can be stored twice.

## Where to get the token

The App creation wizard pre-fills the env vars (with your token already inserted) at the "Send Traces To Sematext" step:

![Managed OTLP endpoint option in the App creation wizard](/docs/images/guide/new-otel-app-managed-otlp.png)

For existing Apps, the token is available in: Sematext Cloud → open the App → **Integrations** → copy the App token.

## Browser-side OpenTelemetry

The managed OTLP endpoint is CORS-enabled, so browser-side OpenTelemetry can POST spans to it directly — no backend proxy required. Point the OTLP exporter at the receiver for your region and authenticate with your Tracing App token. Both `X-API-TOKEN` and `Authorization` are on the CORS allow-list, so either authentication header works from the browser.

See the [Browser JavaScript SDK guide](/docs/tracing/sdks/javascript-browser/) for the full setup.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| No data and no export errors in the application log | The SDK isn't running or isn't exporting that signal: check that auto-instrumentation is loaded and that `OTEL_<SIGNAL>_EXPORTER` isn't `none` |
| `401` from the receiver | No token reached the receiver: the header for that signal isn't set, or it is malformed. The header name must be `X-API-TOKEN` or `Authorization: Bearer <token>`; a raw token in `Authorization`, or a lowercase `bearer`, is ignored. For a signal you don't ship, set `OTEL_<SIGNAL>_EXPORTER=none` instead of leaving its header out. |
| `400` with `receiver rejected the payload` | The receiver doesn't accept the token for that signal: it belongs to the other region, to another App type (e.g. a Logs App token sent with traces), or it is not a valid token |
| gRPC export fails with status `Not Found`, or `415` on HTTP | `OTEL_EXPORTER_OTLP_PROTOCOL` doesn't match the endpoint URL: `grpc` needs the `otlp-grpc-receiver` host, `http/protobuf` the `otlp-receiver` host |
| Traces ship but metrics don't (or vice versa) | The signal-specific header isn't set, or the SDK doesn't export that signal by default; some language SDKs need a flag to turn on metrics |
| `413` on HTTP, or gRPC `RESOURCE_EXHAUSTED` with `larger than max` | One export batch is over the [request size limit](#request-size-limits). Lower the batch size; with the OpenTelemetry Collector, set [`sending_queue.batch.max_size`](#opentelemetry-collector-batching), or `send_batch_max_size` on the `batch` processor |
| `429` on HTTP with `Retry-After`, or gRPC `RESOURCE_EXHAUSTED` with `daily span limit reached` | The Tracing App's daily span limit is reached. Exports are rejected until 00:00 UTC |

## Related

- [AI-Powered OTel Onboarding](ai-powered-otel-onboarding.md) — interactive setup walkthrough
- [Sematext Agent OpenTelemetry](/docs/agents/sematext-agent/opentelemetry/) — the alternative flow
- [Setup OpenTelemetry with Sematext Cloud for Metrics and Logs](/docs/integration/opentelemetry/) — Logs App + Monitoring App onboarding via the agent
- [Creating a Tracing App](/docs/tracing/create-tracing-app/)
- [OpenTelemetry SDKs](/docs/tracing/sdks/) — per-language reference
- [sematext-otel-onboarding repository](https://github.com/sematext/sematext-otel-onboarding) — runnable reference examples per language and an end-to-end multi-service demo
