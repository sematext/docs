title: PHP OpenTelemetry SDK for Sematext Tracing
description: Instrument PHP applications (Laravel, Symfony, Slim, plain PHP) with OpenTelemetry and send traces, metrics, and logs to Sematext, using the OpenTelemetry PHP extension or a manual SDK setup

## PHP OpenTelemetry SDK

This guide covers how to instrument PHP applications with OpenTelemetry and send telemetry to Sematext: traces to the Tracing App, [metrics](#metrics) to the Monitoring App, and [logs](#logs) to the Logs App.

<div class="mdl-tabs__panel is-active" markdown>

**Quick Start:** For complete, working Laravel examples with auto and manual instrumentation for Baremetal, Docker, and Kubernetes, see our **[PHP Examples Repository](https://github.com/sematext/sematext-otel-onboarding/tree/main/php)**.

</div>

### Requirements

- **PHP 8.2 or newer.** The current OpenTelemetry PHP packages (`open-telemetry/sdk` 1.21, `open-telemetry/exporter-otlp` 1.8, `open-telemetry/opentelemetry-auto-laravel` 1.12) declare `"php": "^8.2"`. Laravel 13 itself needs PHP 8.3.
- [Composer](https://getcomposer.org/).
- The OpenTelemetry PHP extension (`ext-opentelemetry`) for auto-instrumentation. Manual instrumentation does not need it.
- A Sematext [Tracing App](/docs/tracing/create-tracing-app/), plus a Monitoring App and a Logs App if you want metrics and logs. Each App has its own token.

## Choose Where to Send Telemetry

Sematext receives OTLP in two ways. The application code is the same for both. Only the endpoint and token settings differ.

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
    The PHP exporters use a per-signal endpoint (`OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` and its metrics and logs siblings) exactly as written. Only the shared `OTEL_EXPORTER_OTLP_ENDPOINT` gets `/v1/traces`, `/v1/metrics` or `/v1/logs` appended automatically. Include the path so the same settings also work with other OTLP receivers.

### Service identity and metrics temporality

Set these for both flows:

```bash
# service.name is what you see in Sematext
export OTEL_SERVICE_NAME=my-php-service
# There is no OTEL_SERVICE_VERSION variable: set service.version here
# Sematext reads deployment.environment, not the newer deployment.environment.name
export OTEL_RESOURCE_ATTRIBUTES=service.version=1.0.0,deployment.environment=production

# Sematext stores counters and histograms as sent, so export deltas
export OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta
```

### Where PHP Reads the Settings

The SDK starts before your framework, so it does not see variables from Laravel's or Symfony's `.env` files. Set them where the PHP process gets them:

- **CLI and `php artisan serve`:** export them in the shell or in the container environment.
- **PHP-FPM:** FPM clears the environment of its workers by default. Pass each variable with an `env[OTEL_SERVICE_NAME] = my-php-service` line in the pool configuration, or set `clear_env = no`.
- **`php.ini`:** the SDK also reads `php.ini` entries with the same names, for example `OTEL_SERVICE_NAME=my-php-service`. Environment variables take precedence.

## Auto-Instrumentation (Recommended)

Auto-instrumentation uses the `ext-opentelemetry` extension to hook into framework and library calls, plus one Composer package per framework or library that registers those hooks. It needs no code changes.

### 1. Install the Extension

```bash
pecl install opentelemetry
```

Enable it in `php.ini`:

```ini
extension=opentelemetry.so
```

Verify:

```bash
php -m | grep opentelemetry
```

In the official PHP Docker images, run `pecl install opentelemetry && docker-php-ext-enable opentelemetry`.

### 2. Install Packages

```bash
composer require \
  open-telemetry/sdk \
  open-telemetry/exporter-otlp \
  open-telemetry/opentelemetry-auto-laravel
```

Composer asks whether to allow the `php-http/discovery` and `tbachert/spi` plugins. Allow both: the SDK uses them to find an HTTP client and to register the instrumentation packages.

For other frameworks and libraries, add the matching package instead of, or next to, the Laravel one:

| Package | Instruments |
|---|---|
| `open-telemetry/opentelemetry-auto-laravel` | Laravel requests, console commands, queues, Eloquent, database queries, cache, Redis, HTTP client calls, and `Log::` calls |
| `open-telemetry/opentelemetry-auto-symfony` | Symfony HttpKernel requests, HttpClient calls, and Messenger |
| `open-telemetry/opentelemetry-auto-slim` | Slim routes |
| `open-telemetry/opentelemetry-auto-psr15` | Any PSR-15 middleware stack |
| `open-telemetry/opentelemetry-auto-guzzle`, `opentelemetry-auto-psr18`, `opentelemetry-auto-curl` | Outgoing HTTP calls, with trace context propagation |
| `open-telemetry/opentelemetry-auto-pdo`, `opentelemetry-auto-mysqli`, `opentelemetry-auto-doctrine` | Database queries |
| `open-telemetry/opentelemetry-auto-psr3` | PSR-3 loggers such as Monolog (see [Logs](#logs)) |

The [OpenTelemetry PHP registry](https://opentelemetry.io/ecosystem/registry/?language=php&component=instrumentation) lists the rest (WordPress, Yii, CodeIgniter, AMQP, Kafka, and more).

### 3. Set the Environment Variables

Turn on auto-loading and choose the exporters:

```bash
export OTEL_PHP_AUTOLOAD_ENABLED=true
export OTEL_TRACES_EXPORTER=otlp
export OTEL_METRICS_EXPORTER=otlp
export OTEL_LOGS_EXPORTER=otlp
```

Then export the endpoint block for your [flow](#choose-where-to-send-telemetry) and the [service identity](#service-identity-and-metrics-temporality) block. Without `OTEL_PHP_AUTOLOAD_ENABLED=true` the SDK does not start and no spans are created.

### 4. Run Your Application

Start the application as usual. The SDK starts when Composer's autoloader is loaded.

What you get out of the box with Laravel:

- **Traces** for incoming requests, console commands, queue jobs, database queries, cache and Redis calls, and outgoing HTTP calls.
- **Logs**: Laravel `Log::` calls are exported as OTLP log records, with the active `trace_id` and `span_id`.
- **Metrics**: none. `opentelemetry-auto-laravel` records no metrics. Add your own [meters](#metrics).

To skip health checks or switch off an instrumentation:

```bash
# Regular expressions matched against the request URI
export OTEL_PHP_EXCLUDED_URLS="^/health$,^/ready$"
export OTEL_PHP_DISABLED_INSTRUMENTATIONS=psr3
```

## Manual Instrumentation

Use a manual setup when you cannot install the extension, or need full control over exporters. It needs only Composer packages:

```bash
composer require \
  open-telemetry/api \
  open-telemetry/sdk \
  open-telemetry/exporter-otlp \
  open-telemetry/sem-conv
```

Build the providers once per request, before your application code runs, for example at the top of `public/index.php` or in a Laravel service provider:

```php
<?php
use OpenTelemetry\API\Common\Time\Clock;
use OpenTelemetry\API\Trace\Propagation\TraceContextPropagator;
use OpenTelemetry\Contrib\Otlp\LogsExporter;
use OpenTelemetry\Contrib\Otlp\MetricExporter;
use OpenTelemetry\Contrib\Otlp\SpanExporter;
use OpenTelemetry\SDK\Common\Export\Http\PsrTransportFactory;
use OpenTelemetry\SDK\Logs\LoggerProvider;
use OpenTelemetry\SDK\Logs\Processor\BatchLogRecordProcessor;
use OpenTelemetry\SDK\Metrics\MeterProvider;
use OpenTelemetry\SDK\Metrics\MetricReader\ExportingReader;
use OpenTelemetry\SDK\Metrics\TemporalityPreference;
use OpenTelemetry\SDK\Resource\ResourceInfoFactory;
use OpenTelemetry\SDK\Sdk;
use OpenTelemetry\SDK\Trace\SpanProcessor\BatchSpanProcessor;
use OpenTelemetry\SDK\Trace\TracerProvider;

// Reads OTEL_SERVICE_NAME and OTEL_RESOURCE_ATTRIBUTES
$resource = ResourceInfoFactory::defaultResource();
$transport = PsrTransportFactory::discover();
$contentType = 'application/x-protobuf';

// Per-signal endpoints are used as written, so they include /v1/<signal>
$tracerProvider = TracerProvider::builder()
    ->addSpanProcessor(new BatchSpanProcessor(
        new SpanExporter($transport->create(getenv('OTEL_EXPORTER_OTLP_TRACES_ENDPOINT'), $contentType)),
        Clock::getDefault(),
    ))
    ->setResource($resource)
    ->build();

// A MetricExporter built in code ignores OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE,
// so set delta here (exporter-otlp 1.5 or newer)
$meterProvider = MeterProvider::builder()
    ->addReader(new ExportingReader(new MetricExporter(
        $transport->create(getenv('OTEL_EXPORTER_OTLP_METRICS_ENDPOINT'), $contentType),
        TemporalityPreference::delta(),
    )))
    ->setResource($resource)
    ->build();

$loggerProvider = LoggerProvider::builder()
    ->addLogRecordProcessor(new BatchLogRecordProcessor(
        new LogsExporter($transport->create(getenv('OTEL_EXPORTER_OTLP_LOGS_ENDPOINT'), $contentType)),
        Clock::getDefault(),
    ))
    ->setResource($resource)
    ->build();

// Registers the providers globally and flushes them when the request ends
Sdk::builder()
    ->setTracerProvider($tracerProvider)
    ->setMeterProvider($meterProvider)
    ->setLoggerProvider($loggerProvider)
    ->setPropagator(TraceContextPropagator::getInstance())
    ->setAutoShutdown(true)
    ->buildAndRegisterGlobal();
```

This example uses the [Sematext Agent](#sematext-agent) endpoints. For the managed endpoint, use the full per-signal URL (for example `https://otlp-receiver.sematext.com/v1/traces`) and pass the App token as the third argument of `$transport->create()`: `['X-API-TOKEN' => '<tracing-app-token>']`. The [manual Laravel example](https://github.com/sematext/sematext-otel-onboarding/tree/main/php/baremetal/manual-instrumentation/laravel) wraps this setup in a reusable `OtelConfig` class.

## Custom Spans

Auto-instrumentation covers the frameworks and libraries you call. Add your own spans around business logic. This works with both setups:

```php
<?php
use OpenTelemetry\API\Globals;
use OpenTelemetry\API\Trace\StatusCode;

$tracer = Globals::tracerProvider()->getTracer('my-php-service');

$span = $tracer->spanBuilder('process-order')->startSpan();
// activate() makes the span current, so child spans are nested under it
$scope = $span->activate();
try {
    $span->setAttribute('order.id', $orderId);
    // ... your code ...
} catch (\Throwable $e) {
    $span->recordException($e);
    $span->setStatus(StatusCode::STATUS_ERROR, $e->getMessage());
    throw $e;
} finally {
    $scope->detach();
    $span->end();
}
```

Always detach the scope and end the span in a `finally` block. A span that is never ended is never exported.

To add attributes to the span that auto-instrumentation created for the current request:

```php
use OpenTelemetry\API\Trace\Span;

Span::getCurrent()->setAttribute('user.tier', $userTier);
```

## Metrics

Metrics feed the Sematext Monitoring App. The PHP auto-instrumentation packages record no metrics, so record your own through the global meter:

```php
<?php
use OpenTelemetry\API\Globals;

$meter = Globals::meterProvider()->getMeter('my-php-service');

$ordersProcessed = $meter->createCounter('orders.processed', description: 'Number of processed orders');
$orderValue = $meter->createHistogram('order.value', unit: 'USD', description: 'Order value');

$ordersProcessed->add(1, ['payment.method' => $order->paymentMethod]);
$orderValue->record($order->total, ['payment.method' => $order->paymentMethod]);
```

> Keep attribute values bounded. Attributes such as a user ID or a raw URL create a new time series per value. Use the route pattern (`/users/{id}`) rather than the resolved path (`/users/12345`).

Export metrics with **delta** temporality. With the SDK default, cumulative, counter and histogram charts only ever grow. Auto-instrumentation reads `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta`; a manual setup passes `TemporalityPreference::delta()` to the exporter, as shown above.

A PHP request is short-lived, so the SDK exports metrics when the request ends, not on a timer.

## Logs

Logs exported through OpenTelemetry carry the `trace_id` and `span_id` of the active span, which is what lets you jump from a log line to its trace in Sematext.

- **Laravel:** with `opentelemetry-auto-laravel` and `OTEL_LOGS_EXPORTER=otlp`, `Log::` calls are exported as OTLP log records. Only messages at or above Laravel's `LOG_LEVEL` are exported.
- **Other PSR-3 loggers, such as Monolog:** install `open-telemetry/opentelemetry-auto-psr3` and set `OTEL_PHP_PSR3_MODE=export` to export each log call as an OTLP log record. The default mode, `inject`, only adds `trace_id` and `span_id` to the log context.
- **Without the extension:** add the `OpenTelemetry\Contrib\Logs\Monolog\Handler` from `open-telemetry/opentelemetry-logger-monolog` to your Monolog stack.

Log lines written while a span is active are correlated with it. Lines written outside a request are still exported but have no trace context.

## Configuration Options

### Environment Variables

| Variable | Example | Purpose |
|---|---|---|
| `OTEL_PHP_AUTOLOAD_ENABLED` | `true` | Start the SDK from the Composer autoloader (auto-instrumentation) |
| `OTEL_SERVICE_NAME` | `checkout` | Service name shown in Sematext |
| `OTEL_RESOURCE_ATTRIBUTES` | `service.version=1.2.3,deployment.environment=prod` | Extra resource attributes |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `http/protobuf` or `grpc` | Wire protocol |
| `OTEL_EXPORTER_OTLP_COMPRESSION` | `gzip` | Payload compression |
| `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE` | `delta` | Required for correct counter and histogram charts |
| `OTEL_TRACES_SAMPLER` | `parentbased_traceidratio` | Sampling strategy |
| `OTEL_TRACES_SAMPLER_ARG` | `0.1` | Keep 10% of new traces |
| `OTEL_TRACES_EXPORTER`, `OTEL_METRICS_EXPORTER`, `OTEL_LOGS_EXPORTER` | `otlp`, `none`, `console` | Choose or disable a signal's exporter |
| `OTEL_PHP_EXCLUDED_URLS` | `^/health$,^/ready$` | Requests to skip (regular expressions) |
| `OTEL_PHP_DISABLED_INSTRUMENTATIONS` | `pdo,psr3` | Instrumentations to switch off |
| `OTEL_PHP_DETECTORS` | `env,host,os,process` | Resource detectors to run |
| `OTEL_LOG_LEVEL` | `debug` | SDK diagnostic logging |
| `OTEL_PHP_LOG_DESTINATION` | `stderr` | Where SDK diagnostics go (`error_log`, `stderr`, `stdout`, `psr3`, `none`) |

### Sampling

`parentbased_traceidratio` keeps the sampling decision of the upstream service, so a distributed trace is either kept or dropped as a whole, and samples new traces at the given ratio:

```bash
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1
```

### gRPC

HTTP/protobuf needs nothing extra and is recommended. gRPC needs the `grpc` PECL extension and one more package:

```bash
pecl install grpc
composer require open-telemetry/transport-grpc
```

```bash
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
# Sematext Agent
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4337
# or managed endpoint, US region
# export OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-grpc-receiver.sematext.com:443
```

## Troubleshooting

### Print What Is Exported

Send spans to stdout instead of Sematext, and turn on SDK diagnostics:

```bash
export OTEL_TRACES_EXPORTER=console
export OTEL_LOG_LEVEL=debug
export OTEL_PHP_LOG_DESTINATION=stderr
```

Export errors (connection refused, `401`, `404`) appear in the diagnostic output.

### Common Issues

| Symptom | Likely cause |
|---|---|
| `php -m` does not list `opentelemetry` | Extension installed but not enabled in the `php.ini` PHP actually loads. Check with `php --ini`; PHP-FPM and the CLI often load different files |
| Auto-instrumentation creates no spans | `OTEL_PHP_AUTOLOAD_ENABLED=true` is missing, the variables are only in `.env` instead of the process environment, or the framework package is not installed |
| Works with `php artisan serve` but not under PHP-FPM | FPM cleared the environment. Use `env[...]` lines in the pool configuration, `clear_env = no`, or `php.ini` entries |
| `service.version` is missing | `OTEL_SERVICE_VERSION` is not an OpenTelemetry variable. Use `OTEL_RESOURCE_ATTRIBUTES=service.version=1.0.0` |
| No data reaches the Sematext Agent | Wrong port for the signal (traces 4338, metrics 4318, logs 4328), or the Agent has no token for that signal in its token group |
| No data on the managed endpoint | Token from the wrong region, or a token from a different App type (a Logs token does not authenticate traces) |
| `401` / `403` from the managed endpoint | Token not sent as `X-API-TOKEN` (or `Authorization: Bearer <token>`) in the per-signal `OTEL_EXPORTER_OTLP_*_HEADERS` variable |
| No metrics with auto-instrumentation only | Expected: PHP auto-instrumentation records no metrics. Add your own [meters](#metrics) |
| Counter and histogram charts only go up | Metrics exported as cumulative. Set `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta`, or `TemporalityPreference::delta()` in a manual setup |
| Monolog logs are not exported | `opentelemetry-auto-psr3` is in its default `inject` mode. Set `OTEL_PHP_PSR3_MODE=export` |

## Next Steps

- [Explore Traces](/docs/tracing/reports/explorer/)
- [Set Up Alerts](/docs/tracing/alerts/creating-alerts/)
- [Other SDK Languages](/docs/tracing/sdks/)
- [Runnable PHP examples](https://github.com/sematext/sematext-otel-onboarding/tree/main/php): Laravel auto and manual instrumentation for Baremetal, Docker and Kubernetes
- [AI-Powered OTel Onboarding](/docs/guide/ai-powered-otel-onboarding/): interactive setup

## Related Documentation

- [Managed OTLP Endpoint](/docs/guide/managed-otlp-endpoint/)
- [Sematext Agent OpenTelemetry](/docs/agents/sematext-agent/opentelemetry/)
- [OpenTelemetry PHP Documentation](https://opentelemetry.io/docs/languages/php/)
- [Zero-Code Instrumentation for PHP](https://opentelemetry.io/docs/zero-code/php/)
- [Troubleshooting Guide](/docs/tracing/troubleshooting/)
