title: AI Provider Accounts
description: Configure Sematext Agent to exclude activity from personal Claude and ChatGPT accounts before sending data to Sematext

An employee can sign in to the same AI tool with a personal account or a company account. By default, Sematext Agent sends data from both accounts to Sematext Cloud. To exclude personal accounts, open **AI Agent Watch → Settings → AI Provider Accounts** and add only your company’s Claude organization IDs and ChatGPT workspace IDs.

To exclude data from personal AI accounts, your hosts need **Sematext Agent 4.13.0 or later**.

You may see this tab labeled **LLM Accounts**, as shown below.

![AI Provider Accounts settings with both provider lists empty](/docs/images/aiam/ai-provider-accounts.png)

## How the Agent decides which accounts to monitor

Sematext Agent checks the account ID on the employee’s machine before sending activity to Sematext.

- **Empty list:** The Agent sends data from all accounts for that provider, including personal accounts.
- **One or more IDs:** When the Agent identifies the account, it sends data only if the ID is on the list. The Agent excludes data from all other identified accounts on the machine, so that data never reaches Sematext Cloud.

**If the Agent can’t identify the account, it still sends the activity.** Check [platform support](platform-support.md#excluding-personal-account-activity) to see which integrations can identify accounts.

## Add a company account

1. In **AI Provider Accounts**, choose **Add Organization** for Claude or **Add Workspace** for ChatGPT.
2. Paste the ID from your provider's settings. See [where to find the ID](#where-to-find-the-id) below.
3. Optionally, enter a name so teammates can recognize the account.
4. Click **Add**. Repeat for each organization or workspace your company uses.

![Add Claude Organization dialog with an example organization ID and name](/docs/images/aiam/llm-add-organization.png)

### Where to find the ID

| Account | Where to look |
|---|---|
| Claude | In claude.ai, open **Admin settings → Organization** and copy the organization ID. |
| Anthropic API keys | In platform.claude.com, open **Settings → Organization**. If your API keys belong to a different organization, add its ID to the Claude list too. |
| ChatGPT | In ChatGPT, open **Admin settings** and copy the **Workspace ID**. |

## Check which accounts are monitored

Suppose an employee uses Claude Code with both the **Acme Engineering** organization and a personal Claude account. Only Acme Engineering is listed below. When the Agent recognizes the personal account’s ID, it sends no data from that account to Sematext Cloud. The ChatGPT list still says **Not set**, so the Agent sends data from all ChatGPT workspaces.

![Acme Engineering listed as the only Claude organization and no ChatGPT workspaces listed](/docs/images/aiam/llm-filtering.png)

To check which account the Agent identified for an event, look for the [AI provider account fields](captured-events.md#ai-provider-account-fields).

## Remove an account

Click the trash icon next to the organization or workspace. If other entries remain, the Agent excludes activity it identifies as belonging to the removed account.

If you remove the **last entry**, Sematext Agent resumes sending activity from all accounts for that provider, including personal accounts.
