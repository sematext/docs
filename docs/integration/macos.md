title: Sematext macOS Monitoring
description: Monitor Macs using a lightweight agent installed with Homebrew and visualize their metrics, processes, inventory and launchd services in Sematext Cloud

Sematext macOS Monitoring provides insights into your Macs, automatically monitoring host metrics, processes, hardware inventory and launchd services on Apple Silicon and Intel Macs. Check the following areas for more information:

- [Servers](/docs/monitoring/servers/)
- [Processes](/docs/monitoring/processes/)
- [Server Inventory](/docs/monitoring/inventory/#servers)
- [Events](/docs/events/), etc.

## How it works

A lightweight agent, called [Sematext Agent](/docs/agents/sematext-agent), is installed on your Mac with Homebrew and runs as a root LaunchDaemon. It sends all infrastructure data to an Infra App in Sematext Cloud, whose token is configured during the agent's installation.

To get started:

1. [Create an Infra App](/docs/monitoring/infrastructure/#create-an-infra-app) in Sematext Cloud.
2. Install Sematext Agent on each Mac you want to monitor:

    ```bash
    brew install --cask sematext/tap/sematext-agent
    sudo st-agent macos-service install --infra-token YOUR_INFRA_APP_TOKEN --region EU
    ```

    Use `--region US` if your Sematext Cloud account is in the US region.

See [Installing Sematext Agent on macOS](/docs/agents/sematext-agent/macos-installation/) for checking the service status, reading agent logs, upgrading, and uninstalling.

## Supported macOS versions

macOS Monitoring supports the following macOS versions:

- macOS 27 Golden Gate
- macOS 26 Tahoe
- macOS 15 Sequoia
- macOS 14 Sonoma
- macOS 13 Ventura

Both Apple Silicon and Intel Macs are supported. For more information, please refer to our [platform support policy](/docs/agents/sematext-agent/platform-support-policy/#macos) page.

## Infrastructure Reports

As soon as the Sematext Agent is installed, you can navigate to Sematext Cloud > Infrastructure section and access a wide variety of prebuilt reports. These reports contain live [infrastructure metrics](/docs/agents/sematext-agent/os-metrics/) (CPU, memory, disk, network) together with their historical data.

All the metrics can be filtered or grouped by each individual host among other [supported tags](/docs/tags/).

Some reports contain information about the [processes](/docs/monitoring/processes/) running on your Macs, and others show host properties such as the OS version, CPU, memory and disks, as part of [Inventory Monitoring](/docs/monitoring/inventory/#servers).

## macOS Services

Sematext Agent collects the status of the launchd jobs in the macOS system domain (the jobs `sudo launchctl list` shows) once a minute. Service collection is enabled by default.

### Metrics

| Name                                | Type   | Description                                         |
|-------------------------------------|--------|-----------------------------------------------------|
| `launchd.service.status`            | gauge  | `1` when the launchd job has a running process, `0` when it does not |
| `launchd.service.last_exit_status`  | gauge  | The exit status of the job's last run, as reported by `launchctl list` |
| `launchd.service.total`             | gauge  | The total number of launchd jobs                    |
| `launchd.service.total.running`     | gauge  | The number of launchd jobs with a running process   |
| `launchd.service.total.not_running` | gauge  | The number of launchd jobs without a running process |

Many launchd jobs start on demand and exit when their work is done, so a status of `0` is not by itself a failure. Watch the status of the jobs you expect to stay up, and a non-zero `launchd.service.last_exit_status`.

### Available Tags

|Tag name                 | Description                                     |
|-------------------------|-------------------------------------------------|
|`launchd.service.label`  | label of the launchd job, for example `com.apple.logd` |
|`launchd.service.pid`    | process ID of the launchd job, when it is running |

### macOS Services Reports

Two reports are available under Infrastructure > macOS in Sematext Cloud:

- **Services Overview**: the total, running and not running launchd jobs, the top services by resource usage, and a searchable table of every service with its host and status.
- **Top Services**: the status over time of core macOS services, such as `configd`, `mDNSResponder`, `logd`, `opendirectoryd`, `securityd`, `powerd`, `timed`, Spotlight (`mds`) and `WindowServer`, grouped by host.

## Out of the box alerts

Each time you create a new Infra App in Sematext Cloud, a number of pre-configured alerts are created as well, fine tuned to catch various issues and prevent your systems from going down.

Refer to our [infrastructure default alerts](/docs/monitoring/servers/#core-infrastructure-alerting) to learn more.

## OpenTelemetry

Sematext Agent on macOS can receive [OpenTelemetry](/docs/agents/sematext-agent/opentelemetry/) metrics, traces and logs from your applications and send them to Sematext. To ship OpenTelemetry logs, create a Logs App in Sematext Cloud and add its token to a [token group](/docs/agents/sematext-agent/opentelemetry/#2-configure-token-groups).

## AI Agent Watch

Sematext Agent **4.13 or later** supports [AI Agent Watch](/docs/ai-agent-watch/) for Claude Code, Codex, OpenCode and pi on macOS. See [AI Agent Watch on macOS, Windows and WSL](/docs/ai-agent-watch/macos-windows/) for the setup.

## Limitations

Log shipping (other than OpenTelemetry logs), Monitoring Integrations, package inventory, containers, Kubernetes, and Service Monitoring are not available on macOS. See [feature availability](/docs/agents/sematext-agent/platform-support-policy/#feature-availability) for the full list.

## Troubleshooting

If data does not show up, check the agent status with `st-agent macos-service status` and read the agent log at `/opt/spm/spm-monitor/logs/st-agent/st-agent.log`. See [Installing Sematext Agent on macOS](/docs/agents/sematext-agent/macos-installation/#how-to-check-sematext-agent-logs) for details.
