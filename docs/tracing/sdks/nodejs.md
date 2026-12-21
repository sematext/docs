title: Node.js OpenTelemetry SDK for Sematext Tracing
description: Instrument Node.js applications with OpenTelemetry and send traces, metrics, and logs to Sematext, using zero-code auto-instrumentation or a programmatic SDK setup

## Node.js OpenTelemetry SDK

This guide covers how to instrument Node.js applications with OpenTelemetry and send telemetry to Sematext: traces to the Tracing App, [metrics](#metrics) to the Monitoring App, and [logs](#logs) to the Logs App.

<div class="mdl-tabs__panel is-active" markdown>

**Quick Start:** For complete, working examples with auto and manual instrumentation for Baremetal, Docker, and Kubernetes, see our **[Node.js Examples Repository](https://github.com/sematext/sematext-otel-onboarding/tree/main/nodejs)**.

</div>

### Requirements

- **Node.js 22.15 or newer.** The current OpenTelemetry JS packages (`@opentelemetry/sdk-node` 0.303.x, `@opentelemetry/auto-instrumentations-node` 0.85.x) declare `"node": ">=22.15.0"`.
- A Sematext [Tracing App](/docs/tracing/create-tracing-app/), plus a Monitoring App and a Logs App if you want metrics and logs. Each App has its own token.

## Choose Where to Send Telemetry

Sematext receives OTLP in two ways. The application code is the same for both. Only the endpoint and token environment variables differ.

| Flow | Use it when | Details |
|---|---|---|
| **Managed OTLP endpoint** | You want the fastest setup with no extra software on your hosts | [Managed OTLP Endpoint](/docs/guide/managed-otlp-endpoint/) |
| **Sematext Agent** | You also want host and container metrics, Network Map, or local buffering | [Sematext Agent OpenTelemetry](/docs/agents/sematext-agent/opentelemetry/) |

### Managed OTLP endpoint

```bash
# US region. For EU use https://otlp-receiver.eu.sematext.com
export OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-receiver.sematext.com
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf

# One token per App. Omit the line for a signal you do not ship.
export OTEL_EXPORTER_OTLP_TRACES_HEADERS=X-API-TOKEN=<tracing-app-token>
export OTEL_EXPORTER_OTLP_METRICS_HEADERS=X-API-TOKEN=<monitoring-app-token>
export OTEL_EXPORTER_OTLP_LOGS_HEADERS=X-API-TOKEN=<logs-app-token>
```

Tokens are region-bound: the other region's endpoint rejects a US token with HTTP `400` (and the reverse), which the exporter logs as a failed export.

### Sematext Agent

The Agent listens on a **different port per signal**, so set one endpoint per signal instead of a shared `OTEL_EXPORTER_OTLP_ENDPOINT`:

```bash
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4338/v1/traces
export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://localhost:4318/v1/metrics
export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://localhost:4328/v1/logs
```

| Signal | Agent HTTP port | Agent gRPC port |
|---|---|---|
| Traces | 4338 | 4337 |
| Metrics | 4318 | 4317 |
| Logs | 4328 | 4327 |

!!! warning "Keep the `/v1/<signal>` path"
    The Node.js exporters use a per-signal endpoint (`OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` and its metrics and logs siblings) exactly as written. `http://localhost:4338` without `/v1/traces` sends spans to `/`. Only the shared `OTEL_EXPORTER_OTLP_ENDPOINT` gets `/v1/traces`, `/v1/metrics` or `/v1/logs` appended automatically.

### Service identity and metrics temporality

Set these for both flows:

```bash
# service.name is what you see in Sematext
export OTEL_SERVICE_NAME=my-node-service
# There is no OTEL_SERVICE_VERSION variable: set service.version here
# Sematext reads deployment.environment, not the newer deployment.environment.name
export OTEL_RESOURCE_ATTRIBUTES=service.version=1.0.0,deployment.environment=production

# Sematext stores counters and histograms as sent, so export deltas
export OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta
```

## Zero-Code Auto-Instrumentation (Recommended)

The `@opentelemetry/auto-instrumentations-node` package starts the SDK and instruments popular libraries (HTTP, Express, Koa, NestJS, gRPC, pg, mysql2, MongoDB, Redis, ioredis, Kafka, pino, winston, and more) without code changes. It ships traces, metrics, and logs.

### 1. Install Dependencies

```bash
npm install @opentelemetry/api @opentelemetry/auto-instrumentations-node
```

### 2. Set the Environment Variables

Export the endpoint block for your [flow](#choose-where-to-send-telemetry) and the [service identity](#service-identity-and-metrics-temporality) block.

### 3. Run Your Application

```bash
node --require @opentelemetry/auto-instrumentations-node/register app.js
```

If your application is started by a script you do not control (`npm start`, a process manager, a container entrypoint), use `NODE_OPTIONS` instead:

```bash
export NODE_OPTIONS="--require @opentelemetry/auto-instrumentations-node/register"
npm start
```

What you get out of the box:

- **Traces** for incoming and outgoing HTTP requests, framework routes, database and cache calls.
- **Metrics** from `@opentelemetry/instrumentation-runtime-node` (event loop delay and utilization, V8 heap, GC) plus HTTP server and client duration histograms.
- **Logs** from `pino`, `winston`, and `bunyan`. Each log record is exported as an OTLP log and stamped with the active `trace_id` and `span_id`.

### Choosing Instrumentations

Instrumentations are configured with environment variables, using the package name without the `@opentelemetry/instrumentation-` prefix:

```bash
# Turn off noisy instrumentations
export OTEL_NODE_DISABLED_INSTRUMENTATIONS=fs,dns,net

# Or enable ONLY the listed ones (includes ones disabled by default)
export OTEL_NODE_ENABLED_INSTRUMENTATIONS=http,express,pg,pino
```

`fs` and `host-metrics` are disabled by default. Per-instrumentation options (hooks, ignored paths) need the [programmatic setup](#programmatic-setup).

!!! note "Fastify"
    The `@opentelemetry/instrumentation-fastify` package was removed from `auto-instrumentations-node`. For Fastify, add the [`@fastify/otel`](https://www.npmjs.com/package/@fastify/otel) plugin maintained by the Fastify authors. HTTP spans are still created without it.

## Programmatic Setup

Use a setup file when you need custom resource attributes, per-instrumentation options, host metrics, or explicit control over exporters.

### 1. Install Dependencies

```bash
npm install @opentelemetry/api \
  @opentelemetry/sdk-node \
  @opentelemetry/auto-instrumentations-node \
  @opentelemetry/exporter-trace-otlp-proto \
  @opentelemetry/exporter-metrics-otlp-proto \
  @opentelemetry/exporter-logs-otlp-proto \
  @opentelemetry/sdk-metrics \
  @opentelemetry/sdk-logs \
  @opentelemetry/resources \
  @opentelemetry/semantic-conventions
```

### 2. Create the Setup File

Create `otel.js`:

```javascript
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');
const { resourceFromAttributes } = require('@opentelemetry/resources');
const { ATTR_SERVICE_NAME, ATTR_SERVICE_VERSION } = require('@opentelemetry/semantic-conventions');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-proto');
const { OTLPMetricExporter } = require('@opentelemetry/exporter-metrics-otlp-proto');
const { OTLPLogExporter } = require('@opentelemetry/exporter-logs-otlp-proto');
const { PeriodicExportingMetricReader } = require('@opentelemetry/sdk-metrics');
const { BatchLogRecordProcessor } = require('@opentelemetry/sdk-logs');

// Exporters read OTEL_EXPORTER_OTLP_* endpoints, headers and temporality from
// the environment, so nothing Sematext-specific is hardcoded here.
const sdk = new NodeSDK({
  // Fallback identity. OTEL_SERVICE_NAME and OTEL_RESOURCE_ATTRIBUTES win.
  resource: resourceFromAttributes({
    [ATTR_SERVICE_NAME]: 'my-node-service',
    [ATTR_SERVICE_VERSION]: '1.0.0',
  }),
  traceExporter: new OTLPTraceExporter(),
  metricReaders: [
    new PeriodicExportingMetricReader({
      exporter: new OTLPMetricExporter(),
      exportIntervalMillis: 60000,
    }),
  ],
  logRecordProcessors: [new BatchLogRecordProcessor({ exporter: new OTLPLogExporter() })],
  instrumentations: [
    getNodeAutoInstrumentations({
      '@opentelemetry/instrumentation-fs': { enabled: false },
      // Process CPU and memory (process.memory.usage), off by default
      '@opentelemetry/instrumentation-host-metrics': { enabled: true },
      '@opentelemetry/instrumentation-http': {
        ignoreIncomingRequestHook: (req) => req.url === '/health',
      },
    }),
  ],
});

sdk.start();

// Flush buffered spans, metrics and logs before the process exits
process.on('SIGTERM', () => {
  sdk.shutdown().finally(() => process.exit(0));
});
```

### 3. Run Your Application

The setup file must load before your application code, so that instrumented modules are patched when they are first required:

```bash
node --require ./otel.js app.js
```

Or in `package.json`:

```json
{
  "scripts": {
    "start": "node --require ./otel.js app.js"
  }
}
```

!!! note "ES modules"
    For an ESM application (`"type": "module"` or `.mjs`), write the setup file as ESM and load it with `node --import ./otel.mjs app.js`. Instrumentation of ESM imports relies on Node.js module hooks and covers fewer libraries than CommonJS. See the [OpenTelemetry JS ESM notes](https://github.com/open-telemetry/opentelemetry-js/blob/main/doc/esm-support.md).

!!! note "`NodeSDK` and `startNodeSdk()`"
    `@opentelemetry/sdk-node` also offers a newer `startNodeSdk()` function that adds declarative (YAML) configuration. It is still under active development, so this guide uses `NodeSDK`, which the auto-instrumentation `register` hook uses as well.

## Custom Spans

Auto-instrumentation covers the libraries you call. Add your own spans around business logic:

```javascript
const { trace, SpanStatusCode } = require('@opentelemetry/api');

const tracer = trace.getTracer('my-node-service');

async function processOrder(orderId) {
  // startActiveSpan makes the span current, so child spans and
  // auto-instrumented calls inside the callback are nested under it
  return tracer.startActiveSpan('process-order', async (span) => {
    try {
      span.setAttribute('order.id', orderId);
      const order = await loadOrder(orderId);
      span.setAttribute('order.items', order.items.length);
      return order;
    } catch (error) {
      span.recordException(error);
      span.setStatus({ code: SpanStatusCode.ERROR, message: error.message });
      throw error;
    } finally {
      span.end();
    }
  });
}
```

Always call `span.end()`, in a `finally` block. A span that is never ended is never exported.

### Express Example

```javascript
// app.js, started with: node --require ./otel.js app.js
const express = require('express');
const { trace, SpanStatusCode } = require('@opentelemetry/api');

const app = express();
const tracer = trace.getTracer('express-api');

app.get('/users/:id', async (req, res) => {
  // The HTTP and Express spans are created automatically.
  // This span is nested under them.
  await tracer.startActiveSpan('load-user', async (span) => {
    try {
      span.setAttribute('user.id', req.params.id);
      const user = await getUserById(req.params.id);
      res.json({ user });
    } catch (error) {
      span.recordException(error);
      span.setStatus({ code: SpanStatusCode.ERROR, message: error.message });
      res.status(500).json({ error: 'Internal server error' });
    } finally {
      span.end();
    }
  });
});

app.listen(3000);
```

The same pattern works for Koa and NestJS: their routes are instrumented automatically, and `tracer.startActiveSpan` adds spans inside a handler.

## Metrics

Metrics feed the Sematext Monitoring App. With either setup, runtime metrics (`nodejs.eventloop.*`, `v8js.*`) and HTTP duration histograms are exported without extra code. Enabling `instrumentation-host-metrics` in the [programmatic setup](#programmatic-setup) adds process CPU and memory.

Record your own metrics through the global meter:

```javascript
const { metrics } = require('@opentelemetry/api');

const meter = metrics.getMeter('my-node-service');

const ordersProcessed = meter.createCounter('orders.processed', {
  description: 'Number of processed orders',
});
const orderValue = meter.createHistogram('order.value', {
  description: 'Order value',
  unit: 'USD',
});

function recordOrder(order) {
  ordersProcessed.add(1, { 'payment.method': order.paymentMethod });
  orderValue.record(order.total, { 'payment.method': order.paymentMethod });
}
```

> Keep attribute values bounded. Attributes such as a user ID or a raw URL create a new time series per value. Use the route pattern (`/users/:id`) rather than the resolved path (`/users/12345`).

Export metrics with **delta** temporality (`OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta`). With the SDK default, cumulative, counter and histogram charts only ever grow.

The export interval defaults to 60 seconds. Override it with `OTEL_METRIC_EXPORT_INTERVAL` (milliseconds) when using the zero-code setup.

## Logs

Logs exported through OpenTelemetry carry the `trace_id` and `span_id` of the active span, which is what lets you jump from a log line to its trace in Sematext.

### Logging Libraries

The `pino`, `winston`, and `bunyan` instrumentations are part of `auto-instrumentations-node` and enabled by default. Keep using your logger as usual:

```javascript
const pino = require('pino');
const logger = pino();

app.get('/orders/:id', (req, res) => {
  // Inside an instrumented request: exported as an OTLP log record,
  // correlated with the request's trace
  logger.info({ orderId: req.params.id }, 'loading order');
  // ...
});
```

Log lines written while a span is active are correlated with it. Lines written outside any request (startup, timers without a span) are still exported but have no trace context.

For `winston`, the OTLP export also needs the transport package:

```bash
npm install @opentelemetry/winston-transport
```

### Logs API

To emit log records without a logging library, use the Logs API, which is part of `@opentelemetry/api` since 1.10:

```javascript
const { logs, SeverityNumber } = require('@opentelemetry/api');

const logger = logs.getLogger('my-node-service');

logger.emit({
  severityNumber: SeverityNumber.INFO,
  severityText: 'INFO',
  body: 'order processed',
  attributes: { 'order.id': '12345' },
});
```

## Configuration Options

### Environment Variables

| Variable | Example | Purpose |
|---|---|---|
| `OTEL_SERVICE_NAME` | `checkout` | Service name shown in Sematext |
| `OTEL_RESOURCE_ATTRIBUTES` | `service.version=1.2.3,deployment.environment=prod` | Extra resource attributes |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `http/protobuf` or `grpc` | Wire protocol |
| `OTEL_EXPORTER_OTLP_COMPRESSION` | `gzip` | Payload compression |
| `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE` | `delta` | Required for correct counter and histogram charts |
| `OTEL_TRACES_SAMPLER` | `parentbased_traceidratio` | Sampling strategy |
| `OTEL_TRACES_SAMPLER_ARG` | `0.1` | Keep 10% of new traces |
| `OTEL_TRACES_EXPORTER`, `OTEL_METRICS_EXPORTER`, `OTEL_LOGS_EXPORTER` | `otlp`, `none`, `otlp,console` | Disable a signal, or also print it to stdout |
| `OTEL_METRIC_EXPORT_INTERVAL` | `60000` | Metrics export interval in milliseconds |
| `OTEL_NODE_RESOURCE_DETECTORS` | `env,host,os,process,serviceinstance` | Resource detectors to run |
| `OTEL_LOG_LEVEL` | `debug` | SDK diagnostic logging |

### Sampling

`parentbased_traceidratio` keeps the sampling decision of the upstream service, so a distributed trace is either kept or dropped as a whole, and samples new traces at the given ratio:

```bash
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1
```

### gRPC

Set the protocol and point at the gRPC endpoint. With the zero-code setup no code change is needed:

```bash
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
# Sematext Agent
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4337
# or managed endpoint, US region
# export OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-grpc-receiver.sematext.com:443
```

In a programmatic setup, swap the `-proto` exporter packages for `@opentelemetry/exporter-trace-otlp-grpc`, `@opentelemetry/exporter-metrics-otlp-grpc`, and `@opentelemetry/exporter-logs-otlp-grpc`.

### Database and Messaging Libraries

MongoDB, PostgreSQL (`pg`), MySQL (`mysql`, `mysql2`), Redis (`redis`, `ioredis`), Kafka (`kafkajs`), RabbitMQ (`amqplib`) and many more are already included in `auto-instrumentations-node`. Do not install and register them separately, which would instrument the same calls twice. Configure them through `getNodeAutoInstrumentations`:

```javascript
getNodeAutoInstrumentations({
  '@opentelemetry/instrumentation-pg': { enhancedDatabaseReporting: false },
  '@opentelemetry/instrumentation-mongodb': { enhancedDatabaseReporting: false },
  '@opentelemetry/instrumentation-ioredis': { enabled: false },
});
```

## TypeScript

The OpenTelemetry packages ship their own type definitions. Write the setup file in TypeScript with the same imports:

```typescript
// otel.ts
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-proto';

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter(),
  instrumentations: [getNodeAutoInstrumentations()],
});

sdk.start();
```

Compile it with the rest of your project and load the compiled file first, for example `node --require ./dist/otel.js dist/app.js`. In handlers, the caught value is `unknown`, so narrow it before recording:

```typescript
} catch (error) {
  const err = error instanceof Error ? error : new Error(String(error));
  span.recordException(err);
  span.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
  throw err;
}
```

## Troubleshooting

### Print What Is Exported

Send each signal to stdout as well as to Sematext, and turn on SDK diagnostics:

```bash
export OTEL_TRACES_EXPORTER=otlp,console
export OTEL_LOG_LEVEL=debug
```

Export errors (connection refused, `401`, `404`) appear in the diagnostic output.

### Common Issues

| Symptom | Likely cause |
|---|---|
| `npm warn EBADENGINE` for `@opentelemetry/*` packages | Node.js older than 22.15. Upgrade Node.js |
| `TypeError: Resource is not a constructor` | Code written for an older SDK. Use `resourceFromAttributes()` from `@opentelemetry/resources` |
| Deprecation warning for `@opentelemetry/sdk-trace-base` or `@opentelemetry/sdk-trace-node` | Both are deprecated. Import samplers, processors and `ConsoleSpanExporter` from `@opentelemetry/sdk-trace` |
| SDK starts but there are no HTTP, Express or database spans | The setup file loads after the application. Use `--require` (CommonJS) or `--import` (ESM) so it runs first |
| No data reaches the Sematext Agent | Per-signal endpoint without the `/v1/<signal>` path, or the wrong port for the signal (traces 4338, metrics 4318, logs 4328) |
| No data on the managed endpoint | Token from the wrong region, or a token from a different App type (a Logs token does not authenticate traces) |
| Counter and histogram charts only go up | Metrics exported as cumulative. Set `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta` |
| Logs arrive without a `trace_id` | The log line was written outside an active span, or the logging library is not one of the instrumented ones |
| Slow start and `MetadataLookupWarning` outside a cloud | Cloud resource detectors probing metadata servers. Set `OTEL_NODE_RESOURCE_DETECTORS=env,host,os,process,serviceinstance` |

## Next Steps

- [Explore Traces](/docs/tracing/reports/explorer/)
- [Set Up Alerts](/docs/tracing/alerts/creating-alerts/)
- [Add Browser Tracing](/docs/tracing/sdks/javascript-browser/): connect frontend traces with your Node.js backend
- [Other SDK Languages](/docs/tracing/sdks/)
- [Runnable Node.js examples](https://github.com/sematext/sematext-otel-onboarding/tree/main/nodejs): auto and manual instrumentation for Baremetal, Docker and Kubernetes

## Related Documentation

- [Managed OTLP Endpoint](/docs/guide/managed-otlp-endpoint/)
- [Sematext Agent OpenTelemetry](/docs/agents/sematext-agent/opentelemetry/)
- [OpenTelemetry JavaScript Documentation](https://opentelemetry.io/docs/languages/js/)
- [Zero-Code Instrumentation for JavaScript](https://opentelemetry.io/docs/zero-code/js/)
- [auto-instrumentations-node](https://github.com/open-telemetry/opentelemetry-js-contrib/tree/main/packages/auto-instrumentations-node): full list of instrumentations
- [Troubleshooting Guide](/docs/tracing/troubleshooting/)
