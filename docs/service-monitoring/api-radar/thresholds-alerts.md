title: Thresholds & Alerts
description: Configure API Radar thresholds, default alert rules, and notifications for endpoint error rates, latency, stopped traffic, and certificate expiry

API Radar uses configurable thresholds to highlight endpoint error rates and latency in reports. These settings help you spot endpoints that need attention; alert rules separately determine when an alert is triggered.

## Metric thresholds

Open **Services**, the API Radar **Overview**, or **Endpoints**, then click **Thresholds** in the top-right toolbar. Set warning and critical levels for **Error Rate**, **p95 Latency**, and **p99 Latency**, then click **Save Changes**. Error rate is measured as a percentage and latency in milliseconds. The defaults are 1% and 5% for error rate, 50 ms and 150 ms for p95, and 100 ms and 300 ms for p99.

![API Radar Thresholds dialog for error rate, p95 latency, and p99 latency](../../images/service-monitoring/api-radar/api-radar-thresholds.png)

These thresholds determine the Healthy, Warning, and Critical classifications used for metric coloring on the [Services](../services/index.md) screens and in API Radar, and for the **Quick Filters** in the Endpoints filter panel. They are account-wide: a change applies to every user and every report.

For example, with the p99 critical threshold set to 300 ms, a p99 value of 311 ms appears red in the endpoint table. Changing this threshold updates the report coloring and filtering; it does not change the threshold configured in an alert rule.

## Create an alert rule

Click **Create Alert Rule** in the API Radar toolbar, or in an endpoint's details panel, to create a rule for a service or endpoint. API Radar rules can alert on error rate, p95 or p99 latency, request rate, and certificate expiry. A rule either compares a metric with a fixed threshold or with the endpoint's own recent baseline.

## Default alert rules

API Radar provides five account-level default rules. With no specific services or endpoints selected, they apply to every endpoint in the account, and each alert names the service and endpoint that met the condition. All five exclude endpoints marked as [Internal](endpoints.md#internal-endpoints) and have notifications turned on.

Only **Automatic - API error rate above baseline** is enabled by default. Enable the others where they're useful.

| Rule | Condition | Analysis window | Priority | Enabled by default | Minimum notification interval | Back-to-normal notification |
|---|---|---|---|---|---|---|
| Automatic - API error rate above baseline | An endpoint's server error rate is more than 5 percentage points above its baseline. | 15 minutes | Error | Yes | 24 hours | No |
| Automatic - API p95 latency above baseline | An endpoint's p95 latency is more than twice its baseline. | 15 minutes | Warning | No | 24 hours | No |
| Automatic - API p99 latency above baseline | An endpoint's p99 latency is more than twice its baseline. | 15 minutes | Warning | No | 24 hours | No |
| Automatic - API traffic stopped | An endpoint that had traffic in the last 24 hours receives no requests. | 10 minutes | Warning | No | 1 hour | Yes |
| Automatic - SSL certificate expiring | An observed TLS certificate expires within 28 days. | 1 hour | Warning | No | 24 hours | Yes |

The analysis window defines the period the rule examines. The minimum notification interval limits how often repeated notifications can be sent; it is not the analysis window or a guarantee of delivery at that interval.

Accounts created before the baseline rules were introduced may also have the earlier fixed-threshold rules: **Automatic - API error rate spike** (error rate above 5%), **Automatic - API p95 latency** (above 1,000 ms), and **Automatic - API p99 latency** (above 2,000 ms). These were removed from accounts that had left them unchanged. Edited copies were kept.

## How baselines work

A baseline rule compares an endpoint with its own recent behavior instead of a fixed number, so one rule can cover endpoints with very different normal latency and error rates.

The baseline is the median of the metric over consecutive 15-minute windows in the previous 24 hours. Only windows with traffic count. Each 15-minute window is compared with that median:

- **Error rate:** the alert fires when the error rate is more than 5 percentage points above the baseline. For example, an endpoint that usually fails 1% of requests alerts above 6%.
- **Latency:** the alert fires when p95 or p99 is more than 100% above the baseline, that is, more than twice the usual value.

An endpoint needs enough history before it's evaluated: about 2 hours of traffic for a new endpoint. Windows with fewer than 20 requests with a known status are not evaluated, so a single slow request or 5xx on a quiet endpoint doesn't fire an alert.

## Set latency thresholds for your services

Expected latency varies between services and endpoints. The latency baseline rules adapt to each endpoint, which is why they can be enabled for all endpoints at once. They stay disabled by default because a doubling of latency matters more for some services than others.

Enable them as they are, or duplicate a rule and limit it to the services or endpoints you care about. When an endpoint has a hard latency target, such as a contractual SLA, create a rule with a fixed threshold for it instead.

## Notifications and recovery

All five default rules send notifications. **API traffic stopped** and **SSL certificate expiring** also send a back-to-normal notification when the condition clears.

![API Radar error-rate alert identifying the affected service and endpoint](../../images/service-monitoring/api-radar/api-radar-alert.png)

![API Radar back-to-normal alert for the affected service and endpoint](../../images/service-monitoring/api-radar/api-radar-alert-btn.png)

Alerts appear on the API Radar **Overview** under **Needs Attention** and on the affected service's **Alerts** tab in [Services](../services/service-page.md#alerts).

Open an alert to see what happened. **View Endpoint** opens the endpoint's metrics around the time of the alert, and **Copy AI Prompt** gives you a prompt that lets your AI agent find out why the alert fired. See [Troubleshooting with Your AI Agent](../../alerts/alert-events.md#troubleshooting-with-your-ai-agent).
