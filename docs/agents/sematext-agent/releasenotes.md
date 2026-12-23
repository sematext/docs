title: Sematext Agent Release Notes
description: Features and improvements releases for the Sematext Agent

Sematext Agent is a dynamic project with frequent releases. This Changelog contains only important changes, new features, and critical bug fixes. To install or upgrade the Sematext Agent, make sure to follow the Sematext Agent Installation instructions provided in Sematext Cloud and refer to our [FAQ section](/docs/monitoring/spm-faq/#agent-updating) for further assistance on agent updating.

<!-- Template:

## Version X.X.X

Date: MM D, YYYY

### New Features

NULL

### Improvements

NULL

### Bug Fixes

NULL

### Action Required Changes

NULL

### Breaking Changes

NULL

### Deprecation Notice

NULL

### Packaging and Installation

NULL

-->

## Version 4.13.0

Date: December 12, 2026

### New Features

- **OpenCode and pi on macOS, Windows, and WSL**: [AI Agent Watch](/docs/ai-agent-watch/) now supports the OpenCode (1.x and 2.x) and pi (1.6 or later) CLIs alongside Claude Code and Codex. Review their sessions, tool calls, file reads and writes, token usage, costs, and PII findings, and use [governance policies](/docs/ai-agent-watch/governance/policies/) to block their tool calls before they run. The same one-time setup covers all four; see [Setup instructions](/docs/ai-agent-watch/macos-windows/).
- **Monitored AI Provider Accounts**: AI Agent Watch can now limit what it reports to your company's own Claude organizations and ChatGPT workspaces. Account owners and admins list them under **AI Agent Watch > Settings > AI Provider Accounts**. A session signed in to an unlisted account of the same vendor, such as a personal Claude login on a work laptop, is not sent to Sematext Cloud. A vendor with no accounts listed is not filtered, so nothing changes until you add one.

### Improvements

- **AI Agent Session and Prompt IDs**: Every AI Agent Watch event now carries the ID of the prompt that caused it, on every OS. A session's ID is now the AI agent's own, such as Claude Code's session ID or Codex's thread ID, so it no longer depends on the OS, and a resumed session keeps it.
- **AI Agent Tool Call Timing on macOS and Windows**: A tool call is now timestamped when the tool starts instead of when it returns, as on Linux. A 3-second command spans 3 seconds and comes before the events it caused.
- **Service Versions and Deploys**: Sematext Agent now reports what each process runs: the container image as the pod spec names it, the image ID, the Deployment revision, `service.version` from the OpenTelemetry environment variables, and the executable's build IDs. On Kubernetes the image used to come from the container runtime, which can name a different tag of the same image. Sematext Cloud uses these values to show each service instance's image and to [detect deploys](/docs/service-monitoring/services/deployments/#detected-deploys).
- **API Radar Service Names Outside Kubernetes**: Outside Kubernetes, Sematext Agent now sends a process's `OTEL_SERVICE_NAME` with its API Radar data, so a service running on many hosts shows up as [one service](/docs/service-monitoring/services/#what-counts-as-a-service).

### Bug Fixes

- AI Agent Watch no longer shows a session as in progress forever after Sematext Agent stops or crashes under it. A stop now ends every open session, and after a crash the next start sends the ends the previous run saved.
- Sematext Agent's eBPF programs now load on Fedora 44 and other distributions running kernel 7.1 or newer built with pahole 1.31. None loaded there, so Network Map and AI Agent Watch sent nothing and governance policies were not enforced.
- Fixed Claude Code calls on Linux with a reply over 128 KB showing no model, the status `MODEL_NOT_FOUND`, and a cost of $0. Their model, service tier, and 1-hour cache writes are now reported.
- On Linux, pi installed from npm now reports its own version instead of the version of `env`.
- Resolved an issue where Kubernetes events were stored more than once, when an event repeated or expired or its batch was resent, and some were dropped in bursts.
- Sematext Agent now keeps sending infra metrics to a service's Monitoring App when the service restarts with a new PID on a host outside Kubernetes, for example when needrestart restarts it after an unattended upgrade. They used to stop until Sematext Agent itself restarted, and since the Monitoring Agent's own metrics kept arriving, only the OS charts, such as CPU and memory, had a gap.

### Packaging and Installation

- On macOS and Windows, `st-agent ai-agent-watch install`, `check`, and `remove` now take all four AI CLIs when none is named. `install` used to set up only Claude Code and Codex.
- The Windows MSI has a new **Set up AI Agent Watch** page, checked by default, that runs `install`. Uninstalling runs `remove`, which takes out what `install` wrote and keeps the user's own settings. It does not touch WSL distros, you need to run WSL install command yourself.
- Windows MSI now also offers to keep the current settings or change them.
- On macOS, `brew uninstall --zap sematext/tap/sematext-agent` now also takes AI Agent Watch out of the AI Agents. A plain `brew uninstall` leaves it in place, so run `sudo st-agent ai-agent-watch remove` before it.

## Version 4.7.0

Date: November 20, 2026

### New Features

- **AI Agent Watch on macOS, Windows, and WSL**: [AI Agent Watch](/docs/ai-agent-watch/) now supports Claude Code and Codex running in terminals, desktop apps, and IDE extensions on macOS, Windows, and WSL. Review sessions, token usage, calculated costs, tool calls, and file activity alongside Linux agents. Use [PII detection](/docs/ai-agent-watch/pii-categories/) to find sensitive information in prompts, tool arguments, and tool output, and [governance policies](/docs/ai-agent-watch/governance/policies/) to block supported tool calls. Sensitive findings are masked on the machine before being sent to Sematext Cloud. Each machine requires a one-time setup; see [Setup instructions](/docs/ai-agent-watch/macos-windows/) and [Platform Support](/docs/ai-agent-watch/platform-support/).
- **Network Map Process Types**: Processes that are not a known service are now typed by the language they are written in: Go, Rust, Java, .NET, Python, Ruby, PHP, Node.js or C++.

### Improvements

- **AI Agent Names**: GitHub Copilot in VS Code now shows up as one agent, GitHub Copilot, instead of one `unknown (<host>)` agent per Copilot host. Cursor, Windsurf, Tabnine, Augment Code, Qodo, Sourcery and PearAI are named after their tool the same way.

### Bug Fixes

- Resolved an issue where Sematext Agent could exceed its memory limit on CI build nodes and on busy hosts with Network Map enabled.
- On hosts outside Kubernetes, a JVM service with a fixed JMX port, such as Kafka or ZooKeeper, that restarted shortly after Sematext Agent started now gets its Monitoring Agent. It could stay unmonitored until Sematext Agent was restarted.
- On Linux, AI Agent Watch again reports model, token usage and cost for the latest Claude Code and Codex versions.
- On Linux, Claude Code's own `grep` and `find` calls, and commands run in Codex's sandbox, no longer show up as separate zero-second sessions. They now count under the session they belong to.
- AI Agent Watch no longer reports `noreply@anthropic.com`, the address Claude Code adds for commit attribution, as sensitive data.
- Network Map no longer sends duplicate connection data, or loses some of it, on hosts with many connections.
- On hosts outside Kubernetes, Network Map now shows OpenSearch, Kafka and ZooKeeper with their own service type instead of switching between it and `jvm`.
- Network Map and Fleet & Discovery now show the same service type for a process.

### Packaging and Installation

- The Windows MSI now also installs the agent as `st-agent.exe` on the system PATH, so commands match Linux and macOS. `st-agent-amd64.exe` stays, so existing scripts keep working.
- On macOS and Windows, Sematext Agent now listens on `127.0.0.1` ports 4347 and 4348 for telemetry from Claude Code and Codex and 4349 for Governance hooks by default. See [Ports and turning it off](/docs/ai-agent-watch/macos-windows/#ports-and-turning-it-off).

## Version 4.6.1

Date: October 15, 2026

### Improvements

- **Solr 10 Monitoring**: Solr 10 is now supported. Solr 10 replaced its JMX metrics with a Prometheus endpoint, so it reported JVM metrics only. Its metrics now arrive under the existing names and tags, so the current Solr dashboards work unchanged.

### Bug Fixes

- Automatic setup now connects to JVMs running a Java security manager, which is Solr's default on Java 17 to 23. The JMX connector it injects failed to start there, so Solr 9 and 10 sent no Solr metrics. The connector also uses one port now instead of two.

## Version 4.6.0

Date: October 12, 2026

### New Features

- **AI Agent Watch Governance**: AI Agent Watch can now block what AI agents do, not only report it. Policies set in Sematext Cloud deny commands, file access and network destinations before they happen, can be scoped by host, cluster, namespace, pod or agent, and every block is reported as an event. Requires Linux kernel 5.17 or newer with BPF-LSM. See the [Governance documentation](/docs/ai-agent-watch/governance/).
- **API Radar**: This release introduces [API Radar](/docs/service-monitoring/api-radar/), a catalog of the HTTP APIs your services serve and call, built from their traffic with no instrumentation. Each endpoint shows method, route, status codes and latency, attributed to the serving and calling workloads. It is enabled together with Network Map.
- **macOS Support**: Sematext Agent now runs on macOS, on Apple Silicon and Intel. Macs report infra metrics, top processes, hardware inventory and launchd services, and can receive OpenTelemetry data.

### Bug Fixes

- An AI agent no longer shows up twice in AI Agent Watch, once with its version and once with an empty one. The version is now resolved before the session starts, so the first events of a session carry it too.

### Packaging and Installation

- macOS packages are published as the Homebrew casks `sematext/tap/sematext-agent` (stable releases) and `sematext/tap/sematext-agent-beta` (every release, including release candidates).

## Version 4.5.3

Date: September 25, 2026

### Bug Fixes

- Sematext Agent 4.5.2 did not start on Linux hosts with glibc older than 2.34, such as Ubuntu 16.04 and CentOS 7, failing with `version 'GLIBC_2.32' not found`. The Linux binaries are now built against glibc 2.17. The Docker image and earlier versions were not affected.

## Version 4.5.2

Date: September 22, 2026

### Improvements

- **AI Agent Watch PII Scanning**: Scanning now runs over the conversation itself rather than the whole request body.
- **AI Agent Watch PII Findings**: A finding now shows the part of the value its rule matched, with masked context either side, instead of a row of stars. The value is still masked inside the Sematext Agent, on the host.
- **AI Agent Watch CPU Overhead**: The TLS resolution cache is keyed on the binary instead of the process, so a binary is scanned once rather than once per launch. Ten sequential runs of one Go binary went from ten scans to one.
- **AI Agent Watch Memory Use**: TLS capture queues now carry a byte budget alongside their slot count, lowering the worst case from several GB of retained copies to 128 MiB. WebSocket and HTTP/2 reassembly buffers are bounded as well.

### Bug Fixes

- AI agents built against recent BoringSSL are now detected, and the library is no longer fingerprinted by details that shift between its upstream builds. They previously produced no events at all, neither LLM calls nor PII findings.
- Request bodies larger than one TLS record are now read. A 40KB request arrives as three separate writes and only the first carries a start line, so everything above roughly 16KB was dropped and went unscanned.
- Agents running in several pods of the same image are no longer missed. Each container sees the image through an overlay mount of its own, so one file looked like several and the duplicate captures broke request reassembly.
- Network Map no longer ships host inventory records for accounts that have it disabled. One of the two emission paths skipped the account check, sending a record per host per minute for the receiver to reject.

## Version 4.5.1

Date: August 27, 2026

### Bug Fixes

- An AI agent is now identified by the hostname it presents in its own TLS handshake rather than by a reverse lookup of the destination address. Shared cloud frontends serve many hostnames from the same addresses, so an agent talking to one LLM provider could be labeled with another provider's domain.
- AI agents that write their TLS handshake with vectored I/O, some Java HTTP clients among them, are now detected. They previously produced no hostname signal at all and stayed invisible.
- Sensitive data scanning now covers requests that write their headers and body in separate calls, as Python's `http.client` does. The body was previously dropped as an unrecognized message.
- Traffic totals for the window in progress are now shipped when Sematext Agent stops, instead of being discarded. An ending agent session also flushes its own rollup only, rather than every session being tracked on the host.

## Version 4.5.0

Date: August 14, 2026

### New Features

- **AI Agent Watch**: This release introduces AI Agent Watch, visibility into the AI agents running on your infrastructure. Sematext Agent continuously discovers AI agents on the hosts it monitors, with no configuration and no changes to the agents themselves, and reports what they do: when a session starts and ends, which tools and shell commands they execute, which files they read, write, or rename, and which hosts they connect to. Outbound data is inspected on the host before it is encrypted, so credentials, keys, and personal data leaving through an HTTPS request are detected without a proxy in front of your agents. Every match is one-way encrypted on the host, so Sematext Cloud only ever receives the masked value. Collection happens in the kernel through eBPF, and every event is attributed to the host, cluster, namespace, and pod it came from. To get started, upgrade the Sematext Agent to 4.5.0 and enable AI Agent Watch for your Infra App in Sematext Cloud. AI Agent Watch requires a Linux kernel of 5.8 or newer. See the [AI Agent Watch documentation](/docs/ai-agent-watch/) for details.

### Improvements

- **Network Map Protocol Classification**: Protocol detection now stops after a bounded number of attempts per connection instead of re-running on every syscall for the life of the connection, lowering CPU overhead on hosts with long-lived TLS, Redis, MySQL, and Kafka connections.

### Bug Fixes

- Network Map no longer attributes live traffic to a closed connection's peer after the operating system reuses a file descriptor, which could show OpenSearch writes against a closed MySQL peer.
- Network Map now captures connections that reach the established state before the connect call returns. Same-node and loopback connections, such as an Nginx upstream dial to a ClusterIP on the same node, were missing from the map entirely.
- Enabling Network Map from Sematext Cloud no longer fails silently on the host when capture cannot start. The failure is now reported.
- A monitored service that restarted could stay unmonitored until Sematext Agent itself was restarted. Stale process entries are now reconciled periodically, so the restarted service is rediscovered.
- Resolved a race where the Monitoring Agent failed to attach to a service that was still starting up, for example OpenSearch binding its transport port before its HTTP port. The attach is now retried with backoff instead of latching as a permanent failure.

## Version 4.4.1

Date: July 21, 2026

### Bug Fixes

- Disk I/O rates for services on standalone (non-Kubernetes) hosts no longer show as zero in Network Map. They are now read from the service's cgroup instead of individual processes.
- Network Map connections no longer intermittently lose their protocol label. The periodic connection scan could re-report an already-classified connection as unclassified, causing edges with HTTP status codes to show a blank or Unknown protocol.

## Version 4.4.0

Date: July 13, 2026

### New Features

- **Network Map**: This release introduces Network Map, a real-time view of your infrastructure topology powered by eBPF. The agent observes network connections at the kernel level and builds a live map of your services, hosts, pods, containers, and processes, and how they communicate, across Kubernetes clusters and standalone hosts. It shows traffic volume, latency, and protocol details on every connection, resolves the domains your services talk to, and reports per-host CPU, memory, and disk and network I/O. To get started, upgrade the Sematext Agent to 4.4.0 and enable Network Map for your Infra App in Sematext Cloud. See the [Network Map documentation](/docs/network-map/) for details.
- **Container Lifecycle State**: The agent reports full container lifecycle state matching the Kubernetes containerStatus API. This includes termination details (exit code, signal, reason, start and finish times), waiting reasons such as CrashLoopBackOff and ImagePullBackOff, and the last termination state alongside the restart count.

### Improvements

- **Auto-Discovery Diagnostics**: When a discovered service cannot be enriched with container or pod metadata, the agent now logs a clear, user-visible message naming the service and the likely cause (unreachable container runtime socket or Kubernetes API, missing volume mounts or RBAC). Previously the service was dropped silently and discovery just looked empty.
- **Structured Agent Logs**: The agent's own logs moved to a structured format with key=value attributes, making them easier to filter and parse. Log severity levels are now uppercase (for example, ERROR).

### Bug Fixes

- Apache access log parsing now coerces the CLF `-` size placeholder to 0, so responses without a body (errors, HEAD requests, 304s) are no longer dropped during ingestion. Timestamp parsing also handles the Apache CLF time format, so events appear correctly in time-based views.
- Container restart counts are now tracked per container and sourced from the same pod data as termination state. This fixes rows where a restart count of zero appeared next to a termination reason, or the other way around.

## Version 4.3.5

Date: May 11, 2026

### Improvements

- **Log Shipper Compression**: Enabled gzip compression on the Sematext logs sink, reducing outbound bandwidth by an expected 5–10× on JSON-heavy log streams.
- **Trace Payload Compression**: Added zstd compression for OpenTelemetry trace payloads, preventing rejected requests when shipping large trace batches.
- **Metrics Compression**: Switched InfluxDB metrics publishing from gzip to zstd for better compression ratios and lower CPU overhead.
- **Log Shipper DaemonSet Tolerations**: The log shipper DaemonSet now inherits tolerations from the Sematext Agent DaemonSet, so log collection works on tainted nodes (e.g., control-plane) without extra configuration.
- **Auto-Discovery Log Noise**: Downgraded the `regcred` image pull secret warning to debug level on clusters that don't use image pull secrets.

### Bug Fixes

- Kubernetes log filters now correctly combine multiple include conditions. Label include rows are joined with OR instead of AND, while scope conditions (container name, namespace, message regex/contains) and excludes remain AND-joined.
- Resolved an issue where the log shipper could stop shipping logs after Kubernetes pod replacements (rolling restarts, scaling events) due to file handle and checkpoint state accumulation. Added `rotate_wait_secs` and `ignore_older_secs` to the `kubernetes_logs` source for safer state cleanup.
- Log shipper topology manager no longer panics on concurrent map writes during configuration reloads.
- Kubernetes `cluster.node.count` metric no longer reports inflated values caused by a race condition between scheduler startup and concurrent pipeline runs.

## Version 4.3.4

Date: April 15, 2026

### Bug Fixes

- ClickHouse multiline log parsing now correctly groups stack traces as single events instead of splitting them into individual entries. Timestamp parsing also handles both dot-separated (`YYYY.MM.DD`) and dash-separated (`YYYY-MM-DD`) formats.
- Auto-discovery no longer misattributes ClickHouse log files to the `clickhouse-watchdog` process. Both `.log` and `.err.log` files now correctly appear under the `clickhouse` service.

## Version 4.3.3

Date: April 1, 2026

### New Features

- **Logs-Only Mode**: New `infra.enabled` configuration flag allows running Sematext Agent in logs-only mode, disabling infrastructure metrics collection (CPU, memory, disk, network). Container discovery and leader election remain functional to support log rule delivery and DaemonSet management.

### Improvements

- **Metrics Publishing**: Added gzip compression for metrics payloads.
- **Log Auto-Discovery**: Reduced log noise by changing unrecognized file warnings from Warn to Debug level.

### Bug Fixes

- Sematext Agent no longer fails to fall through to containerd on containerd-only Kubernetes clusters when Docker is not available.
- Resolved an issue where an empty logs token could cause journal panics on oversized events. Added defense-in-depth guards to skip oversized journal entries and drop poisoned events during replay.

## Version 4.3.2

Date: February 11, 2026

### Improvements

- **Log Auto-Discovery**: Improved how log file paths are detected in eBPF-based discovery, reducing CPU overhead on systems with heavy I/O workloads.

## Version 4.3.1

Date: February 4, 2026

### Bug Fixes

- Resolved high CPU usage during log discovery on systems with heavy I/O workloads.

## Version 4.3.0

Date: February 2, 2026

### New Features

- **Container CPU Limit Percentage**: Added new `container.cpu.limit.percent` metric showing CPU usage as a percentage of the configured CPU limit. Enables meaningful alerting based on pod resource limits rather than node capacity, helping identify over-provisioned and under-provisioned pods.

### Improvements

- **Docker Runtime Images**: Upgraded Docker runtime images from Debian Bullseye to Bookworm (Debian 12), providing updated security packages and modern base images for containerized deployments.

### Bug Fixes

- Kubernetes NodeConditions now correctly reports the node name, fixing an issue where multiple nodes could overwrite each other's data.
- Resolved data race in hostname resolution that could cause intermittent agent restarts.
- kube-controller-manager metrics no longer fail to parse when zone labels contain embedded null bytes.

## Version 4.2.1

Date: January 8, 2026

### Bug Fixes

- Log shipper checkpoint entries now automatically clean up after 24 hours, preventing stale inode accumulation that could cause log shipping to stop after log rotation.
- Resolved goroutine leaks during command server outages that could cause OOMKills.
- Reverted log shipper data directory changes that were causing log duplications in Kubernetes.

## Version 4.2.0

Date: December 23, 2025

### New Features

- **OTel CLI All-Services Support**: Added support for managing all OpenTelemetry services at once via the CLI, making it easier to configure and control multiple OTel services simultaneously.
- **Image Pull Secrets for Auto-Discovery**: Added support for defining `imagePullSecrets` for pods spawned by auto-discovery, enabling use of private container registries.

### Improvements

- **Monitoring Agent Resource Configuration**: Removed hardcoded CPU and memory limits for Elasticsearch and Solr Monitoring Agents. These services now use the same configurable defaults as other services.
- **Log Shipper Resource Management**: Added configurable CPU and memory limits for the log shipper in both Kubernetes and Docker environments.
- **Log Shipper Reliability Enhancements**: Added disk buffer, retry configuration, and rate limiting options for the Elasticsearch sink to prevent data loss and backend overload during high-volume scenarios.

### Bug Fixes

- Resolved OpenSearch mapping conflict where `connection.remote_endpoint` was being used as both a primitive string and an object with nested fields.
- Custom Logs no longer generates empty include patterns for non-JSON files.
- CronJob metrics collection no longer crashes when a job has no StartTime.
- Changing a monitoring rule's token now properly detaches the old monitoring process.
- Resolved goroutine leaks in auto-discovery terminate handler and Monitoring Agent log publishers that could cause OOMKill.
- Resolved log shipper VRL syntax error that caused crash loops on nodes with journald log sources.
- Resolved concurrent map access issues that caused intermittent agent restarts.

## Version 4.1.0

Date: October 8, 2025

### Bug Fixes

- Resolved issue where we weren't able to get metrics for Elasticsearch deployments which have tiered data nodes.
- We now automatically detect if a service being monitored by our App Agent modifies and automatically trigger redeployment for the App Agent.


## Version 4.0.0

Date: August 28, 2025

### Improvements

- Migrated leader election mechanism from ConfigMaps to Leases for improved Kubernetes compatibility.
- Performance improvements.

### Breaking Changes

Due to our leader election changes, updating cluster roles is required.

#### kubectl Installation

Please re-apply `sematext-clusterroles.yaml` to your cluster.

```
kubectl apply -f https://sematext-installer.s3.amazonaws.com/sematext-clusterroles.yaml
```

After applying the new cluster roles, follow the agent upgrade steps from Sematext Cloud.

#### Helm Installation

Please update your `sematext` Helm repository.

```
helm repo add sematext https://cdn.sematext.com/helm-charts
helm repo update
```

Ensure you have at least version **1.8.0** of the `sematext-agent` Helm package.
```
> helm search repo sematext
NAME                   	CHART VERSION	APP VERSION	DESCRIPTION                                       
sematext/sematext-agent	1.8.0        	1.0        	Helm chart for deploying Sematext Agent and Log...
```

After updating the Helm chart, follow the agent upgrade steps from Sematext Cloud.

#### Troubleshooting

For any errors, check our [Sematext Monitoring FAQ](/docs/monitoring/spm-faq/).

## Version 3.10.1

Date: August 22, 2025

### New Features

- **OpenTelemetry Windows Support**: Added OpenTelemetry GUI support to the Windows installer, enabling OTel functionality on Windows environments.

### Improvements

- **Service Permissions**: Added services permission for service catalog functionality in the Helm chart.

### Bug Fixes

- **OTel CLI Type Flag**: Fixed type flag requirement for OpenTelemetry services commands in the CLI.

## Version 3.10.0

Date: August 4, 2025

### New Features

- **Kubernetes/Docker OpenTelemetry Support**: Added support for OpenTelemetry in Kubernetes and Docker environments via environment variables, including Helm chart support.
- **OTel Token Groups**: Introduced bulk service names support for OpenTelemetry configurations, allowing for more efficient management of multiple services.

### Improvements

- **Performance Optimizations**: 
  - Optimized journal retry loop and reduced memory usage for better system resource utilization.
  - Enhanced OTel receivers and Elasticsearch client performance to significantly reduce CPU usage.
- **Traces Configuration**: Added fallback support for `traces_receiver_url` property to improve trace collection reliability.

### Bug Fixes

- **Custom Logs**: Muted excessive logging for example `myapp-logs` application to reduce log noise.
- **Log File Management**: Enhanced log file lifecycle tracking to prevent duplicate log entries and improve data accuracy.
- **OTel Logs**: Disabled payload writing for OpenTelemetry logs to optimize performance and reduce storage overhead.

## Version 3.9.0

Date: June 20, 2025

### New Features

- **OpenTelemetry (OTel) Support (Preview)**: Initial support for OpenTelemetry is now available, allowing the agent to collect metrics, logs, and traces. This feature is currently in testing and is disabled by default.

### Improvements

- **Proxy Support Enhancements**:
  - Added proxy support for communication between the Sematext Cloud Command Server and the agent.
  - Introduced new proxy configuration options for the Monitoring Agent in Kubernetes and Docker.
  - Enabled proxy usage for the Logs-shipper.
- Added a mechanism to remove orphaned Monitoring Agent processes.

### Bug Fixes

- Resolved issues with re-spawning the Monitoring Agent and incorrect Apache PID selection.

### Packaging and Installation

- Docker image aliases have changed. The `latest` alias will no longer be published. Instead, we will publish `latest-{major}` tags to provide more stable releases when breaking changes occur.

## Version 3.8.0

Date: January 15, 2025

### New Features

- **Linux Logpack Support**: Introducing native Linux log collection capabilities, eliminating the need for the legacy log shipper. Configure using the new `include-linux-matches` setting in st-agent.yml.
- **Kubernetes Node Conditions**: Added support for monitoring Kubernetes node conditions, providing better visibility into node health and status.

### Improvements

- **Resource Management Settings**: Added fine-grained control over resource utilization:
  - Docker environments: New `container-cpu-set` and `container-mem-limit` settings for container resource management.
  - Baremetal environments: New `autodisco.agent.baremetal-memory-options` for memory optimization.
- **Windows Services Enhancements**:
  - Added DisplayName support for better service identification.
  - Introduced capability to consistently monitor top processes.
  
### Bug Fixes

- Enhanced text file detection algorithm during log discovery to capture previously missed log files.
- Fixed container CPU metrics collection by improving previous CPU delta calculations.

## Version 3.7.0

Date: September 23, 2024

### New Features
- **Windows Events**: Sematext Agent now supports collecting Windows Events. Stay tuned for the upcoming release of Windows Event Logs integration in Sematext Cloud.

### Improvements

- The agent owner reference has been added to the Log-shipper DaemonSet, ensuring automatic deletion of the Log-shipper DaemonSet when the Sematext Agent DaemonSet is deleted.
- A new error message has been added to notify users when Java is not present. This is a case for using Monitoring Agent without Java.

### Bug Fixes

- Fixed an issue that caused Kubernetes events to be duplicated by an edge-case.

## Version 3.6.0

Date: July 30, 2024

### New Features

- **Custom Logs Support**: Sematext Agent now supports configuring log shipping through a YAML file, `custom-logs.yml`. This feature allows users to specify log file locations and custom parsing rules, which is useful for log files not discovered automatically or when custom log parsing rules are needed. This release only includes support for Linux (baremetal). Support for Windows, Kubernetes, and Docker is coming soon. For more information, please refer to [Custom Logs Shipping](/docs/agents/sematext-agent/custom-logs) docs.

## Version 3.5.0

Date: July 9, 2024

### New Features

- **Windows Services**: We introduce metrics collection for Windows Services. The agent can now ship the status of your Windows Services. Stay tuned for the upcoming release of Windows Services monitoring integration in Sematext Cloud.

### Bug Fixes

- Fixed broken system-generators usage for Ubuntu-24.04 and Fedora-40.
- Fixed a string escaping issue that may affect defining passwords for the MySQL integration.

## Version 3.4.1

Date: May 15, 2024

### New Features

- [**Windows Support**](/docs/agents/sematext-agent/windows-installation/): We are excited to announce that Sematext Agent now supports monitoring Windows hosts. The Sematext Agent can collect a wide range of metrics about your Windows host, including CPU, memory, disk, network, and processes.

### Improvements

- Implemented a new billing system for CronJobs and Jobs that is more favorable to customers than existing container billing.
- Enhanced the reliability of the Kubernetes initialization structure.
- Corrected inaccurate information about `agent_started` events in Sematext Cloud that gave the impression the agent was frequently restarting.

### Bug Fixes

- Resolved a service discovery bug occurring with ElasticSearch version 8.
- Fixed a bug that affected reading Nginx configuration files, to enable discovery of your `server_status` path.
- Addressed specific scenario where pods were not being monitored when utilizing the Containerd runtime in Kubernetes.
- Resolved an edge-case bug occurring during discovering services via eBPF, which led to incorrect service IP addresses.

## Version 3.3.0

Date: March 5, 2024

### Improvements

- Updated the App-Agent command signature to prevent orphan processes after an Out-of-Memory (OOM) event occurs in the JVM.
- Enhanced log-discovery to automatically identify files named `*_log` as log files, without the need for fallback timestamp checking.

### Bug Fixes

- Fixed a service discovery edge-case bug when a cold start happens for the ElasticSearch baremetal service.

## Version 3.2.3

Date: January 31, 2024

### Improvements

- Started using "always-restart" feature in the log-shipping Systemd service to ensure its continuous operation, even in the event of an OOM-kill triggered by the kernel.
- Added File-Descriptor based log-discovery as a fallback to eBPF based log-discovery.
- Enhanced our capability to verify file modified-time values.

### Bug Fixes

- Added guessing `mount_id` offset value to fix broken eBPF based log-discovery for newer kernels.
- Fix discarding `gc.log` files for the Elasticsearch service.

## Version 3.2.2

Date: January 8, 2024

### Improvements

- Added `safe-to-evict` annotation to prevent downscaling issues for `st-jmx` Kubernetes pods.
- Added `org.elasticsearch.launcher.CliToolLauncher` signature to the Elasticsearch autodiscovery signatures.

### Bug Fixes

- Addressed a bug that was preventing the Sematext Agent from spawning monitoring [Monitoring Agent](/docs/agents/sematext-agent/app-agent/) pods in Google Kubernetes Engine (GKE) environments.

## Version 3.2.1

Date: November 11, 2023

### Improvements

- Metrics added: `system load percentage`, `swap total memory`, `OOM`, `process count`, `mem available`, `mem total`.
- Improved Kubernetes event fields to ensure unique identification.

### Bug Fixes

- Addressed a network detection problem specific to Docker Swarm.
- Resolved a nil pointer issue associated with Kubernetes CronJob.
- Implemented a fix to prevent the overwriting of empty Grok fields.

## Version 3.2.0

Date: October 19, 2023

### New Features

- Kubernetes Jobs and CronJobs monitoring: We introduce metrics collection for Kubernetes Jobs and CronJobs. You can check all supported Job and CronJob metrics in [this wiki](/docs/integration/kubernetes/#cronjob-overview-metrics).
- Kubernetes Controller Manager monitoring: We now support the collection of metrics from kube-controller. You can check all supported kube-controller metrics in [this wiki](/docs/integration/kubernetes/#kube-controller-metrics).
- Kubernetes Pod labels: We have added support for collecting metrics related to Kubernetes Pod Labels, allowing for more in-depth monitoring of your pods.
- MySQL General Logs support: In this update, we introduce support for parsing MySQL General Logs.

### Improvements

- Kubernetes API Server: We now monitor the API server even if the nodes are unreachable.
- Ship heartbeat failures from Etcd: We added a metric from Etcd that represents the heartbeat failures for that component.

### Bug Fixes

- Resolved log spam issue: In version 3.1.0, we identified a log spamming issue, and we are pleased to announce that this issue has been resolved. No more unnecessary log spam.
- Kafka signature issue: We've covered a new signature for Kafka that may affect auto-discovery.
- Set OpenSearch processes to `opensearch` group: We have updated the categorisation of OpenSearch processes to `opensearch` group instead of `jvm`.

### Action Required Changes

The new Kubernetes CronJobs monitoring requires additional cluster roles for proper functioning. If you are using Kubernetes, follow the installation method specific steps below:

#### kubectl Installation

Please re-apply `sematext-clusterroles.yaml` to your cluster.

```
kubectl apply -f https://sematext-installer.s3.amazonaws.com/sematext-clusterroles.yaml
```

After applying the new cluster roles, follow the agent upgrade steps from Sematext Cloud.

#### Helm Installation

Please update your `sematext` Helm repository.

```
helm repo add sematext https://cdn.sematext.com/helm-charts
helm repo update
```

Ensure that you have at least **1.3.0** version for the `sematext-agent` Helm package.
```
> helm search repo sematext
NAME                   	CHART VERSION	APP VERSION	DESCRIPTION                                       
sematext/sematext-agent	1.3.0        	1.0        	Helm chart for deploying Sematext Agent and Log...
```

After updating the Helm chart, follow the agent upgrade steps from Sematext Cloud.

## Version 3.1.0

Date: August 24, 2023

### New Features

- Varnish Cache monitoring support: With this update, Sematext Agent can now discover and collect metrics from your Varnish Cache service. Stay tuned for the upcoming release of Varnish Cache monitoring integration in Sematext Cloud.
- Support has been added for kube-proxy and API server monitoring in Google Kubernetes Engine (GKE) as part of our Kubernetes monitoring integration.

### Improvements

- We've fine-tuned data collection in the Kubernetes monitoring integration, resulting in improved performance and efficiency.
- Improved discovery for ElasticSearch integration: We have enhanced the ElasticSearch integration by excluding the unsupported `.log` files. Now, Sematext Agent will only discover and support `.json` files for ElasticSearch integration.
- Enriched Vector diagnostics information for baremetal, Kubernetes, and Docker setups.
- Introducing unified runtime metrics to provide a comprehensive view of system performance in the Kubernetes monitoring integration. You can check all supported runtime metrics in [this wiki](/docs/integration/kubernetes/#runtime-metrics).

### Bug Fixes

- Corrected inaccurate expected and live instance metrics within the Kubernetes monitoring integration.
- Added `/etc/machine-id` as a new option to obtain system UUID.
- Addressed MariaDB monitoring issue by adding `mariadbd` signature to the MySQL integration.

## Version 3.0.0

Date: July 25, 2023

### New Features

- [**Kubernetes Components**](https://kubernetes.io/docs/concepts/overview/components/) monitoring integration: We are excited to announce that Sematext Agent now supports monitoring of critical Kubernetes components, including **API Server**, **CoreDNS**, **kube-proxy**, **kubelet**, **Scheduler**, and **Etcd**. Gain deeper insights into your Kubernetes cluster's performance with this powerful integration. Check out [Kubernetes Monitoring Integration](/docs/integration/kubernetes/) for details.
- Varnish Cache logs parsing support: With this update, Sematext Agent can now parse fields from your Varnish Cache log messages. Stay tuned for the upcoming release of Varnish Cache logs integration in Sematext Cloud, enhancing your logging experience further.

### Improvements

- Improved discovery for OpenSearch integration: We have enhanced the OpenSearch integration by excluding the unsupported `.json` files. Now, Sematext Agent will only discover and support `.log` files for OpenSearch integration, ensuring a smoother experience.

### Bug Fixes

- Fixed incorrect `Not Configured` status for the log shipper: We have resolved the issue that was causing the log shipper to display an incorrect status message.

### Action Required Changes

The new Kubernetes Components monitoring integration introduces additional cluster roles for proper functioning. If you are using Kubernetes, follow the installation method specific steps below:

#### kubectl Installation

Please re-apply `sematext-clusterroles.yaml` to your cluster.

```
kubectl apply -f https://sematext-installer.s3.amazonaws.com/sematext-clusterroles.yaml
```

After applying the new cluster roles, follow the agent upgrade steps from Sematext Cloud.

#### Helm Installation

Please update your `sematext` Helm repository.

```
helm repo add sematext https://cdn.sematext.com/helm-charts
helm repo update
```

Ensure that you have at least **1.2.1** version for the `sematext-agent` Helm package.
```
> helm search repo sematext
NAME                   	CHART VERSION	APP VERSION	DESCRIPTION                                       
sematext/sematext-agent	1.2.1        	1.0        	Helm chart for deploying Sematext Agent and Log...
```

After updating the Helm chart, follow the agent upgrade steps from Sematext Cloud.

#### hostNetwork Setting Usage

In Kubernetes, the `hostNetwork` is a configuration option that allows a container to share the network namespace of its host node. Sematext Agent requires `hostNetwork: true` setting to monitor the control plane components. By default, the `hostNetwork` setting is set to `true` starting from version 3.0.0 of Sematext Agent.

If you want to turn off `hostNetwork` access, check [our docs about hostNetwork](/docs/agents/sematext-agent/kubernetes/hostnetwork/).

#### Troubleshooting

For any errors, check our [Sematext Monitoring FAQ](/docs/monitoring/spm-faq/).

## Version 2.3.0

Date: June 6, 2023

### New Features

- MySQL logs parsing support: We have enhanced the log parsing capabilities of Sematext Agent with this update. Your log messages can now be parsed more effectively, leading to improved visibility and analysis.

### Improvements

- Improved container fields: Sematext Agent now provides more comprehensive fields for containers in Kubernetes. We have introduced the missing `container.type` field, allowing for better categorization of containers. Additionally, we have added the new `container.image.tag` field, providing valuable information about container images for improved management and identification. For details, check [our docs about tags](/docs/tags/common-schema/#container-tags).

### Bug Fixes

- Fixed an edge case for tracer to check network packets via eBPF: We have addressed the issue that previously prevented the tracer from effectively checking network packets via eBPF. This fix improves the functionality and reliability of the tracer, ensuring accurate monitoring of network traffic.
- Fixed nil pointer issue for MySQL and resolved broken portmatcher for MySQL: We have resolved a nil pointer issue that affected MySQL, eliminating potential errors and ensuring smooth operation. Additionally, we fixed a broken portmatcher specifically for MySQL, allowing for accurate monitoring and analysis of MySQL environments.
- Fixed connection issue to MongoDB: We have resolved the issue caused by an outdated data collector.

### Packaging and Installation

- Introduced Beta version for Sematext Agent: This release includes the ability to install the Beta version of the Sematext Agent (currently available for Debian and Ubuntu distributions only).  To opt for the Beta version, install the `sematext-agent-beta` package instead of the standard `sematext-agent`. When you install `sematext-agent-beta` you will receive regular updates like 2.4.0, 2.4.1, 2.5.0, as well as release candidates like 2.4.0-rc.1, for example.

## Version 2.2.0

Date: May 10, 2023

### New Features

- Introducing a new command to gather information about Kubernetes Cluster Roles: This new feature enables our agent to collect Cluster Roles and provide more useful information in Sematext Cloud.
- HTTPS support for OpenSearch and ElasticSearch: Sematext-Agent now supports both HTTP and HTTPS. The agent automatically detects whether HTTPS is available and uses it accordingly.

### Improvements

- Rewritten agent app logs to be under `st-agent`: The Sematext Agent logs are now displayed under `st-agent`, resulting in cleaner and more organized dashboards.
- Removed unnecessary errors from Fleet/Agent Errors page: We've cleaned up some noise from the Fleet/Agent Errors page to improve your monitoring experience.

### Bug Fixes

- Fixed ClickHouse discovery service signature: We have addressed the issue that caused some log files to not be selected.
- Fixed empty data for Infra info page: This fix resolves the issue with delayed data on the Infra info page.
- Fixed non-displayed HTTP request codes for Apache Logs: We have corrected our log field generator for this case, ensuring that all HTTP request codes are properly displayed.

## Version 2.1.0

Date: April 6, 2023

### New Features

- OpenSearch logs parsing support: With this update, we now parse fields of your log messages. We will also be releasing OpenSearch logs integration soon to enhance your logging experience.

### Improvements

- Additional Kubelet metrics: You can now collect a wider range of metrics from your Kubelet nodes, providing you with greater visibility into the health and performance of your Kubernetes cluster.
- Logging process improvements: We have made several enhancements to our logging process to reduce noise and simplify logs shown in Fleet.

### Bug Fixes

- Fixed missing Docker container memory issue: We have resolved the issue where the Docker container memory was not being properly displayed.
- Fixed missing `[]*types.ContainerInfo` issue: We have addressed the issue where `[]*types.ContainerInfo` was missing.
- Fixed JVM garbage collection detection: We have corrected the issue where the JVM GC logs were being identified as logs of another type.
- Fixed log shipping in Docker Swarm for some cases: We have resolved the issue where log shipping was not working properly for Docker Swarm.

### Packaging and Installation

- CentOS 9 package was released.

## Version 2.0.0

Date: March 8, 2023

### New Features

- OpenSearch auto-discovery support. Now you can easily start to collect the metrics of your OpenSearch services. Check [**OpenSearch Monitoring Integration**](https://sematext.com/integrations/opensearch/) for more information.
- StatefulSets and DaemonSets metrics collecting support.

### Bug Fixes

- Swarm housekeeping functionality.

### Breaking Changes

We added StatefulSets and DaemonSets metrics collection support. This new feature requires some additional cluster roles. If you're using Kubernetes and you installed the agent with `kubectl`, please update the clusterroles before upgrading your agent by running the following command:

```
kubectl apply -f https://sematext-installer.s3.amazonaws.com/sematext-clusterroles.yaml
```
