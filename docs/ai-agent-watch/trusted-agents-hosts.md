title: Trusted Agents & Hosts
description: Use agent trust for alerting and governance scope and destination trust for alerting

AI Agent Watch tracks two kinds of trust: which **ai agents** are running on your hosts, and which **destinations** they're expected to talk to. Neither affects whether events are collected. Use trust in [alert rules](alert-rules.md) and reports to separate expected activity from activity worth a closer look.

## Trusted agents

Every distinct AI agent that AI Agent Watch sees - identified by its type and where it runs (its host, or its cluster and namespace on Kubernetes) - is added to your account's list of detected agents the first time it's observed. The agent's version isn't part of its identity, so updating an agent keeps its trust. New agents start out **untrusted**.

![Detected Agents](/docs/images/aiam/detected-agents.png)

To mark an agent as trusted, click **⋯** at the end of its row and choose **Mark as Trusted**, or select several rows and mark them all at once. Trust is saved for the agent type where it runs, so new sessions of the same agent on the same host stay trusted. Every event from that agent is then stamped as coming from a trusted agent.

You can also mark an agent as trusted where you review it: from the agent's details in the [Agent Inventory](agent-inventory.md#agent-details), or from its card on the [Agent Map](agent-map.md#agent).

Use this to distinguish agents you've deliberately deployed and reviewed from ones that show up unexpectedly. A new, untrusted agent appearing on a host is usually worth a look, which is why AI Agent Watch ships with a default alert rule, **New Agent Detected**, that notifies you the moment an `agent_session_started` event comes in from an agent that isn't yet marked trusted.

### Use trust to scope governance

Trust can also determine which [governance policies](governance/policies.md) apply. Policies scoped to **Is Trusted Agent is false** restrict matching operations for untrusted agents, including newly discovered ones. Marking an agent trusted removes it from those policies; other matching policies still apply.

See [Strict Policies for Newly Discovered Agents](governance/strict-default-policies.md) for setup, verification, and the distinction between trusting an agent and allowing individual operations.

## Trusted hosts

A trusted host is an outbound destination - a hostname, IP address, or CIDR block - that you've whitelisted. You manage the list from the AI Agent Watch settings for your App.

![Trusted Hosts](/docs/images/aiam/trusted-hosts.png)

You can also mark a destination as trusted from the [Agent Map](agent-map.md#destination) destination details, or from an agent's **Network Destinations** tab in the [Agent Inventory](agent-inventory.md#network-destinations).

When an agent opens a connection or sends data, AI Agent Watch checks the destination against your trusted host list and stamps the resulting event accordingly. Connections and traffic to destinations not on the list are treated as untrusted, which is what the default "Connection to Untrusted Host" alert rule keys off of.

Notifications for that rule are **disabled by default**. Your trusted host list starts out empty, so until you've populated it, every legitimate destination your agents talk to would also show up as "untrusted" - enabling notifications right away would just bury you in noise. Build out your trusted host list first, then turn notifications on for this rule once it will only fire for destinations you actually haven't approved.

## How trust is used

For event alerting, trust status is exposed as an `isTrustedAgent` field (and `isTrustedHost` for destinations) that becomes available as a condition on any [alert rule](alert-rules.md), for any event type. The default "New Agent Detected" rule is just one example of a rule built on `isTrustedAgent = false`; you can build your own the same way.

For example:

- Add `isTrustedAgent = false` as a condition on a rule for `tool_executed` or `net_connect_started` events, and set its priority to High or Critical - so a shell command or connection from an unrecognized agent gets flagged more seriously than the same action from an agent you already trust.
- Add `isTrustedHost = false` as a condition on a rule for `net_connect_started`, `network_activity`, or `pii_detection` events, regardless of which agent is involved - so any connection or outbound data going to a destination you haven't approved gets flagged, even from an agent you already trust.
- Combine `isTrustedAgent = false` with `isTrustedHost = false` on the same rule to alert specifically on the riskier combination: an untrusted agent talking to a destination you haven't approved.

In other words, trust isn't a single on/off switch for alerting - it's a field you can build as many rules around as you need, each with whatever priority makes sense for your environment.

Trust also decides what the [Agent Map](agent-map.md#choose-what-to-show) shows. Everything an untrusted agent does is drawn, and connections to untrusted destinations are drawn, while a trusted agent's routine work with trusted destinations stays hidden. As you build out your trusted agents and hosts, the map gets quieter and what's left on it is what's worth reviewing.
