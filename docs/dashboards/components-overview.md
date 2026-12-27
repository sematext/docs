title: Dashboard Components Overview
description: Choose the right Sematext Dashboards component for your data, from time series charts to tables, heatmaps, and maps, and switch a chart to another type.

Use the components on this page to build your own charts and tables. You choose the data: metrics, logs, or events, from one App or several.

To add one, open the list of components in your report and select **Other**. The [Quick Start](/docs/dashboards/quick-start/) shows the steps. It also covers the ready-made components in the other categories, which need less setup.

## Choose a Component

| To show | Use |
|---|---|
| How values change over time | [Time Series Chart](/docs/dashboards/time-series-chart/) |
| Which hosts, services, or other groups have the highest values | [Bar Chart](/docs/dashboards/bar-pie-donut-chart/) |
| How a total splits into parts | [Pie Chart or Donut Chart](/docs/dashboards/bar-pie-donut-chart/) |
| Exact values, or text that is too long for a chart | [Datatable](/docs/dashboards/data-table-component/) |
| One number, such as current CPU usage or an error count | [Numeric](/docs/dashboards/numeric-component/) |
| Which hours and weekdays are the busiest | [24x7 Heatmap](/docs/dashboards/heatmap/) |
| Values by country | [Geo Map](/docs/dashboards/geomap/) |
| Several ready-made counts together, such as live hosts, running pods, and active users | Metric Panel |
| Notes, instructions, or links for the people who use the report | [Markdown](/docs/dashboards/markdown/) |

Geo Map needs a Standard plan or higher for every App it gets data from.

To mark when something happened above a time series chart, such as errors or deployments, style a data series in that chart as a [heatbar](/docs/dashboards/heatbar/).

## Set Up a Chart

Charts, tables, and numbers share the same settings: the data to show, filters, grouping, and calculations. The [Chart Builder](/docs/dashboards/chart-builder/) guide explains them. The page for each component covers the settings that only it has.

When you click **Save** in the chart settings, the chart changes in the report, but the report itself is not saved yet. Click **Save Changes** above the report to keep it.

## Switch to Another Type

You don't have to start over if a chart doesn't show your data well. Open its **...** menu, choose **Edit component**, and pick another type from the list at the top. Your metric, filters, and grouping stay the same.

![Chart settings with the list of chart types open and outlined at the top](/docs/images/dashboards/component-type-selector.webp)

You can switch between all the types in this list. Metric Panel and Markdown are not in it.
