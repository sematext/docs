title: Troubleshooting Service Monitoring
description: Requirements and solutions for missing data, missing services, and incorrect service detection in Service Monitoring.

This guide covers requirements and common issues shared by Services, Network Map, and API Radar. For issues specific to the map, such as missing connections or slow rendering, see [Network Map Troubleshooting](/docs/network-map/troubleshooting/).

## Requirements

Service Monitoring requires:

**An Infra App** in your Sematext Cloud account. The Infra App collects infrastructure metrics and provides the foundation for Service Monitoring. If you don't have one, create one at [Sematext Cloud US](https://apps.sematext.com/ui/infrastructure/create) or [Sematext Cloud EU](https://apps.eu.sematext.com/ui/infrastructure/create).

**[Sematext Agent](/docs/agents/sematext-agent/installation/)** installed on your hosts. The minimum version depends on the feature:

| Feature | Minimum Sematext Agent version |
|---|---|
| Network Map | 4.5.2 |
| Services, API Radar | 4.5.3 |

The agent collects the eBPF-based network data that Service Monitoring is built on. Check each host's agent version in [Fleet](/docs/fleet/).

**Linux kernel 5.8 or later** for optimal performance. Service Monitoring uses eBPF ring buffers, which require kernel 5.8+. Older kernels work but with reduced performance and some limitations. Check your kernel version with `uname -r`.

Your kernel must also expose BTF, which is what lets the agent's eBPF programs run across different kernel versions. Every current distribution kernel provides it, but some minimal and appliance kernels do not. To check:

```
ls /sys/kernel/btf/vmlinux
```

If that file is missing, the kernel was built without BTF and Service Monitoring cannot collect data.

## Outdated Agents

Network Map and API Radar show a banner when some monitored hosts run an agent version older than the feature needs. This typically happens when agents were installed before the feature was available, or when some hosts haven't received agent updates.

To resolve this:

1. Click the banner to see which hosts have outdated agents, or use [Fleet](/docs/fleet/) to view all your agents and their versions
2. Update those agents to the minimum version in the [Requirements](#requirements) table, or to the latest version
3. The banner disappears once all agents are current

Follow the [Sematext Agent update instructions](/docs/agents/sematext-agent/installation/) to upgrade your agents.

## No Data Showing

If Services, Network Map, or API Radar shows no data, work through these checks:

**Verify the agent is running:**

```bash
systemctl status sematext-agent
```

If it's not running, start it with `sudo service sematext-agent restart`.

**Check agent logs for errors:**

```bash
journalctl -u spm-monitor-st-agent -f
```

Look for connection errors, authentication failures, or eBPF-related warnings.

**Verify your Infra App token is configured correctly.** The agent needs a valid token to send data. Check your agent configuration and ensure the token matches an Infra App in your Sematext account. To find your Infra App token, go to the Monitoring page in [Sematext Cloud US](https://apps.sematext.com/ui/monitoring) or [Sematext Cloud EU](https://apps.eu.sematext.com/ui/monitoring), find your Infra App in the list, click the three dots in the Actions column, and select "App Settings". The token is displayed on that page.

**Confirm Network Map is enabled.** Visit **Service Monitoring → Network → Map** in Sematext Cloud and confirm it's enabled. If it shows options to enable, click to enable it. See [Getting Started with Network Map](/docs/network-map/getting-started/).

**Check the agent version for the feature you're looking at.** A host on agent 4.5.2 reports network topology but not API traffic, so it appears in Network Map but not in Services or API Radar. See [Requirements](#requirements).

**Wait for data collection.** After enabling Network Map or installing a new agent, data takes a few minutes to appear. The agent needs time to observe network connections and send the data to Sematext.

**Check kernel compatibility.** If you're running a kernel older than 4.15, eBPF features may not work. Check with `uname -r`.

## Missing Services

If some services you expect aren't appearing:

**Give it time.** New services take a few minutes to appear after they start. The agent observes network connections over time, so a service that hasn't made any connections yet won't appear.

**Check the time range and idle services.** In [All Services](/docs/service-monitoring/services/), turn on **Show idle services** to include services without traffic in the selected time range.

**Verify the service is actually running** on a host with Sematext Agent installed. Services on hosts without agents won't be detected.

```bash
ps aux | grep <service-name>
```

**Check that the agent is on that host.** Each host needs its own agent instance. Use [Fleet](/docs/fleet/) to see which hosts have agents installed. If you've added new hosts to your infrastructure, ensure they have agents installed.

**Look for network connectivity issues.** If the agent can't reach Sematext Cloud, data won't be transmitted. Check firewall rules and proxy settings.

**Consider unrecognized services.** Service Monitoring detects [over 100 service types](/docs/service-monitoring/supported-services/), but custom or unusual services might appear with generic names rather than specific icons. They should still show up as processes or connections.

## Incorrect Service Detection

If services are detected with wrong names or types:

Service Monitoring identifies services using multiple signals: container image names, process names, environment variables, Kubernetes metadata, and port-based inference. See [Supported Services](/docs/service-monitoring/supported-services/#detection-methods). Usually this works well, but sometimes:

Custom services might not match any known patterns and appear as generic processes. Services with non-standard configurations might be misidentified. Heavily customized container images might confuse image-based detection.

Currently, service detection is automatic and cannot be manually overridden. The detected service type affects the icon displayed and tier placement on the map, but doesn't affect the underlying data collection.

## Getting More Help

If you're still experiencing issues:

Check the [Sematext Agent troubleshooting guide](/docs/agents/sematext-agent/agent-troubleshooting/) for agent-specific issues.

Check the [Sematext status page](https://status.sematext.com) for any ongoing platform issues.

Review agent logs for specific error messages that might indicate the problem:

```bash
journalctl -u spm-monitor-st-agent --since "1 hour ago" | grep -i error
```

Contact Sematext support with details about your environment, the issue you're experiencing, and any relevant log excerpts.

## Next Steps

- [Getting Started](/docs/service-monitoring/getting-started/) to review requirements and verify data
- [Network Map Troubleshooting](/docs/network-map/troubleshooting/) for missing connections and map performance
- [Supported Services](/docs/service-monitoring/supported-services/) for detected service types and detection methods
