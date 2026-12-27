title: Sematext Dashboards Reports and Components
description: Add components to a Sematext Dashboard report, arrange and save them, and use chart controls to inspect metrics, logs, and events side by side.

A report is one page of a [Dashboard](/docs/dashboards/). It holds components: charts, tables, numbers, and maps that show your metrics, logs, events, infrastructure, Experience, and Synthetics data. Components in the same report can get their data from different Apps, so you can put a service's CPU usage, error logs, and deployment events on one screen and compare them over the same time range.

To create, copy, group, or delete reports, see [Managing Reports](/docs/dashboards/#managing-reports).

## Adding Components

1. Open the report and click the **Add component** icon at the top of the screen, to the left of the time picker. A new, empty report shows the list of components right away.
2. Find the component you need. Pick a category on the left (Events, Experience, Infrastructure, Logs, Monitoring, or Other) or use the search box.
3. Click **+** next to the component, then choose the data it should show. For charts, you do this in the [Chart Builder](/docs/dashboards/chart-builder/).
4. Click **Apply Changes**, or **Save** if you are adding a chart. The component appears in the report.
5. Click **Save Changes** above the report to keep it.

![Dashboard report with number and chart components, and the Add component icon outlined to the left of the time picker](/docs/images/dashboards/report-add-component.webp)

The [Quick Start](/docs/dashboards/quick-start/) walks through these steps with an example. The [components overview](/docs/dashboards/components-overview/) links to a page for each type of chart you can build yourself, such as the time series chart, data table, and heatmap.

To copy a component that already exists in an App or in another Dashboard, open its **...** menu and choose **Add to dashboard**.

## Arranging and Saving

Drag a component by its header to move it, or drag its bottom right corner to resize it. The other components move to make room.

When you move, resize, add, edit, or remove components, the report shows two buttons:

- **Save Changes** saves the report.
- **Reset** discards everything you changed since the last save.

If you leave the Dashboard before saving, Sematext asks you to confirm, because your changes will be lost.

## Working with Charts

Hover over a chart to see its values at that point in time. A dashed line marks the same time on the other charts in the report, so you can check whether a CPU spike lines up with a change elsewhere.

![Pointer over a chart, which shows its values, the time controls, the alert bell, and the more menu; the same time is marked on the other charts](/docs/images/dashboards/component-hover-controls.webp)

These controls also appear while you hover:

- The arrows and magnifying glasses above the chart move the time range back or forward and zoom out or in. The new time range applies to the whole report.
- The bell icon creates an [alert rule](/docs/alerts/) from the chart.
- The **...** menu has the component's actions, such as edit, clone, open in full screen, and export as image. [Working with Components](/docs/dashboards/#working-with-components) describes each one.

Click a data point, or click and drag across a time series chart, to open the [context menu](/docs/dashboards/context-menu/). From there you can zoom in or jump to the logs, events, and alerts for the time you selected.

## Logs Components

Logs components include log tables, log counts, and top values of a log field. A log table in a Dashboard has its own options, such as choosing columns and exporting logs. See [Logs Component Settings](/docs/logs/reports-and-components/#logs-component-settings).

## Saved Views

A [Saved View](/docs/guide/saved-views/) stores the filters and groups you applied to a report, so you can return to them without setting them up again.

## Report Variables

[Report Variables](/docs/dashboards/report-variables/) let you filter or group several components at once. For example, add a variable for the host tag, then pick a host from **Filters** to switch every component that uses the variable to that host.
