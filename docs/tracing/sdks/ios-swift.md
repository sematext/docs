title: iOS/Swift OpenTelemetry SDK for Sematext Tracing
description: Complete guide to instrumenting iOS applications with OpenTelemetry for Sematext Tracing

## iOS/Swift OpenTelemetry SDK

This guide covers how to instrument iOS applications with [OpenTelemetry Swift](https://github.com/open-telemetry/opentelemetry-swift) and send traces to Sematext Tracing. The examples target OpenTelemetry Swift **3.0.0**.

## Instrumentation Approach

iOS has no auto-instrumentation agent, but OpenTelemetry Swift ships instrumentation libraries you turn on in code:

- **URLSession instrumentation**: creates a client span for every `URLSession` request, including requests made by libraries built on `URLSession` such as Alamofire, and propagates trace context to your backend
- **Resource extension**: adds app, device and OS attributes (`service.name`, `service.version`, `device.model.identifier`, `os.version`, `app.installation.id` and more) to every span
- **Manual spans**: for screens, user interactions and business logic, you create spans yourself with the OpenTelemetry API

## Prerequisites

- A Sematext Tracing App ([create one here](/docs/tracing/create-tracing-app/)) and its token
- iOS 15.0+ / macOS 12.0+ / tvOS 15.0+ / watchOS 8.0+ / visionOS 1.0+
- Xcode 26 or later (Swift 6.2 toolchain)

## Installation

OpenTelemetry Swift is distributed through Swift Package Manager. Release 3.0.0 publishes no CocoaPods specs.

### Xcode project

1. In Xcode, select **File > Add Package Dependencies**
2. Enter the package URL: `https://github.com/open-telemetry/opentelemetry-swift`
3. Set **Dependency Rule** to **Up to Next Major Version** from `3.0.0`
4. Add these products to your app target:
    - `OpenTelemetryApi`
    - `OpenTelemetrySdk`
    - `OpenTelemetryProtocolExporterHTTP`
    - `URLSessionInstrumentation`
    - `ResourceExtension`

### Package.swift

```swift
dependencies: [
    .package(url: "https://github.com/open-telemetry/opentelemetry-swift.git", from: "3.0.0")
],
targets: [
    .target(
        name: "MyApp",
        dependencies: [
            .product(name: "OpenTelemetryApi", package: "opentelemetry-swift"),
            .product(name: "OpenTelemetrySdk", package: "opentelemetry-swift"),
            .product(name: "OpenTelemetryProtocolExporterHTTP", package: "opentelemetry-swift"),
            .product(name: "URLSessionInstrumentation", package: "opentelemetry-swift"),
            .product(name: "ResourceExtension", package: "opentelemetry-swift")
        ]
    )
]
```

!!! note "Package traits"
    Since 3.0.0, integrations that need a third-party package (the gRPC exporter, the swift-log and swift-distributed-tracing bridges, crash reporting) are behind [package traits](https://github.com/open-telemetry/opentelemetry-swift#package-traits) that are off by default. The products above need no trait. If you add one that does and the build fails with "no such module", enable the trait the error names.

!!! note "Upgrading from 2.x"
    In 2.x the API and SDK products came from the separate `opentelemetry-swift-core` package. In 3.0.0 they are back in `opentelemetry-swift`. Remove the `opentelemetry-swift-core` dependency and take every product from `opentelemetry-swift`.

## Basic Configuration

### 1. Initialize OpenTelemetry in Your App

Create a tracing configuration class:

```swift
import Foundation
import UIKit
import OpenTelemetryApi
import OpenTelemetrySdk
import OpenTelemetryProtocolExporterHttp
import ResourceExtension
import URLSessionInstrumentation

final class TracingConfiguration: @unchecked Sendable {
    static let shared = TracingConfiguration()

    // US region. For EU use https://otlp-receiver.eu.sematext.com/v1/traces
    static let tracesEndpoint = URL(string: "https://otlp-receiver.sematext.com/v1/traces")!
    static let token = "<YOUR_TRACING_APP_TOKEN>"

    let tracer: Tracer
    let tracerProvider: TracerProviderSdk
    private let urlSessionInstrumentation: URLSessionInstrumentation

    private init() {
        // DefaultResources adds service.name and service.version from the app bundle,
        // plus device.*, os.* and app.installation.id. Attributes passed to
        // merging(other:) override the defaults.
        let resource = DefaultResources().get().merging(other: Resource(attributes: [
            SemanticConventions.Service.name.rawValue: .string("my-ios-app"),
            SemanticConventions.Deployment.environmentName.rawValue: .string(Self.environment)
        ]))

        let exporter = OtlpHttpTraceExporter(
            endpoint: Self.tracesEndpoint,
            config: OtlpConfiguration(headers: [("Authorization", "Bearer \(Self.token)")])
        )

        tracerProvider = TracerProviderBuilder()
            .add(spanProcessor: BatchSpanProcessor(spanExporter: exporter, scheduleDelay: 5))
            .with(resource: resource)
            .with(sampler: Self.sampler(rate: Self.defaultSamplingRate))
            .build()

        OpenTelemetry.registerTracerProvider(tracerProvider: tracerProvider)

        tracer = tracerProvider.get(
            instrumentationName: "my-ios-app",
            instrumentationVersion: Self.appVersion
        )

        // Create after the tracer provider is registered. Skip the exporter's own
        // requests, otherwise every export produces a span that triggers another export.
        urlSessionInstrumentation = URLSessionInstrumentation(
            configuration: URLSessionInstrumentationConfiguration(
                shouldInstrument: { request in
                    request.url?.host != TracingConfiguration.tracesEndpoint.host
                },
                semanticConvention: .stable
            )
        )

        // Export buffered spans before iOS suspends the app.
        NotificationCenter.default.addObserver(
            forName: UIApplication.didEnterBackgroundNotification,
            object: nil,
            queue: nil
        ) { _ in
            TracingConfiguration.shared.tracerProvider.forceFlush(timeout: 2)
        }
    }

    static func sampler(rate: Double) -> Sampler {
        Samplers.parentBased(root: Samplers.traceIdRatio(ratio: rate))
    }

    static var defaultSamplingRate: Double {
        #if DEBUG
        return 1.0   // Sample everything in debug builds
        #else
        return 0.1   // Sample 10% in production
        #endif
    }

    private static var environment: String {
        #if DEBUG
        return "development"
        #else
        return "production"
        #endif
    }

    private static var appVersion: String {
        Bundle.main.infoDictionary?["CFBundleShortVersionString"] as? String ?? "1.0.0"
    }
}
```

The module is imported as `OpenTelemetryProtocolExporterHttp`, while the product you add in Xcode is named `OpenTelemetryProtocolExporterHTTP`.

!!! note "The token ships with your app"
    The token is compiled into the app binary, so anyone who extracts it can send data to this Tracing App. Use a Tracing App dedicated to your mobile clients.

### 2. Initialize at App Launch

Initialize tracing before the app makes its first network request, so `URLSession` calls made during launch are captured.

**UIKit Apps:**
```swift
import UIKit

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {
        _ = TracingConfiguration.shared
        return true
    }
}
```

**SwiftUI Apps:**
```swift
import SwiftUI

@main
struct MyApp: App {
    init() {
        _ = TracingConfiguration.shared
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

## Network Requests

With `URLSessionInstrumentation` enabled, every `URLSession` request gets a client span with the stable HTTP attributes (`http.request.method`, `url.full`, `server.address`, `server.port`, `http.response.status_code`, `error.type`), and a `traceparent` header is added to the request so the trace continues in your backend services. No per-request code is needed:

```swift
let (data, _) = try await URLSession.shared.data(from: url)
```

Use the configuration callbacks to filter or enrich these spans:

```swift
URLSessionInstrumentationConfiguration(
    // Only trace calls to your own API
    shouldInstrument: { request in
        request.url?.host == "api.example.com"
    },
    // Only send trace context headers to hosts you control
    shouldInjectTracingHeaders: { request in
        request.url?.host == "api.example.com"
    },
    semanticConvention: .stable
)
```

`URLSessionInstrumentation` examines every loaded class at startup to find session delegates. In large apps this can add hundreds of milliseconds to launch. If you know your delegate classes, pass them as `delegateClassesToInstrument` to skip the search. See the [URLSession instrumentation README](https://github.com/open-telemetry/opentelemetry-swift/tree/main/Sources/Instrumentation/URLSession).

For a network client that does not use `URLSession`, create the client span yourself with the same attributes:

```swift
import Foundation
import OpenTelemetryApi

func traceRequest(method: String, url: URL, send: () async throws -> Int) async throws {
    let span = TracingConfiguration.shared.tracer
        .spanBuilder(spanName: method)  // HTTP client spans are named after the method
        .setSpanKind(spanKind: .client)
        .startSpan()
    defer { span.end() }

    span.setAttribute(key: SemanticConventions.Http.requestMethod, value: method)
    span.setAttribute(key: SemanticConventions.Url.full, value: url.absoluteString)
    span.setAttribute(key: SemanticConventions.Server.address, value: url.host ?? "")
    span.setAttribute(key: SemanticConventions.Server.port, value: url.port ?? (url.scheme == "http" ? 80 : 443))

    do {
        let statusCode = try await send()
        span.setAttribute(key: SemanticConventions.Http.responseStatusCode, value: statusCode)
        if statusCode >= 400 {
            span.setAttribute(key: SemanticConventions.Error.type, value: String(statusCode))
            span.status = .error(description: "HTTP \(statusCode)")
        }
    } catch {
        span.setAttribute(key: SemanticConventions.Error.type, value: String(describing: type(of: error)))
        span.recordException(error)
        span.status = .error(description: error.localizedDescription)
        throw error
    }
}
```

## Manual Instrumentation

Create spans yourself for the operations the instrumentation libraries do not cover:

- **Screens** (view lifecycle, SwiftUI views)
- **User interactions** (button taps, gestures, form submissions)
- **Database operations** (Core Data, SQLite, Realm)
- **Business logic** (data processing, workflows)
- **Background tasks** (notifications, data sync, uploads)

### View Controller Lifecycle Tracing

```swift
import UIKit
import OpenTelemetryApi

class MainViewController: UIViewController {
    private var viewSpan: Span?

    override func viewDidLoad() {
        super.viewDidLoad()

        let span = TracingConfiguration.shared.tracer
            .spanBuilder(spanName: "MainViewController.viewDidLoad")
            .startSpan()
        defer { span.end() }

        span.setAttribute(key: SemanticConventions.App.screenName, value: "main")

        // Your initialization code
    }

    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)

        viewSpan = TracingConfiguration.shared.tracer
            .spanBuilder(spanName: "MainViewController.active")
            .startSpan()
        viewSpan?.setAttribute(key: SemanticConventions.App.screenName, value: "main")
    }

    override func viewWillDisappear(_ animated: Bool) {
        super.viewWillDisappear(animated)

        viewSpan?.end()
        viewSpan = nil
    }
}
```

### SwiftUI View Tracing

`withActiveSpan` makes the span the parent of spans created inside the closure, including the `URLSession` spans for requests made there, and ends it when the closure returns.

```swift
import SwiftUI
import OpenTelemetryApi

struct ContentView: View {
    @State private var isLoading = false

    var body: some View {
        VStack {
            Button("Fetch Data") {
                Task { await fetchData() }
            }

            if isLoading {
                ProgressView()
            }
        }
        .onAppear {
            trackScreenView("content")
        }
    }

    private func trackScreenView(_ screenName: String) {
        let span = TracingConfiguration.shared.tracer
            .spanBuilder(spanName: "screen-view")
            .startSpan()
        span.setAttribute(key: SemanticConventions.App.screenName, value: screenName)
        span.end()
    }

    private func fetchData() async {
        isLoading = true
        defer { isLoading = false }

        let builder = TracingConfiguration.shared.tracer.spanBuilder(spanName: "fetch-data")
        await builder.withActiveSpan { span in
            do {
                let url = URL(string: "https://api.example.com/items")!
                _ = try await URLSession.shared.data(from: url)  // child span, created automatically
            } catch {
                span.setAttribute(key: SemanticConventions.Error.type, value: String(describing: type(of: error)))
                span.status = .error(description: error.localizedDescription)
            }
        }
    }
}
```

### User Interaction Tracing

```swift
import OpenTelemetryApi

enum UserInteractionTracker {

    static func trackButtonTap(_ buttonName: String, attributes: [String: AttributeValue] = [:]) {
        let span = TracingConfiguration.shared.tracer
            .spanBuilder(spanName: "button-tap")
            .startSpan()

        span.setAttribute(key: SemanticConventions.App.widgetName, value: buttonName)
        span.setAttributes(attributes)
        span.end()
    }

    static func trackGesture(_ gestureType: String, onScreen screenName: String) {
        let span = TracingConfiguration.shared.tracer
            .spanBuilder(spanName: "gesture")
            .startSpan()

        span.setAttribute(key: "gesture.type", value: gestureType)
        span.setAttribute(key: SemanticConventions.App.screenName, value: screenName)
        span.end()
    }
}

// Usage in SwiftUI
Button("Submit") {
    UserInteractionTracker.trackButtonTap("submit", attributes: [
        "form": .string("login"),
        "method": .string("email")
    ])
    // Perform action
}

// Usage in UIKit
@IBAction func submitTapped(_ sender: UIButton) {
    UserInteractionTracker.trackButtonTap("submit")
    // Perform action
}
```

## Sending Traces to Sematext

iOS apps ship spans straight to the Sematext [managed OTLP endpoint](/docs/guide/managed-otlp-endpoint/) over HTTPS. Authenticate with your Tracing App token, sent as `Authorization: Bearer <token>` (as in the configuration above) or as `X-API-Token: <token>`, and pick the endpoint for your account region:

| Region | HTTP endpoint |
|---|---|
| US | `https://otlp-receiver.sematext.com/v1/traces` |
| EU | `https://otlp-receiver.eu.sematext.com/v1/traces` |

!!! warning "Region matters"
    Tokens are region-bound. A US-region token sent to the EU endpoint (or vice versa) is rejected, and the exporter drops the batch, so no traces appear in your App. Match the endpoint to the region of the Sematext Cloud account that owns your App.

## Performance Considerations

### Sampling

The configuration above uses a parent-based ratio sampler: 100% in debug builds, 10% in release builds. Spans with a sampled parent are always kept, so a trace is never cut in half.

### Battery and App State

`TracerProviderSdk.updateActiveSampler` changes the sampling rate at runtime, so you can trace less when the battery is low or the app is in the background:

```swift
import UIKit
import OpenTelemetrySdk

enum AdaptiveTracing {

    static func setSamplingRate(_ rate: Double) {
        TracingConfiguration.shared.tracerProvider
            .updateActiveSampler(TracingConfiguration.sampler(rate: rate))
    }

    static func updateTracingBasedOnBatteryState() {
        UIDevice.current.isBatteryMonitoringEnabled = true

        switch UIDevice.current.batteryState {
        case .unplugged, .unknown:
            // Low battery: reduce tracing
            setSamplingRate(UIDevice.current.batteryLevel < 0.2 ? 0.01 : 0.1)
        case .charging, .full:
            setSamplingRate(0.5)
        @unknown default:
            setSamplingRate(0.1)
        }
    }

    static func updateTracingForAppState() {
        NotificationCenter.default.addObserver(
            forName: UIApplication.didEnterBackgroundNotification,
            object: nil,
            queue: .main
        ) { _ in
            setSamplingRate(0.01)
        }

        NotificationCenter.default.addObserver(
            forName: UIApplication.willEnterForegroundNotification,
            object: nil,
            queue: .main
        ) { _ in
            setSamplingRate(TracingConfiguration.defaultSamplingRate)
        }
    }
}
```

## Best Practices

### Privacy and Security

```swift
import CryptoKit
import Foundation
import OpenTelemetryApi

extension Span {
    /// Add a user identifier without exposing the raw ID
    func setHashedUserId(_ userId: String) {
        let digest = SHA256.hash(data: Data(userId.utf8))
        let hashed = digest.map { String(format: "%02x", $0) }.joined()
        setAttribute(key: SemanticConventions.User.hash, value: hashed)
    }

    /// Record a URL without query parameters, which often carry tokens or personal data
    func setSanitizedURL(_ url: URL) {
        var components = URLComponents(url: url, resolvingAgainstBaseURL: false)
        components?.query = nil
        components?.fragment = nil

        if let sanitizedURL = components?.url {
            setAttribute(key: SemanticConventions.Url.full, value: sanitizedURL.absoluteString)
        }
    }
}
```

For `URLSession` spans, call the same `setSanitizedURL` helper from the `createdRequest` callback of `URLSessionInstrumentationConfiguration`.

### Device and App Attributes

`DefaultResources()` from the `ResourceExtension` product already adds device and OS attributes to every span, including `device.model.identifier`, `device.id`, `app.installation.id`, `os.name`, `os.version` and `os.type`. You do not need to set them on each span. Add your own resource attributes in the `merging(other:)` call of the configuration.

### Error Handling

```swift
import OpenTelemetryApi

extension Span {
    func recordError(_ error: Error, file: String = #fileID, line: Int = #line) {
        recordException(error)
        status = .error(description: error.localizedDescription)
        setAttribute(key: SemanticConventions.Error.type, value: String(describing: type(of: error)))
        setAttribute(key: SemanticConventions.Code.filePath, value: file)
        setAttribute(key: SemanticConventions.Code.lineNumber, value: line)
    }
}
```

## Troubleshooting

### Common Issues

No Traces Appearing:

- Confirm the OTLP endpoint region matches your account (US vs EU)
- Verify the auth header carries a valid Tracing App token
- Make sure `TracingConfiguration.shared` is initialized at launch
- Spans are exported in batches every 5 seconds and when the app goes to the background. A span that is never ended is never exported.
- In debug builds, enable SDK debug output (below) and look for export errors

Spans Missing for Network Requests:

- Create `TracingConfiguration` before the first request. Requests started earlier are not traced.
- Check that `shouldInstrument` does not filter out the host

High Battery Usage:

- Reduce the sampling rate
- Increase the batch `scheduleDelay`
- Lower the sampling rate on low battery or in the background (see [Battery and App State](#battery-and-app-state))

Memory Issues:

- Ensure spans are ended
- Reduce `maxQueueSize` on the `BatchSpanProcessor`

### Debug Logging

The SDK prints export errors and other diagnostics to the console when debug output is on:

```swift
#if DEBUG
OpenTelemetry.setDebugEnabled(true)
#endif
```

### Testing Traces

Use `InMemoryExporter` (product `InMemoryExporter`) to assert on finished spans in unit tests:

```swift
import XCTest
import OpenTelemetryApi
import OpenTelemetrySdk
import InMemoryExporter

final class TracingTests: XCTestCase {

    func testButtonTapSpan() {
        let exporter = InMemoryExporter()
        let provider = TracerProviderBuilder()
            .add(spanProcessor: SimpleSpanProcessor(spanExporter: exporter))
            .build()
        let tracer = provider.get(instrumentationName: "test")

        let span = tracer.spanBuilder(spanName: "button-tap").startSpan()
        span.setAttribute(key: SemanticConventions.App.widgetName, value: "submit")
        span.end()

        let spans = exporter.getFinishedSpanItems()
        XCTAssertEqual(spans.count, 1)
        XCTAssertEqual(spans.first?.name, "button-tap")
        XCTAssertEqual(spans.first?.attributes["app.widget.name"], .string("submit"))
    }
}
```

## Next Steps

- [Managed OTLP Endpoint](/docs/guide/managed-otlp-endpoint/)
- [Set up alerts](/docs/tracing/alerts/creating-alerts/)
- [Explore traces](/docs/tracing/reports/explorer/)
- [Android SDK](/docs/tracing/sdks/android/)

## Related Documentation

- [OpenTelemetry Swift](https://github.com/open-telemetry/opentelemetry-swift)
- [OpenTelemetry Swift iOS example app](https://github.com/open-telemetry/opentelemetry-swift/tree/main/Examples/HackerNewsDemo)
- [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/specs/semconv/)
- [Apple Developer Documentation](https://developer.apple.com/documentation/)
