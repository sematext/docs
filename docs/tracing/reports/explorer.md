title: Traces Explorer
description: Find, filter, and sort spans in Sematext Tracing, from a latency heatmap down to a single trace

The Traces Explorer lists the spans your services sent in the selected time range. Use it to find a slow or failing request, narrow the list down with filters, and open the full trace behind any span.

![Traces Explorer with the span heatmap, the Spans table, and the Filters panel](/docs/images/tracing/trace-explorer.webp)

The page has four parts:

- The toolbar, with the span scope buttons and the Filters button
- The heatmap of span durations over time
- The Spans table
- The Filters panel on the right

The time range picker, refresh, and auto-refresh (play) buttons in the top right work as they do everywhere else in Sematext Cloud. Everything you select, including filters, scope, and sort order, is kept in the page URL, so you can bookmark a view or send it to a teammate.

## Span Scope

The three buttons at the top left choose which spans the page shows. The heatmap, the table, and the counts in the Filters panel all follow this choice.

- **Entry spans** (default): spans where a request enters a service. These are root spans plus server and consumer spans, so you see one row per service hop, not every internal operation.
- **Root spans**: only the first span of each trace. Use this to look at whole requests end to end.
- **All spans**: every span, including internal and client spans.

## Span Heatmap

The heatmap shows how span durations are distributed over time. Time runs along the bottom and span duration up the side, so slow spans sit in the upper rows.

- A darker cell means more spans in that time slot and duration range.
- Cells shift toward red as the share of spans with errors grows.

Click a cell, or drag across several, to see the number of spans, errors, time range, and duration range they cover. Click **Apply Filter** to narrow the page to that time range and duration range. The selection has to cover at least one second.

## Spans Table

Each row is one span. Click a row to open its trace in [Trace Details](/docs/tracing/reports/trace-details/), with that span selected.

| Column | What it shows |
|--------|---------------|
| Status | The HTTP status code, or the span status (Ok, Error, Unset) when the span has no HTTP status |
| Time | When the span started, and how long ago |
| Span | The HTTP method and span name, with the trace ID and a copy button below |
| Service / Host | The service name and the host that sent the span |
| Spans | The number of spans in this span's trace |
| Errors | The number of spans with errors in this span's trace |
| Span Duration | How long the span took. Durations at or above the slow threshold are shown in red |

Sort by Time, Spans, Errors, or Span Duration by clicking the column header. Sorting is always descending: newest first, most spans or errors first, or slowest first. More rows load as you scroll.

### Filter From the Table

Most values in the table open a menu when you click them, so you can filter without leaving the list:

- **Status**: Include value or Exclude value. An HTTP status filters by its class (for example, any 4xx).
- **HTTP method** and **span name**: filter on that method or span name.
- **Service** and **host** pills: Include value, Exclude value, or Copy. The service menu also has **See on Network Map**. The host menu links to that host's infrastructure views and has **See in Service Map**, which opens the [Service Map](/docs/service-map/) filtered to the host.

### Slow Threshold

The `≥ 500 ms` label in the Spans header shows the current slow threshold for the App. To change it, open the Spans panel menu and choose **Edit Threshold Duration**. The threshold is saved for the App.

## Filters

There are two ways to filter the spans. Both change the same filters, and the heatmap, table, and Filters panel counts all update together.

### Filters Button

![Filters button with a new filter row and the field picker open](/docs/images/tracing/trace-explorer-add-filter.webp)

Click **Filters** in the toolbar, then **Add Filter**:

1. Pick a field. `service.name`, `os.host`, `responseStatus`, `spanStatus`, and `error` come first, followed by every attribute key found in your spans.
2. Choose **Include** to keep matching spans or **Exclude** to hide them.
3. Select one or more values.

Each filter appears as a row in the popover. Change its values there, or click the trash icon to remove it. The Filters button shows how many filters are active.

### Filters Panel

The panel on the right lists the most common filters with the share of spans for each value. Show or hide it with the list icon in the top right of the page.

Click **+** next to a value to include it or **−** to exclude it, then click **Apply** for that section. **Clear** removes that section's filter, and **Reset all filters** at the top removes every filter.

**Trace Properties** (open by default):

- **Span Duration**: MIN and MAX in milliseconds. The value applies when you press Enter or leave the field.
- **Response Status**: Success (2xx), Redirect (3xx), Client Error (4xx), Server Error (5xx), and Other. Other includes spans that have no HTTP status, such as database and messaging spans.
- **Span Status**: Ok, Error, and Unset, from the OpenTelemetry span status.
- **Span Error Flag**: Has Errors or No Errors.
- **Service Name** and **Host Name**: the top values first. With more than four values, use the search box or **Show all**.

The sections below list attributes found in your spans, grouped by prefix:

- **Service & Environment**: `service.*`, `deployment.*`, `os.*`, host, and environment attributes
- **HTTP**: `http.*` attributes
- **Database & Messaging**: `db.*` and `messaging.*` attributes
- **Other Attribute**: every other attribute, including your own custom ones

For large time ranges the panel may note that its counts don't include some of the active filters. The table and heatmap still apply every filter.

## Common Use Cases

### Find Slow Requests

1. Look for cells in the upper rows of the heatmap, select them, and click **Apply Filter**. Or set a MIN value under Span Duration.
2. Sort the table by **Span Duration** to see the slowest spans first.
3. Open a span to see where the time went in [Trace Details](/docs/tracing/reports/trace-details/).

### Investigate Errors

1. In the Filters panel, include **Client Error (4xx)** or **Server Error (5xx)** under Response Status, or **Error** under Span Status.
2. Sort by **Errors** to bring the traces with the most failing spans to the top.
3. Click a service pill and choose **Include value** to focus on one service.

### Follow One Service

1. Click **Filters**, then **Add Filter**, and pick `service.name`.
2. Select the service, and keep **Entry spans** selected to see the requests it received.
3. Switch to **All spans** to also see its outgoing calls and internal operations.

### Look at Whole Requests

Choose **Root spans** to show one row per trace. Sorting by **Spans** finds the largest traces, and sorting by **Span Duration** finds the slowest requests end to end.

## Next Steps

- [View detailed trace analysis](/docs/tracing/reports/trace-details/)
- [Visualize service dependencies](/docs/service-map/)
- [Set up alerts for trace conditions](/docs/tracing/alerts/creating-alerts/)
- [Return to Tracing Overview](/docs/tracing/reports/overview/)

## Related Documentation

- [Sematext Tracing quick start](/docs/tracing/#quick-start)
- [OpenTelemetry SDK Configuration](/docs/tracing/sdks/)
- [Troubleshooting Guide](/docs/tracing/troubleshooting/)
