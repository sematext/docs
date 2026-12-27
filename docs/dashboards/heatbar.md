title: Heatbar
description: Show errors, warnings, or events as a colored strip above a time series chart, so you can see what happened when a metric changed.

A heatbar is a strip of colored squares above a time series chart. Each square covers a short period of time, and a darker color means a higher value. Use it to see whether errors, warnings, or events line up with changes in the chart below.

This heatbar shows the number of log warnings above the CPU usage of two pods:

![Dashboard report with a heatbar of log warnings outlined above a CPU usage chart](/docs/images/dashboards/heatbar-warnings-above-cpu.webp)

## Add a Heatbar

A heatbar is a data series in a [time series chart](/docs/dashboards/time-series-chart/), not a separate component. To add one to an existing chart:

1. Open the chart's **...** menu and choose **Edit component**.
2. Add a data series and choose its type. Logs and events work best.
3. Select the **App** and the **Metric**. To count logs, choose `count()`.
4. Enter a short **Label**, such as `Warnings`. It appears to the left of the heatbar, where labels over 15 characters are shortened.
5. Open [Filter by](/docs/dashboards/chart-builder/#filter-by) and enter a **Query**, such as `level:warn`. Press **Enter** to apply it. Field names and values depend on your logs.
6. Open **Style**, set **Type** to **heatbar**, and choose a **Color**.
7. Click **Save**, then click **Save Changes** above the report.

![Edit Component screen with the Style section outlined, where the type is set to heatbar and the color to red](/docs/images/dashboards/heatbar-style.webp)

If you don't have a chart yet, follow the [Quick Start](/docs/dashboards/quick-start/) to create one.

## See What Happened

Hover over a square to see its time range and value.

Click a square in a logs heatbar to open the matching logs. The panel uses the same query as the heatbar and the time range of that square, so you can go from a dark square to the log messages behind it.

## Show Several Heatbars

| To show | Do this |
|---|---|
| Different things, such as errors and deployments | Add a data series for each and set its **Type** to **heatbar** |
| One heatbar per host, service, or other tag | Set [Group by](/docs/dashboards/chart-builder/#group-by) in the heatbar's data series |
| Only heatbars, without a chart below | Set **Type** to **heatbar** in every data series |

To hide the labels next to the heatbars, select **Axes** below the data series and turn off **Heatbar labels**.
