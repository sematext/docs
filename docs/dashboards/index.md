title: Sematext Dashboards
description: Sematext Cloud is a modern monitoring, log management, transaction tracing, real user monitoring, and synthetic monitoring system. Dashboards are a powerful feature for cohesive data analysis from multiple data sources such as logs, metrics, and events.

Dashboards are your central location where you put everything together. Logs, application performance metrics, infrastructure inventory and processes, cluster data with Docker and Kubernetes metrics, traces, and events that give you insight into what is happening with your system in real-time. Everything in one place for easy correlation and troubleshooting.

For example, for a single service you can put Core Web Vitals from a [Synthetics App](/docs/synthetics/), CPU, memory, and network metrics from a [Monitoring App](/docs/monitoring/), and the service's logs from a [Logs App](/docs/logs/) side by side in one dashboard.

![Dashboard with reports in the left panel and charts on the right](/docs/images/dashboards/dashboard-overview.webp)

If you have a development and a production environment, it might make sense to have one Dashboard for each. You can create as many Dashboards as you want.

Note that top level dashboards differ from what we call [App](/docs/guide/app-guide/) specific dashboards/reports. App specific reports are placed within each App, displaying data specific to that particular App. In contrast, dashboards can fetch data from multiple different Apps.

You can create specific reports with various metrics and correlate them with logs and event timelines to get to the bottom of issues much easier.

## Creating Dashboards

To create a Dashboard, go to the Dashboards screen and click **New Dashboard** in the top right corner. If you don't have any Dashboards yet, you can also click **Create Dashboard** in the middle of the screen. In the **Add Dashboard** panel give your Dashboard a **Name** and, optionally, a **Description**, then click **Continue**.

![Add Dashboard panel with Name and Description fields](/docs/images/dashboards/dashboards-new-dashboard.webp)

The new Dashboard opens with an empty **Overview** report in the left panel. The report area lists the components you can add to it, grouped by category: Events, Experience, Infrastructure, Logs, Monitoring, and Other. Click **+** next to a component to add it to the report. Chart components are configured with the [Chart Builder](/docs/dashboards/chart-builder/).

![New dashboard with the Overview report and the list of components to add](/docs/images/dashboards/dashboard-new-component-picker.webp)

Follow the [Quick Start](/docs/dashboards/quick-start/) guide for detailed instructions on adding components to Dashboard reports.

### Chart Builder

<div class="video_container">
<iframe src="https://www.youtube.com/embed/8PxtgrwY8SQ" 
frameborder="0" allow="autoplay; encrypted-media" 
allowfullscreen class="video"></iframe>
</div>

Learn more about [Chart Builder](/docs/dashboards/chart-builder/).

## Managing Dashboards

The Dashboards screen lists all Dashboards in your account. Click **...** in a Dashboard's **Actions** column to **Edit dashboard** (change its name and description), **Clone dashboard**, or **Delete dashboard**.

![Dashboards list with the Actions menu open](/docs/images/dashboards/dashboards-list-actions.webp)

## Managing Reports

Every Dashboard can have multiple Reports that act as buckets for your metrics, logs, infrastructure, traces, events, and experience data. The data in one report is separated into components, which all live under the same roof in a Dashboard for easy correlation and troubleshooting. When you open a Dashboard, its reports are listed in the left panel. To keep a long list tidy, put related reports into groups.

The **...** menu in the top right corner of a Dashboard has these actions:

- **Add Report** adds a new, empty report.
- **Paste Report** adds a report you copied with **Copy Report**, from this or another Dashboard. If the report uses Apps that aren't available to you here, you pick replacements when you paste.
- **Add Group** adds a group to the left panel, so you can organize reports.
- **Edit Report**, **Clone Report**, **Copy Report**, and **Delete Report** act on the report that is open. A Dashboard always keeps at least one report, so **Delete Report** is disabled when only one is left.
- **Manage Variables** defines [report variables](/docs/dashboards/report-variables/).
- **Manage scheduled reports** sets up [scheduled reports](/docs/guide/scheduled-reports/) that email the report on a schedule.

![Dashboard with the more menu in the top right corner open and outlined, showing the report actions](/docs/images/dashboards/dashboard-report-menu.webp)

To act on a report that is not open, hover over its name in the left panel and click the three dots next to it: that menu has **Edit Report**, **Clone Report**, **Copy Report**, **Delete Report**, and **Manage Variables**.

Above the report you can also switch between [Saved Views](/docs/guide/saved-views/), apply **Filters** to the whole report, pick the time range, and open the report in full screen.

## Working with Components

Every component has a **...** menu in its top right corner:

- The buttons at the top reload the component's data, collapse it, open it in full screen, and copy a link to the component. Anyone who opens that link lands on the report with the component scrolled into view and highlighted.
- **Add to dashboard** copies the component into a report of another Dashboard.
- **Edit component** opens the component in the Chart Builder.
- **Clone component** adds a copy of the component to the same report.
- **Remove from report** deletes the component from the report.
- **Export as image** saves the chart as an image.
- Below that, each data series has a toggle to show or hide it in the chart, and a bell icon to create an [alert rule](/docs/alerts/) for it.

![Dashboard with a chart's more menu open and outlined, showing the component's actions and data series](/docs/images/dashboards/dashboard-component-menu.webp)

Click a data point, or click and drag across a time-series chart, to open the [context menu](/docs/dashboards/context-menu/). From there you can zoom in, [explode the chart by tag](/docs/dashboards/explode-by-tag/), see the events and alerts for that time, and jump to the matching logs, traces, or metrics in the Apps the chart's data comes from.

## Getting Support

We hope you enjoy using Sematext Dashboards. If you need further support or have any feedback regarding our products, please don't hesitate to [contact us](mailto:support@sematext.com)! You can also contact / talk to us using chat widget at the bottom right corner of the page.
