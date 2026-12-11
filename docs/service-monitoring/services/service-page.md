title: Service Page
description: Investigate one service: its traffic, endpoints, callers and dependencies, alerts, deploys, instances, and owners

Open a service from [All Services](index.md), from the [Network Map](../../network-map/services-view.md), or from [API Radar](../api-radar/index.md) to see everything Service Monitoring knows about it on one page.

![Service page header and Overview tab with request rate, error rate, latency, and status code charts](../../images/service-monitoring/services/service-page-overview.webp)

## Header

The header identifies the service and links it to related data in Sematext:

| Field | Meaning |
|---|---|
| **Namespace** or **Host** | Where the service runs: the Kubernetes namespace, or the host outside Kubernetes. |
| **Cluster** | The Kubernetes cluster. Links to the cluster in [Kubernetes monitoring](/docs/monitoring/infrastructure/). |
| **Alerts** | **None open**, or the number of open alerts, which links to the **Alerts** tab. |
| **Logs Apps** | Logs Apps that hold logs from the service's pods, or from its hosts outside Kubernetes, in the last 24 hours. |
| **Tracing Apps** | Tracing Apps with spans whose `service.name` matches the service name. |
| **Owners**, **Repository** | The service's [owners and repository](ownership.md). |

**View on Map** opens the [Network Map](../../network-map/services-view.md) focused on the service.

You can also get to a service page from elsewhere in Service Monitoring: click **Open service** in an endpoint's details panel in [API Radar](../api-radar/endpoints.md), or in a service's details panel on the [Network Map](../../network-map/services-view.md).

The **Tracing Apps** link and the **Changes & deploys** tab both rely on matching names. Set your OpenTelemetry `service.name` to the name shown here. See [Use a Consistent service.name](/docs/events/correlation/#use-a-consistent-servicename).


## Overview

Tiles for **Req/s**, **Error Rate** (5xx), **P95**, and the number of **Endpoints**, followed by four charts:

- **Request Rate (req/s)**
- **Error Rate (%)**: the 5xx rate
- **Latency Percentiles (ms)**: P50, P95, and P99
- **Status Codes**: responses by status class

Error rate and p95 are colored by the [API Radar thresholds](../api-radar/thresholds-alerts.md#metric-thresholds), which you can always adjust.

## Endpoints

The service's endpoints, with the same columns and actions as the [API Radar Endpoints](../api-radar/endpoints.md) table: **Method**, **Path**, **Requests**, **Error Rate**, **P50**, **P95**, **P99**, **HTTPS**, **Auth**, **Internal**, and **Observation**. Use **Filters** to narrow the list, and **Ignore Selected** to [ignore](../api-radar/ignored-endpoints.md) endpoints such as health checks.

![Endpoints tab listing the service endpoints with requests, error rate, latency percentiles, and observation](../../images/service-monitoring/services/service-page-endpoints.webp)

## Dependencies

Two tables show who the service talks to:

- **Callers:** services that send requests to this service. These are the services that could be affected when it's slow or failing.
- **Calls:** services this service sends requests to. One of these could be the cause when this service is slow or failing.

Each row shows the other **Service**, its **Namespace / Host**, the **Protocol**, and, for HTTP, **Requests/s**, **Error Rate**, and **p50**, **p95**, and **p99** latency. The p95 and p99 values are colored by the p95 and p99 thresholds. For TCP and other protocols, only the connection is shown. **TCP** means the agent saw the connection but didn't recognize the protocol.

**Unknown caller** and **Unknown service** stand for peers the agent couldn't identify. Usually they're outside your monitored infrastructure, behind a load balancer or ingress, or on a host without Sematext Agent. IP addresses are shown for peers that have no name.

Open a row's menu and select **View on Map** to see the peer on the Network Map.

![Dependencies tab with the Callers and Calls tables, including unknown callers and TCP-only peers](../../images/service-monitoring/services/service-page-dependencies.webp)

### Assess the potential blast radius

When a service is slow or failing, the services that call it may be affected too, directly or through a chain of callers. That set of services is the potential blast radius. Start from **Callers** to find it.

For example, say API Radar shows rising latency on a payment endpoint:

1. In [API Radar Endpoints](../api-radar/endpoints.md), select the endpoint and click **Open service** to open the payment service's page.
2. On the **Dependencies** tab, look at **Callers**, such as checkout or subscription processing. These are the services most likely to feel the slowdown.
3. Open each caller's own page and check it for errors or latency that started around the same time. Then follow its callers in turn.
4. To see where the services run, select **View on Map** from a row's menu.

A connection shows potential impact, not proof of a problem. Compare the timing of each service's errors before concluding that one caused another. For a closer look inside a service, instrument it with [OpenTelemetry](/docs/tracing/sdks/) and follow individual requests in [Tracing](/docs/tracing/).

## Alerts

- **Open Alerts:** Service Monitoring alerts open on the service now.
- **Alert Events:** alerts that fired on the service in the selected time range.
- **Alert Rules:** the [API Radar alert rules](../api-radar/thresholds-alerts.md) that apply to the service, with whether each is enabled and whether it fired. A rule applies when it covers all services or names this service.

![Alerts tab with Open Alerts, Alert Events, and the API Radar alert rules that apply to the service](../../images/service-monitoring/services/service-page-alerts.webp)

## Changes & deploys

The service's deploys, newest first, from two sources (see [Changes and Deployments](deployments.md)):

- **Detected by agent:** deploys Sematext detected from version changes Sematext Agent saw, with no setup. Needs Sematext Agent 4.13 or newer.
- **Deployment event:** [deployment events](/docs/events/adding/#the-deployment-event-type) whose `service.name` matches the service, up to 100. For a Kubernetes service, events with a different `kubernetes.namespace` are excluded. For other services, events with a different `os.host` are excluded.

When a deployment event and a detected deploy describe the same rollout (same version or commit), the deploy is listed once, from the event.

| Column | Meaning |
|---|---|
| **Time** | When the deploy happened. |
| **Source** | **Detected by agent** or **Deployment event**. |
| **Description** | For a deployment event, its message. For a detected deploy, each component's old and new version, such as `checkout-api 2.4.0 → 2.4.1`. |
| **Version / commit** | For a deployment event, the deployed commit, linked to GitHub, when the event has `vcs.ref.head.revision` and a GitHub `vcs.repository.url.full`. Otherwise `service.version`, or the `tag` field. For a detected deploy, the new version the agent saw. |

Every row has an **Analyze** action that opens [Deployment Analysis](deployments.md#deployment-analysis).

Detected deploys have no repository or commit. To link deploys to specific code changes, send a deployment event from your CI/CD pipeline for each deploy. See [Adding Events](/docs/events/adding/#example-2).

![Changes & deploys tab listing deployment events with commit links and Analyze actions](../../images/service-monitoring/services/service-page-changes.webp)

## Instances

The pods or processes that run the service.

For Kubernetes services: **Pod**, **Container** (when pods run more than one container), **Version**, **Node**, **State**, **Restarts**, **Last Termination**, **CPU**, **CPU Req / Limit**, **Memory**, **Mem Req / Limit**, and **Last Seen**.

For other services: **Host**, **PID**, **Version**, **State**, **CPU**, **Memory**, and **Last Seen**.

**Version** shows the container image's tag, or the start of its digest when the image is pinned by digest. Hover over it to see the full image. The column appears when at least one instance reports a version, which needs Sematext Agent 4.13 or newer.

Above the table, **Running versions** lists the versions that instances still seen run, with the number of instances on each, most instances first, such as `Running versions: 2.4.1 on 4 instances · 2.4.0 on 1 instance`. During a rollout, or when one is stuck partway, it shows more than one version.

CPU and memory are colored by the [Network Map thresholds](../../network-map/thresholds.md). An instance not reported in the last 5 minutes of the time range shows as no longer seen. Instance data is kept for about 12 hours for processes and 24 hours for pod state, so longer ranges can show fewer instances.

![Instances tab listing the Kubernetes pods running the service with state, restarts, CPU, and memory](../../images/service-monitoring/services/service-page-instances.webp)

## Owners & repo

The people responsible for the service and its source repository. See [Ownership](ownership.md).

![Owners & repo tab with the service owners and repository](../../images/service-monitoring/services/service-page-owners.webp)

## Related

- [All Services](index.md)
- [Changes and deployments](deployments.md)
- [Network Map Services View](../../network-map/services-view.md)
- [Tracing](/docs/tracing/) for request-level detail inside the service
- [OpenTelemetry Traces](/docs/integration/opentelemetry-traces/#pivot-from-a-span) to get from a span back to this page
