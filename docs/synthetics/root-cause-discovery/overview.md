title: Root Cause Discovery
description: Correlate failed Synthetics monitor runs with metrics, logs, and traces, and troubleshoot them with your AI agent through Sematext MCP, to find the backend cause of failures.

When a Synthetics monitor run fails, its run details give you two ways to find out why:

- The **Troubleshoot this run** box at the top hands the failed run to your AI agent through the [Sematext Cloud MCP Server](/docs/mcp/). See [Troubleshooting with Your AI Agent](#troubleshooting-with-your-ai-agent).
- The **Troubleshoot** tab has **Metrics**, **Logs**, and **Traces** sections. These sections will prompt you to create or connect Tracing, Logs, and Monitoring Apps. Once connected, each section surfaces the backend data around the time of the failure that explains *why* the monitor failed: with metrics you can check CPU usage, memory, and request rates; with logs you can see error messages and warnings from your application; with traces you can follow the full request journey and identify which service or database call caused the problem. This works best when you ship your metrics, logs, and traces to Sematext with OpenTelemetry ([metrics](/docs/integration/opentelemetry-monitoring/), [logs](/docs/integration/opentelemetry-logs/), [traces](/docs/tracing/getting-started/)): OpenTelemetry data is structured and enriched, so it correlates well across signals, and with a [trace ID in your response headers](/docs/synthetics/root-cause-discovery/adding-trace-id-to-response-headers/) the Logs and Traces sections show the exact request that failed. There are multiple ways to set this up and correlate data, all explained in detail in the sections below.

![Failed Browser monitor run with the Troubleshoot this run box at the top](/docs/images/synthetics/root-cause-discovery/failed-run-mcp-box.webp)

## Troubleshooting with Your AI Agent

The **Troubleshoot this run** box gives you a prompt for your AI agent, such as Claude or Codex. Your AI agent uses the [Sematext Cloud MCP Server](/docs/mcp/) to look up the failed run, including its errors, condition results, and screenshots, and can check the logs, metrics, traces, and alerts from the time of the failure. It then tells you why the run failed, with the evidence.

To troubleshoot a failed run with your AI agent:

1. Connect your AI agent to the MCP Server, if you haven't already. Click **Set Up Sematext MCP** for links to the setup steps, or see [Getting Started](/docs/mcp/getting-started/).
2. Click **Copy AI Prompt**.
3. Paste the prompt into your AI agent.

![Set Up Sematext MCP steps in the Troubleshoot this run box](/docs/images/synthetics/root-cause-discovery/failed-run-mcp-setup.webp)

The prompt names the monitor and the Synthetics App, says when and from which location the run failed, and links to the run. Your AI agent uses the monitor ID and run ID to look the run up through the MCP Server, so the prompt includes nothing it can look up on its own. A prompt for a failed Browser monitor run looks like this:

```
Use Sematext Cloud MCP (US) to find out why this run failed, and show me the evidence.

Monitor Checkout Flow (ID 2817) in My Synthetics App
Failed 2026-12-17 10:25 UTC from Ireland
Run ID 98765432
https://apps.sematext.com/ui/synthetics/12345/monitors/2817/runs/98765432
```

Click **Preview Prompt** to see the prompt before you copy it. There you can also select **Hand off to Autofixer**, which adds an instruction to use [Autofixer](/docs/mcp/autofixer/) on this failed run only. If the cause is a confirmed defect in your code, Autofixer files a ticket for it and then fixes it with a pull request, if its [autonomy](/docs/mcp/autofixer/#fix-autonomy-branch-commit-or-pull-request) allows it.

![Preview Prompt with Hand off to Autofixer selected](/docs/images/synthetics/root-cause-discovery/failed-run-mcp-prompt.webp)

Your AI agent works best when the backend behind the monitored endpoint sends its logs, metrics, and traces to Sematext Cloud. Connect them as described in the sections below, so that both your AI agent and the **Troubleshoot** tab can find the backend data from the time of the failure.

You can also ask your AI agent about failed runs without the prompt, for example *Our checkout monitor has been flaky. Can you show me the failed runs from the last 7 days and what the actual errors were?* See [Usage examples](/docs/mcp/#usage-examples).

## Traces

Connect a [Tracing App](/docs/tracing/). Instrument your services with [OpenTelemetry](/docs/tracing/getting-started/) and traces will appear automatically when a monitor hits an instrumented endpoint. With distributed traces you can see exactly where time was spent across your services, identify slow database queries, service timeouts, or errors propagating across microservices.

[Traces correlation →](/docs/synthetics/root-cause-discovery/traces-correlation/)

## Logs

Connect a [Logs App](/docs/logs/). We recommend shipping logs via [OpenTelemetry](/docs/integration/opentelemetry-logs/) for the same reasons — structured, enriched telemetry that correlates well across signals and gives you more context when investigating failures. In addition, if we detect a known service on the monitored host, such as [Nginx](/docs/integration/nginx-integration/) or [Apache](/docs/integration/apache-integration/), we will suggest creating a dedicated Logs App for that service. These come with out-of-the-box dashboards and alerts tailored to each service, so you can start collecting the logs that matter immediately after installing the [Sematext Agent](/docs/agents/sematext-agent/) on your host. 

[Logs correlation →](/docs/synthetics/root-cause-discovery/logs-correlation/)

## Metrics

Connect a [Monitoring App](/docs/monitoring/). We recommend shipping metrics via [OpenTelemetry](/docs/integration/opentelemetry-monitoring/) — it produces structured, enriched telemetry that correlates well across signals and gives you more context when investigating failures. Similar to logs, if we detect a known service running on the monitored host, we will suggest creating a dedicated Monitoring App for that service.

[Metrics correlation →](/docs/synthetics/root-cause-discovery/metrics-correlation/)

## Adding a Trace ID to Response Headers

Once connected, a failed monitor run gives you metrics from the host, logs from the service, and the full distributed trace for the request, all filtered to the moment of failure. For your **OpenTelemetry Logs and Tracing Apps**, you can take correlation a step further by adding a trace ID to your HTTP response headers:

- **Without trace ID** — results are filtered by URL and time window, which may include logs or traces from unrelated requests happening at the same time
- **With trace ID** — Sematext matches the trace ID from the response header directly against your OpenTelemetry logs and traces, filtering to the exact request that failed with no noise

The trace ID comes from your existing OpenTelemetry instrumentation. The change is small: read the active span's trace ID in your request handler and write it to a response header. See [Adding a Trace ID to Response Headers](/docs/synthetics/root-cause-discovery/adding-trace-id-to-response-headers/).

## Getting the Most Out of Root Cause Discovery

Connecting Monitoring, Logs, and Tracing Apps to your Synthetics App gives you the full picture when a monitor fails:

- **Metrics** show whether the failure coincided with resource exhaustion, a traffic spike, or a drop in service health
- **Logs** show what your application was reporting at the time, including errors, warnings, and application-level events
- **Traces** show the full request path through your backend services, pinpointing which service call was slow or failed

Used together, these three data types significantly reduce the time it takes to go from a failed monitor run to the underlying cause. Your AI agent reads the same data through the [MCP Server](/docs/mcp/), so connecting these Apps also gives it more evidence when you [troubleshoot a failed run with it](#troubleshooting-with-your-ai-agent).
