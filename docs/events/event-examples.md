title: Examples of Events in Sematext
description: A list of internal events and examples of events one can send to Sematext

Events originate from internal and external sources.

## Internal Events

Internal events come from sources such as:

* [Kubernetes events](/docs/agents/sematext-agent/events/#kubernetes-events) collected by Sematext Agent
* [Container events](/docs/agents/sematext-agent/events/#container-events) collected by Sematext Agent
* [Linux events](/docs/agents/sematext-agent/events/#linux-events) like OOM Killer events
* [Sematext Agent events](/docs/agents/sematext-agent/events/#internal-events-from-sematext-agent), such as agent starting and stopping
* [Alert events](/docs/alerts/alert-events/) generated when an alert is triggered

## External Events

External events are any events that are pushed into Sematext, whether through the [events API](/docs/events/adding/#adding-events-via-api) or via the UI.

The following are just _some_ examples of the types of data one can send to Sematext as events.

### Application Deployment Tracking

Bugs, performance regressions, etc. happen after modified applications are deployed.  
When you [send a deployment event to Sematext](/docs/events/adding/#example-2) you are able to promptly identify and investigate deployments that caused performance degradation
or caused new errors to appear.  If your deployment events include an identifier that lets you see individual commits you will be able to
trace issues down to a specific commit.

Send one deployment event per service per deploy, from the step in your CI/CD pipeline that rolls the service out. Include:

- `"type": "deployment"`. Sematext [treats this type specially](/docs/events/adding/#the-deployment-event-type).
- `service.name`, set to the same name the service uses in its OpenTelemetry traces and logs (its `OTEL_SERVICE_NAME`) and in [Service Monitoring](/docs/service-monitoring/). See [Use a Consistent service.name](/docs/events/correlation/#use-a-consistent-servicename).
- `service.version` with the release name or version, and `vcs.ref.head.revision` plus `vcs.repository.url.full` with the commit you deployed.

With a consistent `service.name`, a deploy is no longer a lone marker on a timeline. It's linked to the service it changed:

- The service's **Changes & deploys** tab in Service Monitoring lists the deploy with its version or a link to its commit.
- [Deployment Analysis](/docs/service-monitoring/services/deployments/#deployment-analysis) compares the service's latency, error rate, and traffic before and after the deploy and flags a regression. It also shows which endpoints got slower, how downstream services behaved, which log patterns are new, and which alerts fired after the deploy.
- From there you can go to the service's traces and logs, which carry the same `service.name`.

The same events make regressions easier to troubleshoot with AI. The [Sematext Cloud MCP Server](/docs/mcp) gives AI agents such as Claude or ChatGPT read access to your events, metrics, logs, and traces. Ask "did the latest checkout-api deploy make it slower?" and the agent can find the deployment event by `service.name`, compare the service's latency and errors before and after, and look up the commit that shipped. Deployment events without `service.name` or a version leave the agent guessing which deploy matters.

### Infrastructure Changes

Any changes in the infrastructure or its configuration can cause performance changes - whether positive or negative.   A reduction or misconfiguration of infrastructure could cause errors caused by insufficient capacity. Sending an event when infrastructure changes are made in production helps you track track the root cause of issues.

### Builds

Use functionality such as Github Actions to add events with information about builds to Sematext using the [Sematext Events API](/docs/events/adding/#adding-events-via-api).

### Host Boot / Shutdown Events

It's a little retro, perhaps, but a call to the [Events API](/docs/events/adding/#adding-events-via-api) can be made from `/etc/rc.local` to send an event when a host is started.  

### Systemd Service Start / Stop Events

You can add events when your application or a service starts or right before it stops.  For example, when things are run under Systemd you can send events by adjusting the Systemd unit file for a service.  In the example below we are using the [Events API](/docs/events/adding/#adding-events-via-api) to send an event when the Elasticsearch service is started and when it's stopped: 

```
ExecStartPre=/usr/bin/curl -s -XPOST "{{ event_receiver_url }}/{{ app_token }}/event" -d '{"message" : "Starting Elasticsearch on node {{ ansible_hostname }}","type" : "server_start"}'
ExecStopPost=/usr/bin/curl -s -XPOST "{{ event_receiver_url }}/{{ app_token }}/event" -d '{"message" : "Stopped Elasticsearch on node {{ ansible_hostname }}","type" : "server_stop"}'
```
