title: AI Agent Watch FAQ
description: Common questions about AI provider accounts, default restrictions, agent trust, and governance exceptions

## Can I exclude personal accounts from monitoring?

Yes. Add your company’s Claude organization IDs or ChatGPT workspace IDs in **AI Agent Watch → Settings → [AI Provider Accounts](ai-provider-accounts.md)**. For example, if you list only your company’s Claude organization, Sematext Agent stops sending data to Sematext Cloud when it recognizes a personal Claude account.

## What happens if I remove the last account from a list?

Sematext Agent resumes sending data from all accounts for that provider, including personal accounts.

## Can I apply strict policies to every newly discovered agent?

Yes. Create and enable governance policies with **Is Trusted Agent is false** in their scope. New agents start untrusted, so matching policies apply automatically. See [Strict Policies for Newly Discovered Agents](governance/strict-default-policies.md) for the complete setup and verification walkthrough.

## Can I block everything except approved paths or destinations?

AI Agent Watch does not currently provide a general allowlist mode or allow rules that override blocks. You can automatically apply explicit blocking policies to untrusted agents, but this is different from denying every operation except a few exceptions. See [the supported workflow](governance/strict-default-policies.md).

## Does marking an agent trusted disable governance?

Only policies scoped to untrusted agents stop applying to that agent after the update reaches the host. Other matching policies remain active, and activity collection continues. See [Trusted Agents](trusted-agents-hosts.md#trusted-agents).
