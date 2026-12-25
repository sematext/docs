title: Governance Compatibility
description: Check Linux, macOS, and Windows requirements for AI Agent Watch Governance

Governance requirements depend on the platform.

- **Linux:** Sematext Agent **4.6 or later** and BPF-LSM support. The Linux checks and configuration below apply to kernel enforcement.
- **macOS and Windows:** Sematext Agent **4.13 or later** with Claude Code, Codex, OpenCode or pi set up. No BPF-LSM support is required. Follow [workstation setup](../macos-windows.md) and run `st-agent ai-agent-watch check` to verify the setup. Enforcement covers known tool calls, with best-effort shell-command checks, rather than kernel operations.

See [How enforcement works](index.md#how-enforcement-works) for the platform boundaries.

## Linux host requirements

- Linux kernel **5.17 or later**.
- A kernel built with **`CONFIG_BPF_LSM=y`**.
- **`bpf`** included in the active Linux Security Module (LSM) list.

Using a recent kernel does not guarantee that the required BPF-LSM is enabled. See below how to check that.

If the requirements are not met, Sematext Agent falls back to observe-only mode. You can still review captured activity and configure alerts, but should not rely on governance policies to enforce restrictions on hosts where BPF-LSM is not enabled.

Containers use the host's Linux kernel. For Kubernetes workloads, check the kernel version and BPF-LSM configuration on each worker node running your AI agents. Any required kernel upgrade or BPF-LSM configuration change must be made on that host or node.

## Check compatibility in AI Agent Watch

Open **Settings → Governance Compatibility**. The screen lists each host's **Origin**, **Infra App**, **Kernel**, **Status**, remediation under **What to do**, and **Last Seen**. It also shows how many hosts are confirmed governance-ready. Readiness indicates that the kernel meets the requirement and the host supports governance enforcement.

- **READY** - The kernel meets the requirement, and the host supports governance enforcement.
- **NOT READY: kernel too old** - upgrade the host kernel.
- **NOT READY: BPF-LSM unconfirmed** - the kernel is new enough, but enforcement has not yet been confirmed. Check the kernel configuration and active LSM list below.

![Governance Compatibility](/docs/images/aiam/governance-compatibility.png)

## Governance policy attribution

When a governance policy blocks an action, Sematext Agent **4.14.0 or later** reports which policy did it. AI Agent Watch uses that to show the policy name on the block, match [alert rules](../alert-rules.md) that look for a specific policy, and show the block on the [Agent Map](../agent-map.md).

Older agents still enforce your policies, but their blocks can't be tied to a policy. Those blocks still appear in the **Governance** report, but they may not show on the map or trigger alerts that depend on the policy.

The **Governance policy attribution** check in **Settings → Governance Compatibility** tells you which hosts run an older agent. It's only checked once governance itself is ready on the host. When at least one host fails it, the Agent Map shows a notice with the number of hosts to upgrade.

## Check the host

Run these commands on the monitored Linux host:

```bash
uname -r
grep '^CONFIG_BPF_LSM=' /boot/config-$(uname -r)
cat /sys/kernel/security/lsm
```

The kernel version must meet the requirement, the configuration output must be `CONFIG_BPF_LSM=y`, and the comma-separated LSM list must contain `bpf`.

Some distributions expose the kernel configuration through `/proc/config.gz` instead:

```bash
zgrep '^CONFIG_BPF_LSM=' /proc/config.gz
```

If neither configuration file exists, check your distribution's kernel package configuration. A missing file does not establish that BPF-LSM is disabled. If the active LSM list cannot be read, check permissions and whether securityfs is mounted on the host.

The Linux kernel documents the [active LSM list](https://docs.kernel.org/admin-guide/LSM/index.html) and how [BPF programs attach to LSM hooks](https://docs.kernel.org/bpf/prog_lsm.html).

## Upgrade the kernel

Install a supported kernel from your distribution that meets the Governance version requirement and includes `CONFIG_BPF_LSM=y`. If your current distribution cannot provide one, upgrade the distribution or use a supported host image with the required configuration.

Use your distribution's kernel update procedure. For managed Kubernetes nodes, update the node image or node pool through your provider.

Reboot into the updated kernel and run the checks again. Installing a newer kernel does not change the running kernel until the host boots into it.

`CONFIG_BPF_LSM` is a build-time option. It cannot be enabled by editing a configuration file or loading a module on a running kernel. If it is disabled in your installed kernel, choose a kernel built with support for it.

## Enable BPF in the active LSM list

If `CONFIG_BPF_LSM=y` but `bpf` is missing from the active list, configure the kernel's `lsm=` boot parameter to include it. The parameter overrides the kernel's configured LSM list, so preserve the existing security modules and their order. See the official [Linux kernel boot parameter reference](https://docs.kernel.org/admin-guide/kernel-parameters.html).

For Ubuntu, see Canonical's [guide to modifying kernel boot parameters](https://documentation.ubuntu.com/core/how-to-guides/manage-ubuntu-core/modify-kernel-options/) for bootloader configuration and verification. The guide covers setting boot parameters; use the `lsm=` value described below to enable BPF-LSM.

### Ubuntu or Debian hosts using GRUB

1. Read the active list and current boot parameters:

   ```bash
   cat /sys/kernel/security/lsm
   cat /proc/cmdline
   ```

2. Edit `/etc/default/grub`. Append `lsm=<existing-list>,bpf` to the existing value of `GRUB_CMDLINE_LINUX`, replacing `<existing-list>` with the host's LSM list. If an `lsm=` parameter already exists, update it instead of adding another one. Keep the other boot parameters.

   For example, **only for a host whose existing list is `capability,landlock,lockdown,yama,integrity,apparmor`**, the appended parameter is:

   ```text
   lsm=capability,landlock,lockdown,yama,integrity,apparmor,bpf
   ```

   Use the actual list from your host. Do not replace an SELinux or AppArmor configuration with this example.

3. Regenerate the GRUB configuration:

   ```bash
   sudo update-grub
   ```

4. Reboot the host during an appropriate maintenance window, then verify:

   ```bash
   uname -r
   cat /sys/kernel/security/lsm
   ```

The active list should now include `bpf`. Ubuntu's [AppArmor documentation](https://apparmor.net/) describes its GRUB configuration and reboot procedure for LSM boot settings. Other bootloaders and managed images have different procedures; use their supported method to set the same kernel parameter.

## Verify enforcement

After checking host compatibility, enable a narrowly scoped [governance policy](policies.md#create-a-governance-policy) on a test host. Use a harmless test target, such as a disposable file denied by an exact-path File Access policy.

Allow up to five minutes for the policy change to take effect. Have a monitored AI agent attempt the matching operation, then check the **Governance** report for `file_access_denied` for the matching blocked operation. Check the affected host in **Settings → Governance Compatibility** as well.

If no event appears, check that the policy is enabled, its scope includes the host and agent, its conditions match the operation, and Sematext Agent is sending data to an Infra App with AI Agent Watch enabled.
