title: Events in Sematext
description: Event stream captures all your key IT and operations such as server, container, docker, and business events, and lets you search and filter historical alerts and add custom events via the UI or the REST API

## What are Events

Unlike log events, which tend to be generated on an ongoing basis and often in high volume, events in Sematext are intended for low-volume, high-signal sort of events.  What exactly are important events varies from team to team, but alert events and deployment events are among the most commonly used event types.

See [Event Examples](/docs/events/event-examples) for inspiration.

## Why Events

One of the popular uses of events is for [correlation with other data](/docs/events/correlation) in Sematext, such as [correlation in Monitoring](/docs/monitoring/correlation/) or [correlation in Logs](/docs/logs/correlation/).  For example, when you send [deployment events](/docs/events/event-examples/#application-deployment-tracking) to Sematext you are able to correlate performance regressions or new application errors with your application releases.

Add [`service.name`](/docs/events/correlation/#use-a-consistent-servicename) to your deployment events, using the same name as in your OpenTelemetry traces and logs. Each deploy then shows up on its service's page in [Service Monitoring](/docs/service-monitoring/), where [Deployment Analysis](/docs/service-monitoring/services/deployments/#deployment-analysis) compares the service before and after the deploy. AI agents connected through the [Sematext Cloud MCP Server](/docs/mcp) can use the same events. Ask "what changed before the errors started?" and the agent can match the errors to the deploy that preceded them.

See [Correlating Events](/docs/events/correlation) for more info.

## Adding Events

Events in Sematext come from multiple sources.  They are automatically generated and collected from:

- Sematext Agent itself
- monitored environments that emit events, such as Kubernetes
- alerts

In addition, you can add events yourself:

- via an API
- interactively through the user interface

See [Adding Events](/docs/events/adding) for more info.

## Charting, Viewing, Searching, and Filtering Events

The default events screen shows an event histogram grouped by event type along with the list of events.  All events can be searched and filtered.

See [Viewing Events](/docs/events/timeline) for more info.

## Events API

Events can be added, searched, and retrieved via an [event API](/docs/events/event-api).

## Agent Events

Sematext Agent sends events on various occasions, such as when it's started or stopped, when a process is killed, or when a package is installed or removed. It also sends all events coming from Kubernetes and Containers APIs. Check out [Agent Events](/docs/agents/sematext-agent/events/) to learn more.
