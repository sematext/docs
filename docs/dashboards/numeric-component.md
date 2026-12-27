title: Numeric Component
description: Show one number, such as current CPU usage or an error count, and change its color when it crosses a threshold.

The Numeric component shows a metric as one large number. Use it for values people need to see at a glance, such as current CPU usage or the number of errors.

The number covers the time range selected at the top right of the report. To show the most recent value instead, turn on [Only latest interval](/docs/dashboards/chart-builder/#only-latest-interval).

To add one, follow the [Quick Start](/docs/dashboards/quick-start/). To change one, open its **...** menu and choose **Edit component**. In the list of types at the top of the settings, this component is called **Number**.

## Choose the Data

Select the **App** and one or more **Metrics**. The other data settings are optional: [Transformation](/docs/dashboards/chart-builder/#transformation), [Filter by](/docs/dashboards/chart-builder/#filter-by), [Group by](/docs/dashboards/chart-builder/#group-by), and [Rollup by](/docs/dashboards/chart-builder/#rollup-by).

If you group the data or click **Add Data Series**, the component shows one number for each group or data series.

In **Style**, set the unit and the number of decimal places. Turn on **Background** to color the background instead of the number.

## Change the Color by Value

Use color to show when a value needs attention. For example, show CPU usage in red when it is high and in green when it is normal.

1. In **Style**, turn on **Use conditional palette**.
2. Set the condition, the threshold, and the color.
3. Click **New rule** to add another threshold.

![Numeric component settings with two color rules outlined: above 1.2 is red, above 0.5 is green. The preview shows 1.4 in red and 1 in green](/docs/images/dashboards/numeric-conditional-colors.webp)

**The first rule that matches sets the color.** Put the strictest rule first. In this example, 1.4 matches both rules and is red because the red rule comes first. If the green rule came first, both numbers would be green.

If no rule matches, the number keeps its normal color.

For help choosing colors, see the [Color Guidelines](/docs/dashboards/color-guidelines/).

## Filter the Report from a Number

If the data is grouped, click a number to filter the whole report by its group. For example, click a host's number to see only that host in the other charts.
