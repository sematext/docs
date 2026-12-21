title: Python OpenTelemetry SDK for Sematext Tracing
description: Instrument Python applications with OpenTelemetry and send traces, metrics, and logs to Sematext, using zero-code auto-instrumentation or a programmatic SDK setup

## Python OpenTelemetry SDK

This guide covers how to instrument Python applications with OpenTelemetry and send telemetry to Sematext: traces to the Tracing App, [metrics](#metrics) to the Monitoring App, and [logs](#logs) to the Logs App.

<div class="mdl-tabs__panel is-active" markdown>

**Quick Start:** For complete, working examples with auto and manual instrumentation for Baremetal, Docker, and Kubernetes, see our **[Python Examples Repository](https://github.com/sematext/sematext-otel-onboarding/tree/main/python)**.

</div>

### Requirements

- **Python 3.10 or newer.** The current OpenTelemetry Python packages (`opentelemetry-sdk` 1.46.x, `opentelemetry-distro` and the instrumentation packages 0.67bx) declare `requires_python >= 3.10`.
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

# One token per App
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
    A per-signal endpoint (`OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` and its metrics and logs siblings), and the `endpoint=` argument of an exporter constructor, are used exactly as written. `http://localhost:4338` without `/v1/traces` sends spans to `/`. Only the shared `OTEL_EXPORTER_OTLP_ENDPOINT` gets `/v1/traces`, `/v1/metrics` or `/v1/logs` appended automatically.

!!! note "Set the protocol explicitly"
    `opentelemetry-distro` defaults `OTEL_EXPORTER_OTLP_PROTOCOL` to `grpc`. Keep `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf` when you use the HTTP endpoints and ports above.

### Service identity and metrics temporality

Set these for both flows:

```bash
# service.name is what you see in Sematext
export OTEL_SERVICE_NAME=my-python-service
# There is no OTEL_SERVICE_VERSION variable: set service.version here
# Sematext reads deployment.environment, not the newer deployment.environment.name
export OTEL_RESOURCE_ATTRIBUTES=service.version=1.0.0,deployment.environment=production

# Sematext stores counters and histograms as sent, so export deltas
export OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta
```

### Signals you do not ship

`opentelemetry-distro` turns on all three exporters (`OTEL_TRACES_EXPORTER`, `OTEL_METRICS_EXPORTER` and `OTEL_LOGS_EXPORTER` default to `otlp`). Leaving out a token or an endpoint does not stop a signal: it is still exported and rejected. Turn off a signal you do not ship:

```bash
# For example, traces only
export OTEL_METRICS_EXPORTER=none
export OTEL_LOGS_EXPORTER=none
```

## Zero-Code Auto-Instrumentation (Recommended)

The `opentelemetry-instrument` command configures the SDK from environment variables and instruments popular libraries (Flask, Django, FastAPI, requests, httpx, aiohttp, SQLAlchemy, psycopg, Redis, Celery, the `logging` module, and more) without code changes. It ships traces, metrics, and logs.

### 1. Install Dependencies

```bash
pip install "opentelemetry-distro[otlp]"
```

The `otlp` extra pulls in the OTLP exporters (HTTP and gRPC). `opentelemetry-distro` already depends on `opentelemetry-instrumentation`, which provides `opentelemetry-instrument` and `opentelemetry-bootstrap`.

### 2. Install Instrumentations

```bash
opentelemetry-bootstrap -a install
```

`opentelemetry-bootstrap` looks at the packages installed in the current environment and installs the matching instrumentation packages, plus a default set (`logging`, `asyncio`, `threading`, `urllib`, `wsgi`, `sqlite3`). Run it after your application's own dependencies are installed, in the same virtual environment. To pin them in `requirements.txt` instead, print the list with `opentelemetry-bootstrap -a requirements`.

Add the process and runtime metrics used by the Sematext Python reports:

```bash
pip install opentelemetry-instrumentation-system-metrics
```

### 3. Set the Environment Variables

Export the endpoint block for your [flow](#choose-where-to-send-telemetry) and the [service identity](#service-identity-and-metrics-temporality) block.

### 4. Run Your Application

```bash
opentelemetry-instrument python app.py
```

The same prefix works for any entry point: `opentelemetry-instrument gunicorn app:app`, `opentelemetry-instrument uvicorn main:app`, `opentelemetry-instrument celery -A tasks worker`.

What you get out of the box:

- **Traces** for incoming and outgoing HTTP requests, framework routes, database and cache calls.
- **Metrics**: HTTP server and client duration histograms, and with `opentelemetry-instrumentation-system-metrics` the `process.*`, `system.*` and `cpython.gc.*` metrics shown in the Sematext Python reports.
- **Logs** from the standard `logging` module, through `opentelemetry-instrumentation-logging`. Each record is exported as an OTLP log and stamped with the active `trace_id` and `span_id`.

### Choosing Instrumentations

Turn off individual instrumentations with their entry point names (the package name without the `opentelemetry-instrumentation-` prefix):

```bash
export OTEL_PYTHON_DISABLED_INSTRUMENTATIONS=sqlite3,urllib

# Do not trace health checks (comma-separated regular expressions)
export OTEL_PYTHON_EXCLUDED_URLS="health,metrics"
```

!!! note "Pre-fork servers"
    With `uvicorn --reload` or `--workers`, and with `gunicorn --preload`, the application is imported in one process and served by others. Instrumentation applied before the fork may not reach the workers, and the gRPC exporter does not work across `fork()`. Without `--preload`, `opentelemetry-instrument gunicorn ...` works as is. Otherwise use the [programmatic setup](#programmatic-setup) and call it from gunicorn's `post_fork` hook, so each worker configures its own SDK.

## Programmatic Setup

Use a setup module when you need custom resource attributes, explicit control over exporters, or SDK initialization in a pre-fork server hook.

### 1. Install Dependencies

```bash
pip install opentelemetry-api \
  opentelemetry-sdk \
  opentelemetry-exporter-otlp-proto-http \
  opentelemetry-instrumentation-logging \
  opentelemetry-instrumentation-system-metrics \
  opentelemetry-instrumentation-flask \
  opentelemetry-instrumentation-requests
```

Replace the Flask and requests packages with the instrumentations for your libraries.

### 2. Create the Setup Module

Create `otel_setup.py`:

```python
import logging

from opentelemetry import metrics, trace
from opentelemetry.exporter.otlp.proto.http.log_exporter import OTLPLogExporter
from opentelemetry.exporter.otlp.proto.http.metric_exporter import OTLPMetricExporter
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.instrumentation.logging import LoggingInstrumentor
from opentelemetry.instrumentation.requests import RequestsInstrumentor
from opentelemetry.instrumentation.system_metrics import SystemMetricsInstrumentor
from opentelemetry.logs import set_logger_provider
from opentelemetry.sdk.logs import LoggerProvider
from opentelemetry.sdk.logs.export import BatchLogRecordProcessor
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.sdk.metrics.export import PeriodicExportingMetricReader
from opentelemetry.sdk.resources import (
    SERVICE_NAME,
    SERVICE_VERSION,
    OTELResourceDetector,
    Resource,
)
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor


def configure_opentelemetry():
    # Fallback identity. OTEL_SERVICE_NAME and OTEL_RESOURCE_ATTRIBUTES win:
    # values passed to Resource.create() would otherwise override them.
    resource = Resource.create(
        {SERVICE_NAME: "my-python-service", SERVICE_VERSION: "1.0.0"}
    ).merge(OTELResourceDetector().detect())

    # Exporters read OTEL_EXPORTER_OTLP_* endpoints, headers and temporality
    # from the environment, so nothing Sematext-specific is hardcoded here.
    tracer_provider = TracerProvider(resource=resource)
    tracer_provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter()))
    trace.set_tracer_provider(tracer_provider)

    meter_provider = MeterProvider(
        resource=resource,
        metric_readers=[
            PeriodicExportingMetricReader(
                OTLPMetricExporter(), export_interval_millis=60000
            )
        ],
    )
    metrics.set_meter_provider(meter_provider)

    logger_provider = LoggerProvider(resource=resource)
    logger_provider.add_log_record_processor(
        BatchLogRecordProcessor(OTLPLogExporter())
    )
    set_logger_provider(logger_provider)

    # Exports records of the standard logging module as OTLP logs
    LoggingInstrumentor().instrument()
    logging.getLogger().setLevel(logging.INFO)

    # process.*, system.* and cpython.gc.* metrics
    SystemMetricsInstrumentor().instrument()
    # Outgoing HTTP calls made with requests
    RequestsInstrumentor().instrument()
```

If you pass `endpoint=` to an exporter instead of using the environment, give the full URL including the path, for example `OTLPSpanExporter(endpoint="http://localhost:4338/v1/traces")`.

The providers flush buffered spans, metrics and logs when the interpreter exits normally. A process killed with `SIGKILL` loses whatever was still buffered.

### 3. Call It Before Your Application Starts

Call `configure_opentelemetry()` once, before the web framework app is created:

```python
# app.py
from otel_setup import configure_opentelemetry

configure_opentelemetry()

from flask import Flask
from opentelemetry.instrumentation.flask import FlaskInstrumentor

app = Flask(__name__)
FlaskInstrumentor().instrument_app(app)


@app.route("/users/<user_id>")
def get_user(user_id):
    return {"user": user_id}
```

Run it with the [endpoint and service identity variables](#choose-where-to-send-telemetry) set, as a plain `python app.py` (not with `opentelemetry-instrument`, which would configure a second SDK).

For gunicorn with `--preload`, call it from the `post_fork` hook instead:

```python
# gunicorn.conf.py
from otel_setup import configure_opentelemetry


def post_fork(server, worker):
    configure_opentelemetry()
```

## Custom Spans

Auto-instrumentation covers the libraries you call. Add your own spans around business logic:

```python
from opentelemetry import trace
from opentelemetry.trace import Status, StatusCode

tracer = trace.get_tracer(__name__)


def process_order(order_id):
    # start_as_current_span makes the span current, so child spans and
    # auto-instrumented calls inside the block are nested under it.
    # The span is ended when the block exits.
    with tracer.start_as_current_span("process-order") as span:
        span.set_attribute("order.id", order_id)
        try:
            order = load_order(order_id)
            span.set_attribute("order.items", len(order["items"]))
            return order
        except Exception as exc:
            span.record_exception(exc)
            span.set_status(Status(StatusCode.ERROR, str(exc)))
            raise


@tracer.start_as_current_span("load-order")
def load_order(order_id):
    return {"id": order_id, "items": [1, 2, 3]}
```

An exception that leaves the `with` block is recorded and sets the span status to error automatically. The explicit `record_exception` and `set_status` calls are needed only when you catch the exception and do not re-raise it. Leave the status unset on success.

The same code works in `async def` functions: `start_as_current_span` follows the active context across `await`.

## Framework Integration

With zero-code auto-instrumentation, Flask, Django and FastAPI routes are instrumented without any of the calls below. In a [programmatic setup](#programmatic-setup), call `configure_opentelemetry()` first, then instrument the framework.

### Flask

```python
from flask import Flask
from opentelemetry.instrumentation.flask import FlaskInstrumentor

app = Flask(__name__)
FlaskInstrumentor().instrument_app(app)
```

### Django

Instrument Django in `manage.py` (development) and in `wsgi.py` or `asgi.py` (production), after `DJANGO_SETTINGS_MODULE` is set and before the application is loaded. Not in `settings.py`, which Django can import more than once.

```python
# wsgi.py
import os

from django.core.wsgi import get_wsgi_application
from opentelemetry.instrumentation.django import DjangoInstrumentor

from otel_setup import configure_opentelemetry

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "mysite.settings")

configure_opentelemetry()
DjangoInstrumentor().instrument()

application = get_wsgi_application()
```

### FastAPI

```python
from fastapi import FastAPI
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor

app = FastAPI()
FastAPIInstrumentor.instrument_app(app, excluded_urls="health")
```

## Metrics

Metrics feed the Sematext Monitoring App. With either setup, HTTP server and client duration histograms are exported without extra code. `opentelemetry-instrumentation-system-metrics` adds the metrics shown in the Sematext Python reports: process CPU, memory, threads and file descriptors (`process.*`), host memory (`system.memory.*`), and garbage collection (`cpython.gc.*`).

Record your own metrics through the global meter:

```python
from opentelemetry import metrics

meter = metrics.get_meter("my-python-service")

orders_processed = meter.create_counter(
    "orders.processed", description="Number of processed orders"
)
order_value = meter.create_histogram(
    "order.value", unit="USD", description="Order value"
)


def record_order(order):
    attributes = {"payment.method": order["payment_method"]}
    orders_processed.add(1, attributes)
    order_value.record(order["total"], attributes)
```

> Keep attribute values bounded. Attributes such as a user ID or a raw URL create a new time series per value. Use the route pattern (`/users/<user_id>`) rather than the resolved path (`/users/12345`).

Export metrics with **delta** temporality (`OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta`). With the SDK default, cumulative, counter and histogram charts only ever grow.

The export interval defaults to 60 seconds. Override it with `OTEL_METRIC_EXPORT_INTERVAL` (milliseconds) when using the zero-code setup.

## Logs

Logs exported through OpenTelemetry carry the `trace_id` and `span_id` of the active span, which is what lets you jump from a log line to its trace in Sematext.

`opentelemetry-instrumentation-logging` attaches a handler to the root logger that exports records of the standard `logging` module. `opentelemetry-bootstrap` installs it by default, and the [programmatic setup](#programmatic-setup) enables it with `LoggingInstrumentor().instrument()`. Keep using `logging` as usual:

```python
import logging

logger = logging.getLogger(__name__)


@app.route("/orders/<order_id>")
def get_order(order_id):
    # Inside an instrumented request: exported as an OTLP log record,
    # correlated with the request's trace
    logger.info("loading order %s", order_id)
    ...
```

Libraries that log through the `logging` module (structlog configured with the standard library integration, loguru with an `InterceptHandler`) are exported the same way.

| Variable | Default | Purpose |
|---|---|---|
| `OTEL_PYTHON_LOG_AUTO_INSTRUMENTATION` | `true` | Set to `false` to keep trace context injection but not export logs |
| `OTEL_PYTHON_LOG_HANDLER_LEVEL` | `notset` | Minimum level of records exported, for example `warning` |
| `OTEL_PYTHON_LOG_CORRELATION` | `false` | Also add `otelTraceID` and `otelSpanID` to your local log format |

!!! note "`OTEL_PYTHON_LOGGING_AUTO_INSTRUMENTATION_ENABLED` is gone"
    Older guides enable log export with `OTEL_PYTHON_LOGGING_AUTO_INSTRUMENTATION_ENABLED=true`. The SDK no longer supports it, and while it is set `opentelemetry-instrumentation-logging` skips installing its handler, so no logs are exported. Install `opentelemetry-instrumentation-logging` and unset the variable.

## Configuration Options

### Environment Variables

| Variable | Example | Purpose |
|---|---|---|
| `OTEL_SERVICE_NAME` | `checkout` | Service name shown in Sematext |
| `OTEL_RESOURCE_ATTRIBUTES` | `service.version=1.2.3,deployment.environment=prod` | Extra resource attributes |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `http/protobuf` or `grpc` | Wire protocol (distro default: `grpc`) |
| `OTEL_EXPORTER_OTLP_COMPRESSION` | `gzip` | Payload compression |
| `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE` | `delta` | Required for correct counter and histogram charts |
| `OTEL_TRACES_SAMPLER` | `parentbased_traceidratio` | Sampling strategy |
| `OTEL_TRACES_SAMPLER_ARG` | `0.1` | Keep 10% of new traces |
| `OTEL_TRACES_EXPORTER`, `OTEL_METRICS_EXPORTER`, `OTEL_LOGS_EXPORTER` | `otlp`, `none`, `otlp,console` | Disable a signal, or also print it to stdout |
| `OTEL_METRIC_EXPORT_INTERVAL` | `60000` | Metrics export interval in milliseconds |
| `OTEL_PYTHON_DISABLED_INSTRUMENTATIONS` | `sqlite3,urllib` | Instrumentations to skip |
| `OTEL_PYTHON_EXCLUDED_URLS` | `health,metrics` | URLs not traced by the web framework instrumentations |
| `OTEL_SEMCONV_STABILITY_OPT_IN` | `http` | Emit stable HTTP attribute names (see below) |

### Sampling

`parentbased_traceidratio` keeps the sampling decision of the upstream service, so a distributed trace is either kept or dropped as a whole, and samples new traces at the given ratio:

```bash
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1
```

In a programmatic setup:

```python
from opentelemetry.sdk.trace.sampling import ParentBased, TraceIdRatioBased

tracer_provider = TracerProvider(
    resource=resource,
    sampler=ParentBased(TraceIdRatioBased(0.1)),
)
```

Plain `traceidratio` (`TraceIdRatioBased` alone) ignores the upstream decision, so services sample the same trace differently and traces arrive with missing spans.

### HTTP Attribute Names

The Python HTTP instrumentations still emit the older attribute names (`http.method`, `http.url`, `http.status_code`) unless told otherwise. Sematext reads both the older and the stable names. To emit the stable ones (`http.request.method`, `url.full`, `http.response.status_code`):

```bash
export OTEL_SEMCONV_STABILITY_OPT_IN=http
```

Use `http/dup` to emit both while you migrate dashboards and alerts. On your own spans, use the stable names.

### gRPC

Set the protocol and point at the gRPC endpoint. With the zero-code setup no code change is needed, because `opentelemetry-distro[otlp]` installs the gRPC exporter as well:

```bash
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
# Sematext Agent
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4337
export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://localhost:4317
export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://localhost:4327
# or managed endpoint, US region
# export OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-grpc-receiver.sematext.com:443
```

gRPC endpoints take no `/v1/<signal>` path. An `http://` endpoint is a plaintext connection. In a programmatic setup, install `opentelemetry-exporter-otlp-proto-grpc` and import the exporters from `opentelemetry.exporter.otlp.proto.grpc` instead of `opentelemetry.exporter.otlp.proto.http`.

### Database and Messaging Libraries

`opentelemetry-bootstrap -a install` installs instrumentations for the database, cache and messaging clients it finds, such as `sqlalchemy`, `psycopg` (psycopg 3), `psycopg2`, `pymysql`, `pymongo`, `redis`, `celery`, `kafka-python` and `pika`. With zero-code auto-instrumentation they need no code.

In a programmatic setup, install the package and instrument it once:

```bash
pip install opentelemetry-instrumentation-sqlalchemy opentelemetry-instrumentation-redis
```

```python
from opentelemetry.instrumentation.redis import RedisInstrumentor
from opentelemetry.instrumentation.sqlalchemy import SQLAlchemyInstrumentor
from sqlalchemy import create_engine

engine = create_engine("postgresql+psycopg://user:password@localhost/dbname")
SQLAlchemyInstrumentor().instrument(engine=engine)

RedisInstrumentor().instrument()
```

Instrument a library once. Calling both `SQLAlchemyInstrumentor` and the instrumentation of the driver underneath it (`psycopg`, `psycopg2`) creates two spans per query.

## Troubleshooting

### Print What Is Exported

Send each signal to stdout as well as to Sematext:

```bash
export OTEL_TRACES_EXPORTER=otlp,console
export OTEL_METRICS_EXPORTER=otlp,console
export OTEL_LOGS_EXPORTER=otlp,console
```

Export errors (connection refused, `401`, `404`) are logged by the `opentelemetry` loggers at `WARNING` and above. To see more of what the SDK does, raise their level in your application:

```python
import logging

logging.basicConfig()
logging.getLogger("opentelemetry").setLevel(logging.DEBUG)
```

### Common Issues

| Symptom | Likely cause |
|---|---|
| `pip` cannot find a matching version of `opentelemetry-*` | Python older than 3.10. Upgrade Python |
| `opentelemetry-instrument` runs but there are no framework or database spans | `opentelemetry-bootstrap -a install` was not run, or ran in a different virtual environment |
| No data reaches the Sematext Agent | Per-signal endpoint, or `endpoint=` argument, without the `/v1/<signal>` path; the wrong port for the signal (traces 4338, metrics 4318, logs 4328); or `OTEL_EXPORTER_OTLP_PROTOCOL` not set, so the distro uses gRPC against an HTTP port |
| No data on the managed endpoint | Token from the wrong region, or a token from a different App type (a Logs token does not authenticate traces) |
| `401` errors for metrics or logs you do not ship | The distro exports all three signals. Set `OTEL_METRICS_EXPORTER=none` or `OTEL_LOGS_EXPORTER=none` |
| Counter and histogram charts only go up | Metrics exported as cumulative. Set `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta` |
| Python reports in the Monitoring App are empty | `opentelemetry-instrumentation-system-metrics` is not installed |
| Logs are not exported | `opentelemetry-instrumentation-logging` is not installed, or `OTEL_PYTHON_LOGGING_AUTO_INSTRUMENTATION_ENABLED` is still set |
| Logs arrive without a `trace_id` | The record was logged outside an active span (startup, background threads without a span) |
| Traces stop after gunicorn or uvicorn starts workers | SDK configured before the fork. See [Pre-fork servers](#choosing-instrumentations) |
| Service shows as `unknown_service` | `OTEL_SERVICE_NAME` not set, or not exported to the process that runs the application |

## Next Steps

- [Explore Traces](/docs/tracing/reports/explorer/)
- [Set Up Alerts](/docs/tracing/alerts/creating-alerts/)
- [Add Browser Tracing](/docs/tracing/sdks/javascript-browser/): connect frontend traces with your Python backend
- [Other SDK Languages](/docs/tracing/sdks/)
- [Runnable Python examples](https://github.com/sematext/sematext-otel-onboarding/tree/main/python): auto and manual instrumentation for Baremetal, Docker and Kubernetes

## Related Documentation

- [Managed OTLP Endpoint](/docs/guide/managed-otlp-endpoint/)
- [Sematext Agent OpenTelemetry](/docs/agents/sematext-agent/opentelemetry/)
- [OpenTelemetry Python Documentation](https://opentelemetry.io/docs/languages/python/)
- [Zero-Code Instrumentation for Python](https://opentelemetry.io/docs/zero-code/python/)
- [OpenTelemetry Python Contrib](https://github.com/open-telemetry/opentelemetry-python-contrib/tree/main/instrumentation): full list of instrumentations
- [Troubleshooting Guide](/docs/tracing/troubleshooting/)
