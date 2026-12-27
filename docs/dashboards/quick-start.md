title: Sematext Dashboards Quick Start
description: Add your first component to a Sematext Dashboard report, arrange it, and save it. Includes a table that shows which component category to use.

This guide adds a chart of your busiest hosts to a Dashboard report. The steps are the same for other components, except that the button in step 2 is called **Save** when you build your own chart.

Before you start, you need:

- An [App](/docs/guide/app-guide/) that receives data. This example uses infrastructure metrics from an [Infra App](/docs/monitoring/infrastructure/).
- A Dashboard. To create one, see [Creating Dashboards](/docs/dashboards/#creating-dashboards).

## Add a Component

### 1. Choose the component

Open the report and click the **Add component** icon at the top of the screen, to the left of the time picker. If the report is empty, the list of components is already on the screen.

Select **Infrastructure** on the left, then click **+** next to **Top N Hosts**. You can also find a component by typing its name in the search box.

![List of Infrastructure components with Top N Hosts outlined](/docs/images/dashboards/quick-start-choose-component.webp)

### 2. Configure it

The preview at the top shows the component with your own data. For **Top N Hosts**, choose the metric to rank hosts by and how many hosts to show. Add a filter if you want only some of your hosts.

Click **Apply Changes**.

![Top N Hosts settings with a chart preview, and the Apply Changes button outlined](/docs/images/dashboards/quick-start-configure-component.webp)

### 3. Arrange and save

The new component appears at the bottom of the report. Drag it by its header to move it, and drag its bottom right corner to resize it.

Click **Save Changes** to keep the component, or **Reset** to discard it.

![Report with the new Top N Hosts chart, and the Reset and Save Changes buttons outlined](/docs/images/dashboards/quick-start-save-report.webp)

## Which Component to Use

The component list has six categories. Each component in the list has a short description.

| Category | Use it to |
|---|---|
| **Events** | List deployments, restarts, and other [events](/docs/events/) next to your metrics. |
| **Experience** | Track how real users experience your website: page load times, Core Web Vitals, HTTP requests, and Apdex. |
| **Infrastructure** | See the state of hosts, containers, processes, services, and Kubernetes resources as tile maps or tables, or chart the top ones by a metric such as CPU. |
| **Logs** | Show log lines, count them over time, or chart the values of a log field. |
| **Monitoring** | List the hosts, processes, and events of a [Monitoring App](/docs/monitoring/). |
| **Other** | Build your own chart, table, heatmap, map, or number from any metrics, logs, or events, or add a text note. |

Components in the first five categories are ready-made: they know what data to show, so you change only a few settings. Use **Other** when none of them fits, or when you want data from several Apps in one chart. The [Chart Builder](/docs/dashboards/chart-builder/) guide explains the settings, and the [components overview](/docs/dashboards/components-overview/) links to a page for each type.

## Next Steps

- [Set up an alert rule](/docs/alerts/) from a chart in the report.
- [Add report variables](/docs/dashboards/report-variables/) to filter several components at once.
- [Schedule the report](/docs/guide/scheduled-reports/) to receive it by email.
