title: OpenTelemetry Traces
description: Send OpenTelemetry traces to Sematext Cloud and use the service.name resource attribute to move from a single span to the same service's logs, metrics, deployments, Service Map, and Network Map.

OpenTelemetry traces show how a single request moves through your system: which services it touched, how long each step took, and where it failed. Sematext [Tracing](/docs/tracing/) is OpenTelemetry native. Any OpenTelemetry SDK, zero-code agent, or Collector that exports OTLP can send traces to it, with no Sematext-specific instrumentation.

This page covers what you need to know about OpenTelemetry traces in Sematext Cloud, and above all how one attribute, `service.name`, connects a trace to everything else Sematext knows about the service that produced it.

## Send Traces to Sematext

There are two ways to ship OpenTelemetry traces:

- **[Managed OTLP endpoint](/docs/guide/managed-otlp-endpoint/)**: your application exports OTLP straight to Sematext. Nothing to install, the fastest way to get started.
- **[Sematext Agent](/docs/agents/sematext-agent/opentelemetry/)**: your application exports OTLP to a local agent, which forwards the spans. The agent also collects infrastructure metrics, eBPF metrics, and powers the [Network Map](/docs/network-map/), which gives the pivots described below more data to land on.

To get started:

1. [Create a Tracing App](/docs/tracing/create-tracing-app/). The wizard gives you the App token and the OTLP endpoint.
2. Instrument your application with the [OpenTelemetry SDK](/docs/tracing/sdks/) for your language, or with zero-code instrumentation. Working examples for each language are in the [sematext-otel-onboarding](https://github.com/sematext/sematext-otel-onboarding) repository.
3. Set `service.name` for every service. See [Set service.name](#set-servicename).

Coming from another tracing tool? See [Migration](/docs/tracing/migration/) for Jaeger, Zipkin, Datadog, New Relic, and Dynatrace.

## What Every Span Carries

OpenTelemetry SDKs attach [resource attributes](https://opentelemetry.io/docs/concepts/resources/) to every span they export. Sematext stores them as tags, with no extra configuration. The most useful ones are:

| Attribute | What it tells you |
|:--|:--|
| `service.name` | Which service produced the span. The key to cross-signal correlation, see below. |
| `service.version` | The version of the service. Compare latency and errors before and after a release. |
| `service.namespace` | A group of related services, such as a team or a product. |
| `deployment.environment.name` | Where the service runs: `production`, `staging`, and so on. |
| `os.host` | The host the span came from. OpenTelemetry's `host.name` is treated as the same tag. |
| `k8s.namespace.name`, `k8s.pod.name`, `container.id` | Where the service runs on Kubernetes or in a container. |
| `trace.id`, `span.id` | Identifiers of the trace and the span. Logs that carry them link back to the request. |

See [Common Schema](/docs/tags/common-schema/#traces-tags) for how these tags are used across Sematext.

## service.name: One Name, Every Signal

A trace tells you *that* a request was slow and *where* in the call chain the time went. It rarely tells you *why*. The why is usually somewhere else: in the service's logs, in a deployment that went out ten minutes ago, in a pod that is out of memory, in a downstream dependency that started timing out. Getting from the span to that evidence quickly is what shortens an incident.

`service.name` is what makes that jump possible. It is a required [OpenTelemetry resource attribute](https://opentelemetry.io/docs/specs/semconv/resource/service/), so every span, log record, and metric from an OpenTelemetry SDK already carries it. When a service reports the **same** `service.name` in all of its telemetry, Sematext can treat its traces, logs, metrics, deployments, and Service Monitoring data as one service instead of five unrelated streams.

### Pivot from a Span

Open any trace in the [Traces Explorer](/docs/tracing/reports/explorer/), then click a span to open its details flyout. **Service Name** is shown at the top of the flyout. Click it to open a menu of everything Sematext knows about that service:

![Service Name menu in the span details flyout](/docs/images/integrations/otel-traces-service-name-menu.png)

| Menu item | Where it takes you | Why you'd use it |
|:--|:--|:--|
| **Copy** | Copies the service name. | Paste it into a log search, an alert rule, or an incident ticket. |
| **See Service Details** | The service's page in [Service Monitoring](/docs/service-monitoring/services/service-page/), for the time around the span. | Request rate, error rate, and latency for the whole service, its endpoints, callers and dependencies, open alerts, recent **Changes & deploys**, running instances, owners, and the **Logs Apps** that hold the service's logs. One click from a single slow span to "is the whole service unhealthy, and what changed?". |
| **See in Trace Explorer** | The [Traces Explorer](/docs/tracing/reports/explorer/), filtered to `service.name`. | Is this span an outlier, or are all of this service's requests slow right now? |
| **See in Logs** | The Logs App that holds the service's logs, filtered to the service's pods or hosts, for the same time range. If several Logs Apps hold them, pick one from the submenu. | Read what the service was logging while the slow or failing request ran, without rebuilding the filter by hand. |
| **See in Service Map** | The [Service Map](/docs/service-map/), focused on the service. | Who calls this service and what does it call? Which edge is red? |
| **See on Network Map** | The [Network Map](/docs/network-map/), focused on the service. | Network-level traffic between the service and its peers, including connections that are not instrumented with OpenTelemetry. |

**See Service Details** and **See in Logs** rely on Service Monitoring, which requires an Infra App with the [Sematext Agent](/docs/agents/sematext-agent/), to know where the service runs. If either menu item is disabled, its subtext says why, for example no Infra App with an agent, no service with that name in Service Monitoring, or no Logs App that holds the service's logs. If the same service name runs in several Kubernetes namespaces, **See Service Details** lists each namespace so you can pick the right one.

The recording below goes from the Traces Explorer to a `checkout-api` span, opens the **Service Name** menu, and picks **See in Logs** to land on that service's logs for the same time window.

![From a span to the service's logs with See in Logs](/docs/images/integrations/otel-traces-service-name-pivot.gif)

The span's other attributes work the same way. In the **Attributes** tab, click the `os.host` value to go to that host's **Metrics**, **Logs**, **Processes**, and **Events**: if the slow span ran on a host with a full disk or a CPU-hungry neighbour, you see it right away.

### What This Means During an Incident

Here's how it plays out when an alert fires because `checkout` p95 latency doubled:

1. **Engineers** open a slow trace and find the span where the time went. **See in Trace Explorer** shows whether every `checkout` request is slow or just a handful.
2. **SREs and on-call** click **See Service Details**. The error rate jumped at 14:02 and **Changes & deploys** shows `checkout` 2.4.1 deployed at 14:00. That's your lead, found without leaving the service.
3. Back in the span flyout, **See in Logs** opens `checkout`'s logs for the same time window, already filtered to its pods, where the new `NullPointerException` is waiting.
4. **DevOps and platform** teams click **See in Service Map** or **See on Network Map** to check the blast radius: which upstream services are now failing because `checkout` is.

Every hop lands on the same service and the same time window, because every signal agrees on what the service is called. Without a shared `service.name`, each of those steps becomes a manual search for "is `checkout-svc` in the logs the same as `checkout` in the traces?".

The [Sematext Cloud MCP Server](/docs/mcp/) uses the same attribute. An AI agent asked "what changed before checkout got slow?" can then find that service's traces, logs, and deployments in one pass.

### Set service.name

Set it once per service, with the standard OpenTelemetry environment variable:

```bash
export OTEL_SERVICE_NAME=checkout
export OTEL_RESOURCE_ATTRIBUTES=service.version=2.4.1,deployment.environment.name=production
```

On Kubernetes, set the same variables in the container spec:

```yaml
env:
  - name: OTEL_SERVICE_NAME
    value: checkout
  - name: OTEL_RESOURCE_ATTRIBUTES
    value: service.version=2.4.1,deployment.environment.name=production
```

Every OpenTelemetry SDK reads these variables, so the same value lands on the service's traces, logs, and metrics. You can also set `service.name` in the SDK's resource configuration in code. See the [SDK guide](/docs/tracing/sdks/) for your language.

Pick names that hold up across signals:

- **Use the exact same value everywhere.** `checkout`, `checkout-svc`, and `checkout-api` are three different services to Sematext.
- **Match Service Monitoring.** On Kubernetes, Service Monitoring names a service after its Kubernetes Service, or after the Deployment, StatefulSet, or DaemonSet that manages its pods. Make `service.name` match that name so **See Service Details** finds it.
- **Tag your events with it.** Add `service.name` to the [deployment events](/docs/events/adding/#the-deployment-event-type) you send, so they show up under **Changes & deploys**. See [Use a Consistent service.name](/docs/events/correlation/#use-a-consistent-servicename).
- **Don't leave the default.** An SDK with no service name configured reports `unknown_service` (sometimes with the process name appended). Every unnamed service then collapses into one, and none of the pivots above can tell them apart.
- **Keep version and environment out of the name.** Use `service.version` and `deployment.environment.name` for those, so `checkout` stays one service across releases and environments.

## Connect Traces and Logs

When your application logs through an OpenTelemetry SDK, log records written inside a span carry its `trace.id` and `span.id`. See [OpenTelemetry Logs](/docs/integration/opentelemetry-logs/). With those fields in place you can go from a log line to the full request it was part of, or search a service's logs for one `trace.id` to see everything that happened during a slow request.

Use [Connected Apps](/docs/guide/connected-apps/) and [Split Screen](/docs/guide/split-screen/) to look at a Tracing App next to the Logs and Monitoring Apps of the same service.

## Explore Your Traces

Once spans arrive, the Tracing App's built-in reports let you dig in:

- [Tracing Overview](/docs/tracing/reports/overview/): request volume, latency percentiles, and error rates per service and operation.
- [Traces Explorer](/docs/tracing/reports/explorer/): search and filter traces by service, operation, duration, status, and any attribute.
- [Trace Details](/docs/tracing/reports/trace-details/): the waterfall of a single trace, with span attributes, events, errors, and links.
- [Service Map](/docs/service-map/): the dependency graph built from your spans, with per-service and per-edge health.

Set up [trace alerts](/docs/tracing/alerts/creating-alerts/) on latency, error rate, and volume, and send [events](/docs/events/) such as deployments with the matching `service.name` so they show up alongside your traces.

## Control Cost and Volume

High-traffic services can produce a lot of spans. See [Sampling](/docs/tracing/sampling/) and [Cost Optimization](/docs/tracing/cost-optimization/) to keep the useful traces and drop the rest, and [Limits](/docs/tracing/tracing-limits/) for per-plan limits.

## Troubleshooting

- **No traces arrive.** Check the OTLP endpoint and the App token, and see [Tracing Troubleshooting](/docs/tracing/troubleshooting/).
- **Spans show `unknown_service`.** `OTEL_SERVICE_NAME` is not set in the process that produces them. Set it in the environment the process actually runs in, such as the container spec, not only in your shell.
- **See Service Details is disabled.** Service Monitoring needs an Infra App with the Sematext Agent, and a service with the same name. Compare the span's `service.name` with the name on the [All Services](/docs/service-monitoring/services/) page.
- **A service's logs and traces don't line up.** Compare `service.name` in a span's **Attributes** tab with the `service.name` field of the service's logs. They must be identical.
