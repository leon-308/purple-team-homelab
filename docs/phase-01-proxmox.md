# Phase 1: BIOS Configuration & Proxmox VE Deployment

## 🎯 Objective

Deploy Proxmox VE on a dedicated HP ProDesk 405 G6 Mini as the virtualization foundation of the Purple Team homelab. Establish a resource-efficient host baseline, configure management networking, and prepare Wake-on-LAN (WoL) for on-demand remote operation in Phase 3.

## ⚙️ Prerequisites

| Component | Specification |
| :--- | :--- |
| Virtualization host | HP ProDesk 405 G6 Mini |
| CPU | AMD Ryzen 5 4600GE (6 cores / 12 threads) |
| Memory | 32 GB DDR4 |
| Storage | 512 GB NVMe SSD |
| Installation media | Intenso 64 GB USB flash drive |
| Boot utility | Ventoy 1.1.19 for Windows |
| Partition scheme (USB) | GPT |
| Hypervisor installer | Proxmox VE 9.3-1 ISO |
| Management connectivity | Wired Ethernet and home network |

Software sources: [Ventoy](https://ventoy.net/) and [Proxmox VE ISO Downloads](https://www.proxmox.com/de/downloads/proxmox-virtual-environment/iso).

## 🛠️ Step-by-Step Implementation

### 1. Prepare the Installation Media

1. Download and extract `ventoy-1.1.19-windows.zip`.
2. Install Ventoy on the 64 GB USB flash drive using the GPT partition scheme.
3. Download the Proxmox VE 9.3-1 ISO (approximately 1.80 GB) and copy it to the Ventoy drive.
4. Boot the HP ProDesk from the prepared installation media.

Ventoy provides reusable multiboot installation media without requiring the USB drive to be reformatted for each additional operating system.

ISO checksum validation was not documented.

### 2. Configure BIOS Settings

The following firmware settings were configured and verified:

| Setting | Configuration | Rationale |
| :--- | :--- | :--- |
| SVM Mode | Enabled | Enables AMD hardware-assisted virtualization for KVM guests. |
| Wake on LAN | Boot to Hard Drive / Follow Boot Order | Allows remote startup using a network magic packet. |
| S4/S5 Maximum Power Savings / ErP | Disabled | Maintains the standby power required by the network adapter for WoL. |
| Secure Boot | Disabled | Reduces boot compatibility constraints during installation, at the cost of firmware-level boot integrity enforcement. |
| Extended Idle Power States | Disabled | Intended to improve host stability; may increase idle power consumption. |

### 3. Install Proxmox VE

Proxmox VE 9.3 was installed on the dedicated virtualization host. The selected filesystem is `ext4`.

For a single-drive host with 32 GB of RAM shared among multiple lab workloads, ext4 avoids the additional memory overhead associated with ZFS caching. This choice prioritizes resource availability for guest systems over ZFS-specific storage capabilities.

### 4. Configure Management Networking

| Parameter | Value |
| :--- | :--- |
| Node name | `pve` |
| FQDN | `pve.lab.local` |
| Management IP | `<PROXMOX_MGMT_IP>` |
| Default gateway | `<HOME_ROUTER_IP>` |
| DNS server | `<HOME_ROUTER_IP>` |
| Physical interface | `nic0` |
| MAC address | `<MAC_ADDRESS>` |

The static management address provides a predictable endpoint for administration and future remote-access integration.

Management URL:

```text
https://<PROXMOX_MGMT_IP>:8006
```

The dedicated lab networks and OPNsense firewall are introduced in Phase 2.

### 5. Configure the No-Subscription Repository

Initial attempts to configure updates through a third-party post-installation script and manual APT source modifications failed. The repository management interface was subsequently selected as the recovery method.

In the Proxmox web interface, navigate to **pve → Updates → Repositories**.

The recovery procedure was:

1. Disable the enterprise entry in `ceph.sources`.
2. Disable the entry in `pve-enterprise.sources`.
3. Disable or remove the incorrectly configured entry in `pve-no-subscription.list`.
4. Select **Add → No-Subscription → Add**.

The no-subscription repository is suitable for a non-production homelab without an enterprise subscription. It provides updates without requiring enterprise repository credentials, but does not offer the same validation level as the enterprise channel.

The following command completed successfully:

```bash
apt update && apt full-upgrade -y && apt install -y ethtool
```

### 6. Prepare Wake-on-LAN

Inspect the capabilities and current wake configuration of the physical network interface:

```bash
ethtool nic0 | grep Wake-on
```

Observed output:

```text
Supports Wake-on: pumbg
Wake-on: d
```

The adapter supports magic-packet wake (`g`), but WoL was disabled (`d`) when the command was executed.

Magic-packet wake was enabled using the following command:

```bash
ethtool -s nic0 wol g && ethtool nic0 | grep Wake-on
```

Expected output after activation (activation confirmed by the operator):

```text
Supports Wake-on: pumbg
Wake-on: g
```

The persistence configuration adds a `post-up` directive to the existing `nic0` stanza in `/etc/network/interfaces`:

```bash
sed -i '/iface nic0 inet manual/a \        post-up /sbin/ethtool -s nic0 wol g' /etc/network/interfaces
cat /etc/network/interfaces
```

Configured directive within the existing interface configuration:

```text
iface nic0 inet manual
        post-up /sbin/ethtool -s nic0 wol g
```

The directive reapplies magic-packet wake when the interface is brought up. The insertion command should not be repeated blindly because it can create duplicate directives.

## 🔒 Security & Hardening Decisions

| Decision | Rationale and Trade-off |
| :--- | :--- |
| Dedicated bare-metal hypervisor | Separates virtualized lab workloads from the primary desktop. Actual network isolation will be implemented in Phase 2. |
| Hardware-assisted virtualization | Provides efficient VM execution; virtualization support alone is not a security isolation policy. |
| ext4 storage baseline | Preserves RAM for guest workloads on the single-drive host; does not provide ZFS-native integrity and redundancy features. |
| Static management addressing | Provides consistent administrative access; does not by itself restrict access. |
| Explicit repository management | Improves configuration transparency and avoids blind execution of remotely downloaded scripts. APT signature verification should remain enabled. |
| No-subscription updates | Enables package maintenance without a paid subscription; appropriate for non-production use. |
| Secure Boot disabled | Installation compatibility trade-off, not a hardening measure. Boot-chain verification is reduced. |
| Magic-packet WoL (persistent) | Supports energy-efficient on-demand operation. WoL is a power-management mechanism, not an authentication mechanism. |

## 🐛 Troubleshooting & Lessons Learned

### Issue 1: Third-Party Post-Install Script Download Failed

The recorded command used an incomplete download URL and failed twice:

```bash
bash -c "$(curl -fsSL https://githubusercontent.com)"
```

Observed error:

```text
curl: (6) Could not resolve host: githubusercontent.com
```

To distinguish basic IP connectivity from the hostname failure, an ICMP connectivity test was performed:

```bash
ping -c 2 1.1.1.1
```

Observed output (excerpt):

```text
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 21.293/26.330/31.367/5.037 ms
```

The result confirmed connectivity to the tested public IP address. It did not independently verify general DNS functionality. The incomplete URL was the likely cause of the script download failure.

**Lesson learned:** Validate complete download URLs and inspect third-party scripts before privileged execution. Prefer explicit, auditable configuration changes.

### Issue 2: Invalid APT Repository Configuration

A manual attempt to disable the enterprise repositories and create a no-subscription source was made:

```bash
sed -i 's/^deb/#deb/' /etc/apt/sources.list.d/pve-enterprise.list 2>/dev/null || true
sed -i 's/^Enabled: yes/Enabled: no/' /etc/apt/sources.list.d/pve-enterprise.sources 2>/dev/null || true
echo "deb http://proxmox.com trixie pve-no-subscription" > /etc/apt/sources.list.d/pve-no-subscription.list
```

> These commands are retained as a historical record of the failed attempt, not as installation instructions.

The subsequent APT update returned the following errors (sanitized excerpts):

```text
https://enterprise.proxmox.com/debian/ceph-tentacle trixie InRelease
401 Unauthorized [IP: <ENTERPRISE_REPO_IP> 443]

https://enterprise.proxmox.com/debian/pve trixie InRelease
401 Unauthorized [IP: <ENTERPRISE_REPO_IP> 443]

https://proxmox.com trixie Release
404 Not Found [IP: <INVALID_REPO_ENDPOINT_IP> 443]
```

The enterprise repositories remained active, and the newly added repository did not provide the required Release file. The chained upgrade and installation commands could not proceed after the failed `apt update`.

The recovery procedure moved repository configuration into the Proxmox web interface (Step 5), avoiding further manual URL and source-format errors.

**Lesson learned:** Verify repository endpoints and source-file formats before modifying APT configuration. Suppressing command errors with `2>/dev/null || true` can hide failed changes. Do not bypass repository signature verification to resolve these errors.

### Issue 3: Wake-on-LAN Disabled at OS Level

The `ethtool` output established that the physical adapter supported magic-packet wake but that the feature was disabled at runtime.

The activation and persistence procedure is documented in Step 6. Activation, persistence after reboot, and wake from S5 shutdown were subsequently verified by the operator.

**Lesson learned:** Firmware settings and operating-system interface settings must both be considered. NIC capability does not establish operational WoL functionality.

## ✅ Verification

| Verification item | Status | Evidence |
| :--- | :--- | :--- |
| Proxmox host boot and shell access | Passed | Recorded Linux kernel banner and root shell output. |
| Proxmox web interface access | Passed | Management interface access documented during setup. |
| Basic external IP connectivity | Passed | Two ICMP replies; 0% packet loss. |
| Magic-packet wake capability | Passed | `Supports Wake-on: pumbg`. |
| Final BIOS configuration | Passed | Operator-confirmed firmware settings. |
| ext4 storage layout | Passed | Operator-confirmed filesystem selection. |
| No-subscription repository and successful updates | Passed | Operator-confirmed repository configuration and upgrade. |
| Final WoL state and persistence | Passed | Operator-confirmed activation and persistence after reboot. |
| Wake from S5 shutdown | Passed | Operator-confirmed physical wake test. |

**Phase status: Completed.** The hypervisor is operational, package maintenance is configured, and persistent Wake-on-LAN has been validated. The host is ready for Phase 2 (network segmentation and OPNsense deployment). End-to-end Raspberry Pi integration remains scheduled for Phase 3.
