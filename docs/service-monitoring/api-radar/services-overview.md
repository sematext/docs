title: API Radar Overview
description: Review API traffic across services and find endpoints with server errors or high latency

Open **Service Monitoring → API Radar → Overview** for a summary of observed API activity in the selected time range. For a per-service view with request rate, error rate, and latency, see [Services](../services/index.md).

## Summary

The summary includes **Services**, **Endpoints**, **Requests**, **HTTPS**, **Full Duplex**, **Error Rate**, **SSL Issues**, and **Proxied**. **Full Duplex** shows the percentage of traffic for which both requests and responses were observed, allowing API Radar to show response status codes, error rates, and latency. With **Egress Only**, only outgoing requests are observed: request activity is visible, but response status codes, error rates, and latency are unavailable.

![Services Overview summary and Traffic by Service chart](../../images/service-monitoring/api-radar/api-radar-services-overview.png)

## Traffic by Service

The service chart shows which services account for observed request traffic. Switch between **Traffic** and **Error Rate** to compare volume with server errors. A busy service is not necessarily the service with the highest error rate. Services with lower traffic can still have a high proportion of failing requests, so switch to **Error Rate** to find issues that may be less prominent in the Traffic view.

## Top Endpoints by Error Rate

The endpoint table identifies the service, HTTP method, and path, with error rate and latency percentiles. Use it to find failing operations. Click the service row to open the corresponding endpoint details and inspect its status-code and latency breakdown.

## Needs Attention

Lists API Radar alerts that fired on an endpoint in the selected time range. Switch to **Alert Rules** to review the rules behind them. See [Thresholds & Alerts](thresholds-alerts.md).

## Top Hosts by Host Header

The hosts requested most often, by the HTTP `Host` header, with their request counts. Use it to see which domains and upstream addresses receive the most observed traffic.

See [Endpoints](endpoints.md) for metric definitions and observation limits.

