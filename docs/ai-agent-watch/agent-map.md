title: Agent Map
description: See how your AI agents connect to the commands they run, the files they touch, and the destinations they talk to, with risky activity shown first

The **Map** helps you see how your AI agents' risky activity fits together. Instead of going through events one by one, you see on one screen which agent ran the command that triggered an alert and which destinations that same agent connected to.

It puts your agents in the middle, the commands they ran or the directories they touched on the left, and the destinations they connected to on the right. A line connects each agent to what it used, and colors show risk, so the activity that needs attention stands out.

The map only shows activity worth a look: anything with a risk alert, PII detection, or governance block, everything an [untrusted agent](trusted-agents-hosts.md#trusted-agents) does, and connections to [untrusted destinations](trusted-agents-hosts.md#trusted-hosts). A trusted agent's routine work with trusted hosts is left out.

Open it from **AI Agent Watch → Map** in the left-hand menu.

![Agent Map with commands on the left, agents in the middle, and destinations on the right, with risky lines in red](/docs/images/aiam/agent-map.png)

## Choose what to show

Click the filters icon at the top right to open the **Filters** panel.

![Agent Map with the Filters panel open, showing the Show options with counts and the Agent Type and Origin filters](/docs/images/aiam/agent-map-filters.png)

The **Show** options pick which kinds of activity are drawn:

- **[Risk Alerts](alert-rules.md)**, **[PII detections](pii-categories.md)**, and **[Governance policies](governance/policies.md)** - anything with a finding.
- **Untrusted agents** - all commands, files, and connections of an [untrusted agent](trusted-agents-hosts.md#trusted-agents), including routine ones with no alert, PII detection, or policy block.
- **Untrusted destinations** - every connection to a destination that isn't on your [trusted hosts](trusted-agents-hosts.md#trusted-hosts) list.

All of them are on when you open the map. Turn some off to focus, for example keep only **Governance policies** to see what was blocked. The number next to each option tells you how many items match it.

Activity that matches none of them, such as a trusted agent running `git` and talking to a trusted host, is never drawn. That's why a trusted agent with only routine activity is listed in the [Inventory](agent-inventory.md) but doesn't appear on the map. To look at that activity, use the Inventory or [Explore](reports.md#explore).

## Reading the map

The map has three columns:

- **Left** - the commands the agents ran, or, if you switch to **Files**, the directories they read from or wrote to.
- **Middle** - the agents, one card per agent type and origin, the same as in the [Inventory](agent-inventory.md).
- **Right** - the network destinations the agents connected to, as host and port, with the IP below.

A line means the agent ran that command, accessed that directory, or connected to that destination in the selected time range. The arrow shows the direction: a command runs into the agent, data goes out to a destination, and a write goes into a directory.

Colors tell you why something is on the map:

- **Red** - a [risk alert](alert-rules.md), a [PII detection](pii-categories.md), or a [governance policy](governance/policies.md) is involved.
- **Orange** - the destination isn't on your [trusted hosts](trusted-agents-hosts.md#trusted-hosts) list.
- **Green** - trusted.
- **Gray** - nothing was found. The line is shown because the agent isn't [trusted](trusted-agents-hosts.md#trusted-agents), so all of its activity is on the map.

The chips on a node count what was found there: 🔔 risk alerts, 🔒 PII detections, and ⛔ governance policies. An **Untrusted** badge means the [agent](trusted-agents-hosts.md#trusted-agents) or [destination](trusted-agents-hosts.md#trusted-hosts) isn't trusted. "1 blocked" means a governance policy blocked the action at least once.

![Close-up of map nodes: psql with 1 blocked and a governance chip, the claude-code agent card with 8 risk alerts, 1 PII detection and 3 governance policies, and untrusted destinations with their chips](/docs/images/aiam/agent-map-chips.png)

### Agent cards without lines

An agent card can carry findings without any lines. This happens when something was found on the agent itself rather than on a command or destination, for example a password that showed up in a tool's output. In the example below, `cursor` on `dev-laptop-02` and `claude-code` on `dev-laptop-01` are both trusted agents. But `cursor` has credentials detected in a tool's output, and `claude-code` has a PII detection. Their other commands and connections are routine, so they aren't drawn and neither card has lines. Compare them with `codex` in between: it's an untrusted agent, so all of its activity is drawn and its card has lines.

![Agent cards for claude-code on dev-laptop-01 and cursor on dev-laptop-02 with finding chips but no lines, and codex with lines in between](/docs/images/aiam/agent-map-cards.png)

## Commands and Files

Use **Left side: Commands / Files** to choose what the left column shows.

- **Commands** shows what the agents ran, for example `psql` or `docker-credential-desktop`.
- **Files** shows directories instead of single files, so that hundreds of files in a project don't fill the map. `~` stands for the user's home directory. Click a directory to see the files in it, in its [details flyout](#directory).

![Files view of the Agent Map with directories such as ~/.aws, /etc and /var/run on the left](/docs/images/aiam/agent-map-files.png)

## Search

Type in the search box to highlight the commands, directories, agents, origins, or destinations that match. Everything else fades out, and the number next to the box tells you how many matches are on the map.

![Agent Map search for docker, with docker-credential-desktop highlighted and the rest of the map faded](/docs/images/aiam/agent-map-search.png)

Search only looks at what's on the map. A trusted agent's routine activity isn't there, so look for it in the [Inventory](agent-inventory.md) or [Explore](reports.md#explore).

## Details flyouts

Click any node to open its details. Each flyout starts with a summary, lists the findings, and shows which agents were involved.

### Command

The command flyout shows how many times the command ran and how often it was blocked, the risk alerts and policies it triggered, the agents that ran it, and its most recent executions with the full command line. From here you can:

- Click **Executions** or **Risk Alerts** in the summary to see those events in [Explore](reports.md#explore).
- In the **Risk Alerts** list, click **⋯** at the end of a row to edit the alert rule, PII category, or policy behind it, or to see the events that triggered it.
- In the **Agents that executed** list, click **⋯** to open the agent, edit what it triggered, or see that agent's executions of the command.
- In the **Recent executions** list, click **⋯** to see that single execution in Explore.

![Command flyout for psql, showing a governance policy block for credentials on the command line, the agent that ran it, and recent executions](/docs/images/aiam/agent-map-command.png)

### Directory

The directory flyout shows reads, writes, and how many files were involved, the findings, the agents that accessed it, and the **Files** list with reads, writes, and last access per file. From here you can:

- In the **Risk Alerts** list, click **⋯** at the end of a row to edit the alert rule, PII category, or policy behind it, or to see the events that triggered it.
- In the **Agents that accessed** list, click **⋯** to open the agent, edit what it triggered, or see that agent's file events in this directory.

![Directory flyout for ~/.aws, showing an Access to Credential File risk alert, the agent that accessed it, and the credentials file](/docs/images/aiam/agent-map-directory.png)

### Destination

The destination flyout shows connections and data sent and received, the findings, and the agents that connected. From here you can:

- Click **Mark as Trusted** if the destination is one you expect, to add it to your [trusted hosts](trusted-agents-hosts.md#trusted-hosts).
- Click **Connections**, **Sent**, or **Received** in the summary to see those events in [Explore](reports.md#explore).
- In the **Risk Alerts** list, click **⋯** at the end of a row to edit the alert rule, PII category, or policy behind it, or to see the events that triggered it.
- In the **Agents that connected** list, click **⋯** to open the agent, edit what it triggered, or see that agent's connections to this destination.

![Destination flyout for uploads.example.net, showing a High Outbound Data Volume alert and an AWS key detected in the data sent](/docs/images/aiam/agent-map-destination.png)

### Agent

The agent flyout shows all of the agent's findings, followed by the commands, directories, and untrusted destinations that have findings.

![Agent flyout for claude-code on build-server-02, listing its risk alerts such as Credential Access via Shell and Access to Credential File](/docs/images/aiam/agent-map-agent.png)

Use **Show Only This Agent** to narrow the map to it, **Open in AI Agent Inventory** to see all its commands and destinations, and **Mark as Trusted** once you've reviewed it.

## Large accounts

The map is built to stay readable when you have a lot of activity.

Each column draws up to 25 nodes, with the riskiest first: findings, then untrusted items, then the most active ones. The rest are collected in a **+N more** node at the bottom of the column.

![The bottom of the destinations column, ending with a +1,074 more node](/docs/images/aiam/agent-map-more-node.png)

Click **+N more** to see the remaining items as a list you can search. Click **⋯** at the end of a row and choose **Show on map** to add that item to the map. Once it's on the map, the same menu offers **Remove from map** to take it off again. Choose **Open** to see the item's details.

![The +N more list with the remaining destinations, their trust and activity](/docs/images/aiam/agent-map-more.png)

The map loads up to 1,000 commands or directories and 1,000 destinations, again riskiest first: findings, then untrusted items, then the most active ones. When there are more, a notice tells you how many there are in total, and search only covers the ones that were loaded. Use the filters, or a shorter time range, to narrow things down and see the rest.

![Agent Map on a busy account, showing a notice that 1,000 of 1,099 destinations are shown](/docs/images/aiam/agent-map-large.png)

## Investigate with the map

### Follow an alert

You got a **High Outbound Data Volume** alert. Open the map for the alert's time range and type the destination's host name in the search box to find it. Its line leads back to the agent that sent the data. Open the destination to see how much was sent and whether PII was detected in it, then open the agent to see what else it did in the same time range.

### Check who touched credentials

Credential access is flagged by the two default [credential access alerts](alert-rules.md#credential-access-alerts), and each shows up in a different view:

- **Access to Credential File** flags file reads. Switch to **Files** and look for red directories such as `~/.aws`, `~/.ssh`, or `~/certs`. Open one to see which agents read from it and which files they read.
- **Credential Access via Shell** flags commands, such as `cat ~/.aws/credentials`. In **Commands**, the command node is red. Open it to see the full command line and which agents ran it.

If the same agent also connects to an untrusted destination, that's worth a closer look. To change which credential sources raise these alerts, see [Choose which sources trigger alerts](alert-rules.md#choose-which-sources-trigger-alerts).

### Review an untrusted agent

Select the agent in the **Agent Type** and **Origin** filters, or open its card and use **Show Only This Agent**. With **Untrusted agents** on in Show, you see everything it did: every command and every destination. If it all looks expected, mark it as trusted from its card.
