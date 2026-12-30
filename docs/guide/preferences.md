title: Preferences
description: Personalize how Sematext Cloud looks for you: light, dark, or system theme, table density and style, 24-hour time, chart colors, gridlines, legends, line width, and the events heatbar.

The Preferences page lets you personalize how Sematext Cloud displays data for you. You can choose a light or dark theme, how dense tables are, how time is formatted, and how charts are drawn.

To open it, click **Settings** at the bottom of the [left navigation](/docs/guide/navigation-guide/), then select the **Preferences** tab. You can also go directly to [apps.sematext.com/ui/account/preferences](https://apps.sematext.com/ui/account/preferences) (or [apps.eu.sematext.com/ui/account/preferences](https://apps.eu.sematext.com/ui/account/preferences) if your account is in the EU region).

![Settings, Preferences tab](/docs/images/guide/preferences/preferences-overview.png)

## How Preferences Work

- **Preferences are per user, not per account.** They apply only to you. Changing them does not affect other members of your [team](/docs/team/), and their choices do not affect you.
- **Changes are saved immediately.** There is no Save button. Each change is stored as soon as you make it and a short confirmation message is shown.
- **Preferences travel with you.** When you switch into another account (for example, a team account you were invited to), you keep seeing data with your own preferences. The Preferences page shows a notice reminding you that you are editing your own preferences, not those of the account you switched into.

## Display

![Preferences: Display section with Theme, Table Density and Table Appearance](/docs/images/guide/preferences/preferences-display.png)

### Theme

Choose how Sematext Cloud looks:

- **Light**: the default.
- **Dark**: a dark background that is easier on the eyes in dim environments.
- **System**: follows your operating system or browser setting and switches automatically between light and dark when that setting changes.

### Table Density

Controls how much vertical space each table row takes, which in turn controls how many rows fit on the screen:

- **Comfortable**: the most spacing between rows.
- **Cozy**: the default.
- **Compact**: the least spacing, so you see the most rows at once.

This applies to tables throughout Sematext Cloud, such as the logs table, events tables, and table components on [dashboards](/docs/dashboards/).

### Table Appearance

- **Default**: all rows share the same background.
- **Zebra**: alternating rows have a slightly different background, which makes it easier to follow long rows across wide tables.

## Time Format

![Preferences: Time Format toggle](/docs/images/guide/preferences/preferences-time-format.png)

Turn on **Display time using 24-hour format** to show times as `14:30` instead of `2:30 PM`. If you never change this setting, Sematext Cloud uses the time format of your browser's locale.

## Charts

These settings control how charts are drawn in Monitoring, Logs, Synthetics, Experience and other Apps, as well as on dashboards.

![Preferences: Charts section with colors, gridlines, legends, line width, and the Events Heatbar toggle](/docs/images/guide/preferences/preferences-charts.png)

### Chart Colors

Pick the color palette used for series in charts: **Classic** (the default), **Bold**, **Meadow**, **Beach**, **Lollipop**, or **Fresh mint**. Each palette is previewed on the page, so you can see the colors before choosing one.

### Timeseries Chart Gridlines

Choose which gridlines are drawn behind timeseries charts:

- **None**
- **Horizontal** (the default)
- **Vertical**
- **Horizontal + Vertical**

### Timeseries Chart Legend

Choose where the legend of timeseries charts is shown: **Bottom** (the default), **Right**, or **Hide** to not show the legend at all and leave more room for the chart itself.

### Pie Chart Legend

Choose where the legend of pie and donut charts is shown: **Right** (the default), **Bottom**, or **Hide**.

### Line Width

Choose the thickness of lines in line charts, from 1 (the thinnest, the default) to 5. Thicker lines are easier to see on large screens, such as a TV displaying a dashboard.

## Events Heatbar

Turn **Show Events Heatbar in Logs and Monitoring Apps** off to hide the strip shown above the charts in Logs and Monitoring Apps that highlights when [events](/docs/guide/events-guide/), such as [alerts](/docs/alerts/), happened. The heatbar is shown by default.

## Overriding Preferences on Dashboards

Some dashboard components can override your preferences. For example, when you add a logs table, events table, or infrastructure table to a [dashboard](/docs/dashboards/), you can turn on **Override Account Preferences table density** and pick a different density for that one component. That component then uses its own density for everyone who views the dashboard, regardless of their own preferences. All other tables keep using the density from your Preferences.
