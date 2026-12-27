title: 24x7 Heatmap
description: Find the busiest hours and weekdays with a heatmap that shows a metric or log count for each hour of the week.

A 24x7 heatmap shows which hours and weekdays have the highest values. Each row is a weekday and each column is an hour. The stronger the color, the higher the value.

Use it to find regular patterns, such as traffic peaks on weekday mornings, or a quiet time for maintenance.

To add a heatmap, follow the [Quick Start](/docs/dashboards/quick-start/). To change one, open its **...** menu and choose **Edit component**.

## Use a Time Range of 7 Days or More

The heatmap only has data for the time range selected at the top right of the report. If you select the last hour, almost all of the heatmap is empty. Select 7 days or more to fill the whole week.

The preview in the settings has its own time range.

![24x7 Heatmap settings with the preview time range outlined and set to 7 days, which fills the whole heatmap](/docs/images/dashboards/heatmap-7-days.webp)

## Choose the Data

Select the **App** and a metric. The other data settings are optional: [Transformation](/docs/dashboards/chart-builder/#transformation), [Filter by](/docs/dashboards/chart-builder/#filter-by), [Group by](/docs/dashboards/chart-builder/#group-by), and [Rollup by](/docs/dashboards/chart-builder/#rollup-by).

The heatmap shows one data series at a time. If you add more data series, or group the data by a tag such as the host, choose which one to show in the heatmap's **...** menu.

## Change the Labels

Select **Axes** below the data series to change how weekdays and hours are written, or to hide them.

## Look Closer at One Hour

Click a cell to set the report's time range to that hour on the most recent matching weekday. The other charts in the report then show the same hour.
