title: Bar, Pie, and Donut Charts
description: Compare hosts, services, or other groups with a bar chart, or show how a total splits into parts with a pie or donut chart.

Use a bar chart to compare groups, such as the hosts with the highest CPU usage. Use a pie or donut chart to show how a total splits into parts, such as log events by severity. If there are many groups, use a bar chart, because small slices are hard to compare.

Each bar or slice is one value for the whole time range selected at the top right of the report. To see how values change over time, use a [Time Series Chart](/docs/dashboards/time-series-chart/).

To add a chart, follow the [Quick Start](/docs/dashboards/quick-start/). To change one, open its **...** menu and choose **Edit component**.

## Choose the Data

1. Select the **App** and one or more **Metrics**.
2. In [Group by](/docs/dashboards/chart-builder/#group-by), select the tag to compare, such as the host. Each value of the tag gets its own bar or slice.
3. To show only the most recent value instead of the whole time range, turn on [Only latest interval](/docs/dashboards/chart-builder/#only-latest-interval).

[Transformation](/docs/dashboards/chart-builder/#transformation), [Filter by](/docs/dashboards/chart-builder/#filter-by), and [Rollup by](/docs/dashboards/chart-builder/#rollup-by) are optional. Click **Add Data Series** to show more data in the same chart.

## Change the Layout

Select **Options** below the data series.

![Bar chart settings with Options selected, and Chart orientation and Individual series outlined](/docs/images/dashboards/bar-chart-options.webp)

- **Chart orientation** makes the bars horizontal or vertical. Horizontal bars leave more room for long names.
- **Chart Type** switches between a pie and a donut.
- **Individual series** puts each data series on its own tab.

Pie and donut charts also have a **Legend** section, where you set the legend's position.

## Filter the Report from a Chart

Click a bar or slice to filter the whole report by its value. For example, click a host to see only that host in the other charts.

If the chart shows logs or events, the click opens a menu instead. Choose **Filter by** to filter the report, or one of the other options to see the matching logs or events.
