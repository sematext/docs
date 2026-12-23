title: LLM Accounts
description: Configure Sematext Agent to exclude activity from personal Claude and ChatGPT accounts before sending data to Sematext

When employees use work and personal accounts on the same machine, you can keep personal activity from reaching Sematext. In **AI Agent Watch → Settings → LLM Accounts**, list only your company’s Claude organizations and ChatGPT workspaces.

The lists apply to **all Infra Apps in your Sematext account**. Everyone can view them. Only account owners and admins can add or remove entries. Hosts need **Sematext Agent 4.13.0 or later**.

![LLM Accounts settings with both provider lists empty](/docs/images/aiam/llm-accounts.png)

## How the Agent excludes personal activity

Sematext Agent checks the account ID on the employee’s machine before sending activity to Sematext. Claude and ChatGPT have separate lists.

- **Empty list:** The Agent sends both work and personal activity for that provider.
- **One or more entries:** The Agent sends activity from listed accounts and skips activity it identifies as coming from any other account for that provider. This includes company accounts you leave off the list.

**If the Agent can’t identify the account, it still sends the activity.** Some integrations always send activity regardless of the lists. Check [platform support](platform-support.md#excluding-personal-account-activity) to see which integrations can identify accounts.

## Add a company account

1. In **LLM Accounts**, choose **Add Organization** for Claude or **Add Workspace** for ChatGPT.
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

In this example, **Acme Engineering** is the only listed Claude organization. The Agent excludes activity it identifies as belonging to another Claude organization. The ChatGPT list still says **Not set**, so the Agent continues to send activity from all ChatGPT workspaces.

![Acme Engineering listed as the only Claude organization and no ChatGPT workspaces listed](/docs/images/aiam/llm-filtering.png)

To check which account the Agent identified for an event, look for the [LLM account fields](captured-events.md#llm-account-fields).

## Remove an account

Click the trash icon next to the organization or workspace. If other entries remain, the Agent excludes activity it identifies as belonging to the removed account.

If you remove the **last entry**, Sematext asks you to confirm. The Agent then resumes sending activity from all accounts for that provider, including personal accounts.
