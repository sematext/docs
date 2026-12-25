title: Agent Inventory
description: See every AI agent AI Agent Watch has detected, where it runs, whether you trust it, and what it started doing recently

The **Inventory** lists every AI agent AI Agent Watch has detected in your account. Use it to answer the basic questions first: which agents are running, where they run, which ones you have reviewed, and which ones started doing something new.

Open it from **AI Agent Watch → Inventory** in the left-hand menu.

![Agent Inventory with agent counts and the list of detected agents, their origin, trust, first and last seen, and new commands and destinations](/docs/images/aiam/agent-inventory.png)

## What counts as an agent

Each row is one agent type on one origin. The origin is where the agent runs:

- On a server or workstation, the origin is the host name, for example `dev-laptop-01`.
- On Kubernetes, the origin is the cluster and namespace, for example `prod-k8s / payments`. Pods come and go, so all pods of the same agent type in one namespace are counted as one agent.

The same agent type on two hosts shows up as two rows. Claude Code on `dev-laptop-01` and Claude Code on `build-server-02` can have different trust, different commands, and different destinations, so they are listed separately.

## Agent counts

The two tiles at the top show:

- **Detected AI Agents - All time** - how many agents you have, how many of them are [untrusted](trusted-agents-hosts.md#trusted-agents), and how many origins they run on.
- **Detected AI Agents** for the selected time range - the same counts for agents that were active in that range, with the change compared to the previous period of the same length. "no prior data" means there was nothing to compare against.

Click **Untrusted** to see the untrusted agents in a popup. From there you can filter the report to one of them, mark it as trusted, or filter the table to all untrusted agents.

![Untrusted Agents popup listing codex on prod-k8s / payments and claude-code on build-server-02, with filter and mark as trusted actions](/docs/images/aiam/agent-inventory-untrusted.png)

## The agents table

The table has one row per agent:

- **Agent** and **Origin** - the agent type and where it runs.
- **Trusted** - whether you have marked the agent as trusted. See [Trusted agents](trusted-agents-hosts.md#trusted-agents).
- **First Seen** and **Last Seen** - when the agent was first detected and when it was last active.
- **New Commands** and **New Destinations** - how many commands the agent ran, and how many destinations it connected to, for the first time in the selected time range.

![The agents table with each agent's origin, trust, first and last seen, and new commands and destinations](/docs/images/aiam/agent-inventory-table.png)

Type in the filter box to narrow the table by agent or origin. Turn on **Group by agent** to group the rows under each agent type, which is handy when the same agent runs on many hosts.

![The agents table grouped by agent, with claude-code on dev-laptop-01 and build-server-02 under one claude-code group](/docs/images/aiam/agent-inventory-grouped.png)

### New commands and new destinations

"New" means the agent had never done it before, as far back as AI Agent Watch has data for it. If an AI agent on a build server that only ever ran `git` and `make` suddenly runs `curl` or connects to a host it never used, it shows up here.

A dash (**-**) means AI Agent Watch can't tell what's new. That happens when the agent has no activity in the previous period, for example a brand-new agent, or a time range that starts before you began collecting data.

## Agent details

Click a row to open the agent's details.

![Agent details flyout for codex on prod-k8s / payments, showing the Commands tab with psql marked as executed for the first time](/docs/images/aiam/agent-inventory-agent.png)

At the top you see the agent's trust, when it was first and last seen, and how many distinct commands and destinations it used in the selected time range. If the same agent type runs on more than one origin, use the **Origin** picker under the agent's name to switch between them, or to see [all origins](#all-origins) at once.

The buttons let you:

- **Mark as Trusted** (or **Mark as Untrusted**).
- **View LLM Usage**, **View Session Risk**, and **View Session Usage** - open the [LLM Usage](cost-tracking/reports.md#llm-usage), [Session Risk](reports.md#agent-sessions), and [Session Usage](cost-tracking/reports.md#session-usage) reports filtered to this agent.
- **Open as page** - open the details as a full page, with a link you can share.

### Commands

The **Commands** tab lists every command the agent ran in the selected time range, with the number of executions, exit errors, and when each was first and last executed. Commands run for the first time in this range are marked **First time**. Tick **Only commands executed for the first time** to see just those.

Use the **⋯** menu on a row to see the executions in [Explore](reports.md#explore).

### Network Destinations

The **Network Destinations** tab lists every host and IP the agent connected to, with the port, whether the destination is [trusted](trusted-agents-hosts.md#trusted-hosts), the number of connections, and when it was first and last seen. Use **All / Trusted / Untrusted** to filter by trust, and **Only destinations connected to for the first time** to see the new ones.

![Network Destinations tab for codex, listing postgres.payments.svc as an untrusted destination connected to for the first time and api.openai.com as trusted](/docs/images/aiam/agent-inventory-destinations.png)

From the **⋯** menu you can mark a destination as trusted or untrusted, or see its connections in Explore.

### All origins

An origin is where an agent runs: a host, or a Kubernetes cluster and namespace. The same agent can run in several places, for example `claude-code` on a laptop and on a build server. Each one is a separate row in the table, and clicking a row opens the details for that one only. To switch to another without going back to the table, click the **Origin** picker under the agent's name and pick it.

The first option in the picker, **All origins**, shows the agent everywhere it runs at once.

![The Origin picker open in the claude-code details, listing All origins (2), dev-laptop-01 and build-server-02](/docs/images/aiam/agent-inventory-origin-picker.png)

With **All origins** selected, the text next to the picker tells you how many there are and how many of them are untrusted. The numbers below it, such as **Commands** and **Destinations**, now include what the agent did on the laptop and on the build server together.
![The claude-code details with All origins selected, showing 2 origins and 1 untrusted next to the picker](/docs/images/aiam/agent-inventory-origin-all-header.png)

A new **Origins** tab lists each one with its trust and when it was first and last seen. To change the trust of one, click **⋯** at the end of its row and choose **Mark as Trusted** or **Mark as Untrusted**. The same menu has **View events in Explore** to see its events.

![The Origins tab listing dev-laptop-01 as trusted and build-server-02 as untrusted](/docs/images/aiam/agent-inventory-origin-all-origins.png)

The **Commands** and **Network Destinations** tabs get an **Origin** column, so you can see where each command ran or each connection came from.
![The Commands tab with an Origin column, showing curl and cat on build-server-02 and node and ls on dev-laptop-01](/docs/images/aiam/agent-inventory-origin-all-commands.png)

## Use the Inventory

### Review a new agent

When a new agent shows up, often after a [New Agent Detected](alert-rules.md) alert, find it in the Inventory and open it. Check what it ran and where it connected. If it's an agent you expect, mark it as trusted. If it isn't, use **View Session Risk** to look at its sessions in [Session Risk](reports.md#agent-sessions), and consider [strict default policies](governance/strict-default-policies.md) to restrict untrusted agents until you've reviewed them.

### Spot a change in behavior

Sort or scan the **New Commands** and **New Destinations** columns. An agent that has been doing the same work for weeks and suddenly runs a new command or talks to a new host is worth a look. Open the agent, tick the "first time" filter, and check what changed.

### See where an agent's activity leads

The Inventory tells you what each agent did. To see how agents, commands, files, and destinations connect, and where the risky activity is, open the [Agent Map](agent-map.md).
