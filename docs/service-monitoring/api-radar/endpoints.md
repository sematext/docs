title: Endpoints
description: Filter discovered API endpoints and inspect request metrics, coverage, and network context

Open **Service Monitoring → API Radar → Endpoints** to browse observed API operations. Each row identifies a service, HTTP method, and path.

## Summary

Tiles above the table show the number of **Services**, **Endpoints**, and **Providers**, the overall **Error Rate**, the **Worst P95**, the number of **SSL Issues**, and the number of **Ignored** endpoints. Click a tile for a breakdown. For example, **Ignored** splits the count into manually ignored endpoints and endpoints matched by an ignore rule, and links to [Ignored Endpoints](ignored-endpoints.md).

## Read the endpoint table

![Endpoints grouped by service with the Endpoint Filters panel open](../../images/service-monitoring/api-radar/api-radar-endpoints.webp)

| Field | Meaning |
|---|---|
| Service, Method, Path | The service and API operation represented by the row. |
| Requests | Observed request count and request rate in the selected range. |
| Error Rate | Server error percentage, shown alongside the observed 5xx count when available. Inspect status codes separately for 4xx responses. |
| p50, p95, p99 | Response-time percentiles. p95 is the value at or below which 95% of measured response times fall. |
| HTTPS | Whether HTTPS was observed for the endpoint. |
| Auth | Whether an authentication header was observed, or **Unknown** when the traffic gave no signal either way. This is not a test of authentication enforcement. |
| Internal | A [manually applied classification](#internal-endpoints) used to exclude endpoints from alert rules. |
| Observation | Whether both requests and responses, or only outbound requests, were observed. |

## Filter and group

Use **Filter by path** to narrow the list. Turn on **Group by service** to collect each service's endpoints under a header that shows its endpoint count, total requests and request rate, and error rate.

Click **Filters** to open the **Endpoint Filters** panel:

- **Quick Filters** show endpoints whose **Error Rate**, **p95 Latency**, or **p99 Latency** is **Healthy**, **Warning**, or **Critical**, based on your [thresholds](thresholds-alerts.md).
- **HTTP Method**, **Protocol** (HTTPS or HTTP), **Observation Type**, **Auth Observed**, and **Proxied** narrow the list by those properties.
- **Service** and **Host** have a search box for long lists.

Each option shows how many endpoints match it. Click **Reset All** to clear every filter.

Use column sorting to find high-volume, slow, or failing operations.

## Observation coverage

- **Full duplex** - both request and response activity were observed.
- **Egress only** - request activity was observed without the corresponding response.

Missing responses limit status-code, error-rate, and response-time information. Do not interpret missing measurements as zero errors or zero latency. **Proxied** endpoints had their traffic observed through a proxy. The endpoint's **Info** tab shows whether it was proxied and, when known, through which service. Keep it in mind when reading which service the endpoint belongs to.

## Endpoint details

Select a row to open its details panel. The summary shows the request rate and total requests, error rate, p95, and p99.

- **Metrics** - request rate, status codes, error rate, and latency percentiles over time.
- **Alerts** - Service Monitoring alerts that fired on the endpoint in the selected time range. Click one to see the alert event.
- **Logs** - logs from the service that share trace IDs with the endpoint's requests, with counts of all logs, errors, and warnings, and a **View in Logs** link. This needs the service's traces in a Tracing App and its logs in an OpenTelemetry Logs App, because only OpenTelemetry logs carry trace IDs.
- [Traces](/docs/tracing/) - related tracing context where available. API Radar observation does not by itself create distributed traces.
- [SSL](ssl-certificates.md) - available certificate details for the endpoint's observed TLS traffic.
- **Info** - service and provider identity, host or Kubernetes context, observation status, discovery times, and available TCP health information.

![Endpoint details Metrics tab showing request volume, status codes, error rate, and latency percentiles](../../images/service-monitoring/api-radar/api-radar-endpoint-metrics.webp)

Click **Open service** in the details header to open the [service page](../services/service-page.md). From there, the **Dependencies** tab shows the service's callers and the services it calls, and **View on Map** shows it on the Network Map.

## Endpoint actions

Use the row menu to **Create Alert Rule** for the endpoint, **Ignore Endpoint**, or **Mark as Internal** (**Unmark Internal** if it's already marked). The same actions are in the **⋯** menu of the endpoint details panel. Select several rows and click **Ignore Selected** to ignore them together.

- [Ignored endpoints](ignored-endpoints.md) are excluded from the main reports, charts, and alert rule evaluation. Use this for health-check endpoints such as `/health` and `/healthz`, readiness-probe endpoints such as `/ready`, and other endpoints whose traffic would add noise to your reports. To include an endpoint again, unignore it on the [Ignored Endpoints](ignored-endpoints.md) page.
- [Internal endpoints](#internal-endpoints) remain visible in reports. Mark them manually so you can exclude them from alert rules by selecting **Exclude Internal** when defining a rule. Marking an endpoint as Internal does not exclude it from rules unless that option is selected.

## Internal endpoints

Mark an endpoint as **Internal** when you want to classify it as intended for communication between your own services and exclude it from relevant alert rules. This classification is always applied manually; API Radar does not automatically mark endpoints as internal based on their address or observed traffic.

In the **Endpoints** table, open the endpoint's row menu and select **Mark as Internal**. Use **Unmark Internal** to remove the classification.

Alert rules with **Exclude Internal** selected skip endpoints marked as Internal. All [default API Radar alert rules](thresholds-alerts.md#default-alert-rules) use this exclusion. Marking an endpoint as Internal does not exclude it from a rule that has this option turned off.

