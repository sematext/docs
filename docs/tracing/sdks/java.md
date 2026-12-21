title: Java OpenTelemetry SDK for Sematext Tracing
description: Complete guide to instrumenting Java applications with OpenTelemetry for Sematext Tracing, using the OpenTelemetry Java agent, the Java SDK, or the Spring Boot starter

## Java OpenTelemetry SDK

This guide covers how to instrument Java applications with OpenTelemetry to send traces (and optionally metrics and logs) to Sematext. There are three ways to instrument a Java application:

| Approach | When to use it |
|---|---|
| [Java agent](#auto-instrumentation-with-the-java-agent-recommended) (recommended) | No code changes. Instruments Spring, servlet containers, JDBC, HTTP clients, Kafka and [many more libraries](https://github.com/open-telemetry/opentelemetry-java-instrumentation/blob/main/docs/supported-libraries.md). |
| [Spring Boot starter](#spring-boot-starter) | Spring Boot apps that cannot use a `-javaagent` flag, such as GraalVM native images. |
| [Manual instrumentation](#manual-instrumentation) | Full control over the SDK, or adding custom spans on top of the agent. |

**Quick Start:** For complete, working Spring Boot examples with auto and manual instrumentation for bare metal, Docker, and Kubernetes, see our **[Java Examples Repository](https://github.com/sematext/sematext-otel-onboarding/tree/main/java)**.

> **Note**: Kotlin and other JVM languages use the same Java agent and SDK. All examples below work from Kotlin code.

## Prerequisites

- Java 8 or newer (the agent and SDK support Java 8+)
- A Tracing App ([create one](/docs/tracing/create-tracing-app/)) and its token
- One of:
    - Direct connectivity to the [managed OTLP endpoint](/docs/guide/managed-otlp-endpoint/) (managed flow, recommended for new setups), or
    - The [Sematext Agent](/docs/agents/sematext-agent/opentelemetry/) running locally (agent flow)

## Choose where to send data

The Java agent and the SDK read the standard `OTEL_*` environment variables (or the equivalent `-Dotel.*` system properties). Pick the block that matches your flow; the rest of this page uses it as-is.

The Java agent and the SDK export **traces, metrics and logs** by default. Each signal goes to its own Sematext App, so either point each signal at a destination or turn it off with `OTEL_<SIGNAL>_EXPORTER=none`. Leaving a signal on with no destination fills the application log with failed exports for it.

Always set `OTEL_EXPORTER_OTLP_PROTOCOL`. The Java agent defaults to `http/protobuf`, but the SDK's autoconfiguration defaults to `grpc`, and with `grpc` it rejects an endpoint that has a `/v1/<signal>` path.

=== "Managed OTLP endpoint"

    ```bash
    export OTEL_SERVICE_NAME=your-service-name
    export OTEL_RESOURCE_ATTRIBUTES=service.version=1.0.0,deployment.environment=production

    # US region; EU: https://otlp-receiver.eu.sematext.com
    export OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-receiver.sematext.com
    export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf

    # Traces go to your Tracing App
    export OTEL_EXPORTER_OTLP_TRACES_HEADERS=X-API-TOKEN=<tracing-app-token>

    # Metrics and logs: either set the token of a Monitoring App and a Logs App...
    # export OTEL_EXPORTER_OTLP_METRICS_HEADERS=X-API-TOKEN=<monitoring-app-token>
    # export OTEL_EXPORTER_OTLP_LOGS_HEADERS=X-API-TOKEN=<logs-app-token>
    # ...or turn them off:
    export OTEL_METRICS_EXPORTER=none
    export OTEL_LOGS_EXPORTER=none
    ```

    Tokens are region-bound: use the endpoint of the region your Sematext account is in. See [Managed OTLP endpoint](/docs/guide/managed-otlp-endpoint/) for the gRPC endpoints and the `Authorization: Bearer` header alternative.

=== "Sematext Agent"

    ```bash
    export OTEL_SERVICE_NAME=your-service-name
    export OTEL_RESOURCE_ATTRIBUTES=service.version=1.0.0,deployment.environment=production
    export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf

    # Signal-specific endpoints are used as-is: include the /v1/<signal> path.
    export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4338/v1/traces

    # Metrics and logs: either point them at the agent's metrics and logs receivers...
    # export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://localhost:4318/v1/metrics
    # export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://localhost:4328/v1/logs
    # ...or turn them off:
    export OTEL_METRICS_EXPORTER=none
    export OTEL_LOGS_EXPORTER=none
    ```

    The Sematext Agent receives each signal on its own port (traces on 4338, metrics on 4318, logs on 4328 over HTTP), so set a per-signal endpoint rather than a single `OTEL_EXPORTER_OTLP_ENDPOINT`. Enable each receiver in the agent first; see [Sematext Agent OpenTelemetry](/docs/agents/sematext-agent/opentelemetry/).

`deployment.environment` is optional. The [Service Map filters](/docs/service-map/filters/) use it to filter services by environment. The newest OpenTelemetry semantic conventions rename it to `deployment.environment.name`, which Sematext does not read yet, so set `deployment.environment`.

## Auto-Instrumentation with the Java agent (Recommended)

The [OpenTelemetry Java agent](https://opentelemetry.io/docs/zero-code/java/agent/) attaches to the JVM and instruments supported frameworks and libraries without code changes.

### 1. Download the Java agent

```bash
curl -L -O https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/latest/download/opentelemetry-javaagent.jar
```

For reproducible builds, pin a release instead of `latest`, e.g. `.../releases/download/v2.34.0/opentelemetry-javaagent.jar`. See the [releases page](https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases).

### 2. Run your application with the agent

With the environment variables from [Choose where to send data](#choose-where-to-send-data) exported:

```bash
java -javaagent:/path/to/opentelemetry-javaagent.jar -jar your-application.jar
```

Every environment variable has an equivalent system property: lower-case it and replace `_` with `.`. For example, with the managed OTLP endpoint and traces only:

```bash
java -javaagent:/path/to/opentelemetry-javaagent.jar \
  -Dotel.service.name=your-service-name \
  -Dotel.exporter.otlp.endpoint=https://otlp-receiver.sematext.com \
  -Dotel.exporter.otlp.protocol=http/protobuf \
  -Dotel.exporter.otlp.traces.headers=X-API-TOKEN=<tracing-app-token> \
  -Dotel.metrics.exporter=none \
  -Dotel.logs.exporter=none \
  -jar your-application.jar
```

Prefer an environment variable for the token over a `-D` flag: system properties are visible to anyone who can list processes on the host.

### Application servers

- **Spring Boot, Quarkus, Micronaut, plain `main()`**: add `-javaagent` to the `java` command, as above.
- **Tomcat**: add the flag to `CATALINA_OPTS` in `bin/setenv.sh`: `export CATALINA_OPTS="$CATALINA_OPTS -javaagent:/path/to/opentelemetry-javaagent.jar"`.
- **Jetty, WildFly, WebLogic, WebSphere and others**: add the flag to the server's JVM options. See [Application server configuration](https://opentelemetry.io/docs/zero-code/java/agent/server-config/).
- **Kubernetes**: download the agent in an init container into a shared volume and set `JAVA_TOOL_OPTIONS=-javaagent:/otel/opentelemetry-javaagent.jar`. See the [Kubernetes example](https://github.com/sematext/sematext-otel-onboarding/tree/main/java/kubernetes/auto-instrumentation/spring-boot).

### Add custom spans with annotations

The agent turns annotated methods into spans. Add the annotations library (it contains no instrumentation logic, so it is safe to ship without the agent):

**Maven**:

```xml
<dependency>
  <groupId>io.opentelemetry.instrumentation</groupId>
  <artifactId>opentelemetry-instrumentation-annotations</artifactId>
  <version>2.34.0</version>
</dependency>
```

**Gradle**:

```gradle
implementation 'io.opentelemetry.instrumentation:opentelemetry-instrumentation-annotations:2.34.0'
```

```java
import io.opentelemetry.instrumentation.annotations.SpanAttribute;
import io.opentelemetry.instrumentation.annotations.WithSpan;

public class OrderService {

    @WithSpan("load-user")
    public User getUserById(@SpanAttribute("user.id") String userId) {
        return userRepository.findById(userId);
    }

    @WithSpan // the span is named OrderService.processOrder
    public void processOrder(@SpanAttribute("order.id") String orderId) {
        orderProcessor.process(orderId);
    }
}
```

To create spans in code while running the agent, use `GlobalOpenTelemetry.getTracer(...)` as shown in [Create spans](#3-create-spans); the agent installs its SDK as the global instance. Do not add the SDK or an exporter to your application when you use the agent.

## Manual Instrumentation

Use the SDK directly when you cannot use the agent or want full control over how it is configured.

### 1. Add dependencies

Import the OpenTelemetry BOM so all SDK artifacts stay on the same version.

**Maven (pom.xml)**:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>io.opentelemetry</groupId>
      <artifactId>opentelemetry-bom</artifactId>
      <version>1.69.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-api</artifactId>
  </dependency>
  <dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-sdk</artifactId>
  </dependency>
  <dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
  </dependency>
  <dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-sdk-extension-autoconfigure</artifactId>
  </dependency>
  <dependency>
    <groupId>io.opentelemetry.semconv</groupId>
    <artifactId>opentelemetry-semconv</artifactId>
    <version>1.45.0</version>
  </dependency>
</dependencies>
```

**Gradle (build.gradle)**:

```gradle
dependencies {
    implementation platform('io.opentelemetry:opentelemetry-bom:1.69.1')
    implementation 'io.opentelemetry:opentelemetry-api'
    implementation 'io.opentelemetry:opentelemetry-sdk'
    implementation 'io.opentelemetry:opentelemetry-exporter-otlp'
    implementation 'io.opentelemetry:opentelemetry-sdk-extension-autoconfigure'
    implementation 'io.opentelemetry.semconv:opentelemetry-semconv:1.45.0'
}
```

### 2. Initialize OpenTelemetry

The simplest option is SDK autoconfiguration. It reads the same environment variables as the agent (see [Choose where to send data](#choose-where-to-send-data)), registers the SDK as the global instance, and flushes pending spans at JVM shutdown:

```java
import io.opentelemetry.api.OpenTelemetry;
import io.opentelemetry.sdk.autoconfigure.AutoConfiguredOpenTelemetrySdk;

public class TracingConfiguration {
    public static OpenTelemetry initializeOpenTelemetry() {
        return AutoConfiguredOpenTelemetrySdk.initialize().getOpenTelemetrySdk();
    }
}
```

To configure the SDK in code instead, build it yourself. This example sends traces to the managed OTLP endpoint (US region):

```java
import io.opentelemetry.api.OpenTelemetry;
import io.opentelemetry.exporter.otlp.http.trace.OtlpHttpSpanExporter;
import io.opentelemetry.sdk.OpenTelemetrySdk;
import io.opentelemetry.sdk.resources.Resource;
import io.opentelemetry.sdk.trace.SdkTracerProvider;
import io.opentelemetry.sdk.trace.export.BatchSpanProcessor;
import io.opentelemetry.sdk.trace.samplers.Sampler;
import io.opentelemetry.semconv.ServiceAttributes;

public class TracingConfiguration {
    public static OpenTelemetry initializeOpenTelemetry() {
        Resource resource = Resource.getDefault().toBuilder()
            .put(ServiceAttributes.SERVICE_NAME, "your-service-name")
            .put(ServiceAttributes.SERVICE_VERSION, "1.0.0")
            .build();

        OtlpHttpSpanExporter exporter = OtlpHttpSpanExporter.builder()
            // The full URL, including /v1/traces.
            // Sematext Agent: http://localhost:4338/v1/traces, and no header.
            .setEndpoint("https://otlp-receiver.sematext.com/v1/traces")
            .addHeader("X-API-TOKEN", System.getenv("SEMATEXT_TRACING_TOKEN"))
            .setCompression("gzip")
            .build();

        SdkTracerProvider tracerProvider = SdkTracerProvider.builder()
            .setResource(resource)
            .addSpanProcessor(BatchSpanProcessor.builder(exporter).build())
            .setSampler(Sampler.parentBased(Sampler.traceIdRatioBased(0.1)))
            .build();

        OpenTelemetrySdk sdk = OpenTelemetrySdk.builder()
            .setTracerProvider(tracerProvider)
            .buildAndRegisterGlobal();

        // Flush buffered spans before the JVM exits.
        Runtime.getRuntime().addShutdownHook(new Thread(sdk::close));
        return sdk;
    }
}
```

### 3. Create spans

Get a `Tracer` named after your library or component (the instrumentation scope), not after the service; the service name comes from the resource.

```java
import io.opentelemetry.api.GlobalOpenTelemetry;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.StatusCode;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.context.Scope;

public class OrderService {
    private static final Tracer tracer =
        GlobalOpenTelemetry.getTracer("com.example.orders");

    public void processOrder(String orderId) {
        Span span = tracer.spanBuilder("process-order").startSpan();

        try (Scope scope = span.makeCurrent()) {
            span.setAttribute("order.id", orderId);
            // Your business logic here. Spans started in this block,
            // including ones from instrumented libraries, become children of this span.
            orderProcessor.process(orderId);
        } catch (RuntimeException e) {
            span.recordException(e);
            span.setStatus(StatusCode.ERROR, e.getMessage());
            throw e;
        } finally {
            span.end();
        }
    }
}
```

Leave the status unset on success and set `StatusCode.ERROR` on failure. Set `StatusCode.OK` only when you want to mark the operation as successful explicitly, overriding any status from instrumentation.

## Spring Boot starter

The [OpenTelemetry Spring Boot starter](https://opentelemetry.io/docs/zero-code/java/spring-boot-starter/) instruments a Spring Boot application from inside the app instead of through `-javaagent`. Use it when you cannot change the JVM flags, or for GraalVM native images. Otherwise prefer the Java agent, which instruments more libraries. Do not use the starter and the agent together.

### 1. Add dependencies

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>io.opentelemetry.instrumentation</groupId>
      <artifactId>opentelemetry-instrumentation-bom</artifactId>
      <version>2.34.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>io.opentelemetry.instrumentation</groupId>
    <artifactId>opentelemetry-spring-boot-starter</artifactId>
  </dependency>
</dependencies>
```

If your build also uses the `spring-boot-dependencies` BOM, list the OpenTelemetry BOM before it so the OpenTelemetry versions win.

### 2. Configure

The starter reads the same `OTEL_*` environment variables as the agent (see [Choose where to send data](#choose-where-to-send-data)), which keeps the token out of your repository. You can also set the non-secret options in `application.yaml`:

```yaml
otel:
  traces:
    sampler: parentbased_traceidratio
    sampler.arg: 0.1
  metrics:
    exporter: none
  logs:
    exporter: none
```

If `OTEL_SERVICE_NAME` is not set, the starter uses `spring.application.name` as the service name.

### 3. Custom spans

The starter exposes an `OpenTelemetry` bean. Inject it and get a `Tracer` from it:

```java
import io.opentelemetry.api.OpenTelemetry;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.context.Scope;
import org.springframework.stereotype.Service;

@Service
public class OrderService {
    private final Tracer tracer;

    public OrderService(OpenTelemetry openTelemetry) {
        this.tracer = openTelemetry.getTracer("com.example.orders");
    }

    public void processOrder(String orderId) {
        Span span = tracer.spanBuilder("process-order")
            .setAttribute("order.id", orderId)
            .startSpan();

        try (Scope scope = span.makeCurrent()) {
            // Process the order
        } finally {
            span.end();
        }
    }
}
```

The `@WithSpan` and `@SpanAttribute` annotations also work with the starter.

## Configuration Options

### Endpoints

| Flow | Protocol | Traces endpoint | Notes |
|---|---|---|---|
| Managed, US | HTTP (default) | `OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-receiver.sematext.com` | Needs `X-API-TOKEN` |
| Managed, EU | HTTP (default) | `OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-receiver.eu.sematext.com` | Needs `X-API-TOKEN` |
| Managed, US / EU | gRPC | `https://otlp-grpc-receiver.sematext.com:443` / `https://otlp-grpc-receiver.eu.sematext.com:443` | Set `OTEL_EXPORTER_OTLP_PROTOCOL=grpc` |
| Sematext Agent | HTTP (default) | `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4338/v1/traces` | |
| Sematext Agent | gRPC | `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4337` | Set `OTEL_EXPORTER_OTLP_PROTOCOL=grpc` |

Use HTTP unless you have a reason to prefer gRPC. The protocol must match the endpoint: an HTTP URL with `grpc`, or the reverse, fails to connect.

### Service identity

```bash
# Service name (required): what you see in Sematext
OTEL_SERVICE_NAME=my-java-service

# Other resource attributes, comma-separated
OTEL_RESOURCE_ATTRIBUTES=service.version=1.0.0,service.namespace=shop,deployment.environment=production
```

There is no separate service version variable: set `service.version` in `OTEL_RESOURCE_ATTRIBUTES`. The [Service Map filters](/docs/service-map/filters/) include `deployment.environment`, `service.namespace` and `service.version`.

### Sampling

```bash
# Sample every trace (the default)
OTEL_TRACES_SAMPLER=parentbased_always_on

# Sample 10% of new traces, and follow the caller's decision for the rest
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1

# Turn tracing off
OTEL_TRACES_SAMPLER=always_off
```

Use the `parentbased_` samplers. A plain `traceidratio` sampler decides again in every service, so a trace sampled by one service can lose its spans from the next one.

### Compression

For high span volume, compress exports to the managed OTLP endpoint:

```bash
OTEL_EXPORTER_OTLP_COMPRESSION=gzip
```

## Troubleshooting

### No traces appearing

- Check that `OTEL_SERVICE_NAME` is set and that the agent or SDK actually starts: the Java agent logs `opentelemetry-javaagent - version: ...` at startup.
- Managed flow: check that the token belongs to a Tracing App and that the endpoint region matches your account's region. A US token sent to the EU endpoint (or the reverse) is rejected: the agent logs `Failed to export ... spans. Server responded with HTTP status code 400`.
- Agent flow: check that the Sematext Agent is running, that its traces receiver is enabled, and that the port in `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` matches the protocol.

### Export errors for metrics or logs

`Failed to export metrics` or `Failed to export logs` in the application log, often with a `401` from the managed endpoint, means those signals are on but have no destination or token. Set `OTEL_METRICS_EXPORTER=none` and `OTEL_LOGS_EXPORTER=none`, or give each signal its own endpoint and token as shown in [Choose where to send data](#choose-where-to-send-data).

### Overhead

- Lower the sampling ratio with `parentbased_traceidratio`.
- Turn off instrumentation you don't need, e.g. `OTEL_INSTRUMENTATION_JDBC_ENABLED=false`. See [Suppressing instrumentation](https://opentelemetry.io/docs/zero-code/java/agent/disable/).
- The batch span processor already exports in a background thread; tune it with `OTEL_BSP_MAX_QUEUE_SIZE` and `OTEL_BSP_MAX_EXPORT_BATCH_SIZE` if spans are dropped under load.

### Debug output

Java agent: log the agent's own activity:

```bash
-Dotel.javaagent.debug=true
```

Agent or SDK autoconfiguration: print every span to the console in addition to exporting it:

```bash
OTEL_TRACES_EXPORTER=otlp,console
```

The agent includes the console exporter. With the SDK, add the `io.opentelemetry:opentelemetry-exporter-logging` dependency.

## Best Practices

### Span naming

- Use low-cardinality names that describe the operation, such as `process-order` or `GET /orders/{id}`.
- Put IDs and other variable values in attributes, not in the span name.

### Attributes

- Use [semantic conventions](https://opentelemetry.io/docs/specs/semconv/) where one exists (e.g. `http.request.method`), and your own namespace for business attributes (e.g. `shop.order.id`).
- Never put sensitive data (passwords, tokens, personal data) in attributes.

### Always end spans

Start a span, make it current in a try-with-resources block, and end it in `finally`, as in [Create spans](#3-create-spans). A span that is never ended is never exported.

## Next Steps

- [Managed OTLP endpoint](/docs/guide/managed-otlp-endpoint/)
- [Configure Sematext Agent](/docs/agents/sematext-agent/opentelemetry/)
- [Explore Traces](/docs/tracing/reports/explorer/)
- [Set Up Alerts](/docs/tracing/alerts/creating-alerts/)
- [Other SDK Languages](index.md)

## Related Documentation

- [OpenTelemetry Java documentation](https://opentelemetry.io/docs/languages/java/)
- [Java agent configuration](https://opentelemetry.io/docs/zero-code/java/agent/configuration/)
- [SDK configuration reference](https://opentelemetry.io/docs/languages/java/configuration/)
- [Spring Boot starter](https://opentelemetry.io/docs/zero-code/java/spring-boot-starter/)
- [Troubleshooting Guide](/docs/tracing/troubleshooting/)
