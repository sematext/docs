title: Service Map Filters
description: Filter the Service Map by health, service, host, metrics, topology, and resource attributes

Filters narrow the [Service Map](/docs/service-map/) to the services you care about.

## Filtering the Map

Click the **Filters** button in the toolbar to open the filters panel, which lets you focus the map on specific services or conditions. Services that don't match are dimmed. The **Filters** button shows how many filters are active.

![Filters button and Service Filters panel](../images/tracing/service-map-filters.webp)

The **Service Name**, **os.host**, and **Resource Attributes** filters also narrow what the [timeline](/docs/service-map/live-and-replay/#filters-and-the-timeline) counts.

### Health Status

Show only services that are Healthy, Degraded, or Critical, as defined by your [thresholds](/docs/service-map/thresholds/).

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
- **Only services with high latency**: Show only services exceeding the [latency threshold](/docs/service-map/thresholds/#latency-threshold)
- **Show orphaned services**: Show only services with no connections to other services

### Resource Attributes

Filter by the OpenTelemetry resource attributes your services report, such as deployment environment or Kubernetes namespace.

## Related Documentation

- [Service Map Overview](/docs/service-map/)
- [Live and Replay](/docs/service-map/live-and-replay/)
- [Details Panels](/docs/service-map/details-panels/)
- [Thresholds](/docs/service-map/thresholds/)
- [Traces Explorer](/docs/tracing/reports/explorer/)
