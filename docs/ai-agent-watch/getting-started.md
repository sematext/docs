title: Getting Started with AI Agent Watch
description: How to enable AI Agent Watch on an App and start sending AI agent activity to Sematext Cloud

## Enabling AI Agent Watch

AI Agent Watch is enabled on a per-[Infra App](/docs/monitoring/infrastructure/) basis.

If you don't already have an Infra App, [create one first](/docs/monitoring/infrastructure/#create-an-infra-app). Then open the **AI Agent Watch** page, click **Enable**, and select the Infra App(s) for which you want to enable AI Agent Watch.

![Infra Apps](/docs/images/aiam/pick-infra-apps.png)

Enabling AI Agent Watch adds default [PII categories](pii-categories.md), [alert rules](alert-rules.md), and [governance policies](governance/policies.md), and gives you access to built-in [activity and security reports](reports.md) and [cost tracking](cost-tracking/index.md). Governance policies are disabled by default; review and enable them when you’re ready to enforce restrictions.

Employees can use a personal AI account, a company AI account, or both on the same machine. By default, when AI Agent Watch is enabled, [Sematext Agent](/docs/agents/sematext-agent/) sends data from both types of accounts to Sematext Cloud.

To monitor only company accounts, open **AI Agent Watch → Settings → [LLM Accounts](llm-accounts.md)** before connecting employees’ machines. Add your company’s Claude organization IDs and ChatGPT workspace IDs.

For example, if you add only your company’s Claude organization, Sematext Agent **4.13.0 or later** sends data to Sematext Cloud when employees use that organization. **When they switch to a personal Claude account, the Agent stops sending their Claude data.**

This works only when the Agent can tell which account an employee is using. If it can’t, it still sends the data. Claude and ChatGPT have separate lists, so adding a Claude organization doesn’t change what the Agent sends from ChatGPT.

## Connect servers or workstations

Install or upgrade [Sematext Agent](/docs/agents/sematext-agent/) on each machine with your [Infra App token](#find-your-infra-app-token). Workstations can run Linux, macOS, or Windows; choose the setup path by operating system. See [Platform Support](platform-support.md) for requirements and capability differences.

- **Linux servers and workstations:** Follow [Linux installation](/docs/agents/sematext-agent/linux-installation/). On supported hosts, Sematext Agent automatically discovers AI agents.
- **macOS, Windows and WSL:** Use Sematext Agent **4.13 or later**, then set up **Claude Code, Codex, OpenCode and pi** with one command. Follow [macOS, Windows and WSL Setup](macos-windows.md).

    > AI Agent Watch currently supports only Claude Code, Codex, OpenCode and pi on macOS and Windows.

### Find your Infra App token

1. In Sematext Cloud, open **Fleet & Discovery → Agents → Install Agent**.
2. Select the Infra App you enabled for AI Agent Watch. If you need a new one, [create an Infra App](/docs/monitoring/infrastructure/#create-an-infra-app) first.
3. Select the operating system or deployment environment for your machine.
4. Copy the token from the installation instructions.

Use this token when installing or configuring Sematext Agent.

## Verifying data is flowing

After completing the setup, open the AI Agent Watch Overview screen for the App. You should see [captured events](captured-events.md) - starting with an `agent_session_started` event - within a few minutes.

![Overview](/docs/images/aiam/overview.png)

## No AI Agents Detected Yet

[Sematext Agent](/docs/agents/sematext-agent) continuously discovers AI agents and automatically begins monitoring their activity. If none are running, no AI agent data will appear.

This is expected—and valuable. Leaving Sematext Agent running provides continuous visibility into your environment and gives you immediate awareness when new AI agents are introduced, whether intentionally or without authorization. Early detection helps identify potentially malicious, misconfigured, or high-risk AI agents before they become a security or compliance concern.

For the best coverage and strongest security posture, deploy Sematext Agent on as many hosts as possible. The broader your deployment, the greater the likelihood of discovering AI agents wherever they appear across your infrastructure.


## Next steps

- Check [Platform Support](platform-support.md) for available capabilities
- Explore [Cost Tracking](cost-tracking/index.md) and configure [cost alerts](cost-alert-rules.md)
- Review the [captured events](captured-events.md) AI Agent Watch records
- Mark known agents and destinations as [trusted](trusted-agents-hosts.md) to tune alerting
- Review or customize the default [PII categories](pii-categories.md) and [alert rules](alert-rules.md)

- Review the default [governance policies](governance/policies.md) or create your own, define their conditions and scope, and enable them on [compatible hosts](governance/compatibility.md) to block the operations you want to restrict.
