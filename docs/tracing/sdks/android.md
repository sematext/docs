title: Android OpenTelemetry SDK for Sematext Tracing
description: Instrument Android apps with the OpenTelemetry Android agent and send traces, metrics, and logs to Sematext Cloud through the managed OTLP endpoint.

## Android OpenTelemetry SDK

This guide covers how to instrument Android apps with the [OpenTelemetry Android agent](https://github.com/open-telemetry/opentelemetry-android) and send telemetry to Sematext: traces to the Tracing App, [metrics](#metrics) to the Monitoring App, and [logs](#logs) to the Logs App.

The examples on this page use OpenTelemetry Android 1.9.0, which is built on the OpenTelemetry Java SDK 1.68.0 and Java instrumentation 2.34.0. The `android-agent` artifact is stable. Most instrumentation modules still carry an `-alpha` version suffix and can change between releases.

## What the agent collects

The agent starts the OpenTelemetry Java SDK for you, wires up the OTLP exporters, and installs a set of instrumentations. You don't need to build an `SdkTracerProvider` or exporters yourself.

| Signal | Collected automatically | Sematext App |
|---|---|---|
| Traces | App startup, Activity and Fragment lifecycle, HTTP client calls (OkHttp, `HttpURLConnection`, with the [instrumentation modules](#http-client-instrumentation)) | Tracing App |
| Logs | Crashes (`app.crash`), ANRs (`device.anr`), slow and frozen frames (`app.jank`), network changes (`network.change`), session start and end, and `android.util.Log` calls with the [Log bridge](#logs) | Logs App |
| Metrics | HTTP client request duration (`http.client.request.duration`) from the HTTP client instrumentation, plus any metrics you record | Monitoring App |

Every span, log record, and metric carries the app's `service.name` (the app label from the manifest unless you override it) and `service.version` (the version name). Spans and log records also get device and OS attributes (`device.manufacturer`, `device.model.identifier`, `os.version`, `android.os.api_level`), `session.id`, and the current screen name.

## Prerequisites

- A Tracing App ([create one](/docs/tracing/create-tracing-app/)) and its token. To also send metrics and logs, a Monitoring App and a Logs App, each with its own token. See [One token per App](/docs/guide/managed-otlp-endpoint/#one-token-per-app).
- `minSdk` 23 or higher. Below 26, enable [core library desugaring](https://developer.android.com/studio/write/java8-support#library-desugaring).
- At build time: Kotlin 2.1 or higher, Android Gradle Plugin 8.12 or higher, Gradle 8.13 or higher, `compileSdk` 37, and JDK 17.

## Endpoints

A mobile app ships straight to the [managed OTLP endpoint](/docs/guide/managed-otlp-endpoint/): there is no Sematext Agent on a phone. Use HTTP, which is the agent's default export protocol.

| Region | Endpoint |
|---|---|
| US | `https://otlp-receiver.sematext.com` |
| EU | `https://otlp-receiver.eu.sematext.com` |

The agent appends `/v1/traces`, `/v1/metrics`, and `/v1/logs` to the endpoint.

!!! warning "Region matters"
    Tokens are region-bound. A US-region token sent to the EU endpoint (or vice versa) silently drops data. Use the endpoint of the region your Sematext account is in.

## Installation

### 1. Add the Byte Buddy plugin and dependencies

The HTTP client and `android.util.Log` instrumentations rewrite your bytecode at build time, so they need the Byte Buddy Gradle plugin. In your app module's `build.gradle.kts`:

```kotlin
plugins {
    id("com.android.application")
    id("net.bytebuddy.byte-buddy-gradle-plugin") version "1.18.17-jdk5"
}

android {
    defaultConfig {
        minSdk = 23

        // Sematext App tokens, read from gradle.properties or the environment.
        // See "Tokens in a mobile app" below.
        buildConfigField("String", "SEMATEXT_TRACING_TOKEN", "\"${providers.gradleProperty("sematextTracingToken").get()}\"")
        buildConfigField("String", "SEMATEXT_MONITORING_TOKEN", "\"${providers.gradleProperty("sematextMonitoringToken").get()}\"")
        buildConfigField("String", "SEMATEXT_LOGS_TOKEN", "\"${providers.gradleProperty("sematextLogsToken").get()}\"")
    }

    buildFeatures {
        buildConfig = true
    }

    // Only needed when minSdk is below 26.
    compileOptions {
        isCoreLibraryDesugaringEnabled = true
    }
}

dependencies {
    implementation(platform("io.opentelemetry.android:opentelemetry-android-bom:1.9.0-alpha"))
    byteBuddy(platform("io.opentelemetry.android:opentelemetry-android-bom:1.9.0-alpha"))
    implementation("io.opentelemetry.android:android-agent")

    // HTTP client spans and metrics for OkHttp (and Retrofit, which runs on OkHttp)
    implementation("io.opentelemetry.android.instrumentation:okhttp3-library")
    byteBuddy("io.opentelemetry.android.instrumentation:okhttp3-agent")

    // android.util.Log calls become OpenTelemetry log records
    implementation("io.opentelemetry.android.instrumentation:android-log-library")
    byteBuddy("io.opentelemetry.android.instrumentation:android-log-agent")

    // Only needed when minSdk is below 26.
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.5")
}
```

The BOM sets the versions of the agent and of every instrumentation module, so only the BOM lines carry a version. Add it to both `implementation` and `byteBuddy`: Gradle applies a platform to one configuration only, and without the second line the `-agent` artifacts fail to resolve.

The `plugins` block assumes Android Gradle Plugin 9, which compiles Kotlin itself. On AGP 8, also apply `org.jetbrains.kotlin.android`.

Instrumentation modules are found on the classpath and installed automatically when the agent starts. You don't register them in code.

### 2. Initialize the agent

Call `OpenTelemetryRumInitializer.initialize()` from your `Application.onCreate()`, as early as possible after `super.onCreate()`:

```kotlin
import android.app.Application
import android.util.Log
import io.opentelemetry.android.OpenTelemetryRum
import io.opentelemetry.android.agent.OpenTelemetryRumInitializer

class MyApplication : Application() {

    var otelRum: OpenTelemetryRum? = null
        private set

    override fun onCreate() {
        super.onCreate()
        otelRum = runCatching {
            OpenTelemetryRumInitializer.initialize(context = this) {
                httpExport {
                    // US region; EU: https://otlp-receiver.eu.sematext.com
                    baseUrl = "https://otlp-receiver.sematext.com"

                    // One token per Sematext App. Put the tokens in the per-signal
                    // blocks, not in baseHeaders: baseHeaders apply to every signal
                    // and override the per-signal headers.
                    spans {
                        headers = mapOf("X-API-TOKEN" to BuildConfig.SEMATEXT_TRACING_TOKEN)
                    }
                    metrics {
                        headers = mapOf("X-API-TOKEN" to BuildConfig.SEMATEXT_MONITORING_TOKEN)
                    }
                    logs {
                        headers = mapOf("X-API-TOKEN" to BuildConfig.SEMATEXT_LOGS_TOKEN)
                    }
                }
                resource {
                    put("deployment.environment", if (BuildConfig.DEBUG) "development" else "production")
                }
            }
        }.onFailure {
            Log.e("MyApplication", "OpenTelemetry initialization failed", it)
        }.getOrNull()
    }
}
```

Register the class in `AndroidManifest.xml` and make sure the app can reach the network:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:name=".MyApplication"
        ...>
    </application>
</manifest>
```

`initialize()` returns an `OpenTelemetryRum`. Its `openTelemetry` property is a regular OpenTelemetry Java API object, which you use for [manual instrumentation](#manual-instrumentation), metrics, and logs.

`deployment.environment` is optional. The [Service Map filters](/docs/service-map/filters/) use it to filter services by environment. Newer OpenTelemetry semantic conventions rename it to `deployment.environment.name`, which Sematext does not read yet, so set `deployment.environment`.

To ship only some signals, call `disableTracing()`, `disableMetrics()`, or `disableLogging()` inside the `initialize` block and leave out that signal's token. If you don't, the agent still exports the signal and the request is rejected for lack of a token.

### Tokens in a mobile app

Anything compiled into an APK can be extracted from it, so treat these tokens as public. A Sematext App token only allows writing data into that App, but anyone who extracts it can send data to your Apps. To limit exposure:

- Use dedicated Apps for the mobile app, separate from your backend services.
- Keep the tokens out of source control: pass them as Gradle properties (`-PsematextTracingToken=...`, or `~/.gradle/gradle.properties`), as in the example above.
- To rotate tokens without shipping a new release, fetch them from your backend at startup and supply them with `headerSupplier { ... }` inside `httpExport`. The supplier runs for every export request and applies to all signals, so return the right token for each request yourself, or proxy the traffic through your backend instead.

## HTTP client instrumentation

With the `okhttp3-library` and `okhttp3-agent` dependencies from step 1, every OkHttp client in the app is instrumented at build time, including the clients Retrofit, Coil, and other libraries create. Each request produces a client span with `http.request.method`, `url.full`, `http.response.status_code`, and `server.address`, and a W3C `traceparent` header is added to the outgoing request so the trace continues into your backend services.

For `HttpURLConnection`, use `httpurlconnection-library` and `httpurlconnection-agent` the same way.

To keep spans for some hosts only (for example, drop calls to a third-party analytics SDK), filter by host:

```kotlin
import io.opentelemetry.android.Incubating
import io.opentelemetry.android.agent.dsl.OpenTelemetryConfiguration

@OptIn(Incubating::class)
fun OpenTelemetryConfiguration.httpFilters() {
    instrumentations {
        httpTelemetry {
            shouldRecordSpanForHost { it != "analytics.example.net" }
        }
    }
}
```

Call `httpFilters()` from inside the `initialize` block. The filter drops spans only. HTTP client metrics and trace context propagation are unaffected.

Request and response body size metrics (`http.client.request.body.size`, `http.client.response.body.size`) are off by default.

## Manual Instrumentation

Get a tracer from the `OpenTelemetryRum` instance and wrap the work you want to time in a span:

```kotlin
import io.opentelemetry.api.trace.StatusCode

class CheckoutViewModel(app: Application) : AndroidViewModel(app) {

    private val tracer = (app as MyApplication).otelRum
        ?.openTelemetry
        ?.getTracer("com.example.checkout")

    fun placeOrder(cart: Cart) {
        val span = tracer?.spanBuilder("place-order")
            ?.setAttribute("cart.items", cart.items.size.toLong())
            ?.startSpan()
        try {
            span?.makeCurrent().use {
                orderRepository.submit(cart) // OkHttp calls made here become child spans
            }
        } catch (e: Exception) {
            span?.recordException(e)
            span?.setStatus(StatusCode.ERROR, e.message ?: "Order failed")
            throw e
        } finally {
            span?.end()
        }
    }
}
```

`makeCurrent()` makes the span the parent of anything started on the same thread inside the `use` block, including the instrumented HTTP calls. With coroutines, the current span does not follow the coroutine to other threads on its own. Add `coroutines-library` and `byteBuddy("io.opentelemetry.android.instrumentation:coroutines-agent")` to carry it across, or pass the span explicitly. The coroutines instrumentation needs Kotlin 2.3.

Name spans after the operation (`place-order`, `load-feed`), not after values that change per call, and keep user identifiers out of span names and attributes.

## Metrics

Metrics recorded through the OpenTelemetry Meter API go to the Monitoring App whose token you set in the `metrics { }` block.

```kotlin
import io.opentelemetry.api.common.AttributeKey
import io.opentelemetry.api.common.Attributes

val meter = otelRum?.openTelemetry?.getMeter("com.example.checkout")

val ordersPlaced = meter?.counterBuilder("checkout.orders")
    ?.setDescription("Orders placed")
    ?.setUnit("{order}")
    ?.build()

val paymentMethod = AttributeKey.stringKey("payment.method")

ordersPlaced?.add(1, Attributes.of(paymentMethod, "card"))
```

How the metrics look in Sematext:

- Metrics land in the `otel` measurement, one field per metric. Dots in the metric name become underscores, so `checkout.orders` shows up as `checkout_orders`.
- Data point attributes become tags (`payment.method` becomes the `payment_method` tag). From the resource, only `service.name` is kept, so device and OS attributes are not on metrics. Add an attribute to the data point when you need to split by it, and keep the number of distinct values small: a tag per user or per device ID multiplies the number of series.
- Histograms, such as `http.client.request.duration`, are stored as `.count`, `.sum`, `.min`, `.max`, and per-bucket `.bucket` fields.

## Logs

Logs go to the Logs App whose token you set in the `logs { }` block. They come from three places.

**Agent events.** Crashes, ANRs, slow and frozen frames, network changes, screen orientation changes, and session start and end are emitted as log records without any code. Each one is an OpenTelemetry event: its name is in the `eventName` field and its body is empty, so search by `eventName` rather than by message.

| `eventName` | Emitted on |
|---|---|
| `app.crash` | Uncaught exception. Carries `exception.type`, `exception.message`, and `exception.stacktrace`. |
| `device.anr` | Main thread blocked for 5 seconds or more |
| `app.jank` | Slow or frozen frames in the last polling period |
| `network.change` | Connectivity change (Wi-Fi, cellular, offline) |
| `device.screen_orientation` | Rotation between portrait and landscape |
| `session.start`, `session.end` | Session boundaries |

For example, `eventName:"app.crash"` lists crashes, and `eventName:"app.crash" AND resource.service.version:"2.4.0"` narrows them to one release.

**`android.util.Log` calls.** With the `android-log-library` and `android-log-agent` dependencies from step 1, `Log.v` through `Log.e` calls compiled into your app (not into third-party libraries) are also sent as log records. The tag goes into `android.log.tag`, and a `Throwable` passed to `Log.e` or `Log.w` adds the `exception.*` attributes. The calls still write to logcat as before.

!!! note
    Verbose and debug calls are shipped too. Strip them from release builds (for example with an R8 `-assumenosideeffects` rule for `android.util.Log`) or guard them with `BuildConfig.DEBUG` to avoid paying for debug output from every device.

**Structured log records.** To attach your own attributes, emit a record through the Logs API:

```kotlin
import io.opentelemetry.api.common.AttributeKey
import io.opentelemetry.api.common.Attributes
import io.opentelemetry.api.logs.Severity

val logger = otelRum?.openTelemetry?.logsBridge?.get("com.example.checkout")

logger?.logRecordBuilder()
    ?.setSeverity(Severity.WARN)
    ?.setBody("Payment retried")
    ?.setAllAttributes(Attributes.of(AttributeKey.longKey("payment.attempt"), 2L))
    ?.emit()
```

Log records emitted while a span is current carry its `traceId` and `spanId`, which link the log line to the trace in Sematext.

How the logs look in Sematext:

- The record body is the `message` field, and log record attributes are top-level fields.
- Resource attributes are prefixed with `resource.`, for example `resource.service.name` and `resource.device.model.identifier`.
- Severity is in two fields. `severityNumber` is the OpenTelemetry severity number, and `severity` is its name: `trace`, `debug`, `info`, `warn`, `error`, or `fatal`. The `android.util.Log` bridge sets only the number, and Sematext fills in `severity` from it, so `severity:error` finds `Log.e` calls. A severity text you set yourself with `setSeverityText()` is kept as is. The agent's events (crashes, ANRs, and the rest of the table above) carry no severity at all: find them by `eventName`.
- An event's name is in `eventName`. Log records that are not events, such as `android.util.Log` calls, have no `eventName`.

## Configuration Options

All options go inside the `initialize { }` block.

### Sessions

The agent groups telemetry into sessions and adds `session.id` to every span and log record. A session ends after 15 minutes in the background or after 4 hours, whichever comes first. To change that:

```kotlin
import kotlin.time.Duration.Companion.days
import kotlin.time.Duration.Companion.minutes

session {
    backgroundInactivityTimeout = 5.minutes
    maxLifetime = 1.days
}
```

### Offline buffering

Disk buffering is on by default: telemetry is written to the app's cache directory and exported every 10 seconds, so data recorded while the device is offline is sent when it reconnects. The cache is capped at 10 MB. To change the cap or the export period:

```kotlin
import kotlin.time.Duration.Companion.seconds

diskBuffering {
    maxCacheSize = 10 * 1024 * 1024
    exportPeriod = 30.seconds
}
```

### Sampling

By default every trace is kept. To keep a fraction of sessions, with all the traces of a kept session together, add `implementation("io.opentelemetry.android:core")` (the sampler class is not exposed through `android-agent`) and configure the sampler:

```kotlin
import io.opentelemetry.android.Incubating
import io.opentelemetry.android.SessionIdRatioBasedSampler
import io.opentelemetry.android.agent.dsl.OpenTelemetryConfiguration

@OptIn(Incubating::class)
fun OpenTelemetryConfiguration.sampleSessions() {
    sampler {
        trace { sessionProvider -> SessionIdRatioBasedSampler(0.1, sessionProvider) }
    }
}
```

The sampler applies to traces only. Logs and metrics are always sent.

### Instrumentations

Turn individual instrumentations off in the `instrumentations` block:

```kotlin
instrumentations {
    fragment { enabled(false) }
    screenOrientation { enabled(false) }
}
```

### Compression

Export requests are gzip-compressed by default, which the managed OTLP endpoint accepts.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| No data in any App | Token-region mismatch, or the app has no `INTERNET` permission. Initialization errors go to logcat under the tag you log them with in `onFailure`. |
| Traces arrive but logs or metrics don't | That signal's token is missing, or the token is in `baseHeaders` and overrides the per-signal header. Each signal needs the token of its own App type: a Tracing App token does not authenticate logs. |
| No HTTP spans | The Byte Buddy plugin is not applied in the app module, or the `byteBuddy(...)` dependency is missing. Check that the plugin runs during the build. |
| HTTP spans are not connected to your backend traces | The backend does not read the W3C `traceparent` header, or a proxy in between strips it. |
| Data from the emulator does not show up | The emulator has no network connection, or its clock is far off. Sematext places data by its timestamp. |

To check the setup, enable `adb logcat` for the app, trigger a few screens and network calls, and look for the service in the [Traces Explorer](/docs/tracing/reports/explorer/) within a minute. With disk buffering on, data appears after the next 10-second export period.

## Next Steps

- [Managed OTLP endpoint](/docs/guide/managed-otlp-endpoint/)
- [Explore Traces](/docs/tracing/reports/explorer/)
- [Set Up Alerts](/docs/tracing/alerts/creating-alerts/)
- [iOS/Swift SDK](/docs/tracing/sdks/ios-swift/)
- [Other SDK Languages](/docs/tracing/sdks/)

## Related Documentation

- [OpenTelemetry Android](https://github.com/open-telemetry/opentelemetry-android) — agent source, instrumentation modules, and the demo app
- [OpenTelemetry Android documentation](https://opentelemetry.io/docs/platforms/android/)
- [OpenTelemetry Java API](https://opentelemetry.io/docs/languages/java/api/)
