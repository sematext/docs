title: .NET OpenTelemetry SDK for Sematext Tracing
description: Instrument .NET applications with OpenTelemetry and send traces, metrics, and logs to Sematext, using zero-code auto-instrumentation or the OpenTelemetry .NET SDK

## .NET OpenTelemetry SDK

This guide covers how to instrument .NET applications with OpenTelemetry and send telemetry to Sematext: traces to the Tracing App, [metrics](#metrics) to the Monitoring App, and [logs](#logs) to the Logs App.

<div class="mdl-tabs__panel is-active" markdown>

**Quick Start:** For complete, working examples with auto and manual instrumentation for Baremetal, Docker, and Kubernetes, see our **[.NET Examples Repository](https://github.com/sematext/sematext-otel-onboarding/tree/main/dotnet)**.

</div>

### Requirements

- **.NET 10 or newer.** OpenTelemetry .NET 1.22.0 ships builds for .NET 10 and 11 (plus .NET Standard 2.0 and .NET Framework 4.6.2). On .NET 8 and 9 it falls back to the .NET Standard build and pulls in `Microsoft.Extensions.*` 11.0 packages, which warn at build time that they are not supported on those runtimes.
- OpenTelemetry .NET **1.22.0** (`OpenTelemetry`, `OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Exporter.OpenTelemetryProtocol`) and OpenTelemetry .NET Automatic Instrumentation **1.21.0** are the versions this page was checked against.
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
    With `http/protobuf`, a per-signal endpoint (`OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` and its metrics and logs siblings) must include the `/v1/traces`, `/v1/metrics` or `/v1/logs` path. Only the shared `OTEL_EXPORTER_OTLP_ENDPOINT` gets the path appended automatically. A shared `OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4338` would send metrics and logs to the Agent's traces port.

!!! warning "Always set `OTEL_EXPORTER_OTLP_PROTOCOL`"
    The OpenTelemetry .NET SDK exporter defaults to `grpc`, while the auto-instrumentation defaults to `http/protobuf`. Set the protocol explicitly so both behave the same and match the endpoint you chose.

### Service identity and metrics temporality

Set these for both flows:

```bash
# service.name is what you see in Sematext
export OTEL_SERVICE_NAME=my-dotnet-service
# There is no OTEL_SERVICE_VERSION variable: set service.version here
export OTEL_RESOURCE_ATTRIBUTES=service.version=1.0.0,deployment.environment.name=production

# Sematext stores counters and histograms as sent, so export deltas
export OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta
```

## Zero-Code Auto-Instrumentation (Recommended)

[OpenTelemetry .NET Automatic Instrumentation](https://opentelemetry.io/docs/zero-code/dotnet/) instruments ASP.NET Core, `HttpClient`, SQL Client, Entity Framework Core, gRPC, Redis, and many other libraries without code changes. It exports traces, metrics, and `ILogger` logs.

### 1. Install

**Linux and macOS:**

```bash
curl -sSfL https://github.com/open-telemetry/opentelemetry-dotnet-instrumentation/releases/latest/download/otel-dotnet-auto-install.sh -O
sh ./otel-dotnet-auto-install.sh
chmod +x $HOME/.otel-dotnet-auto/instrument.sh
```

The script installs into `$HOME/.otel-dotnet-auto`. Set `OTEL_DOTNET_AUTO_HOME` before running it to install elsewhere.

**Windows (PowerShell, as Administrator):**

```powershell
$module_url = "https://github.com/open-telemetry/opentelemetry-dotnet-instrumentation/releases/latest/download/OpenTelemetry.DotNet.Auto.psm1"
$download_path = Join-Path $env:temp "OpenTelemetry.DotNet.Auto.psm1"
Invoke-WebRequest -Uri $module_url -OutFile $download_path -UseBasicParsing
Import-Module $download_path
Install-OpenTelemetryCore
```

### 2. Set the Environment Variables

Export the variables for your flow from [Choose Where to Send Telemetry](#choose-where-to-send-telemetry), plus the service identity block. If you only created a Tracing App, turn the other signals off:

```bash
export OTEL_METRICS_EXPORTER=none
export OTEL_LOGS_EXPORTER=none
```

### 3. Run Your Application

**Linux and macOS:** source `instrument.sh` in the shell that starts the app. It sets the CLR profiler and startup hook variables (`CORECLR_ENABLE_PROFILING`, `CORECLR_PROFILER`, `CORECLR_PROFILER_PATH`, `DOTNET_STARTUP_HOOKS`, and others) for you:

```bash
. $HOME/.otel-dotnet-auto/instrument.sh
dotnet MyApp.dll
```

**Windows:** register the current PowerShell session, then start the app from it:

```powershell
Register-OpenTelemetryForCurrentSession -OTelServiceName "my-dotnet-service"
dotnet MyApp.dll
```

For IIS and Windows services, use `Register-OpenTelemetryForIIS` or `Register-OpenTelemetryForWindowsService`. See the [OpenTelemetry .NET zero-code docs](https://opentelemetry.io/docs/zero-code/dotnet/) for details.

### NuGet Package Alternative

For self-contained apps, or when you control the build but not the host, add the auto-instrumentation as a package instead of installing it on the host:

```bash
dotnet add package OpenTelemetry.AutoInstrumentation
dotnet publish -c Release -o out
# Linux and macOS
./out/instrument.sh dotnet out/MyApp.dll
# Windows
.\out\instrument.cmd dotnet out\MyApp.dll
```

### Choosing Instrumentations

```bash
# Turn off a noisy instrumentation
export OTEL_DOTNET_AUTO_TRACES_HTTPCLIENT_INSTRUMENTATION_ENABLED=false

# Or enable ONLY the listed ones
export OTEL_DOTNET_AUTO_TRACES_INSTRUMENTATION_ENABLED=false
export OTEL_DOTNET_AUTO_TRACES_ASPNETCORE_INSTRUMENTATION_ENABLED=true
export OTEL_DOTNET_AUTO_TRACES_SQLCLIENT_INSTRUMENTATION_ENABLED=true

# Capture spans from your own ActivitySource
export OTEL_DOTNET_AUTO_TRACES_ADDITIONAL_SOURCES=MyCompany.MyApp
```

The full list of instrumentation names is in the [auto-instrumentation configuration reference](https://github.com/open-telemetry/opentelemetry-dotnet-instrumentation/blob/main/docs/config.md).

## Programmatic Setup

Use the SDK directly when you want full control in code, or cannot attach the CLR profiler.

### 1. Install Dependencies

```bash
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Instrumentation.Http
dotnet add package OpenTelemetry.Instrumentation.Runtime
# Process metrics are still a release candidate
dotnet add package OpenTelemetry.Instrumentation.Process --prerelease
```

### 2. Configure in Program.cs (ASP.NET Core)

```csharp
using OpenTelemetry;
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

builder.Services.AddOpenTelemetry()
    // OTEL_SERVICE_NAME and OTEL_RESOURCE_ATTRIBUTES are read automatically.
    // The values here are fallbacks for when those variables are unset.
    .ConfigureResource(resource => resource
        .AddService(serviceName: "my-dotnet-service", serviceVersion: "1.0.0"))
    .WithTracing(tracing => tracing
        .AddSource("MyCompany.MyApp")
        .AddAspNetCoreInstrumentation(options =>
        {
            // Skip health checks
            options.Filter = httpContext =>
                !httpContext.Request.Path.StartsWithSegments("/health");
        })
        .AddHttpClientInstrumentation())
    .WithMetrics(metrics => metrics
        .AddMeter("MyCompany.MyApp")
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddProcessInstrumentation())
    .WithLogging()
    // One OTLP exporter for traces, metrics, and logs, configured from the
    // OTEL_EXPORTER_OTLP_* environment variables, per-signal ones included.
    .UseOtlpExporter();

var app = builder.Build();

app.MapControllers();
app.Run();
```

`UseOtlpExporter()` reads the per-signal endpoint and header variables shown in [Choose Where to Send Telemetry](#choose-where-to-send-telemetry), so the same code works for the Agent and the managed endpoint. The per-signal `AddOtlpExporter()` methods (inside `WithTracing`, `WithMetrics`, `WithLogging`) do **not** read the per-signal variables. Use them only if you set `Endpoint`, `Protocol` and `Headers` in code, and then include the `/v1/<signal>` path in `Endpoint` yourself. Do not combine `UseOtlpExporter()` with `AddOtlpExporter()`.

### Console Apps and Worker Services

`Host.CreateApplicationBuilder(args)` takes the same `builder.Services.AddOpenTelemetry()` block as above, minus the ASP.NET Core instrumentation. For a plain console app without a host, build the providers yourself and dispose them before exit so buffered spans are flushed:

```csharp
using System.Diagnostics;
using OpenTelemetry;
using OpenTelemetry.Exporter;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

using var tracerProvider = Sdk.CreateTracerProviderBuilder()
    .ConfigureResource(resource => resource.AddService("my-console-app"))
    .AddSource("MyCompany.MyApp")
    .AddOtlpExporter(options =>
    {
        // Sematext Agent; for the managed endpoint use
        // https://otlp-receiver.sematext.com/v1/traces and set options.Headers
        options.Endpoint = new Uri("http://localhost:4338/v1/traces");
        options.Protocol = OtlpExportProtocol.HttpProtobuf;
    })
    .Build();

var activitySource = new ActivitySource("MyCompany.MyApp");
using (var activity = activitySource.StartActivity("main-operation"))
{
    // your code
}
```

## Custom Spans

.NET uses `System.Diagnostics.ActivitySource` and `Activity` as the OpenTelemetry tracing API. Create one `ActivitySource` per library or component, and register its name with `AddSource(...)` (programmatic setup) or `OTEL_DOTNET_AUTO_TRACES_ADDITIONAL_SOURCES` (auto-instrumentation). Spans from an unregistered source are dropped.

```csharp
using System.Diagnostics;

public static class Telemetry
{
    public static readonly ActivitySource ActivitySource = new("MyCompany.MyApp");
}

public class UserService
{
    public async Task<User?> GetUserAsync(string userId)
    {
        using var activity = Telemetry.ActivitySource.StartActivity("get-user");
        activity?.SetTag("app.user.id", userId);

        try
        {
            var user = await FetchUserFromDatabaseAsync(userId);
            activity?.SetTag("app.user.found", user != null);
            return user;
        }
        catch (Exception ex)
        {
            activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
            activity?.AddException(ex);
            throw;
        }
    }

    private async Task<User?> FetchUserFromDatabaseAsync(string userId)
    {
        using var activity = Telemetry.ActivitySource.StartActivity("SELECT users", ActivityKind.Client);
        activity?.SetTag("db.system.name", "postgresql");
        activity?.SetTag("db.operation.name", "SELECT");
        activity?.SetTag("db.collection.name", "users");

        await Task.Delay(100); // your data access
        return new User(userId, "Jane Doe");
    }
}

public record User(string Id, string Name);
```

- Leave the status unset on success. Set `ActivityStatusCode.Error` only on failure.
- `Activity.AddException` records the exception as a span event. It replaces the OpenTelemetry `activity.RecordException(ex)` extension, which is now obsolete.
- Prefix your own attributes (`app.` above) so they do not collide with [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/specs/semconv/). Do not set `http.*` attributes yourself on spans the ASP.NET Core or `HttpClient` instrumentation already creates: they set `http.request.method`, `http.route`, `http.response.status_code`, and `url.*`. To add attributes to those spans, use `Activity.Current?.SetTag(...)` in your controller, or the `EnrichWithHttpRequest` and `EnrichWithHttpResponse` instrumentation options.

## Database Instrumentation

The auto-instrumentation covers these libraries already. With the programmatic setup, add the package and register it:

| Library | Package | Registration |
|---|---|---|
| `Microsoft.Data.SqlClient`, `System.Data.SqlClient` | `OpenTelemetry.Instrumentation.SqlClient` | `.AddSqlClientInstrumentation()` |
| Entity Framework Core | `OpenTelemetry.Instrumentation.EntityFrameworkCore` (prerelease) | `.AddEntityFrameworkCoreInstrumentation()` |
| StackExchange.Redis | `OpenTelemetry.Instrumentation.StackExchangeRedis` (prerelease) | `.AddRedisInstrumentation()` |

```csharp
builder.Services.AddSingleton<IConnectionMultiplexer>(
    ConnectionMultiplexer.Connect("localhost:6379"));

builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddSqlClientInstrumentation(options => options.RecordException = true)
        .AddEntityFrameworkCoreInstrumentation()
        // Resolves IConnectionMultiplexer from the service container
        .AddRedisInstrumentation());
```

Query text is captured by default. The older `SetDbStatementForText` and `SetDbStatementForStoredProcedure` options were removed from the SqlClient and Entity Framework Core instrumentations. Remove them from existing code when upgrading.

## Metrics

With `.WithMetrics(...)` from the programmatic setup (or the auto-instrumentation defaults), ASP.NET Core, `HttpClient`, .NET runtime (GC, thread pool, exceptions) and process metrics are exported to your Monitoring App. Add your own instruments with `System.Diagnostics.Metrics`, and register the meter name with `AddMeter(...)` or, for auto-instrumentation, `OTEL_DOTNET_AUTO_METRICS_ADDITIONAL_SOURCES`:

```csharp
using System.Diagnostics.Metrics;

public static class AppMetrics
{
    private static readonly Meter Meter = new("MyCompany.MyApp");

    public static readonly Counter<long> OrdersPlaced =
        Meter.CreateCounter<long>("app.orders.placed", unit: "{order}");
}

AppMetrics.OrdersPlaced.Add(1, new KeyValuePair<string, object?>("app.order.type", "online"));
```

Keep `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta` set so counters and histograms chart correctly in Sematext.

## Logs

`.WithLogging()` in the programmatic setup, and the auto-instrumentation by default (`OTEL_DOTNET_AUTO_LOGS_ENABLED=true`), export `ILogger` records to your Logs App. Records written inside a span carry its trace and span IDs, so you can jump from a log line to its trace.

```csharp
public class OrdersController(ILogger<OrdersController> logger) : ControllerBase
{
    [HttpPost]
    public IActionResult Create(Order order)
    {
        logger.LogInformation("Order {OrderId} created for {Customer}", order.Id, order.Customer);
        return Ok();
    }
}
```

Use message templates (`{OrderId}`) rather than string interpolation: each placeholder becomes a structured attribute on the log record.

## Configuration Options

### Environment Variables

| Variable | Example | Purpose |
|---|---|---|
| `OTEL_SERVICE_NAME` | `checkout` | Service name shown in Sematext |
| `OTEL_RESOURCE_ATTRIBUTES` | `service.version=1.2.3,deployment.environment.name=prod` | Extra resource attributes |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `http/protobuf` or `grpc` | Wire protocol. Always set it, see above |
| `OTEL_EXPORTER_OTLP_COMPRESSION` | `gzip` | Payload compression (`gzip` is the only option in .NET) |
| `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE` | `delta` | Required for correct counter and histogram charts |
| `OTEL_TRACES_SAMPLER` | `parentbased_traceidratio` | Sampling strategy |
| `OTEL_TRACES_SAMPLER_ARG` | `0.1` | Keep 10% of new traces |
| `OTEL_TRACES_EXPORTER`, `OTEL_METRICS_EXPORTER`, `OTEL_LOGS_EXPORTER` | `otlp`, `none`, `console` | Auto-instrumentation only: disable a signal, or print it to stdout |
| `OTEL_METRIC_EXPORT_INTERVAL` | `60000` | Metrics export interval in milliseconds |

### Sampling

Prefer the environment variables, so you can change the rate without a rebuild:

```bash
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1
```

`parentbased_traceidratio` keeps the upstream service's decision for incoming requests, so traces are not cut in half across services. A sampler set in code with `.SetSampler(new ParentBasedSampler(new TraceIdRatioBasedSampler(0.1)))` overrides the variables.

### gRPC

```bash
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
# Sematext Agent
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4337
export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://localhost:4317
export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://localhost:4327
# or managed endpoint, US region
# export OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-grpc-receiver.sematext.com:443
```

gRPC endpoints take no `/v1/<signal>` path.

## Troubleshooting

### Print Telemetry to the Console

Add the console exporter (`dotnet add package OpenTelemetry.Exporter.Console`) next to the OTLP one to see what the SDK produces:

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing.AddConsoleExporter());
```

With auto-instrumentation, set `OTEL_TRACES_EXPORTER=otlp,console`. For the SDK's own diagnostics, set `OTEL_DOTNET_AUTO_LOG_DIRECTORY` and `OTEL_LOG_LEVEL=debug` (auto-instrumentation), or use the [self-diagnostics](https://github.com/open-telemetry/opentelemetry-dotnet/tree/main/src/OpenTelemetry#self-diagnostics) `OTEL_DIAGNOSTICS.json` file (SDK).

### Common Issues

| Symptom | Likely cause |
|---|---|
| No traces at all | Agent not running, wrong endpoint, or `OTEL_EXPORTER_OTLP_PROTOCOL` not set (the SDK then uses gRPC against an HTTP endpoint) |
| Custom spans missing, framework spans present | The `ActivitySource` name is not registered with `AddSource(...)` or `OTEL_DOTNET_AUTO_TRACES_ADDITIONAL_SOURCES` |
| Traces arrive but metrics or logs do not | A shared `OTEL_EXPORTER_OTLP_ENDPOINT` pointing at the Agent's traces port, a per-signal endpoint missing its `/v1/<signal>` path, or a missing `*_HEADERS` token for that signal on the managed endpoint |
| Per-signal endpoint or header variables ignored | The code uses per-signal `AddOtlpExporter()`, which does not read them: switch to `UseOtlpExporter()` |
| Auto-instrumentation produces nothing | `instrument.sh` was run instead of sourced (`. instrument.sh`), or the app was started from a different shell |
| 401 from the managed endpoint | Token for the wrong region or App, or an `Authorization` header without the `Bearer%20` prefix. See [Managed OTLP Endpoint](/docs/guide/managed-otlp-endpoint/) |
| Counter and histogram charts look wrong | `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta` not set |

## Next Steps

- [Configure Sematext Agent](/docs/agents/sematext-agent/opentelemetry/)
- [Managed OTLP Endpoint](/docs/guide/managed-otlp-endpoint/)
- [Explore Traces](/docs/tracing/reports/explorer/)
- [Set Up Alerts](/docs/tracing/alerts/creating-alerts/)
- [Other SDK Languages](/docs/tracing/sdks/)

## Related Documentation

- [OpenTelemetry .NET Documentation](https://opentelemetry.io/docs/languages/dotnet/)
- [.NET Zero-Code Instrumentation](https://opentelemetry.io/docs/zero-code/dotnet/)
- [OTLP Exporter Configuration](https://github.com/open-telemetry/opentelemetry-dotnet/blob/main/src/OpenTelemetry.Exporter.OpenTelemetryProtocol/README.md)
- [AI-Powered OTel Onboarding](/docs/guide/ai-powered-otel-onboarding/)
- [Troubleshooting Guide](/docs/tracing/troubleshooting/)
