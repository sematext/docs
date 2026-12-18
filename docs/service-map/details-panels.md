title: Service Map Details Panels
description: Service and dependency details in the Service Map: quick actions to traces, latency, dependencies, endpoints, errors, and instances

Click a service (node) or a dependency (edge) on the [Service Map](/docs/service-map/) to open a details panel. The panel's numbers are for the minute the map shows, which you pick on the [timeline](/docs/service-map/live-and-replay/).

## Service Details Panel

Clicking on any node opens a details panel with deeper insights into that service. Under the service name, the panel shows the minute its numbers are for.

![Node Details](../images/tracing/service-map-node-details.webp)

Click the service name in the panel header for more actions on that service.

### Quick Actions

- **View All Traces**: Opens [Traces Explorer](/docs/tracing/reports/explorer/) filtered to this service
- **View Slow Traces**: Opens [Traces Explorer](/docs/tracing/reports/explorer/) filtered to high-latency traces for this service
- **View Error Traces**: Opens [Traces Explorer](/docs/tracing/reports/explorer/) filtered to traces with errors for this service
- **View in Service Monitoring**: Opens this service in [Service Monitoring](/docs/service-monitoring/), or helps you set Service Monitoring up if it isn't on yet

### Overview

The service's numbers for the minute, including two that the node on the map doesn't show (Request Count and Avg Latency):

- **Request Count**: The approximate number of requests in the minute, where the node shows requests per second. Use it to judge how much an error rate means: 50% of 4 requests is 2 failed requests
- **Error Rate**: Colored by your [service error rate thresholds](/docs/service-map/thresholds/#service-error-rate)
- **Avg Latency**, **P95 Latency**, **P99 Latency**: Colored orange when at or above your [latency threshold](/docs/service-map/thresholds/#latency-threshold). Compare the average with P95 and P99: an average close to P99 means the whole service is slow, while an average far below P99 means most requests are fast and a few slow ones pull the tail up

### Latency Distribution

Shows how request latencies are distributed (0-100 ms, 100-500 ms, 500-1000 ms, > 1000 ms), helping you understand whether latency issues affect all requests or just a tail. **See latency by endpoint** opens the [service's endpoints in Service Monitoring](/docs/service-monitoring/services/service-page/#endpoints).

### Dependencies

Lists the services this node calls and is called by. Filter dependencies by direction (All, Incoming, Outgoing) and sort them by Requests, Response Time, or Error Rate. Each dependency shows its request rate, P95 response time, and error rate. Click a dependency to move to that service.

![Dependencies and Top Endpoints](../images/tracing/service-map-dependencies.webp)

### Top Endpoints

Shows the most frequently called endpoints for this service, with their share of requests and request counts. This is valuable for understanding which endpoints are actively being used: identify unused endpoints, discover undocumented APIs, and verify that traffic is flowing where you expect it.

### Error Breakdown

Groups the service's errors by status code, with each code's share and count.

### Running Instances

Lists the instances (for example, Kubernetes pods) that reported spans for this service. Use the menu next to an instance for more actions on it, or **See in Service Monitoring** to open the service's instances there.

![Top Endpoints, Error Breakdown, and Running Instances](../images/tracing/service-map-top-endpoints.webp)

## Dependency Details Panel

Clicking on any edge (connection line) between two services opens a details panel showing the health and characteristics of that dependency.

![Edge Details](../images/tracing/service-map-edge-details.webp)

The panel header shows the caller and the service it depends on, each with its request rate, error rate, and P95 latency.

### Quick Actions

- **View Traces (Both)**: Opens [Traces Explorer](/docs/tracing/reports/explorer/) showing traces that involve both services
- **View Slow Requests**: Shows only high-latency traces between the two services
- **View Failed Requests**: Shows only traces with errors between the two services

### Request Metrics

- **Total Requests**: Number of requests between the two services
- **Successful**: Count and percentage of successful requests
- **Errors**: Count and percentage of failed requests

### Latency Metrics

- **Avg Latency**: Mean response time for requests between the services
- **P50 Latency**: Median response time
- **P95 Latency**: 95th percentile response time
- **P99 Latency**: 99th percentile response time

### Protocol Information

Shows the communication protocol (e.g., HTTP) and the breakdown of primary methods used (e.g., GET, POST) with their percentages.

### Top Endpoints

Lists the most frequently called endpoints in this service-to-service communication.

## Related Documentation

- [Service Map Overview](/docs/service-map/)
- [Live and Replay](/docs/service-map/live-and-replay/)
- [Details Panels](/docs/service-map/details-panels/)
- [Filters](/docs/service-map/filters/)
- [Thresholds](/docs/service-map/thresholds/)
- [Traces Explorer](/docs/tracing/reports/explorer/)
