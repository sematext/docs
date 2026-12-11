title: Setup OpenTelemetry with Sematext Cloud for Metrics, Logs, and Traces
description: Complete guide for integrating OpenTelemetry metrics, logs, and traces with Sematext Cloud. Learn how to set up the Sematext Agent as an OpenTelemetry collector, or ship directly to the managed OTLP endpoint, configure SDK-specific instrumentation for Java, Python, .NET, Node.js, Go, PHP, Ruby, browser JavaScript, Android, and iOS applications, and explore built-in dashboards, visualizations, and alert rules.

OpenTelemetry is an observability framework that helps you collect data from your applications and servers. It can gather logs, metrics, and traces in one place. Sematext Cloud works with OpenTelemetry to store and display this data.

This page explains how to get your application's metrics, logs, and traces by using OpenTelemetry and [Sematext Agent](/docs/agents/sematext-agent) to ship these signals to Sematext Cloud. With support for [OpenTelemetry Tracing](/docs/tracing/), you can collect metrics, logs, and traces in a single platform, making it easy to correlate data across your applications. This unified view helps you monitor performance, troubleshoot issues, detect anomalies, and connect telemetry to [events](/docs/events) such as deployments or restarts. [Connected Apps](/docs/guide/connected-apps) link your Tracing, Logs, and Monitoring Apps so you can move between a service's traces, logs, and metrics for faster root-cause investigation.

!!! tip "Already using OpenTelemetry? Migrate by changing the endpoint"
    Sematext runs [managed OTLP endpoints](/docs/guide/managed-otlp-endpoint/) in the US and EU regions that accept traces, metrics, and logs over OTLP (HTTP or gRPC). If your applications are already instrumented with OpenTelemetry, whether they ship to another vendor, to Jaeger, or to your own Collector, you can move to Sematext Cloud without touching your instrumentation code: point `OTEL_EXPORTER_OTLP_ENDPOINT` at the Sematext endpoint and add your App token as a header. No local agent is required. See the [tracing migration guides](/docs/tracing/migration/) for vendor-specific steps.

    The Sematext Agent flow described on this page additionally enables eBPF metrics, Network Map, and infrastructure monitoring on top of OTel shipping. You can mix both flows across services; pick whichever fits each part of your setup.

## Why use OpenTelemetry with Sematext Cloud?

With OpenTelemetry Traces, Logs and Metrics in Sematext Cloud, you can:

- Monitor your **applications as first-class entities**, not just the infrastructure they run on
- Track **application-level performance** such as request rates, latency, errors, and custom business metrics
- **Alert on application behavior**, not just resource usage
- **Follow requests across services** with [distributed traces](/docs/tracing/), and see where time is spent and where errors originate
- **Correlate logs, metrics, and traces** to quickly understand what happened and why, using `service.name` as the common key
- **Troubleshoot with AI**: the [Sematext Cloud MCP Server](/docs/mcp/) lets AI agents query the same traces, logs, metrics, and events by service
- Connect telemetry with **events** like deployments or restarts to spot regressions faster

## service.name: The Key to Troubleshooting

`service.name` is the [OpenTelemetry resource attribute](https://opentelemetry.io/docs/specs/semconv/resource/service/) that identifies the service that produced a span, a log record, or a metric. In Sematext Cloud it is the linchpin that ties everything about a service together:

- **In the UI**, clicking a span's **Service Name** in the [Traces Explorer](/docs/tracing/reports/explorer/) takes you to that service's other traces, its logs for the same time window, its Service Monitoring details, and its recent deployments.
- **With AI**, an agent connected through the [Sematext Cloud MCP Server](/docs/mcp/) uses `service.name` to find a service's traces, logs, metrics, and deployment events in one pass, for example when asked "what changed before checkout got slow?".

Both only work when every service reports the **same** `service.name` in its traces, logs, and metrics, and in the [deployment events](/docs/events/correlation/#use-a-consistent-servicename) you send. Set it once per service, for example with the `OTEL_SERVICE_NAME` environment variable, and never leave the SDK default (`unknown_service`), which merges all unnamed services into one. See [OpenTelemetry Traces](/docs/integration/opentelemetry-traces/#servicename-one-name-every-signal) for details.

Below, you’ll find step-by-step instructions for setting up OpenTelemetry and configuring your applications to ship traces, logs, and metrics.
 
## Install Sematext Agent

- Create a [Tracing App](/docs/tracing/create-tracing-app/), or an OpenTelemetry Logs or Monitoring [App](/docs/guide/app-guide). This will let you install the agent and control access to your traces, logs, and monitoring data.
- Set up trace, log, and metrics exporting in your application. Follow the SDK-specific instructions provided in the UI. Choose your language and integrate OpenTelemetry into your code.
- Install the [Sematext Agent](/docs/agents/sematext-agent/releasenotes) using the instructions shown in the App creation flow. The Agent acts as an OpenTelemetry Collector and ships all observability signals collected by the OpenTelemetry SDKs to Sematext.

Sematext Cloud accepts OpenTelemetry data from any language that has an OpenTelemetry SDK, because all of them export over OTLP. **After you create an App**, the setup flow shows step-by-step examples for `Java`, `Python`, `.NET`, `Node.js`, and `React`, and links to SDK guides for [Go](/docs/tracing/sdks/go/), [PHP](/docs/tracing/sdks/php/), [Ruby](/docs/tracing/sdks/ruby/), [browser JavaScript](/docs/tracing/sdks/javascript-browser/), [Android](/docs/tracing/sdks/android/), and [iOS/Swift](/docs/tracing/sdks/ios-swift/). See the [OpenTelemetry SDK guides](/docs/tracing/sdks/) for all of them. Maturity of the OpenTelemetry logs SDK varies by language (Ruby, for example, has no stable logs SDK yet), so the UI notes where a language needs manual log instrumentation.

After completing the SDK-specific setup, traces, logs, and metrics will begin flowing into your Apps. The following pages describe the available OpenTelemetry signals in Sematext Cloud:

- [Traces](/docs/integration/opentelemetry-traces): sending spans, pivoting from a span to the service's logs, metrics, and deployments, and connecting traces with logs. For the tracing UI, see the [Tracing Overview](/docs/tracing/reports/overview/), [Traces Explorer](/docs/tracing/reports/explorer/), and [Trace Details](/docs/tracing/reports/trace-details/), plus [trace alerts](/docs/tracing/alerts/creating-alerts/) and [sampling](/docs/tracing/sampling/).
- [Metrics](/docs/integration/opentelemetry-monitoring): built-in dashboards, visualizations, and alert rules.
- [Logs](/docs/integration/opentelemetry-logs): log shipping, fields, and alert rules.
