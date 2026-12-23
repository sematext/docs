title: AI Agent Watch FAQ
description: Common questions about LLM accounts, default restrictions, agent trust, and governance exceptions

## Can I exclude personal accounts from monitoring?

Add your company's Claude organizations and ChatGPT workspaces in [LLM Accounts](llm-accounts.md). Each provider has its own list. If you add only a Claude organization, personal ChatGPT activity is still collected.

## Why do I still see activity without an account ID?

The Agent still sends activity when it cannot identify the account. Some integrations, including OpenCode and pi on macOS and Windows, do not report an account ID. Check [platform support](platform-support.md#llm-account-filtering) for details.

## What happens if I remove the last account from a list?

Filtering turns off for that provider. AI Agent Watch collects both work and personal activity for that provider again. The other provider's list stays unchanged.

## Can I apply strict policies to every newly discovered agent?

Yes. Create and enable governance policies with **Is Trusted Agent is false** in their scope. New agents start untrusted, so matching policies apply automatically. See [Strict Policies for Newly Discovered Agents](governance/strict-default-policies.md) for the complete setup and verification walkthrough.

## Can I block everything except approved paths or destinations?

AI Agent Watch does not currently provide a general allowlist mode or allow rules that override blocks. You can automatically apply explicit blocking policies to untrusted agents, but this is different from denying every operation except a few exceptions. See [the supported workflow](governance/strict-default-policies.md).

## Does marking an agent trusted disable governance?

Only policies scoped to untrusted agents stop applying to that agent after the update reaches the host. Other matching policies remain active, and activity collection continues. See [Trusted Agents](trusted-agents-hosts.md#trusted-agents).
