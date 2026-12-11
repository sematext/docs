title: Log Patterns
description: Group similar log events into patterns and compare two periods, for example before and after a deployment, to see which patterns are new, gone, more frequent or less frequent.

A busy application can write thousands of logs a minute, but most of them are the same few messages with different numbers, IDs and names in them. Log Patterns groups those logs into patterns, so you read a short list instead of thousands of logs.

<div class="compact-example" markdown>

These three log events, for example:

```
Payment declined for order 81723, card expired
Payment declined for order 81731, card expired
Payment declined for order 81902, card expired
```

become one pattern, `Payment declined for order <*>, card expired`, with `<*>` in place of the part that changes.

</div>

Log Patterns compares two periods. The **target** is the time range you are looking at. The **baseline** is a period of the same length that the target is compared with. For each pattern, Log Patterns counts its logs in both periods and shows whether the pattern is new, gone, more frequent or less frequent.

![Log Patterns comparing the target with the period before it](/docs/images/logs/log-patterns/log-patterns-page.png)

## When to Use Log Patterns

### Troubleshooting: Finding What Changed

When something breaks, it usually breaks right after something changed: a deployment, a configuration change, a feature flag, an infrastructure change or a spike in traffic. Reading through thousands of logs to see what is different after such a change is slow. Log Patterns shows it in a short list: the patterns that are new after the change, the ones that became more frequent, and the ones that stopped. Use it to answer questions such as:

- What changed in my logs after this deployment or configuration change?
- Did the deployment introduce a regression?
- Was this error fixed in the deployment?
- Which messages are behind this spike in log volume?
- Is this error new, or did it happen yesterday as well?

Deployments are the most common change to check. There are three ways to compare a service's logs before and after a deployment:

- **From Deployment Analysis.** On a service's [Changes & deploys](/docs/service-monitoring/services/service-page/#changes-deploys) tab, click **Analyze** on a deploy. [Deployment Analysis](/docs/service-monitoring/services/deployments/#deployment-analysis) shows the patterns that are new, increased, gone or decreased after the deploy, next to the service's latency, error rate and alerts. Click **Full Comparison** to open Log Patterns around the deploy, with only that service's logs.
- **From the deployment event.** Click the deployment in the [Events](/docs/events/timeline/) table, then the **Log Patterns Around This Event** icon. See [From an Event](#from-an-event).
- **In Log Patterns.** Pick the deployment in **Around an event...**. See [Around an Event](#around-an-event).

The [Deployments screen](/docs/service-monitoring/services/deployments/#deployments-screen) shows when each service was deployed, which helps you find the deployment that came right before a problem. To check that a change is not just part of a daily or weekly cycle, compare with **1 day earlier** or **7 days earlier**.

### Finding Noisy Logs

A large part of your log volume often comes from just a few messages, such as debug logs left on, health checks, or a warning logged in a loop. These logs make the important ones harder to find, and you pay to store them. Because Log Patterns groups logs into patterns, it shows which messages these are and how many logs each of them writes.

To find them, click the **Target** column header to sort the patterns by how many logs they have. To catch noise that a new release added, look at the patterns marked **New** or **Increased** after the deployment. Once you know which patterns are noise, you can:

- remove them at the source, for example by fixing the code that logs them or by raising the log level
- drop them before they are stored, with a Drop processor in [Pipelines](/docs/logs/pipelines/). See [Reduce Your Log Monitoring Costs](/docs/logs/reduce-costs-with-pipelines/).

Afterwards, compare the time before the fix with the time after it. The patterns you removed show up as **Gone** or **Decreased**.

## Opening Log Patterns

### From the Logs App Menu

Open a Logs App and click **Log Patterns** in the **Analysis** section of its menu. The page uses the time range, search and filters you had in the Logs App.

![Log Patterns in the Analysis section of the Logs App menu](/docs/images/logs/log-patterns/log-patterns-menu.png)

### From a Chart

In a Logs App report or on a dashboard, drag across a chart of logs or click one of its bars. This opens the [Context Menu](/docs/dashboards/context-menu/). Click **Compare Log Patterns**, and the selected range becomes the target. The comparison uses the chart's filters, so it covers the same logs as the chart. If the chart has several data series, or shows logs from several Logs Apps, pick one from the submenu.

![Compare Log Patterns in the Context Menu of a logs chart](/docs/images/logs/log-patterns/log-patterns-context-menu.png)

### From an Event

![Log Patterns comparing the target with the period before it](/docs/images/logs/log-patterns/log-patterns-page.png)

In the [Events](/docs/events/timeline/) table, click an event, such as a deployment. At the top of its details panel, click the **Log Patterns Around This Event** icon. Log Patterns opens in a new tab and compares the 15 minutes before the event with the 15 minutes after it.

The icon is there only when the event belongs to a Logs App, or to an App with a [connected](/docs/guide/connected-apps/) Logs App. If several Logs Apps are connected, clicking the icon lets you pick one.

![The Log Patterns Around This Event icon in the details panel of a deployment event on the Events screen](/docs/images/logs/log-patterns/log-patterns-event-details.png)

## Choosing What to Compare

The target is the time range in the time picker at the top of the page, and the baseline is always just as long. The **Log volume** chart shows both periods and highlights the target. To change the target, drag across the chart or pick a different time range in the time picker.

Use **Compare with** to pick the baseline:

| Compare with | Baseline | Use it to |
|---|---|---|
| **Period before** (default) | The period right before the target | See what changed when the target began, for example after a deployment or at the start of an incident. |
| **Period after** | The period right after the target | Compare the target with what came after it, for example an incident with the time after the fix. |
| **1 hour earlier** | The same range, one hour earlier | Compare with a time before the problem, if it started a while ago. |
| **1 day earlier** | The same time of day, one day earlier | Check if a change is real or if it happens at this time every day. |
| **7 days earlier** | The same time, one week earlier | Check if a change is real or if it happens at this time every week, for example because of a weekly job. |

The **Change** labels in the table always describe the target compared with the baseline. So with **Period after**, a pattern marked **New** has logs in the target but none in the period after it.

A choice is grayed out when its baseline would overlap the target, or has not ended yet. For example, **1 day earlier** works only for ranges of 1 day or less, and **Period after** only once the period after the target has ended. Hover over a grayed-out choice to see why.

### Around an Event

To compare the time before an event with the time after it, pick the event in **Around an event...** above the chart. The list shows [deployment events](/docs/events/adding/#the-deployment-event-type) first, then other [events](/docs/events/). Type to search the list, or click its filter icon to narrow it down by event type, App and time.

Only deploys that your CI/CD pipeline sends as deployment events are in the list. Deploys that Sematext Agent detects on its own are not events, so they show up only on the service's [Changes & deploys](/docs/service-monitoring/services/service-page/#changes-deploys) tab. To compare the logs around one of them, click **Analyze** on it there, then **Full Comparison** in the **Log Patterns, Before vs After** panel of [Deployment Analysis](/docs/service-monitoring/services/deployments/#deployment-analysis). See [Changes and Deployments](/docs/service-monitoring/services/deployments/) for both kinds of deploys.

When you pick an event, the target becomes the time right after it, and the baseline the same amount of time right before it. **Each side** sets how long both periods are: 15 minutes (the default), 30 or 60 minutes. A dashed vertical line on the **Log volume** chart marks the event. To go back to **Compare with**, clear the event.

![Comparing the 15 minutes before a deployment with the 15 minutes after it](/docs/images/logs/log-patterns/log-patterns-around-event.png)

## Narrowing Down the Logs

In both periods, Log Patterns compares only the logs that match the search and filters at the top of the page. The search and filters work as in a Logs App report. See [Search Syntax](/docs/logs/search-syntax/) and [Fields](/docs/logs/fields/).

Use **Levels** to compare only some log levels, for example errors and warnings. It lists the levels found in the logs you are comparing. Each level you pick is added as a filter, so you also see it in the filter bar. Levels come from the `severity`, `level`, `levelname` or `status` field. If your logs have none of these fields, the list is empty.

Picking fewer levels also means fewer logs to read. On a busy App, Log Patterns can then compare more of each period. See [When Not All Logs Are Compared](#when-not-all-logs-are-compared).

## Reading the Patterns Table

Each row of the **Patterns** table is one pattern.

| Column | What it shows |
|---|---|
| **Change** | How the pattern changed from the baseline to the target. See the labels below. |
| **Pattern** | The text of the pattern. `<*>` stands for the parts that change. |
| **Level** | The log level of the pattern's logs. The same message logged at two levels makes two patterns. |
| **Baseline** | How many of the pattern's logs are in the baseline, in total and per minute. |
| **Target** | The same for the target. |
| **Rate change** | How much the pattern's logs per minute went up or down from the baseline to the target, in percent. A dash (—) means the pattern has no logs in the baseline to compare with. |

The **Change** column uses these labels:

| Label | Meaning |
|---|---|
| **New** | No logs in the baseline, and at least 3 in the target. |
| **Increased** | A rate change of +50% or more, with at least 5 logs in the target. |
| **Gone** | No logs in the target, and at least 3 in the baseline. |
| **Decreased** | A rate change of -33% or less, with at least 5 logs in the baseline. |
| **Stable** | Any other pattern. |

A pattern with only one or two logs stays **Stable**, so that a few stray logs don't count as a change. The table lists new patterns first, then increased, gone, decreased and stable ones. Click a column header to sort by it.

If the two periods have more than 1,000 patterns, the table shows the first 1,000, starting with the new ones, and says how many there are in total. Narrow the search to see the rest.

### Filtering the Table

Above the table, type in **Search patterns…** to find patterns by their text. Five filters narrow down the rows:

- **Change** and **Level**: pick one or more values. Next to each value is the number of patterns that have it.
- **Baseline** and **Target**: type a number to show only the patterns with more than, at least, less than, at most or exactly that many logs. Switch to **Per minute** to compare logs per minute instead, or pick **Between** to give a range.
- **Rate change**: the same comparisons, in percent. Pick **—** to show only the patterns with no logs in the baseline.

**Clear All** removes all five filters. These filters only hide rows. They don't change which logs are compared. For that, use the search, the filters and **Levels** at the top of the page.

![The Rate change filter of the Patterns table](/docs/images/logs/log-patterns/log-patterns-table-filters.png)

## Viewing the Logs of a Pattern

Click a pattern to open its details in a side panel. For the baseline and the target, the panel shows how many logs the pattern has and up to three of them as examples, with their time and level. Click **Show more** under a long message to see all of it.

To see what happened around an example, click the **Open in Logs** icon next to it. The [Context View](/docs/logs/context-view/) opens in a new tab and shows that log event together with the logs right before and after it.

![Example logs of a pattern in the side panel](/docs/images/logs/log-patterns/log-patterns-details.png)

## When Not All Logs Are Compared

Log Patterns reads the logs of both periods before it compares them. When it can't read all the logs of a period, it compares the ones it did read and shows a warning above the chart. For each period that was cut short, the warning shows how many of its logs were read and which part of the period they come from. It also says why reading stopped:

- **too many logs to read in time**: the period has more logs than can be read in a few seconds.
- **too many logs to compare at once**: comparing many or very large logs takes a lot of memory, so Log Patterns stops reading once a comparison gets too big.
- **older logs not kept**: part of the period is older than your App's data retention, so those logs are no longer stored.

With **Period before**, **Period after** and around an event, the two periods are next to each other, so Log Patterns reads each of them starting from the moment they meet. So if a period is cut short, the logs compared are the ones closest to that moment, such as right before and right after a deployment. When the periods are apart, both are read backward from their end, so the most recent logs of each period are compared.

Rates per minute count only the time that was read, so a period that was cut short still compares fairly with the other period.

To compare more of your logs:

- pick a shorter time range
- narrow the search or the filters, for example to one service or host
- pick only the levels you need in **Levels**, such as errors and warnings

![The warning shown when not all logs were compared](/docs/images/logs/log-patterns/log-patterns-not-all-compared.png)

A note above the table also tells you when a period has no logs, or too few logs for a fair comparison. If not all of the target has passed yet, for example right after a deployment, it is compared up to the moment the comparison ran. Click **Compare again** to include the logs that came in since.

## If the Comparison Fails

| Message | What to do |
|---|---|
| The search could not be read | Check the search for a typo, such as a missing quote or bracket. |
| The comparison took too long | Pick a shorter time range or narrow the search. |
| Too many comparisons are running | Try again in a few seconds. |
| This Logs App has no logs yet | Patterns show up once the App receives logs. |

When trying again can help, the message has a **Compare again** button.

## How Patterns Are Found

Log Patterns looks only at the `message` field of your logs. Logs go into the same pattern when their messages differ only in things like numbers, IDs, IP addresses, URLs, paths, or a word that changes from message to message. A few rules keep logs apart:

- Logs with different levels always go into separate patterns.
- HTTP status codes, such as `status=500`, and error names, such as `TimeoutException`, are never replaced by `<*>`. Logs with different codes or errors go into separate patterns.
- Some words take only a few values, such as `processed` and `declined` after `Payment`. Each value can get its own pattern, so a rise in declined payments isn't hidden among the processed ones.

Messages longer than 4 KB are left out of the patterns.
