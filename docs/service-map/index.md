title: Service Map
description: Visualize service dependencies and communication patterns derived from distributed traces, live or replayed minute by minute

Service Map gives you a visual representation of your service architecture based on your distributed traces. It automatically discovers services and their dependencies from OpenTelemetry trace data, showing you how requests flow through your system along with key performance indicators for each service.

Instead of digging through individual traces to understand your architecture, Service Map shows you the full picture: which services talk to each other, how they're performing, and where problems are occurring. Watch it **live** as traffic flows, or [**replay**](/docs/service-map/live-and-replay/) any past hour minute by minute to see how an incident unfolded.

![Service Map](../images/tracing/service-map.webp)

## Why Use Service Map?

Traditional monitoring tells you that a service is slow or throwing errors. Service Map shows you the bigger picture: which services are affected, what they depend on, and where the problem originates.

With Service Map, you can:

**See your architecture as it actually is.** Service Map is built from real trace data, not static diagrams or manual configuration. Every service and dependency you see reflects actual request flow, so you're always looking at the truth.

**Investigate incidents faster.** When a service starts failing, open Service Map to immediately see its upstream callers and downstream dependencies. Spot cascading failures, identify the root cause service, and jump straight into filtered traces with one click.

**Replay what happened.** Scrub back to the minute an alert fired, or replay the hour around it, and watch errors and latency spread from service to service. No need to reconstruct the sequence of events from individual traces.

**Track service health at a glance.** Color-coded nodes and edges surface degraded or critical services without digging through dashboards. Error rates above your thresholds turn nodes red, and high-latency dependencies stand out with orange edges.

**Understand latency patterns.** Each service node shows P95 and P99 latency, and the details panel includes a latency distribution. Quickly tell whether slowness is systemic or caused by occasional outliers.

**Validate deployments and changes.** After deploying a new service or modifying communication patterns, use Service Map to verify dependencies are correct and no unexpected connections have appeared. Replay the minutes before and after the deploy to compare.

**Onboard faster.** New team members can open Service Map to understand how services interact without reading outdated documentation or tracing through code.

## Accessing Service Map

Service Map lives in your [Tracing App](/docs/tracing/):

1. **From within a Tracing App**: Open any Tracing App and click **Service Map** in the left sidebar
2. **From a host or service name elsewhere in Sematext Cloud**: Click a host name or service name in Logs, in the [Traces Explorer](/docs/tracing/reports/explorer/) hostname column, or in a span's details, and choose **See in Service Map** from the context menu. The map opens at the time of the log line or span you came from

Being reachable from these entry points means you can jump to Service Map during any troubleshooting workflow without losing context.

The map is generated from trace data flowing into your Tracing App, so it reflects actual service communication patterns, not static configuration.

## Understanding the Map

### Nodes (Services)

Each node on the map represents a service detected in your traces. Nodes display key metrics for the minute shown:

![Service Map Node](../images/tracing/service-map-node.webp)

- **Service Name**: The name reported by your OpenTelemetry instrumentation (`service.name`)
- **Request Rate**: Number of requests per second handled by the service
- **Error Rate**: Percentage of requests resulting in errors
- **P95 Latency**: 95th percentile response time
- **P99 Latency**: 99th percentile response time

### Node Health Status

Nodes are color-coded based on their error rate:

| Status | Color | Default Threshold |
|--------|-------|-------------------|
| Healthy | Green | < 2% errors |
| Degraded | Orange | 2-4% errors |
| Critical | Red | > 4% errors |
| No Data | Gray | No traffic in this minute |

### Edges (Dependencies)

Lines connecting nodes represent service-to-service dependencies discovered from trace data. Edge appearance indicates the health of the communication:

| Status | Appearance | Default Threshold |
|--------|-----------|-------------------|
| Healthy | Green solid line | < 500ms latency |
| High Latency | Orange solid line | >= 500ms latency |
| Errors Present | Red animated dashed line | Errors detected |

The **Quick Guide** button in the top-right corner of the page shows these indicators with your current [thresholds](/docs/service-map/thresholds/).

![Quick Guide](../images/tracing/service-map-quick-guide.webp)

### Layout

Use the **Hierarchical** / **Organic** switch in the toolbar to choose how the map is laid out:

- **Hierarchical**: Callers above the services they call, in layers. Best for following request flow from top to bottom
- **Organic**: A force-directed layout that groups services that talk to each other. Best for spotting clusters in large maps

### Navigating the Map

![Service Map navigation controls](../images/tracing/service-map-navigation.webp)

Zoom and pan with the mouse or trackpad, or use the controls in the corners of the map:

1. **Zoom in and out**: The **+** and **−** buttons in the bottom-left corner
2. **Fit view**: Zooms and centers the map so every service fits on screen
3. **Lock**: Unlocks the map so you can drag services around to rearrange them
4. **Minimap**: The bottom-right corner shows the whole map. Click a service in the minimap to center and focus it

## Explore Service Map

- [Live and Replay](/docs/service-map/live-and-replay/): Follow the latest minute, or scrub and replay any past hour at 1×, 10×, or 60×
- [Details Panels](/docs/service-map/details-panels/): Click a service or dependency for quick actions, latency, dependencies, endpoints, errors, and instances
- [Filters](/docs/service-map/filters/): Focus the map on the services you care about
- [Thresholds](/docs/service-map/thresholds/): Tune when services and dependencies turn orange or red

## Service Map vs. Network Map

Sematext offers two complementary topology visualization features:

| | Service Map | [Network Map](/docs/network-map/) |
|---|---|---|
| **Data Source** | OpenTelemetry traces | eBPF network probes |
| **Scope** | Application-level service dependencies | Infrastructure-level network connections |
| **Metrics** | Request rate, latency, error rate | Traffic bytes, CPU, memory, I/O |
| **Accessed From** | Tracing App | Infra App |
| **Best For** | Understanding request flow and service health | Understanding infrastructure topology and network traffic |

Use **Service Map** when you need to understand how your application services interact and where performance bottlenecks exist. Use **Network Map** when you need to understand infrastructure-level connectivity, resource consumption, and network traffic patterns.

## Next Steps

- [Search and analyze traces](/docs/tracing/reports/explorer/) for specific services
- [View detailed trace waterfalls](/docs/tracing/reports/trace-details/) to understand individual requests
- [Set up alerts](/docs/tracing/alerts/creating-alerts/) on latency and error rates
- [Explore Network Map](/docs/network-map/) for infrastructure-level topology
- [Monitor services and endpoints](/docs/service-monitoring/) without instrumentation, with Service Monitoring

## Related Documentation

- [Tracing Overview](/docs/tracing/)
- [Traces Explorer](/docs/tracing/reports/explorer/)
- [Trace Details](/docs/tracing/reports/trace-details/)
- [Network Map](/docs/network-map/)
- [Service Monitoring](/docs/service-monitoring/)
- [Service Map Live and Replay](/docs/service-map/live-and-replay/)
- [Service Map Details Panels](/docs/service-map/details-panels/)
- [Service Map Filters](/docs/service-map/filters/)
- [Service Map Thresholds](/docs/service-map/thresholds/)
