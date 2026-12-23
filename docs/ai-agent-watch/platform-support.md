title: AI Agent Watch Platform Support
description: Compare AI Agent Watch requirements, setup, and capabilities on Linux, macOS, and Windows

AI Agent Watch supports Linux, macOS, and Windows. The operating system and the AI agent determine how activity is collected and which capabilities are available.

## Choose your setup path

| Platform | Where it can be used | Setup |
|---|---|---|
| Linux | Employee workstations, servers, containers, and Kubernetes workloads. | Install Sematext Agent and enable AI Agent Watch for its Infra App. AI agents are discovered automatically. |
| macOS | Employee workstations and other supported macOS hosts. | Only Claude Code, Codex, OpenCode and pi are currently supported. See [configuration instructions](macos-windows.md). |
| Windows | Employee workstations and supported Windows Server hosts. | Only Claude Code, Codex, OpenCode and pi are currently supported. See [configuration instructions](macos-windows.md). |

For supported operating-system releases, see the [Sematext Agent Platform Support Policy](/docs/agents/sematext-agent/platform-support-policy/).

## Linux

The Linux collection path applies to both personal development machines and shared infrastructure. Sematext Agent automatically discovers supported AI agent processes and observes their activity through eBPF; you do not need the macOS/Windows telemetry and hook setup.

- **Activity collection:** AI Agent Watch was introduced in Sematext Agent **4.5.0** and requires Linux kernel **5.8 or newer**. Keep Sematext Agent up to date to collect the latest supported events and model usage.
- **Installation:** Follow [Linux installation](/docs/agents/sematext-agent/linux-installation/) for a workstation or server, or the relevant [Sematext Agent deployment instructions](/docs/agents/sematext-agent/) for containers and Kubernetes.
- **Governance:** Requires Sematext Agent **4.6 or later**, Linux kernel **5.17 or newer**, and BPF-LSM enabled. Check [Governance Compatibility](governance/compatibility.md) before relying on enforcement.

## macOS and Windows

AI Agent Watch supports **Claude Code**, **Codex**, **OpenCode** and **pi** on these platforms: their CLIs, Claude Code in the Claude desktop app, the Codex app, and IDE extensions such as the Claude Code and Codex extensions for VS Code. See [what's covered](macos-windows.md).

- **Sematext Agent:** Version **4.13 or later** is required.
- **Collection:** [Set up the coding agents](macos-windows.md#set-up) to report to Sematext Agent. Unlike Linux, installing the collector and enabling the Infra App alone does not configure AI-agent activity reporting.
- **Governance and additional scanning:** The same setup adds hooks to Claude Code and Codex, a plugin to OpenCode and an extension to pi. Governance checks known tool calls before they run; it does not enforce policy on the underlying operating-system activity.
- **Setup and verification:** Follow [macOS, Windows and WSL Setup](macos-windows.md) for the installer command, supported coding-agent versions, managed settings, and checks.

## Excluding personal account activity

Add your company’s Claude organization IDs or ChatGPT workspace IDs in [LLM Accounts](llm-accounts.md). For each provider you configure, Sematext Agent **4.13.0 or later** excludes data from unlisted accounts it identifies on the machine. The way the Agent identifies accounts depends on the platform.

| Collection method | How the Agent identifies accounts |
|---|---|
| Linux network monitoring | The Agent reads a ChatGPT workspace ID from a request or a Claude organization ID from an Anthropic API response. Claude organization detection requires an HTTP/1.1 response. |
| Workstation telemetry on macOS, Windows and WSL | Claude Code reports the organization ID and Codex reports the workspace ID when available. OpenCode and pi activity is collected regardless of the lists. |

If the Agent cannot identify the account, it still sends activity to Sematext.

## Capability comparison

The macOS and Windows column applies to Claude Code, Codex, OpenCode and pi after completing their setup. Requirements for each platform are listed above.

| Capability | Linux | macOS and Windows |
|---|---|---|
| Discover AI agents automatically | Yes | No — set up the coding agents first. |
| Review agent sessions | Yes | Yes |
| See commands and tools used | Yes — includes activity from processes the agent starts. | Yes — tool calls the coding agents report. Activity inside a command is not shown separately. |
| See which files agents access | Yes | Limited — files accessed through supported tools and patches. Shell commands do not produce separate file-read events. |
| See network connections and traffic volume | Yes | No |
| Detect sensitive information | Yes — scans captured outbound content for credentials and personal data. | Yes — scans reported prompts, tool inputs, and tool results. |
| Block actions with governance policies | Yes — blocks matching actions at the operating-system level, including actions from processes the agent starts. Requires [kernel support](governance/compatibility.md); without it, activity is monitored but policies are not enforced. | Limited — the configured hooks, plugin and extension check supported tool calls. Shell checks are best effort; MCP calls and activity inside commands are not checked. See [coverage](macos-windows.md#what-governance-checks). |
| Track token usage and calculated costs | Yes | Yes |

Event availability depends on the agent and version. See [Captured Events](captured-events.md#event-types) for details.
