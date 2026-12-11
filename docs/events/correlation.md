title: Correlating Events with Performance Metrics and Logs
description: Split Screen is product-wide correlation and data-pivoting feature. With Split Screen you can compare Events report with any other report or dashboard, even with Events report but with different filters in the two different screens

Events can be correlated with other data in Sematext using our [Split Screen](/docs/guide/split-screen) feature, or you can have your AI agents do it with the [Sematext Cloud MCP Server](/docs/mcp). When you send meaningful events to Sematext, this sort of correlation aids and speeds up troubleshooting.

## Use a Consistent service.name

`service.name` is the field that ties a service's events, logs, traces, and [Service Monitoring](/docs/service-monitoring/) data together. It comes from the [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/specs/semconv/resource/service/), so traces and logs sent with an OpenTelemetry SDK already carry it, set through `OTEL_SERVICE_NAME` or the SDK's resource configuration.

Use the same `service.name` value everywhere a service shows up:

- **Events.** Add `service.name` to every event you send about a service, especially [deployment events](/docs/events/adding/#the-deployment-event-type). A service's page in [Service Monitoring](/docs/service-monitoring/services/service-page/) lists a deployment event under **Changes & deploys** only when the event's `service.name` matches the service.
- **Traces.** A service's page links to the Tracing Apps whose spans carry the same `service.name`, so you can go from a slow endpoint to the traces behind it. In the other direction, the **Service Name** in a span's details opens the service's page and its logs. See [OpenTelemetry Traces](/docs/integration/opentelemetry-traces/#pivot-from-a-span).
- **Logs.** Logs sent with an OpenTelemetry SDK or Collector carry `service.name` as a resource attribute. Filter on it to see the logs of the service you're investigating.
- **Service Monitoring.** On Kubernetes, Service Monitoring names a service after its Kubernetes Service, or after the Deployment, StatefulSet, or DaemonSet that manages its pods. Outside Kubernetes, it uses the process's `OTEL_SERVICE_NAME` environment variable when it's set. Make the OpenTelemetry `service.name` match the name Service Monitoring shows.

When the names match, every step of an investigation stays on the same service. A jump in a service's error rate leads to the deployment event just before it, then to the traces of the failing requests and the logs around them. You never have to guess whether `checkout`, `checkout-svc`, and `checkout-api` are the same thing. The [Sematext Cloud MCP Server](/docs/mcp) relies on the same field. An AI agent asked "what changed before checkout got slow?" can then find that service's deployments, traces, and logs in one pass.

Pick a naming convention, such as the Kubernetes Service name. Use it in your OpenTelemetry configuration, your deployment scripts, and your log shippers.

## Correlation with Metrics, Logs, User Experience, and Synthetic Monitors.
With [Split Screen](/docs/guide/split-screen) you can compare and correlate events with any [Monitoring](/docs/monitoring/), [Logs](/docs/logs/), [Infrastructure](/docs/monitoring/infrastructure/) or [Experience](/docs/experience/) report. Correlation is also possible with [Synthetic Monitors](/docs/synthetics/). It can be used to correlate even with Events report but with different filters in the two different screens. 

![Correlate Events with Infrastructure in Split Screen](/docs/images/guide/split-screen/events-infra.png)

## Event-Event Correlation
Correlation of one type of events with another type of events can also be done.  Simply select events from within [Split Screen](/docs/guide/split-screen) and apply two different filters and/or queries to select different sets of events on left and right side of the split screen.

![Correlate Monitoring with Events in Split Screen](/docs/images/guide/split-screen/monitoring-events.png)

Once you select a report you want to correlate with, it’ll be remembered so you can quickly toggle it.
