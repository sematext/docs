title: Service Monitoring
description: Monitor discovered services, their connections, and their API traffic with Services, Network Map, and API Radar

Service Monitoring automatically discovers services, network connections, and HTTP API endpoints **without code instrumentation**. Install [Sematext Agent](../agents/sematext-agent/index.md) to see service dependencies, request volume, error rates, and latency from observed traffic. Unlike [OpenTelemetry tracing](../tracing/sdks/index.md), which requires application instrumentation to capture request spans, Service Monitoring gives you this visibility without changing your application code.

## Why use it

- **See every service in one list.** Services shows each discovered service's request rate, error rate, latency, and open alerts, with a page per service for its endpoints, dependencies, deploys, and instances.
- **Find dependencies.** Network Map shows observed connections between services, hosts, and Kubernetes workloads.
- **Find slow or failing endpoints.** API Radar shows request volume, server errors, and response-time percentiles by endpoint.
- **Catch regressions from deploys.** Send [deployment events](/docs/events/adding/#the-deployment-event-type) and use [Deployment Analysis](services/deployments.md#deployment-analysis) to compare a service before and after each deploy.
- **Get alerted about API issues.** Use [API Radar alert rules](api-radar/thresholds-alerts.md) for error rates and latency above a service's usual levels, traffic that stopped, and upcoming certificate expiry. Configure notification recipients to receive alerts identifying the affected service and endpoint.
- **Discover services and API endpoints automatically.** Install Sematext Agent on your hosts to discover services, network connections, and API endpoints as traffic is observed, without configuring each service or endpoint separately.
- **Review transport security.** Inspect observed HTTPS usage and discovered certificate validity.
- **Move between API and network context.** Open an endpoint's network context or inspect a service from either feature.

![Navigating between Network and API Radar in Service Monitoring](../images/service-monitoring/api-radar-network-map-navigation.gif)

## Services

Open **Service Monitoring → Services**. **All Services** lists every discovered service with its request rate, error rate, latency, and open alerts. Open a service for its [service page](services/service-page.md). **Ownership** records who owns each service, and **Deployments** shows deployment events across services.

See [Services](services/index.md).

## Network

Open **Service Monitoring → Network**. The **Map** has Services and Infrastructure views. **Kubernetes**, **Hosts**, and **Connections** provide tabular views of the discovered topology.

See [Network Map](../network-map/index.md) for topology, filtering, thresholds, and supported service types.

## API Radar

Open **Service Monitoring → API Radar**. Start with the [Overview](api-radar/services-overview.md), inspect individual [Endpoints](api-radar/endpoints.md), manage [Ignored Endpoints](api-radar/ignored-endpoints.md), or review [SSL Certs](api-radar/ssl-certificates.md).

See [API Radar](api-radar/index.md) for endpoint metrics and investigation workflows.

## From discovery to investigation

1. **Discover services and endpoints.** Install [Sematext Agent](../agents/sematext-agent/index.md) to discover network connections and HTTP API endpoints automatically, without code instrumentation.
2. **Find the affected service.** Sort [All Services](services/index.md) by error rate or p95, or check open alerts, then open the service's page.
3. **Narrow it down.** Check the service's **Endpoints** for the failing operation, **Dependencies** for a slow downstream service, and **Changes & deploys** for a deploy that came just before the problem.
4. **Investigate inside the application.** For deeper analysis, instrument the affected service with [OpenTelemetry](../tracing/sdks/index.md) and send its [traces](../tracing/index.md) to Sematext. Follow individual requests through the application to identify operations contributing to errors or delays.

Start with automatically discovered API and network data, then add [tracing](../tracing/index.md) to the services that need deeper investigation.

Give each service the same name in Service Monitoring, in its OpenTelemetry `service.name`, and in the deployment events you send. Matching names link a service page to the service's traces and deploys. See [Use a Consistent service.name](/docs/events/correlation/#use-a-consistent-servicename).

When a service is slow or failing, [assess its potential blast radius](services/service-page.md#assess-the-potential-blast-radius) by identifying the services that depend on it and checking them for related problems.

## Getting started

See [Getting Started](getting-started.md) for requirements and verification. Network and API Radar have different minimum Sematext Agent versions; a host reporting topology does not necessarily report API traffic.

