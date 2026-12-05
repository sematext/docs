title: Services
description: See every service Sematext Agent discovered, with request rate, error rate, latency, and open alerts, and open any service for details

**Service Monitoring → Services → All Services** lists the services [Sematext Agent](/docs/agents/sematext-agent/) discovered from observed network traffic, without code instrumentation. Use it to find the services handling the most traffic, returning server errors, or responding slowly. Then open a service to see its [service page](service-page.md).

The list is the tabular counterpart of the [Network Map Services View](../../network-map/services-view.md). The map shows how services connect. The list shows each service's request rate, error rate, latency, and open alerts. **View on Map** on a service page takes you from one to the other.

<!-- Screenshot needed: images/service-monitoring/services/services-list.png. All Services with summary tiles, Kubernetes / Bare-Metal chips, and the table sorted by Requests/s. -->

## What counts as a service

A service is a process that handled HTTP requests or accepted TCP connections in the selected time range. Databases, caches, and message brokers appear here too, but request rate, error rate, and latency are measured for HTTP traffic only.

Sematext Agent names a service like this:

- **Kubernetes:** after the Kubernetes Service that selects its pods, or, without one, after the Deployment, StatefulSet, or DaemonSet that manages them. A service is identified by its name and namespace.
- **Outside Kubernetes:** after the process's `OTEL_SERVICE_NAME` environment variable when it's set, otherwise after the detected service type or process name. A service is identified by its name and host. Processes with the same `OTEL_SERVICE_NAME` on several hosts are shown as one service.

Services with the same name in two Infra Apps are listed separately.

To link a service to its traces, logs, and deployment events, use the same name for it everywhere. See [Use a Consistent service.name](/docs/events/correlation/#use-a-consistent-servicename).

## Summary

| Tile | Meaning |
|---|---|
| **Services** | Services that handled at least one HTTP request in the selected time range. |
| **Requests/s** | Total request rate across those services. |
| **Error Rate** | Server errors (5xx) as a percentage of requests with a known status code, across all services. |
| **Worst P95** | The highest p95 latency of any service. |

## Services table

| Column | Meaning |
|---|---|
| **Service** | The service name. Click it to open the [service page](service-page.md). |
| **Environment** | **Kubernetes** or **Bare-Metal**. |
| **Namespace / Host** | The Kubernetes namespace, or the host for services outside Kubernetes. |
| **Open Alerts** | Service Monitoring alerts open on the service right now, regardless of the selected time range. |
| **Requests/s** | HTTP request rate in the selected time range. |
| **Error Rate** | Percentage of requests that returned a 5xx status. |
| **P95** | 95th percentile response time. |
| **Last Seen** | When the agent last saw traffic for the service. |

The table is sorted by **Requests/s** by default. Click a column header to sort by another column.

**Error Rate** and **P95** are colored by the account's [API Radar thresholds](../api-radar/thresholds-alerts.md#metric-thresholds): amber at or above the warning level, red at or above the critical level. The defaults are 1% and 5% for error rate, and 50 ms and 150 ms for p95. Click **Thresholds** in the toolbar to change them. The same thresholds apply across Services and API Radar.

Service latency is a request-weighted percentile computed from the latency histograms of all of a service's endpoints. It's accurate to within about 9%.

## Filter the list

- **Search services** matches the service name, namespace or host, environment, and other visible values.
- The **Kubernetes** and **Bare-Metal** chips show how many listed services run in each environment. Click one to show only those services.
- **Show idle services** adds services with no traffic in the selected time range that the agent saw recently: up to about 30 days ago for HTTP services, and up to 24 hours ago for services seen only through TCP connections.

The time range defaults to the last 30 minutes and can be up to 7 days long.

## Related screens

- [Service page](service-page.md): one service's traffic, endpoints, dependencies, alerts, deploys, instances, and owners.
- [Ownership](ownership.md): owners and repositories for all services.
- [Changes and deployments](deployments.md): deployment events across services, and Deployment Analysis.
- [Network Map](../../network-map/index.md): the map of service connections.
- [API Radar](../api-radar/index.md): endpoints across all services.

## Requirements

Services use the same data as Network Map and API Radar, so the section needs Network Map to be enabled in an [Infra App](/docs/monitoring/infrastructure/). See [Getting Started](../getting-started.md).
