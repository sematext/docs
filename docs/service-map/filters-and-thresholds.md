title: Service Map Filters and Thresholds
description: Filter the Service Map by health, service, host, metrics, topology, and resource attributes, and customize its health thresholds

Filters narrow the [Service Map](/docs/service-map/) to the services you care about. Thresholds decide when services and dependencies turn orange or red, on the map and on the [timeline](/docs/service-map/live-and-replay/).

## Filtering the Map

Click the **Filters** button in the toolbar to open the filters panel, which lets you focus the map on specific services or conditions. Services that don't match are dimmed. The **Filters** button shows how many filters are active.

![Service Filters](../images/tracing/service-map-filters.webp)

### Health Status

Show only services that are Healthy, Degraded, or Critical.

### Service Name

Show only the services you pick.

### os.host

Show only services running on the hosts (or pods) you pick.

### Performance Metrics

Set limits on key metrics to show only the services within them:

- **Latency (P95)**: Show only services whose P95 latency is at most this value
- **Error Rate (%)**: Show only services whose error rate is at most this value
- **Request Count**: Show only services whose request rate is between a minimum and a maximum

### Topology Filter

Focus on specific parts of the service graph:

- **Only services with errors**: Show only services that have errors
- **Only services with high latency**: Show only services exceeding the latency threshold
- **Show orphaned services**: Show only services with no connections to other services

### Resource Attributes

Filter by the OpenTelemetry resource attributes your services report, such as deployment environment or Kubernetes namespace.

## Customizing Thresholds

Default health thresholds may not fit every environment. Click the **Thresholds** button in the toolbar to customize warning and critical levels:

![Edit Thresholds](../images/tracing/service-map-thresholds.webp)

### Service Error Rate

Configure which error rate is considered healthy, degraded (warning), or critical. These thresholds color the nodes and the timeline bars.

### Latency Threshold

Configure the latency (in milliseconds) above which an edge is shown as slow.

Changes apply immediately to the map, the details panels, and the timeline, and they're saved for the Tracing App.

## Related Documentation

- [Service Map Overview](/docs/service-map/)
- [Live and Replay](/docs/service-map/live-and-replay/)
- [Details Panels](/docs/service-map/details-panels/)
- [Filters and Thresholds](/docs/service-map/filters-and-thresholds/)
- [Traces Explorer](/docs/tracing/reports/explorer/)
