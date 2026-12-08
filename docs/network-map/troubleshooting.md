title: Troubleshooting Network Map
description: Solutions for Network Map issues such as outdated agents, missing connections, and slow rendering.

This guide covers issues specific to Network Map. For requirements, missing data, missing services, and service detection, which apply to all of Service Monitoring, see [Service Monitoring Troubleshooting](/docs/service-monitoring/troubleshooting/).

## Outdated Agents Warning

![Outdated Agents Warning](../images/service-monitoring/network/network-map-outdated-agents.png)

If you see a warning like "Update 9 outdated Agents to see the full Network Map", some of your agents are running older versions that don't support all Network Map features.

This typically happens when you've added Network Map to an environment where agents were installed before the feature was available, or when some hosts haven't received agent updates.

To resolve this:

1. Click the warning banner to see which hosts have outdated agents, or use [Fleet](/docs/fleet/) to view all your agents and their versions
2. Update those agents to **version 4.5.2 or later** (Services and API Radar need 4.5.3, see [Requirements](/docs/service-monitoring/troubleshooting/#requirements))
3. The warning disappears once all agents are current

Follow the [Sematext Agent update instructions](/docs/agents/sematext-agent/installation/) to upgrade your agents to the latest version.

## Missing Connections

If services appear but connections between them don't:

**Ensure there's active traffic.** Connections only appear when there's actual network communication. If a service hasn't sent or received data recently, its connections won't show.

**Check if it's loopback traffic.** Connections to localhost (127.0.0.1) are filtered out by default since they're typically internal to a host.

**Verify both endpoints have agents.** For a connection to appear, the agent needs to observe it. Connections to external services outside your monitored infrastructure show differently than internal connections.

**Consider kernel limitations.** Some connection types may not be captured on older kernels. Kernel 5.8+ provides the best coverage.

## Performance Issues

If Network Map is slow or your browser struggles:

**Zoom out.** At lower zoom levels, Network Map renders less detail per element, improving performance. Use the zoom controls to find a balance between detail and responsiveness.

**Apply filters.** Instead of displaying your entire infrastructure, use [filters](/docs/network-map/filtering-search/) to focus on specific services, namespaces, or service types. Fewer elements means better performance.

**Use Quick Filters.** If you're troubleshooting, Quick Filters like "High CPU" immediately narrow the view to relevant services.

**Try a different browser.** Network Map uses modern browser features for rendering. Chrome and Firefox typically provide the best performance.

## Next Steps

- [Service Monitoring Troubleshooting](/docs/service-monitoring/troubleshooting/) for requirements, missing data, and missing services
- [Getting Started](/docs/network-map/getting-started/) to review prerequisites and setup
- [Services View](/docs/network-map/services-view/) to understand how services are displayed
- [Infrastructure View](/docs/network-map/infrastructure-view/) to navigate your infrastructure hierarchy
