title: Alert Rules
description: Defining what counts as risky AI agent activity and getting notified when it happens

An alert rule watches for events of a specific type and, when its conditions match, tags the event with a priority and notifies you if you've asked it to. This is how AI Agent Watch turns a stream of raw events into "this is worth your attention."

## How a rule is built

Each rule has:

- A **name**
- A single **event type** it applies to (for example `pii_detection`, `tool_executed`, `net_connect_started`) - see [Captured Events](captured-events.md) for the full list
- One or more **conditions**, all of which must match (AND logic) for the rule to match an event
- A **priority** - Info, Medium, High, or Critical - applied to any event the rule matches
- A disabled rule is skipped entirely: it's never evaluated against incoming events, so it won't assign a priority or risk score to anything

A condition compares one field of the event against a value, using an operator: `=`, `!=`, `in`, `contains`, `starts with`, `ends with`, `>`, `>=`, `<`, `<=`. `in` and `contains` accept a comma-separated list of values, matching if any one of them applies. The available fields and valid operators depend on the event type the rule is scoped to.

![Edit Alert Rule](/docs/images/aiam/edit-alert-rule.png)

## How matching works

An event can match more than one rule. When that happens, the **highest-priority match wins** - that's the priority and risk score recorded on the event - but every rule that matched is recorded, so you can still see all of them. An event that matches no rule is left at Info priority with no risk score. See [Risk Scores & Priorities](risk-scores.md) for how this feeds into scoring.

## Notifications

A rule only sends a notification if it's enabled, has notifications turned on, and has at least one recipient (email addresses and/or a notification hook) configured. Notifications can be [restricted to a schedule (specific days/time windows)](/docs/alerts/alert-scheduling/) and are throttled so a rule that keeps matching doesn't send a new alert every time - see [Alert Notification Hooks](/docs/alerts/alert-notifications/) for the supported delivery channels.

## Investigate an alert

An alert's page has a **Troubleshoot this alert** box below the alert's summary. Click **Copy AI Prompt** and paste the prompt into an AI agent connected to the [Sematext Cloud MCP Server](/docs/mcp/). The MCP Server can't read AI Agent Watch data, so the prompt describes what the agent did and links to its events, and your AI agent checks the host where the agent ran, such as its logs and metrics. **Open Agent Events** opens the events captured from the same agent and host. See [Troubleshooting with Your AI Agent](/docs/alerts/alert-events/#troubleshooting-with-your-ai-agent).

## Default rules

When you enable AI Agent Watch, it adds default rules to your account. These include rules for:

- Connections to suspicious ports (for example, 22, 1080, 4444, 8080, and 9200)
- High outbound data volume in a session
- File writes under sensitive system paths
- Access to private-key files
- PII detected in sensitive categories such as Credentials, AWS Key, and SSN
- Credential-like strings passed on a command line
- A session's overall [risk score](risk-scores.md#session-risk-score) crossing a critical threshold

**New Agent Detected** and **Connection to Untrusted Host** are disabled by default so you can first mark the agents and outbound destinations you expect as trusted. After setting up [Trusted Agents & Hosts](trusted-agents-hosts.md), enable these rules to flag sessions started by agents you haven’t marked as trusted and connections to destinations outside your trusted host list.

**Read from System Path**, **Access to .env File**, and **Shell Command Execution** are included as examples and are disabled by default. You can edit their conditions to fit your environment before enabling them.

Open **AI Agent Watch → Event Alerting → Risk Alerts** to review the defaults, edit conditions, enable or disable rules, or create your own. You can also configure notification recipients and schedules for each rule.

![Alert Rules](/docs/images/aiam/alert-rules.png)

## Credential access alerts

The [Sematext Agent](/docs/agents/sematext-agent/) reports shell commands and file reads to AI Agent Watch, where they are checked against a built-in catalog of credential sources. When a command or path matches, AI Agent Watch adds the corresponding category to the original event's `credentialSource` field.

Two default alert rules use this field. Both are enabled by default with **CRITICAL** priority.

| Rule | Event type |
|---|---|
| Access to Credential File | `file_read` |
| Credential Access via Shell | `tool_executed` |

For example, running `cat ~/.aws/credentials` can trigger **Credential Access via Shell** with `credentialSource` set to `Cloud credentials`.

### Choose which sources trigger alerts

Under **AI Agent Watch → Event Alerting → Risk Alerts**, edit **Access to Credential File** for file reads or **Credential Access via Shell** for commands. In the **Credential source** condition, use `in`, select the categories you want, and save the rule. To change both rules, edit each one separately.

The catalog covers eight categories — Password store, SSH / GPG key, Cloud credentials, Kubernetes / Docker, Developer tool tokens, Secrets manager, OS credential dump, and Browser credentials.

Sematext maintains the command and path patterns behind these categories. [PII Categories](pii-categories.md#credential-values-and-credential-access) let you configure regex patterns for values in captured content. For example, reading an AWS credentials file can trigger an access alert, while a password in a prompt can generate a `pii_detection` event without any file read. Changing the **Credentials** regex leaves both access rules unchanged.

### Block access to a credential file

Risk alerts report activity. To block access on supported hosts, open **AI Agent Watch → Event Alerting → [Governance Policies](governance/policies.md)** and create a **File Access** policy. Governance policies match the file path directly and cannot use `credentialSource`.

For example, set **Path** to **ends with** `/.aws/credentials`, choose which agents and hosts the policy applies to, and enable it. This blocks matching file access even when an agent uses a command other than `cat`.

## Governance events

Alert rules can match `exec_denied`, `file_access_denied`, and `net_denied` events emitted when a governance policy blocks an operation. Governance policies enforce restrictions on the host; alert rules assign event priorities and send notifications. Disabling notifications does not disable enforcement. See [Governance Policies](governance/policies.md#get-notified-when-a-policy-matches) for configuration.

## Cost alerts

Cost alerts help you spot unexpected spending, reduced cache reuse, and model calls whose costs cannot be calculated.

### Default cost alerts

AI Agent Watch includes the following default cost alert rules:

| Default rule | What it helps you catch |
|---|---|
| Automatic - Unknown Model Detected | Lets you know an agent is using a model whose pricing is missing, so you know that spending is not included in your cost totals. |
| Automatic - Unrecognized Service Tier Detected | Flags a service tier Sematext does not recognize, so you can investigate why its usage has no calculated cost. |
| Automatic - Unsupported Billing Mode Detected | Highlights usage billed through arrangements such as reserved capacity, where token-based calculations cannot represent the cost. |
| Automatic - Provider Cost Spike | Draws your attention to an unusual increase in spending with a provider, so you can investigate what is driving it. |
| Automatic - Agent Cost Spike | Helps you find an agent spending more than usual and investigate its sessions, model choices, and token usage. |
| Automatic - Cache Hit Rate Drop | Warns you when an agent is reusing less cached input, which can make its model requests more expensive. |

Open **AI Agent Watch → Event Alerting → Cost Alerts** to review the defaults, adjust their conditions, or create your own rules.
