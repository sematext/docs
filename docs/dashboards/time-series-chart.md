title: Time Series Chart
description: Show how metrics, logs, or events change over time, and set the chart's line style, axes, units, legend, and granularity.

A time series chart shows how metrics, log counts, or event counts change over time. One chart can hold data from several Apps, so you can compare, for example, CPU usage with the number of errors. The chart covers the time range selected at the top right of the report.

To add one, follow the [Quick Start](/docs/dashboards/quick-start/). To change one, open its **...** menu and choose **Edit component**.

## Choose the Data

Select the **App** and one or more **Metrics**. The other data settings are optional: [Transformation](/docs/dashboards/chart-builder/#transformation), [Filter by](/docs/dashboards/chart-builder/#filter-by), [Group by](/docs/dashboards/chart-builder/#group-by), and [Rollup by](/docs/dashboards/chart-builder/#rollup-by).

Click **Add Data Series** to show more data in the same chart. The eye icon hides or shows a data series, and its **...** menu lets you clone or remove it. The preview updates as you make changes.

## Style a Data Series

Open **Style** to choose how a data series looks. Each one can have its own type, so a chart can combine lines and bars.

![Time series chart settings with the Style section outlined: type, color, line width, line style, and stacking](/docs/images/dashboards/time-series-chart-style.webp)

| To do this | Change |
|---|---|
| Show the data as a line, bars, an area, or points | **Type** |
| Mark when something happened, such as an error or a deployment | **Type**, set to [heatbar](/docs/dashboards/heatbar/) |
| Give each group its own color | **Group Color Scheme** |
| Show how groups add up to a total | **Stacked** |

## Set the Axes and Legend

If two data series have very different values or units, set **Axis** to **Right** in one of them. Each then has its own scale.

Select **Axes** below the data series to set the unit for each Y axis, show or hide gridlines, and change the granularity. Select **Legend** to move or hide the legend and to choose which values it shows.

### Granularity

Granularity is how much time each data point covers. Leave it on **Auto granularity** unless you have a reason to change it. The chart then picks a value that fits the time range.

- To close gaps in sparse data or smooth a noisy line, choose a longer granularity.
- To see short spikes, choose a shorter one.

The value you choose is a minimum, so the chart can still use longer intervals for long time ranges. To always use the same interval, turn on **Fixed granularity**. It is available for granularity of 10 minutes or more.
