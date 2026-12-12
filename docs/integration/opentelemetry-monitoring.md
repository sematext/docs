title: OpenTelemetry Metrics
description: Ship OpenTelemetry metrics to Sematext Cloud and get built-in reports and alert rules for HTTP, database connection pools, JVM, .NET, and Python runtimes. Covers setup, metric naming, required attributes, and the full list of metrics the reports use.

Sematext Cloud stores OpenTelemetry metrics in an OpenTelemetry Monitoring App and gives you [built-in reports](#reports) and [default alert rules](#default-metric-alerts) for them. This page explains how to ship the metrics, how their names and attributes appear in Sematext, and which metrics each report needs.

## Send Metrics to Sematext

The built-in reports and alert rules read metrics in the format the [Sematext Agent](/docs/agents/sematext-agent/opentelemetry/) writes (see [Metric Naming](#metric-naming)). To get them:

1. Create an OpenTelemetry Monitoring [App](/docs/guide/app-guide). The App creation flow shows the SDK setup for your language and the agent install command, with your App token filled in.
2. Install the [Sematext Agent](/docs/agents/sematext-agent/opentelemetry/) with OpenTelemetry metrics enabled. It receives OTLP metrics on port `4318` (HTTP) and `4317` (gRPC).
3. Point your application's OpenTelemetry SDK at the agent and turn on the metrics exporter:

```bash
export OTEL_SERVICE_NAME=my-service
export OTEL_METRICS_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://localhost:4318/v1/metrics
export OTEL_EXPORTER_OTLP_METRICS_PROTOCOL=http/protobuf
```

Some SDKs export traces by default but need `OTEL_METRICS_EXPORTER=otlp` before they export metrics. Per-language setup is in [OpenTelemetry SDKs](/docs/tracing/sdks/), and runnable examples are in the [sematext-otel-onboarding](https://github.com/sematext/sematext-otel-onboarding) repository.

!!! note "Managed OTLP endpoint"
    You can also send metrics straight to the [managed OTLP endpoint](/docs/guide/managed-otlp-endpoint/) with no agent. Those metrics keep their OpenTelemetry names (for example `http.server.request.duration.count`), so the built-in reports and default alert rules on this page do not show them. Chart them with the [Chart Builder](/docs/dashboards/chart-builder/) and alert on them with your own [alert rules](/docs/alerts/creating-metrics-alerts/).

## Zero-Code or Manual Instrumentation

**Zero-code instrumentation (recommended).** The OpenTelemetry agent or auto-instrumentation package for your language records HTTP, database client, and runtime metrics with no code changes. These are the metrics the built-in reports and alert rules use.

**Manual instrumentation.** You call the OpenTelemetry metrics API from your code. Use it for business metrics, or when your language has no zero-code instrumentation. To make manually recorded metrics show up in the built-in reports, record them under the [OpenTelemetry metric names](#metrics-used-by-reports-and-alerts) listed below, with the [attributes](#attributes) the reports group by, and in the units given. Any other metric is stored as well, and you can chart it with the [Chart Builder](/docs/dashboards/chart-builder/) and alert on it with [alert rules](/docs/alerts/creating-metrics-alerts/).

## Metric Naming

The Sematext Agent stores each OpenTelemetry metric under a key built from its name:

1. The prefix `otel.` is added.
2. Dots, spaces, commas, and `=` in the name become underscores.
3. Histograms are split into one key per field: `.count`, `.sum`, `.min` and `.max` (when the SDK reports them), and `.bucket`.

For example, the histogram `http.server.request.duration` becomes `otel.http_server_request_duration.count`, `otel.http_server_request_duration.sum`, `otel.http_server_request_duration.max`, and `otel.http_server_request_duration.bucket`. The gauge `jvm.memory.used` becomes `otel.jvm_memory_used`.

`.bucket` holds cumulative bucket counts, one series per upper bound in the `le` tag (rounded to two decimals, plus `le=+Inf`). The response time distribution charts use the default OpenTelemetry HTTP duration buckets (0.005 to 10 seconds). If you configure custom bucket boundaries, those charts can come out empty.

Summary and exponential histogram metrics are not converted by the agent. Configure your SDK to export explicit-bucket histograms, which is the default in every OpenTelemetry SDK.

### Attributes

Data point attributes become tags, with dots replaced by underscores. For example, `http.response.status_code` becomes the `http_response_status_code` tag. The tags the built-in reports and alert rules use are:

| Tag | OpenTelemetry attribute | Used for |
|:--|:--|:--|
| `service.name` | `service.name` resource attribute | Grouping every report and alert rule by service |
| `os.host` | Set by the agent to the host it runs on | Filtering by host |
| `http_response_status_code` | `http.response.status_code` | Status code breakdowns and error rates |
| `http_request_method` | `http.request.method` | Client requests by method |
| `http_route` | `http.route` | Grouping the HTTP latency alerts by route |
| `le` | Histogram bucket upper bound | Response time distribution |
| `db_client_connection_pool_name` | `db.client.connection.pool.name` | Connection pool charts |
| `db_client_connection_state` | `db.client.connection.state` (`used`, `idle`) | Used vs idle connections |
| `state`, `type`, `direction`, `generation`, `process_cpu_state` | Attributes of the runtime and system metrics | CPU state, memory type, disk and network direction, .NET GC generation |

Of the resource attributes, the agent keeps `service.name`, and turns `process.runtime.name` and `process.runtime.version` into `runtime` and `runtime.version` tags. Set `service.name` (for example with `OTEL_SERVICE_NAME`) in every service: without it, the reports cannot tell services apart. See [OpenTelemetry Traces](/docs/integration/opentelemetry-traces/#servicename-one-name-every-signal) for why the same `service.name` should be used in traces, logs, and metrics.

## Metrics Used by Reports and Alerts

These are the metrics the built-in reports and default alert rules read. Zero-code instrumentation produces them. Which ones you get depends on your language and instrumentation library: HTTP metrics come from any language, database connection pool metrics from instrumented pools (for example HikariCP in Java), and the runtime metrics from the Java agent, the .NET runtime instrumentation, and the Python system metrics instrumentation.

Units follow the OpenTelemetry semantic conventions: durations are in seconds, and the reports convert them to milliseconds for display.

#### HTTP

| Sematext key | OpenTelemetry metric | Unit | Description |
|:--|:--|:--|:--|
| `otel.http_server_request_duration.count`<br>`otel.http_server_request_duration.sum`<br>`otel.http_server_request_duration.max`<br>`otel.http_server_request_duration.bucket` | `http.server.request.duration` (histogram) | s | Duration of inbound HTTP requests. `.count` is the number of requests. |
| `otel.http_client_request_duration.count`<br>`otel.http_client_request_duration.sum`<br>`otel.http_client_request_duration.max`<br>`otel.http_client_request_duration.bucket` | `http.client.request.duration` (histogram) | s | Duration of outbound HTTP requests. `.count` is the number of requests. |

#### Database Connection Pools

| Sematext key | OpenTelemetry metric | Unit | Description |
|:--|:--|:--|:--|
| `otel.db_client_connection_count` | `db.client.connection.count` | connections | Connections in the pool, by `db_client_connection_state` (`used`, `idle`) |
| `otel.db_client_connection_max` | `db.client.connection.max` | connections | Maximum connections the pool allows |
| `otel.db_client_connection_pending_requests` | `db.client.connection.pending_requests` | requests | Requests waiting for a connection |
| `otel.db_client_connection_timeouts` | `db.client.connection.timeouts` | timeouts | Connection requests that timed out |
| `otel.db_client_connection_wait_time.sum`<br>`otel.db_client_connection_wait_time.count` | `db.client.connection.wait_time` (histogram) | s | Time spent waiting for a connection from the pool |
| `otel.db_client_connection_create_time.sum`<br>`otel.db_client_connection_create_time.count` | `db.client.connection.create_time` (histogram) | s | Time to open a new connection |
| `otel.db_client_connection_use_time.sum`<br>`otel.db_client_connection_use_time.count` | `db.client.connection.use_time` (histogram) | s | Time between taking a connection from the pool and returning it |

#### JVM

| Sematext key | OpenTelemetry metric | Unit | Description |
|:--|:--|:--|:--|
| `otel.jvm_memory_used` | `jvm.memory.used` | bytes | Memory in use |
| `otel.jvm_memory_committed` | `jvm.memory.committed` | bytes | Memory committed by the JVM |
| `otel.jvm_memory_used_after_last_gc` | `jvm.memory.used_after_last_gc` | bytes | Memory in use after the most recent garbage collection |
| `otel.jvm_gc_duration.sum`<br>`otel.jvm_gc_duration.max` | `jvm.gc.duration` (histogram) | s | Garbage collection pause duration |
| `otel.jvm_thread_count` | `jvm.thread.count` | threads | Live threads |
| `otel.jvm_class_loaded` | `jvm.class.loaded` | classes | Classes loaded since the JVM started |
| `otel.jvm_class_count` | `jvm.class.count` | classes | Classes currently loaded |
| `otel.jvm_cpu_recent_utilization` | `jvm.cpu.recent_utilization` | ratio | Recent CPU utilization of the JVM process |

#### Process

| Sematext key | OpenTelemetry metric | Unit | Description |
|:--|:--|:--|:--|
| `otel.process_cpu_count` | `process.cpu.count` | CPUs | CPUs available to the process |
| `otel.process_cpu_time` | `process.cpu.time` | s | CPU time used by the process, by `process_cpu_state` |
| `otel.process_memory_usage` | `process.memory.usage` | bytes | Physical memory (RSS) used by the process |
| `otel.process_thread_count` | `process.thread.count` | threads | Threads in the process |

#### .NET

| Sematext key | OpenTelemetry metric | Unit | Description |
|:--|:--|:--|:--|
| `otel.process_runtime_dotnet_gc_collections_count` | `process.runtime.dotnet.gc.collections.count` | collections | Garbage collections, by `generation` |
| `otel.process_runtime_dotnet_gc_objects_size` | `process.runtime.dotnet.gc.objects.size` | bytes | Size of objects on the managed heap |
| `otel.process_runtime_dotnet_assemblies_count` | `process.runtime.dotnet.assemblies.count` | assemblies | Loaded assemblies |
| `otel.process_runtime_dotnet_exceptions_count` | `process.runtime.dotnet.exceptions.count` | exceptions | Exceptions thrown |

These names come from the `OpenTelemetry.Instrumentation.Runtime` package. The metrics built into .NET 9 and later use different names (`dotnet.*`) and do not appear in the .NET reports.

#### Python (CPython)

| Sematext key | OpenTelemetry metric | Unit | Description |
|:--|:--|:--|:--|
| `otel.process_runtime_cpython_cpu_utilization` | `process.runtime.cpython.cpu.utilization` | ratio | CPU utilization of the Python process |
| `otel.process_runtime_cpython_cpu_time` | `process.runtime.cpython.cpu_time` | s | CPU time used by the Python process |
| `otel.process_runtime_cpython_thread_count` | `process.runtime.cpython.thread_count` | threads | Python threads |
| `otel.process_runtime_cpython_context_switches` | `process.runtime.cpython.context_switches` | switches | Voluntary and involuntary context switches |
| `otel.process_runtime_cpython_memory` | `process.runtime.cpython.memory` | bytes | Python process memory, RSS and VMS |

These names come from the `opentelemetry-instrumentation-system-metrics` package.

#### System

| Sematext key | OpenTelemetry metric | Unit | Description |
|:--|:--|:--|:--|
| `otel.system_cpu_utilization` | `system.cpu.utilization` | ratio | Host CPU utilization, by `state` |
| `otel.system_memory_usage` | `system.memory.usage` | bytes | Host memory in use, by `state` |
| `otel.system_memory_utilization` | `system.memory.utilization` | ratio | Host memory utilization |
| `otel.system_disk_io` | `system.disk.io` | bytes | Disk bytes read and written, by `direction` |
| `otel.system_disk_operations` | `system.disk.operations` | operations | Disk read and write operations, by `direction` |
| `otel.system_network_io` | `system.network.io` | bytes | Network bytes received and transmitted, by `direction` |
| `otel.system_network_packets` | `system.network.packets` | packets | Network packets, by `direction` |
| `otel.system_network_errors` | `system.network.errors` | errors | Network errors |
| `otel.system_network_dropped_packets` | `system.network.dropped_packets` | packets | Dropped network packets |
| `otel.system_network_connections` | `system.network.connections` | connections | Network connections, by `state` |
| `otel.system_thread_count` | `system.thread_count` | threads | Threads on the host |

Node.js, Go, PHP, and Ruby services get the HTTP and database reports, but there are no runtime-specific reports for them yet.

## Reports

OpenTelemetry Monitoring integration reports help you monitor your services and understand how they behave. The first set consists of **generic reports** under the main category, which support metrics from multiple SDKs and provide a high-level view of service performance. These reports help you quickly identify potential issues and can be grouped or filtered by service for more detailed investigation. The second set consists of **SDK-specific reports**, which capture metrics unique to each service and provide insights tailored to the particular behavior and characteristics of that programming language. Together, these reports offer both a broad overview and SDK-specific visibility, helping you understand and optimize your applications.

### Service Health Report

Provides HTTP service monitoring focused on request performance, reliability, and traffic patterns using OpenTelemetry metrics.

##### Operational Health Metrics

- **Total Requests** - Volume of incoming traffic to track usage patterns
- **Average Response Time** - Calculate from duration sum/count to identify performance trends
- **Success Rate** - Ratio of 2XX responses vs total requests to measure reliability

##### Performance Analysis

- **Hourly Request Count** - Traffic patterns over time to identify peak hours and unusual spikes
- **Max Durations** - Outlier detection for slowest requests
- **Duration Analysis** - Compare max vs average response times to spot performance degradation

##### Response Time Distribution

- Categorizes requests into **fast** (up to 750 ms), **moderate** (750 ms to 7.5 s), and **slow** (over 7.5 s) buckets
- Helps identify if slowdowns affect all requests or specific segments
- Enables capacity planning by understanding response time patterns

##### Error Tracking

- **HTTP Status Distribution** pie chart breaks down 1XX, 2XX, 3XX, 4XX, and 5XX responses
- Quickly spot error rate increases or unusual redirect patterns

![OTEL Monitoring Service Health](/docs/images/integrations/otel-monitoring-service-health.png)

### Performance Summary Report

Request duration and latency analysis across all services

##### Performance Comparison Metrics
- **Avg Server Response Time** - Calculated server-side request processing time in milliseconds
- **Avg Client Call Duration** - Outbound HTTP request duration from client perspective in milliseconds
- **Average Response Time Comparison** - Side-by-side trend chart comparing server vs client average response times over time

##### Response Time Distribution Analysis
- **Response Time Comparison (server vs client requests)** - Categorizes both server and client requests into three performance tiers:
  - **Fast** (up to 750 ms) - Optimal performance range displayed in green tones
  - **Moderate** (750 ms to 7.5 s) - Acceptable performance range in orange tones
  - **Slow** (over 7.5 s) - Concerning performance requiring attention in red/brown tones
- Enables identification of whether latency originates from server processing or client-side calls

##### Error Analysis
- **Error Rate Comparison** - Tracks total errors (4XX + 5XX) for both server and client requests
- **Server 5XX vs Client 5XX** - Isolates server errors to distinguish infrastructure issues from client-side problems
- Helps pinpoint whether errors stem from internal services or external dependencies

![OTEL Monitoring Performance Summary](/docs/images/integrations/otel-monitoring-performance-summary.png)

### Cross-Service Report

Compare HTTP performance between different services

#### Service Performance Metrics
- **Avg Response Time per Service** - Big number display showing average response time grouped by service name
- Calculated from duration sum/count metrics, converted to milliseconds
- Enables quick identification of slowest services

#### Service Comparison Chart
- **Avg Response Time per Service** - Time-series chart displaying response time trends for each service
- Grouped by `service.name` tag to track individual service performance
- Helps identify service degradation patterns and compare relative performance

![OTEL Monitoring Cross Service](/docs/images/integrations/otel-monitoring-cross-service.png)

### Client Performance Report

Monitor outbound HTTP requests made by your services

#### Request Duration by Method
- **HTTP Client Request Duration** - Tracks average response time for each HTTP method
- Calculated as (sum/count) × 1000 to convert seconds to milliseconds

#### Request Volume Analysis
- **Client Request** bar chart - Shows request count distribution across HTTP methods
- Helps understand which operations dominate client-side traffic

#### Status Code Tracking
- **Response Status Distribution** pie chart - Breaks down client responses by status category

#### Error Rate Monitoring
- **Client Error Rate** - Displays both error count (4XX + 5XX) and total requests
- Enables calculation of error percentage for client-side calls

![OTEL Monitoring Client Performance](/docs/images/integrations/otel-monitoring-client-performance.png)

### Database Performance Report

Monitor database connection pool health and query performance

#### Connection Pool Overview
- **Total Active Connections** - Current number of active database connections
- **Connection Timeouts** - Count of connection timeout events
- **Avg Response Time** - Average time spent waiting for a connection from the pool, in milliseconds. This is connection wait time, not query execution time

#### Pool Efficiency Metrics
- **Pool Efficiency** - Displays used, idle, and total connections
- **Connection Pool Status** pie chart - Visual breakdown of used vs idle connections

#### Capacity Management
- **Pool Capacity vs Usage** - Stacked bar chart comparing used connections against max pool size
- Grouped by connection pool name for multi-database monitoring
- Helps identify pools approaching capacity limits

#### Performance Bottlenecks
- **Pending Requests Over Time** - Area chart tracking queued connection requests by pool
- **Connection Timeouts by Pool** - Bar chart highlighting which pools experience timeout issues

#### Connection Lifecycle Metrics
- **Connection Performance Metrics** - Tracks three key timing phases:
  - **Create Time** - Time to establish new database connections
  - **Wait Time** - Time spent waiting in queue for available connection
  - **Use Time** - Active connection usage duration

![OTEL Monitoring Database Performance](/docs/images/integrations/otel-monitoring-database-performance.png)

### Java-specific JVM Runtime Report

Complete JVM runtime monitoring

#### Memory Metrics
- **Memory Used** - Current JVM memory consumption in bytes
- **Memory Utilization** - Percentage of committed memory being used
  - Color-coded thresholds:
    - Critical: >85% utilization
    - Warning: >70% utilization
    - Healthy: ≤70% utilization

#### Resource Tracking
- **Thread Count** - Maximum number of active JVM threads
- **Loaded Classes** - Current count of loaded classes in JVM

#### Detailed Charts
- **Memory Utilization** - Stacked area chart showing used vs committed memory
- **GC Duration** - Bar chart displaying maximum garbage collection pause times
- **Thread Count** - Line chart tracking thread count over time
- **Class Count** - Line chart monitoring total loaded classes

![OTEL Monitoring Java JVM Runtime](/docs/images/integrations/otel-monitoring-java-jvm-runtime.png)

### Java-specific Memory Analysis Report

JVM memory usage and garbage collection analysis

#### Current State Metrics
- **Current Memory** - Real-time memory usage in bytes (average aggregation)
- **Avg GC Duration** - Average garbage collection duration in milliseconds
- **Max GC Pause** - Longest garbage collection pause time (critical for latency-sensitive applications)

#### Memory & GC Correlation
- **Memory Usage & GC Events** - Dual-metric chart displaying average memory used vs memory after last GC
- Helps identify memory leak patterns and GC efficiency

#### GC Performance Analysis
- **GC Duration Analysis** - Compares average vs maximum GC duration
- Identifies GC pause outliers affecting application performance

![OTEL Monitoring Java Memory Analysis](/docs/images/integrations/otel-monitoring-java-memory-analysis.png)

### Java-specific System Resource Report

System-level resource consumption tracking

#### CPU Monitoring
- **System CPU Usage** - Displays both average and max CPU utilization percentages
- **System CPU Utilization** - Area chart with gradient showing average CPU usage trends

#### Memory Tracking
- **Memory Usage** - Dual metric displaying memory usage vs memory utilization as percentage of committed memory
- **System Memory** - Stacked area chart showing used vs free memory (titled System CPU Utilization in the report)

![OTEL Monitoring Java System Resource](/docs/images/integrations/otel-monitoring-java-system-resource.png)

### .Net-specific CPU & Memory Report

Track process CPU and memory utilization for .NET applications

#### Resource Usage Metrics
- **CPU Usage** - Calculated as (cpu_time / cpu_count) × 100 for percentage utilization
- **Physical Memory Usage** - RSS (Resident Set Size) in bytes showing actual RAM consumption
- **Thread Count** - Displays average and maximum thread counts

#### CPU Utilization Breakdown
- **CPU Usage** - Stacked area chart separating user CPU time and system CPU time
- Helps identify whether CPU is spent in application code vs system calls

![OTEL Monitoring Dotnet CPU & Memory](/docs/images/integrations/otel-monitoring-dotnet-cpu-memory.png)

### .Net-specific Garbage Collection Report

Monitor .NET garbage collection patterns and heap management

#### Generation Collection Rates
- **Gen 0 Collections** - Frequent, fast collections for short-lived objects
- **Gen 1 Collections** - Medium-lived objects
- **Gen 2 Collections** - Expensive collections for long-lived objects
  - High Gen2 rates indicate potential memory issues or large object heap problems
- **Total Heap Occupied** - Current heap size in bytes

#### Collection Trends
- **Cumulative GC Collections Over Time** - Stacked area chart showing total collections by generation

#### Collection Rate Analysis
- **GC Collection Rate by Generation** - Line chart with points tracking collection frequency
- **GC Collection Distribution** pie chart - Proportional breakdown of collections across generations

![OTEL Monitoring Dotnet Garbage Collection](/docs/images/integrations/otel-monitoring-dotnet-garbage-collection.png)

### .Net-specific Assembly & Exceptions Report

Monitor assembly loading and exception patterns

#### Assembly Management
- **Loaded Assemblies** - Current count of loaded assemblies 
  - Useful for detecting assembly leak issues
- **Assembly Growth** - Line chart tracking assembly count over time
  - Sudden increases may indicate dynamic loading issues

#### Exception Monitoring
- **Total Exceptions** - Cumulative exception count 
- **Exception Rate** - Average exception rate over time
- Helps identify error hotspots and application stability issues

![OTEL Monitoring Dotnet Assembly & Exceptions](/docs/images/integrations/otel-monitoring-dotnet-assembly-exceptions.png)

### Python-specific CPython Runtime Report

CPython runtime performance monitoring

#### CPU Metrics
- **CPU Utilization** - Process CPU usage as percentage 
- **CPU Time (Cumulative)** - Tracks total CPU time consumed

#### Thread & Context Management
- **Thread Count** - Average number of active Python threads 
- **Context Switches** - Cumulative context switch tracking voluntary switches vs involuntary switches

![OTEL Monitoring Python Runtime](/docs/images/integrations/otel-monitoring-python-runtime.png)

### Python-specific Memory Management Report

Python process memory usage patterns

#### Memory Overview
- **Memory Usage** - Dual display showing physical RAM usage vs virtual memory size

#### System Memory Analysis
- **System Memory** - Stacked area chart with gradient showing used memory vs free memory
- **System Memory Utilization** - Percentage view of memory usage 

#### Process Memory Tracking
- **Process Memory Usage** - Stacked area chart comparing VMS vs RSS
- Helps identify memory leaks and allocation patterns

![OTEL Monitoring Python Memory Management](/docs/images/integrations/otel-monitoring-python-memory-management.png)

### Python-specific System Performance Report

System-level performance and context switching

#### CPU Monitoring
- **CPU User** - System CPU usage for user processes as percentage
- **System CPU Utilization by State** - Area chart breaking down CPU usage by state (user, system, idle, etc.)

#### Disk Performance
- **Disk** - Tracks disk I/O: Read vs Write
- **Disk Operations** - Stacked area chart with gradient for write/read operations

#### Network Monitoring
- **Net Errors** - Count of network errors
- **Network I/O** - Line chart tracking: Receive vs Transmit
- **Network Packets** - Line chart showing packet counts: Receive vs Transmit
  
![OTEL Monitoring Python System Performance](/docs/images/integrations/otel-monitoring-python-system-performance.png)

### Python-specific Process Analysis Report

Process thread management and CPU analysis

#### Process Metrics
- **Process Threads** - Average thread count 
- **Process CPU** - CPU utilization percentage
- **System User CPU** - System-wide user CPU percentage
- **RSS Memory** - Physical memory usage 
- **Active Connections** - Number of established network connections

#### Comparative Analysis
- **Thread Count Comparison** - Compares: Process vs System Threads
- **CPU Utilization Comparison** - Overlays: Process CPU vs System CPU

#### CPU Percentiles
- **CPU Utilization Percentiles** - Multi-percentile view:
  - P50 (Median) 
  - P95 
  - P99
- Helps identify CPU usage distribution and outliers

#### Network Connections
- **Network Connections by State** - Tracks connections:
  - Established
  - Time Wait 
  - Close Wait
- Useful for identifying connection leak or timeout issues

![OTEL Monitoring Python Process Analysis](/docs/images/integrations/otel-monitoring-python-process-analysis.png)

## Default Metric Alerts

Pre-configured [alert rules](/docs/guide/alerts-guide) will notify you about the conditions below. They are regular alert rules: you can change their thresholds, disable them, or add notification hooks in the App's alert rules.

- **HTTP Server Error Rate Anomaly Alert**: Alerts when services exhibit abnormal spikes in 4xx/5xx HTTP response codes, indicating application issues, bad requests, or service degradation. 
- **HTTP Client Error Rate Anomaly Alert**: Alerts when services experience abnormal spikes in 4xx/5xx errors from outbound HTTP calls to dependencies. Indicates issues with downstream services, API misconfigurations, or authentication problems affecting external integrations.
- **HTTP Client Latency Anomaly Alert**: Alerts on unusual increases in outbound HTTP request response times, grouped by service and route. Detects performance degradation in downstream dependencies that often precedes complete failures and impacts user experience.
- **HTTP Server Latency Anomaly Alert**: Alerts on unusual increases in server-side request processing time, grouped by service and HTTP route. Detects performance degradation from application code issues, resource contention, or downstream dependency slowness that impacts user-facing response times.
- **Database Connection Pool Timeout Alert**: Alerts when database connection timeout events exceed 5 occurrences within a 10-minute period, indicating the database layer is struggling to handle connection requests. Early warning sign of database saturation or connectivity issues.
- **Database Connection Pool Saturation Alert**: Alerts when pending database connection requests exceed 10 within a 10-minute window, signaling that the connection pool is at or near capacity. Indicates insufficient database connection resources or slow query execution blocking connections.
- **JVM Memory Pressure Alert**: Alerts when JVM memory utilization exceeds 85% of committed memory for 5 minutes, indicating potential memory exhaustion. Warns of approaching out-of-memory conditions that could cause application crashes or severe performance degradation.
- **JVM Long Garbage Collection Pauses Alert**: Alerts when JVM garbage collection pauses exceed 1 second within a 5-minute window. Long GC pauses cause application freezes, request timeouts, and degraded user experience, often indicating memory pressure or inefficient memory usage patterns.
- **High CPU Usage Alert**: Alerts when process CPU utilization exceeds 70% over a 10-minute period. Indicates compute resource saturation that can lead to request queueing, increased latency, and potential service instability.
- **Database Query Performance Degradation Alert**: Alerts on anomalous increases in average connection use time (`otel.db_client_connection_use_time`) over a 10-minute window. Use time is how long the application holds a connection taken from the pool, so it grows with slow queries, long transactions, lock contention, or database resource constraints.

