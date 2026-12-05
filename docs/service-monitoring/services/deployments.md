title: Changes and Deployments
description: Track deploys per service and find regressions with Deployment Analysis

Most regressions start with a change. Service Monitoring connects the deployment events you send with each service's traffic, so you can see what changed and whether a deploy made a service slower or less reliable.

## Send deployment events

Sematext doesn't detect deploys on its own. Add a step to your CI/CD pipeline that sends a [deployment event](/docs/events/adding/#the-deployment-event-type) for each service it deploys:

```json
{
  "type": "deployment",
  "message": "checkout-api 2.4.1 deployed to production",
  "service.name": "checkout-api",
  "service.version": "2.4.1",
  "vcs.repository.url.full": "https://github.com/example-org/checkout-api",
  "vcs.ref.head.revision": "9f2c1e7b4a6d8e0f1a2b3c4d5e6f708192a3b4c5"
}
```

- `service.name` must match the service name in Service Monitoring, which should also be the service's OpenTelemetry `service.name`. See [Use a Consistent service.name](/docs/events/correlation/#use-a-consistent-servicename).
- `service.version` and the `vcs.*` fields identify what was deployed. See [Adding Events, Example 2](/docs/events/adding/#example-2) for every field and the full `curl` command.

## Deployments screen

**Service Monitoring → Services → Deployments** shows deployment events from all your Apps: a **Deployment Events** chart over time, **Deployments per Service**, and the list of deployments. Use it to see how often each service is deployed and which deploys fall inside an incident window.

<!-- Screenshot needed: images/service-monitoring/services/deployments.png. Deployments screen with the chart, per-service breakdown, and list. -->

## Changes on a service

A service's **Changes & deploys** tab lists the events with its `service.name`, with the version or commit of each deploy. See [Service Page](service-page.md#changes-deploys).

## Deployment Analysis

Click **Analyze** on a deployment in **Changes & deploys** to compare the service before and after the deploy.

<!-- Screenshot needed: images/service-monitoring/services/deployment-analysis.png. Deployment Analysis with the verdict, Before vs After table, and charts around the deploy. -->

### Comparison windows

Deployment Analysis compares the window before the deploy with the window after it. Choose 15, 30 (default), or 60 minutes. The deploy time is rounded to the minute, and the charts show twice the window on each side of the deploy.

### Verdict

| Verdict | Meaning |
|---|---|
| **Regression detected** | p95 latency rose by at least 10% and at least 15 ms, or the error rate rose by at least 50% and at least 0.3 percentage points. |
| **No regression** | Neither condition was met. |
| **In progress** | The after-deploy window hasn't ended yet. |
| **No traffic** | The service had no requests to compare. |
| **No verdict** | There's not enough data for a comparison. |

### What it shows

- **Before vs After:** p95 latency, error rate, and requests per second in each window, with the change and its status.
- Charts of p95 latency and error rate around the deploy.
- **Endpoints (p95):** the service's endpoints with their p95 before and after, regressed endpoints first.
- **Downstream Services:** the services this service calls, before and after, to tell a regression in the service from one in its dependencies.
- **Log Patterns, Before vs After:** log patterns that are new, increased, decreased, or gone after the deploy.
- **Alerts in the 60 Min After the Deploy.**
- **Other Changes in These Windows:** other events for the service in the same windows, so you can tell when two changes overlap.

When the service has a [repository](ownership.md#repository) on GitHub and the event has a commit, the header links to the repository at that commit.

### Troubleshoot with AI

The [Sematext Cloud MCP Server](/docs/mcp) gives AI agents read access to the same events, metrics, logs, and traces. With consistent `service.name` values, you can ask an agent "did the 2.4.1 checkout-api deploy cause the latency increase?" The agent can find the deployment event, compare the service's latency and errors around it, and look at the traces and logs from after the deploy.
