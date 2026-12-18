title: Alert Events
description: Observe triggered alerts and understand their significance in monitoring your applications.

Alert events are critical indicators that inform you when certain conditions within your applications or infrastructure are met. They serve as alerts for potential issues that may require immediate attention, making sure that you can maintain optimal performance and uptime for your services.

## Viewing Alert Events

In the **Alerts** page ([US](https://apps.sematext.com/ui/alerts/events) or [EU](https://apps.eu.sematext.com/ui/alerts/events)), you can easily observe and analyze triggered alerts. This view includes a 24/7 heatmap, histogram, and a detailed table displaying alerts triggered within the selected time period.

You can also have your AI agents analyze your alert events using the [Sematext Cloud MCP Server](/docs/mcp). Each alert's page has a ready-made prompt for this; see [Troubleshooting with Your AI Agent](#troubleshooting-with-your-ai-agent).

### Visualizations

- **Heatmap:** Offers a quick visual representation of alert frequency over time, allowing you to identify patterns at a glance.
- **Histogram:** Displays the distribution of alert events across the selected time period, helping you understand when alerts are most frequently triggered.
- **Alerts table:** Lists all triggered alerts, sortable by various parameters.

### Accessing Alert Events

By default, alerts for all Apps are displayed. However, you can filter alerts to focus on specific parameters. Here's how:

- **Filter by App:** Use the dropdown menu at the top of the alerts table to select one or more Apps.
- **Filter by alert rule:** Use the dropdown menu at the top of the alerts table to select one or more alert rules.
- **Time range:** Adjust the time range using the date picker to view alerts for specific periods.
- **Alerts Stream search bar:** Use the search bar at the top of the **Alerts Stream** table to search for a specific text string.

![Alert Events](/docs/images/alerts/alert-events.png)

### User Actions

- **Viewing alert details:** Click on the timestamp of an alert in the alerts table to view detailed information.
- **Viewing alert rule details:** Click the alert rule name in the alerts table to view detailed information about the specific rule.
- **Go to App:** Click the App name in the alerts table to visit the App for which this alert was created.
- **Create new alert rule:** Use the **New Alert Rule** dropdown menu at the top right of the page to create a new alert rule.

## Alert Event Details

Upon clicking an alert in the alerts table, you will be taken to a detailed view that provides comprehensive information about the selected alert event.

![Alert Event](/docs/images/alerts/alert-event.png)

### Alert Event Summary

![Alert Event Summary](/docs/images/alerts/alert-event-summary.png)

At the top of the alert event detail view, you'll find key information that varies based on the alert type, including:

- **Triggered Time:** The exact time the alert was triggered.
- **Reason:** The reason the alert was triggered.
- **Triggered Value:** The value that caused the alert to trigger.
- **Threshold:** The threshold value that was crossed.
- **Current Value:** The current value of the metric associated with the alert.
- **App Name:** The name of the App for which the alert was created.
- **Tags:** A list of [tags](/docs/tags/) based on the alert rule configuration. Clickable tags, such as `os.host`, provide more detailed insights about the host, including metrics, processes, logs, and events.

![Alert Event Host Quick Menu](/docs/images/alerts/alert-event-oshost-quick-menu.gif)

### Alert Chart

Directly below the Alert Summary, you will find the Alert Chart. This chart visualizes the behavior of the alert’s monitored value over time, giving you an understanding of how the metric evolved both leading up to and following the alert trigger. You can see trends, spikes, or drops in the metric value, helping you understand whether the issue is recurring or isolated.

Past triggered alerts are marked with annotations directly on the chart, so you can easily see when similar events occurred. These annotations include timestamps and alert threshold lines, which make it easier to correlate multiple incidents.

Hovering over specific points on the chart will display detailed information, such as the metric value at a particular time. You can zoom in and out on the chart to focus on specific time intervals, helping you analyze short-term or long-term trends.

![Alert Event Chart](/docs/images/alerts/alert-event-chart.png)

### Troubleshooting with Your AI Agent

Below the Alert Chart, the **Troubleshoot this alert** box gives you a prompt for your AI agent, such as Claude or Codex. Your AI agent uses the [Sematext Cloud MCP Server](/docs/mcp) to look through your logs, metrics, traces, and other alerts, and tells you why the alert fired, with the evidence.

![Troubleshoot this alert box on a Logs alert, with the latest logs that match the alert](/docs/images/alerts/alert-event-troubleshooting.png)

To troubleshoot an alert with your AI agent:

1. Connect your AI agent to the MCP Server, if you haven't already. Click **Set Up Sematext MCP** for links to the setup steps, or see [Getting Started](/docs/mcp/getting-started/).
2. Click **Copy AI Prompt**.
3. Paste the prompt into your AI agent.

The prompt says which alert fired, when, and what triggered it, and links to the alert event. It includes only what your AI agent can't look up on its own through the MCP Server. A prompt for a Logs alert looks like this:

```
Use Sematext Cloud MCP (US) to find out why this alert fired, and show me the evidence.

Application errors above threshold in Checkout Production
Fired 2026-12-01 09:35 UTC, value 84 (count() > 30 during 10m)
Query: +(level:ERROR AND service:checkout) +environment:"production"
https://apps.sematext.com/ui/alerts/events/24117/24117-3f9a1c2e7b5d4f60a8e2c1b9d7f3a6e4
```

Click **Preview Prompt** to read the prompt before you copy it. There you can also choose to:

- **Include related alerts**: adds the other alerts that fired around the same time, so your AI agent can check whether they are part of the same incident. This option is only on Service Monitoring alerts, and only when other alerts fired then.
- **Hand off to Autofixer**: adds an instruction to the prompt to use [Autofixer](/docs/mcp/autofixer/) on this alert. If the cause is a confirmed bug in your code, Autofixer files a ticket for it. To get the fix, ask for it in a new session, for example "Fix PROJ-123". Autofixer then opens a pull request if its [autonomy](/docs/mcp/autofixer/#fix-autonomy-branch-commit-or-pull-request) allows it.

Next to **Copy AI Prompt**, a button opens the most relevant report, filtered to what the alert is about and set to the time of the alert, so you can look for yourself. Its name tells you where it goes, for example **Open Logs**, **Open Metrics**, or **Go to Pod**.

On a Logs alert, the box also shows up to three of the latest logs that match the alert's query, from the time window the alert rule looks at.

If none of your Logs Apps received logs in the last 7 days, the box reminds you that your AI agent will see what changed, but not why: error messages and stack traces live in logs. Click **Ship Logs** to find log sources or create a Logs App, or **Hide for 1 Week** to hide the reminder.

Every type of alert has this box, with a few differences:

- **Service Monitoring alerts**: when the alert is about one endpoint, the box is called **Troubleshoot this endpoint**, and **View Endpoint** opens the endpoint's metrics around the time of the alert. See [Thresholds and Alerts](/docs/service-monitoring/api-radar/thresholds-alerts/).
- **Synthetics alerts**: an alert about a failed run opens that run, and an alert about an SSL certificate opens the monitor's certificate page, with the box near the top. Every failed run has a **Troubleshoot this run** box, whether or not it fired an alert. See [Troubleshooting with Your AI Agent](/docs/synthetics/root-cause-discovery/overview/#troubleshooting-with-your-ai-agent). **Open Monitor** opens the monitor, and on SLO alerts **Open SLO** opens the SLO.
- **Experience alerts**: the MCP Server can't read Experience data, so the prompt asks your AI agent to check the backend behind your website and links to what the browsers measured.
- **AI Agent Watch alerts**: the MCP Server can't read AI Agent Watch data either, so the prompt describes what the agent did, and your AI agent checks the host where the agent ran. **Open Agent Events** opens the events captured from the same agent and host.
- **Cost alerts**: the prompt names the agents and hosts behind most of the spend or calls. See [Investigate a cost alert](/docs/ai-agent-watch/cost-alert-rules/#investigate-a-cost-alert).

### Built-in Correlation for Troubleshooting

The next sections provide the means to correlate alert events with other relevant observability data.

### Alert Events Heatbar

The **Events** heatbar shows the alert events from this alert's App over the time range shown at the top of the panel. Each tile is a slice of that range, and a colored tile means at least one alert fired in that slice. Back-to-normal events are not counted. Hover over a tile to see its time range and how many alert events it holds, and click it to open the [Events](/docs/events/) view with the alert events from that slice.

![Alert Events Heatbar](/docs/images/alerts/alert-event-alerts-heatbar.webp)

### Alert Events from this App and Connected Apps

Below the heatbar, a chart provides a stacked view of alert events from the current App and any [Connected Apps](/docs/guide/connected-apps/). This chart visually represents how multiple alerts are interacting over time, helping you understand if other Apps are experiencing similar issues.

![Alert Events Chart From Connected Apps](/docs/images/alerts/alert-event-events-chart.png)

### Alert Events Table

A table follows the stacked view chart, listing alert events for both the current App and any connected Apps. Each row displays key details such as the alert type, alert rule name, triggered time, and priority. Two actions are available on each row:

- The split screen icon opens the [Split Screen](/docs/guide/split-screen/) feature, allowing you to compare side-by-side reports from the current alert's App with those from the selected alert's App. This way you can easily identify relationships between different Apps, helping determine if a broader issue is affecting multiple components of your system.
- A `NN+` logs icon that opens the Logs App connected to the selected alert and filters all logs by warning and/or error severity.

![Alert Events From Connected Apps](/docs/images/alerts/alert-events-other-events.png)

### Alert Rule Details

This section gives you insights into the parameters and configurations of the alert rule that triggered the alert event.

You can configure an alert rule by clicking the three vertical dots in the top right corner and selecting **Edit Alert Rule**.

![Edit Alert Rule](/docs/images/alerts/alert-event-edit-rule-menu.webp)
