title: Network Tables
description: Inspect discovered hosts, Kubernetes resources, and network connections in sortable, searchable tables under Service Monitoring > Network.

The Network section in **Service Monitoring** has three tables next to the [Network Map](/docs/network-map/): **Kubernetes**, **Hosts**, and **Connections**. They show the same topology as the map, as rows you can search, sort, and filter. Use them when you need exact values or a ranked list rather than a picture.

All three tables share these behaviors:

- **Search** filters rows by name and related fields, such as IP, namespace, or image.
- **Sort** by any column. Click a column header to sort, and again to reverse the order.
- **Threshold colors.** CPU, memory, disk I/O, and network I/O values are colored by the [Network Map thresholds](/docs/network-map/thresholds/). In **Connections**, throughput, latency, and TCP errors are colored by the traffic volume and connection health thresholds.
- **Details panel.** Click a row to open a side panel with details for that host, Kubernetes resource, or connection. Click the row again to close it. While the panel is open, the up and down arrow keys move to the previous or next row.
- **View on Map** in the details panel opens the Network Map in a new tab, zoomed to that item.

The tables refresh every 15 seconds.

## Hosts

Open **Service Monitoring → Network → Hosts**. Each row is a host with Sematext Agent installed.

| Column | Description |
|---|---|
| **Host** | Host name. |
| **IP** | Host IP address. |
| **Services** | Number of services discovered on the host. |
| **CPU**, **Memory**, **Disk I/O**, **Network I/O** | Host resource usage. |
| **Connections** | Number of network connections observed on the host. |
| **AI Agents** | AI agents observed on the host. See [AI Agent Watch](/docs/ai-agent-watch/). |

![Hosts table](https://sematext.com/wp-content/uploads/2026/08/nm-tabular-hosts.png)

## Kubernetes

Open **Service Monitoring → Network → Kubernetes**. Each tab shows one level of the Kubernetes hierarchy.

| Tab | Columns |
|---|---|
| **Clusters** | Cluster, Nodes, Pods, CPU, Memory, Disk I/O, Network I/O, Connections |
| **Nodes** | Node, K8s Cluster, Pods, CPU, Memory, Disk I/O, Network I/O, Connections |
| **Pods** | Pod, Namespace, Node, K8s Cluster, Containers, CPU, Memory, Disk I/O, Network I/O, Restarts, Connections |
| **Containers** | Container, Pod, Namespace, Image, CPU, Memory, Disk I/O, Restarts, Connections |

Sort **Pods** or **Containers** by **Restarts** to find crash-looping workloads.

![Kubernetes table](https://sematext.com/wp-content/uploads/2026/08/nm-tabular-kubernetes.png)

## Connections

Open **Service Monitoring → Network → Connections**. The tabs answer two questions: which connections need attention, and which services send or receive the most traffic.

### Overview

Each row is one source and destination pair.

| Column | Description |
|---|---|
| **Source**, **Destination** | The two ends of the connection. |
| **Protocol** | Detected protocol. See [Supported Protocols](/docs/service-monitoring/supported-services/#supported-protocols). |
| **Status** | **Critical**, **Warning**, **Healthy**, or **No Data**, based on throughput and the traffic volume thresholds. |
| **Throughput Rate** | Bytes per second on the connection. |
| **Latency** | Connection latency. |
| **TCP Errors** | Share of TCP connections with errors. |
| **Packet Loss** | Share of packets lost. |
| **Requests**, **4xx**, **5xx** | Request count and HTTP 4xx and 5xx responses, for HTTP connections. |

Filter chips above the table narrow the rows by status, by protocol (**HTTP** or **Non-HTTP**), and by destination. **External** destinations are outside your fleet, such as third-party or internet endpoints. **Internal** destinations are your own services. Sort by **5xx** or **TCP Errors** to find the connections failing most often.

![Connections table](https://sematext.com/wp-content/uploads/2026/08/nm-tabular-connections-full.png)

### Top Sources and Top Destinations

Each row is a service, ranked by the traffic it sends (**Top Sources**) or receives (**Top Destinations**). Use **Based on** to rank by:

- **Volume**: total bytes on the service's outgoing or incoming connections.
- **Connections**: number of outgoing or incoming connections.

These tabs show only the services that stand out: those above the average plus one standard deviation across all services, up to 50 rows. A note next to **Based on** states the cutoff and how many services qualified. If no service stands out, the tab shows the 10 highest.

Columns: Source or Destination, Type, Environment, K8s Cluster, Namespace, Out Conns or In Conns, Out Volume or In Volume, CPU, Memory, Network I/O, and Disk I/O. Filter by **Environment** to show only Kubernetes or Bare-Metal services.

In the details panel, click a connection to jump to the peer service's row, when that service is in the table.

### All Sources and All Destinations

The same columns as the Top tabs, for every service with outgoing or incoming connections, without the cutoff.

![Connection details panel](https://sematext.com/wp-content/uploads/2026/08/nm-tabular-details.png)

## Next Steps

- [Network Map](/docs/network-map/) to see the same topology as a graph
- [Thresholds](/docs/network-map/thresholds/) to change what the colors in these tables mean
- [All Services](/docs/service-monitoring/services/) for request rate, error rate, and latency per service
