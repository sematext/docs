title: Network Tables
description: Browse your hosts, Kubernetes resources, and network connections as searchable, sortable tables under Service Monitoring > Network.

The [Network Map](/docs/network-map/) is great for seeing how everything fits together, but sometimes you just want a list. Which host is using the most CPU? Which pods keep restarting? Which connections are returning 5xx errors? The three tables under **Service Monitoring → Network** (**Kubernetes**, **Hosts**, and **Connections**) answer questions like these. They show the same data as the map, laid out in rows you can search and sort.

## Working with the tables

A few things work the same way in every table:

- **Search** to narrow the list. It matches names and related fields such as IP address, namespace, or container image.
- **Sort** by clicking a column header. Click it again to flip the order.
- **Colors** tell you what needs attention. CPU, memory, disk I/O, and network I/O turn yellow or red when they cross your [Network Map thresholds](/docs/network-map/thresholds/), so the trouble spots stand out as you scroll.
- **Click a row** to open a details panel on the right. Click the same row again to close it. While the panel is open, use the up and down arrow keys to step through the rows.
- **View on Map** in the details panel opens the Network Map in a new tab, zoomed in on what you selected.

The tables refresh every 15 seconds.

## Hosts

**Service Monitoring → Network → Hosts** lists every host running Sematext Agent, with its IP address, the number of services on it, CPU, memory, disk and network I/O, and the number of network connections.

The **AI Agents** column shows when AI agents are running on a host. See [AI Agent Watch](/docs/ai-agent-watch/) for more about them.

![Hosts table](../images/service-monitoring/network/network-tables-hosts.webp)

## Kubernetes

**Service Monitoring → Network → Kubernetes** follows the Kubernetes hierarchy, with one tab per level:

- **Clusters**: node and pod counts, resource usage, and connections for each cluster.
- **Nodes**: the cluster each node belongs to, its pod count, resource usage, and connections.
- **Pods**: namespace, node, cluster, container count, resource usage, restarts, and connections.
- **Containers**: pod, namespace, image, resource usage, restarts, and connections.

To find workloads stuck in a crash loop, open **Pods** or **Containers** and sort by **Restarts**.

![Kubernetes Pods table](../images/service-monitoring/network/network-tables-kubernetes.webp)

## Connections

**Service Monitoring → Network → Connections** helps with two kinds of questions: which connections are in trouble, and which services move the most traffic. Each one has its own tabs.

### Overview: every connection

On the **Overview** tab, each row is a single connection between a source and a destination. For each one you see:

- the **Protocol**, such as HTTP or PostgreSQL (see [Supported Protocols](/docs/service-monitoring/supported-services/#supported-protocols))
- **Throughput Rate**, **Latency**, **TCP Errors**, and **Packet Loss**
- for HTTP connections, the number of **Requests** and how many came back **4xx** or **5xx**

**Status** shows **Critical**, **Warning**, **Healthy**, or **No Data**. It's based on how much traffic the connection carries, compared with your traffic volume thresholds. It doesn't reflect latency or errors, so sort by **5xx** or **TCP Errors** when you're hunting for failures.

Use the chips above the table to filter by status, by protocol (**HTTP** or **Non-HTTP**), or by destination. **External** destinations are outside your infrastructure, such as third-party APIs or other internet endpoints. **Internal** destinations are your own services.

![Connections Overview table](../images/service-monitoring/network/network-tables-connections.webp)

Click a connection to see its throughput, requests by HTTP method, latency percentiles, and links to related traces and logs.

![Connection details panel](../images/service-monitoring/network/network-tables-connection-details.webp)

### Top Sources and Top Destinations: the busiest services

**Top Sources** shows the services sending the most traffic. **Top Destinations** shows the ones receiving the most. Use **Based on** to rank them by total **Volume** or by number of **Connections**.

Instead of listing every service, these tabs show only the ones that clearly stand out from the rest: those more than one standard deviation above the average, up to 50. A short note next to **Based on** tells you the cutoff and how many services made it. If none stand out, you'll see the top 10.

Each row shows the service type, whether it runs in Kubernetes or on bare metal, its cluster and namespace, its connection count and traffic volume, and its resource usage. Click **Kubernetes** or **Bare-Metal** to show only those services.

When the details panel is open, click one of the service's connections to jump to the service on the other end, if it's in the table.

![Top Sources table](../images/service-monitoring/network/network-tables-connections-top-sources.webp)

### All Sources and All Destinations

These tabs have the same columns as the Top tabs, but list every service with outgoing or incoming connections, not just the busiest ones.

## Next steps

- [Network Map](/docs/network-map/) to see the same data as a graph
- [Thresholds](/docs/network-map/thresholds/) to change when values turn yellow or red
- [All Services](/docs/service-monitoring/services/) for request rate, error rate, and latency per service
