title: Captured Events
description: The event types AI Agent Watch records for each AI agent session and what each one contains

AI Agent Watch reports activity as events. Events belong to a session (an `agent_session_started`/`agent_session_end` pair, identified by a session ID) and share a common set of fields, plus fields specific to that event type.

## Common fields

Every event carries, among others:

- **App**, **host**, **agent type/version/process**, and the **session ID** it belongs to
- **Event type** and a human-readable message
- **Is trusted agent** - whether the agent that produced the event is [trusted](trusted-agents-hosts.md)
- **Priority** and **risk score** - set by whichever [alert rule](alert-rules.md) matched the event, if any
- **Matched rules** - which rule(s) matched, if any

### AI provider account fields

If an employee uses more than one AI account on the same machine, you can check which account they used for a particular event. When account information is available, the event includes two fields:

- `llmAccountVendor` tells you whether the employee used Claude (`claude`) or ChatGPT (`chatgpt`).
- `llmAccountId` tells you which Claude organization or ChatGPT workspace they used.

For example, to check whether a Claude Code event came from your company’s Claude organization, compare `llmAccountId` with the organization ID in [AI Provider Accounts](ai-provider-accounts.md). A match means the employee used that organization.

## Event types

Available event types and fields vary by platform. See [Platform Support](platform-support.md#capability-comparison) for macOS and Windows differences.

| Event type | What it represents |
|---|---|
| `agent_session_started` | An AI agent process/session began. Carries the command line used to start it. |
| `agent_session_end` | The session ended. Carries the session's rolled-up totals - duration, [session risk score](risk-scores.md#session-risk-score), number of tool executions, connections, requests, file reads/writes, and bytes sent/received. |
| `llm_usage` | A model call's available token usage, provider/model, calculated cost, and pricing status. See [LLM usage and session costs](#llm-usage-and-session-costs). |
| `tool_executed` | The agent spawned a tool, shell command, or subprocess. Carries the command, its full command line, and the spawned process' PID. |
| `tool_exit` | A previously spawned tool/subprocess exited. Carries its exit code. |
| `file_read` | The agent read a file. Carries the file path and extension. |
| `file_write` | The agent wrote to a file. Carries the file path and extension. |
| `file_rename` | The agent renamed or moved a file. Carries the old and new paths. |
| `net_connect_started` | The agent opened an outbound connection. Carries the destination host/IP/port and whether that destination is a [trusted host](trusted-agents-hosts.md#trusted-hosts). |
| `network_activity` | A rollup of traffic to a given destination. Carries bytes sent/received and request count. |
| `pii_detection` | Captured content matched one of your [PII categories](pii-categories.md). Carries the category, the masked/one-way-encrypted payload (see [PII Categories](pii-categories.md)), the HTTP method/URL, and the destination. |
| `exec_failed` | The kernel blocked the agent from executing a binary - due to an existing OS-level permission or security policy, not anything AI Agent Watch enforces. Carries an error code/reason. |
| `file_open_failed` | The kernel blocked the agent from opening a file, for the same reason. Carries the file path/extension and an error code/reason. |
| `exec_denied` | A governance policy blocked tool execution based on a binary or command-argument match. |
| `file_access_denied` | A governance policy denied file access based on a path or extension. |
| `net_denied` | A governance policy blocked network activity based on an IP, port, CIDR, or destination-host match. |

`exec_failed` and `file_open_failed` report denials caused by existing OS permissions or security policies. `exec_denied`, `file_access_denied`, and `net_denied` report AI Agent Watch Governance enforcement. See [Governance](governance/index.md) for policy configuration and notifications.

Governance events record the matched condition for the blocked operation. Depending on the event type, they also carry the binary, file path, or destination IP and port.

## Credential source

AI Agent Watch checks the file path in a `file_read` event or the command line in a `tool_executed` event against a built-in catalog of credential sources. If it finds a match, it adds the matching category to the event's `credentialSource` field. Otherwise, the event omits this field.

For example, when an AI agent runs `cat ~/.aws/credentials`, AI Agent Watch sets `credentialSource` to `Cloud credentials` on the `tool_executed` event. You can use this field to [choose which categories trigger credential access alerts](alert-rules.md#choose-which-sources-trigger-alerts).

## LLM usage and session costs

`llm_usage` reports a model call's provider, model, available input/output/cache token counts, and, where available, reasoning tokens and service-tier metadata. Sematext calculates the call's cost and records its pricing status. At `agent_session_end`, captured usage and costs are aggregated for the session.

See [Cost Tracking](cost-tracking/index.md) and [Pricing and Calculations](cost-tracking/pricing.md) for collection requirements and billing boundaries.
