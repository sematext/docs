title: Adding Events to Sematext
description: How to add Events to Sematext interactively via the UI or via an API

Events can be added interactively via the UI as well as via the API.

## Event Fields

Each field has a few required and several optional fields.  See [Sematext Common Schema](/docs/tags/common-schema/) for required and optional [event fields](/docs/tags/common-schema/#events-tags).

## Event Types

Event `type` is one of the required event fields.  Events that originate from Sematext itself have types like `agent` for agent events, and `infra` for alert events.  Think of those as reserved keywords.

### The deployment Event Type

`deployment` is the one type you send yourself that Sematext treats specially.

Sematext also [detects deploys](/docs/service-monitoring/services/deployments/#detected-deploys) on its own, from the version changes Sematext Agent 4.13 and newer sees, and they can be analyzed for regressions like deployment events. Detected deploys aren't stored as events, and they carry no repository information: no repository URL, no commit hash, no author. To link deploys to specific code changes, have your CI/CD pipeline or deploy script send a deployment event, with the commit, for each deploy.

Suppose a deployment event's [`service.name`](/docs/events/correlation/#use-a-consistent-servicename) matches a service in [Service Monitoring](/docs/service-monitoring/). Then the event:

- Appears on that service's **Changes & deploys** tab, with its version or commit.
- Gets an **Analyze** action that opens [Deployment Analysis](/docs/service-monitoring/services/deployments/#deployment-analysis). Deployment Analysis compares the service's latency, error rate, and traffic before and after the deploy, and flags a regression. It also shows the affected endpoints, downstream services, new log patterns, and alerts that fired after the deploy.
- Appears on the **Service Monitoring → Services → Deployments** screen, which lists deployment events from all your Apps.

When the event and a detected deploy describe the same rollout (same version or commit), **Changes & deploys** lists the deploy once, from the event.

Events of other types don't appear under **Changes & deploys**. Set `type` to exactly `deployment`, not `deploy` or `release`.

Include the release or commit you deployed, so you can tell deploys apart and trace a regression to a specific change. [Example 2](#example-2) shows the fields to use.

## Adding Events via API

Adding events via an API is meant to integration with other tools or scripts.  For example, you would call the events API to add your deployments to Sematext as events.

The endpoint for the API used for adding events is:

`https://event-receiver.sematext.com/APP_TOKEN/event` in Sematext Cloud US and `https://event-receiver.eu.sematext.com/APP_TOKEN/event` for EU.

Because an event is always associated with a Sematext App, the App token must
be specified in the URL. Thus, to send multiple events associated with multiple
Apps, separate API call will need to be made for each App.  

## Examples

### Example 1

Consider an App with token `1111111-2222-3333-4444-555555555555` (find your real App tokens [here](https://apps.sematext.com/ui/integrations/apps) Sematext Cloud US or [here](https://apps.eu.sematext.com/ui/integrations/apps) for EU).  To send a `server-info` type of event call the events API with the App token in the URL:

`https://event-receiver.sematext.com/1111111-2222-3333-4444-555555555555/event`

with POST content, including event type, in `JSON` format like this:

```json
curl -XPOST "https://event-receiver.sematext.com/1111111-2222-3333-4444-555555555555/event" -d '
{
  "timestamp" : "2014-02-17T15:29:04+0100",
  "message" : "MyApp on MyHost04 restarted",
  "severity": "warn",
  "type" : "server-info"
}'
```

### Example 2

Same App, but now we post a `deployment` event with more properties populated: the service that was deployed, and the release and commit that went out.

```json
curl -XPOST "https://event-receiver.sematext.com/1111111-2222-3333-4444-555555555555/event" -d '
{
  "timestamp" : "2024-02-17T15:58:04+0100",
  "message" : "checkout-api 2.4.1 deployed to production",
  "title" : "checkout-api 2.4.1 deployment",
  "service.name" : "checkout-api",
  "service.version" : "2.4.1",
  "vcs.repository.url.full" : "https://github.com/example-org/checkout-api",
  "vcs.ref.head.revision" : "9f2c1e7b4a6d8e0f1a2b3c4d5e6f708192a3b4c5",
  "kubernetes.namespace" : "production",
  "tags" : ["checkout", "2.4.1", "deployment"],
  "severity": "info",
  "creator" : "GitHub Actions",
  "type" : "deployment"
}'
```

These fields tie the deploy to the rest of your data:

| Field | What it's for |
|---|---|
| `service.name` | The service that was deployed. Use the same value as the service's OpenTelemetry `service.name` and the name [Service Monitoring](/docs/service-monitoring/) shows. Without it, the deploy doesn't appear on the service's page. See [Use a Consistent service.name](/docs/events/correlation/#use-a-consistent-servicename). |
| `service.version` | The release name or version you deployed, such as `2.4.1` or `2024-02-17-rc2`. Shown in the **Version / commit** column of the service's **Changes & deploys** tab. |
| `vcs.ref.head.revision` | The commit hash you deployed. |
| `vcs.repository.url.full` | The repository URL, such as `https://github.com/example-org/checkout-api`. For a GitHub repository, it's combined with `vcs.ref.head.revision` to link to the deployed commit. |
| `kubernetes.namespace` or `os.host` | Optional. Where the service runs. When set, the event appears only on the service with that name in that namespace or on that host. Leave both out to show the event on every service with that `service.name`. |

The **Version / commit** column shows the short commit hash, linked to the commit, when both `vcs.*` fields are set and the repository is on GitHub. Otherwise it shows `service.version`, and if that's missing too, the value of a `tag` field. Send at least a version or a commit, so you can tell which change each deploy shipped. The `service.name`, `service.version`, `vcs.ref.head.revision`, and `vcs.repository.url.full` names come from the [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/specs/semconv/).

## Adding Events through UI

Calling API methods is not the only way to add an event. You can create a new event
via the user interface, too. This is very useful for all kinds of events that are important, but are not
created automatically. Imagine you have an emergency deployment or configuration change
which doesn't go through CI/CD pipeline so there is no automatic event triggered. You may still
need to leave a message on the timeline for future analysis how the deployment impacts
system or application metrics.  Or if you simply want to leave "a note".  

Adding events via the UI supports markdown format.

[![Create a custom event](/docs/images/events/custom-event.gif "Create a custom event")](/docs/images/events/custom-event.gif)
