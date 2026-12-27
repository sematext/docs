title: Datatable
description: Show metrics or logs as a table with exact values, sort it, and export it to a CSV file.

A datatable shows exact values in rows and columns. Use it when you need precise numbers, or when names are too long to read in a chart.

The values cover the time range selected at the top right of the report.

To add a datatable, follow the [Quick Start](/docs/dashboards/quick-start/). To change one, open its **...** menu and choose **Edit component**.

## Choose the Data

1. Select the **App** and one metric. A datatable has one data series with one metric.
2. In [Group by](/docs/dashboards/chart-builder/#group-by), select one or more tags. Each tag becomes a column. The table stays empty until you select a tag.
3. To show only the most recent value instead of the whole time range, turn on [Only latest interval](/docs/dashboards/chart-builder/#only-latest-interval).

[Transformation](/docs/dashboards/chart-builder/#transformation), [Filter by](/docs/dashboards/chart-builder/#filter-by), and [Rollup by](/docs/dashboards/chart-builder/#rollup-by) are optional.

## Sort the Table

Click a column header to sort the table while you look at it.

To set the order everyone sees when they open the report, use **Sort by** in the settings. Choose a tag and an order, click **Save**, and then click **Save Changes** above the report.

![Datatable settings with Group by and Sort by outlined, and the table preview on the left](/docs/images/dashboards/data-table-sort.webp)

## Export to CSV

Hold the pointer over the table and click the **Export as CSV** icon in its header. If the header is hidden, the option is in the **...** menu.

![Report with the Export as CSV icon outlined in the header of a datatable](/docs/images/dashboards/data-table-export-csv.webp)
