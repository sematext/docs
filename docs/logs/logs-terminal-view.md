title: Terminal View for Logs
description: Read logs in Sematext Logs in a compact, terminal-like format. Choose and color the fields shown on each line, open any log in the details panel, and step through logs with the arrow keys.

Terminal View shows each log as a single compact line, the way you would read it in a terminal: timestamp, severity, and the fields you care about, without table columns and cell borders. It works well for scanning a live log stream, reading logs from one service in sequence, and getting more logs onto the screen at once.

Terminal View is available in every [Logs Table component](/docs/logs/reports-and-components/#logs-components). Each component remembers which view it uses, so a report can have one logs table in Terminal View and another in the regular table view.

## Switch to Terminal View

Use the toggle in the top-right corner of the Logs Table component to switch between **Regular** (table) and **Terminal** view.

![Switching a Logs Table component from Regular view to Terminal View](/docs/images/guide/logs/logs-table-switch-to-terminal-view.gif)

The toggle is not shown when you view logs in [Context View](/docs/logs/context-view/).

To make Terminal View the default for a component, open the component's **Edit component** form and set **View Type** to **Terminal View**.

## What each line shows

Before you choose any fields, each line shows:

- **Time.** For today's logs only the time is shown; for older logs, the date and time. Hover over it to see the full timestamp.
- **Severity**, taken from the `severity`, `level`, or `status` field.
- **Host** (`os.host`) and **container name** (`container.name`), when the log has them.
- **Message** (`message`). If a log has no `message` field, all of its fields are shown as `name: value` pairs instead.

![Terminal View showing time, severity, host, and message on each line](/docs/images/guide/logs/logs-table-terminal-view.png)

## Choose which fields to show

Once you choose fields, each line shows the time, the severity, and then only the fields you selected, in your order, as `name: value` pairs. Host, container name, and message are no longer added automatically; select them like any other field if you want them.

There are two places to choose fields:

- **From the component menu.** While the component is in Terminal View, open its menu (the **⋯** icon in the component header). The menu lists the log fields.
- **From Edit component.** Open the component's **Edit component** form to choose the fields that everyone sees by default.

![Selecting and coloring fields in the Edit component form](/docs/images/guide/logs/logs-table-terminal-view-edit-component.gif)

In either place you can:

- **Search** field names to find a field quickly.
- **Select** a field to show it, or clear it to hide it.
- **Reorder** selected fields by dragging them by the handle next to their name. Lines show the fields in this order.
- **Color** a selected field's name by clicking its color swatch and picking one of eight colors. Color makes a field easy to spot when you scan many lines.

`@timestamp` and the severity field are always shown and cannot be hidden.

### Your changes and the component default

Field changes you make from the component menu are saved in your browser, for that component only. They do not change what other team members see, and they do not follow you to another browser.

Fields chosen in **Edit component** are saved with the component and are the default for everyone.

To discard your local changes and go back to the component default, choose **Reset fields** from the component menu.

## Inspect a log

To see all fields of a log, double-click its line or click the menu icon at the end of the line. This opens the log in the details panel. From there you can use the field [quick actions](/docs/logs/logs-table-quick-actions/), such as copying a value, creating a chart from a field, adding a pipeline processor, or jumping to the related host, trace, or Network Map.

While the details panel is open:

- Click any other line to show that log in the panel.
- Press **↑** and **↓** to move to the previous or next log. Moving past the last loaded log loads more logs.
- The line shown in the panel stays highlighted, so you can see where you are in the stream.

**See Event Context** is not available from the Terminal View details panel. To see the logs before and after a log, switch the component to the Regular view and open the log there.

## Keyboard shortcuts

These shortcuts work while the details panel is open:

| Key | Action |
|-----|--------|
| **↓** | Show the next log. Past the last loaded log, loads more logs. |
| **↑** | Show the previous log. |
| **Esc** | Close the details panel. |

With the details panel closed, pressing **↑** or **↓** while the Terminal View has keyboard focus opens the first log.

## Correlate with charts

Hovering over a line marks that log's time with a vertical line on the charts in the same report. This makes it easy to see where a log falls relative to spikes in log volume or metrics.
