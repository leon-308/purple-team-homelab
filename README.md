# 🛡️ Purple Team Homelab

> Self-hosted, segmented Cybersecurity & Purple Team Homelab built on **Proxmox VE**, **OPNsense**, **Active Directory**, **Wazuh SIEM**, **Kali Linux**, and **Tailscale**.

---

## 🎯 Project Goals

This repository documents the design, deployment, and continuous operation of my personal cybersecurity lab. The primary goal is to bridge offensive security (**Red Team**) and defensive monitoring (**Blue Team**) in a realistic, isolated enterprise-like environment:

- **Network Segmentation & Firewalling:** Designing isolated Layer 2/3 subnets (`vmbr`) with stateful firewall rules, inter-VLAN routing, and strict outbound isolation.
- **Enterprise Active Directory Attacks:** Simulating realistic attack paths (Enumeration, Kerberoasting, AS-REP Roasting, Lateral Movement, Privilege Escalation).
- **Detection Engineering & SIEM:** Monitoring attacks in real time using **Wazuh SIEM**, **Sysmon**, and **Suricata IDS/IPS** to analyze telemetry and write custom detection rules.
- **Safe Malware & Ransomware Simulation:** Testing adversarial techniques (e.g., *Atomic Red Team*) inside an air-gapped sandbox (`vmbr99`) using hypervisor snapshots.
- **Energy-Efficient Remote Access:** Leveraging a 24/7 **Raspberry Pi** jump host with **Tailscale Subnet Routing** and **Wake-on-LAN (WoL)** to power systems on demand.
- **Wireless Security & 802.11 Attacks:** Simulating Wi-Fi attacks (WPA2 auditing, Evil Twin, Deauthentication, MitM) alongside wireless threat detection and hardening in an isolated lab environment.

---

## 🏗️ Hardware & Infrastructure Architecture

The lab is distributed across three physical nodes to separate 24/7 management, GPU-accelerated attacking, and virtualized target workloads:

| Role | Device | Specifications | Key Responsibilities |
| :--- | :--- | :--- | :--- |
| **Management & Jump Host** | **Raspberry Pi** *(24/7)* | Low-power ARM SBC (~3W) | Tailscale VPN Subnet Router (`10.10.0.0/16`), SSH Jump Host, Wake-on-LAN controller |
| **Attacker & Cracking Rig** | **Main Desktop PC** | AMD Ryzen 5 3600, **RTX 2070 Super (8GB)**, 16GB RAM | Windows 11 Host, **Kali Linux** (VMware Workstation), GPU-accelerated **Hashcat**, **Atheros AR9271 USB Wi-Fi Adapter** (2.4 GHz, Monitor Mode & Packet Injection) |
| **Virtualization Server** | **HP ProDesk 405 G6 Mini** | AMD Ryzen 5 4600GE (6C/12T), **32GB DDR4**, 512GB NVMe | **Proxmox VE** Hypervisor hosting OPNsense, Active Directory, Linux Targets & Wazuh SIEM |

---

## 🌐 Network Topology & Segmentation

```mermaid
flowchart TD
    User["👤 Remote / Local Access<br/>(Tailscale VPN)"] --> RPi["🍓 Raspberry Pi (24/7 Jump Host)<br/>Tailscale Subnet Router + Wake-on-LAN"]
    
    RPi -. "Magic Packet (WoL)" .-> Desktop["💻 Main Desktop PC<br/>Kali Linux (VMware) + RTX 2070 Super<br/>Atheros AR9271 USB Wi-Fi"]
    RPi -. "Magic Packet (WoL)" .-> Proxmox["🖥️ HP ProDesk 405 G6 Mini<br/>Proxmox VE (32GB RAM)"]

    Desktop == "Attack Traffic<br/>(Stateful One-Way)" ==> OPNsense

    subgraph Proxmox_Host ["Proxmox VE Virtual Infrastructure"]
        vmbr0["vmbr0: Management / WAN<br/>192.168.x.0/24"] --- OPNsense["🔥 OPNsense Firewall<br/>Routing, DHCP, DNS, Suricata IDS"]
        
        OPNsense --- vmbr1["vmbr1: LAB-CORP (Internal AD)<br/>10.10.10.0/24"]
        OPNsense --- vmbr2["vmbr2: LAB-DMZ & SIEM<br/>10.10.20.0/24"]
        
        vmbr1 --- DC["🪟 Windows Server 2022<br/>Domain Controller (AD / DNS)"]
        vmbr1 --- WinClient["🪟 Windows 10/11 Clients<br/>Sysmon + Wazuh Agent"]
        
        vmbr2 --- DMZ["🐧 Ubuntu Docker Host<br/>Vulnerable Web Apps / Pivoting"]
        vmbr2 --- Wazuh["📊 Wazuh SIEM Server<br/>Log Aggregation & Alerting"]

        vmbr99["☣️ vmbr99: Air-Gapped Sandbox<br/>10.10.99.0/24 (No WAN / No Host Access)"] --- MalwareVM["🧪 Isolated Target VM<br/>Atomic Red Team / Ransomware Tests"]

        subgraph Wireless_Lab ["Wireless Lab (Future - Phase 7)"]
            AP["📡 Vulnerable Access Point (Linux VM)<br/>hostapd + dnsmasq<br/>Physical Wi-Fi Card (PCI/USB Passthrough)"]
        end

        OPNsense -. "Planned isolated network" .-> AP
    end

    Desktop -. "802.11 Attack Simulations" .-> AP
    AP -.- Client["📱 Wireless Test Client"]

    style Wireless_Lab stroke-dasharray:5 5
    style AP stroke-dasharray:5 5
    style Client stroke-dasharray:5 5
```

### 🔒 Security & Isolation Principles
- **Stateful One-Way Firewalling:** Traffic initiated from the attacker machine into `10.10.10.0/24` and `10.10.20.0/24` is permitted, while unsolicited outbound connections from victim subnets to the home network or internet are strictly blocked.
- **Tailscale ACLs:** Access Control Lists restrict lab routes so compromised lab machines cannot initiate connections back into personal Tailscale nodes.
- **Air-Gapped Malware Sandbox (`vmbr99`):** Completely detached from OPNsense and physical NICs; accessed solely via Proxmox noVNC console with pre-execution hypervisor snapshots.

---

## 🚀 Implementation Roadmap

- [x] **Phase 0:** Architecture planning, hardware acquisition & GitHub documentation setup
- [x] **Phase 1:** HP ProDesk 405 G6 BIOS hardening (SVM Virtualization, S4/S5 Wake-on-LAN) & Proxmox VE installation ([Setup Guide](docs/phase-01-proxmox.md))
- [ ] **Phase 2:** Virtual network bridges (`vmbr1`, `vmbr2`, `vmbr99`) & OPNsense firewall deployment
- [ ] **Phase 3:** Raspberry Pi Tailscale Subnet Router & Wake-on-LAN automation
- [ ] **Phase 4:** Active Directory lab deployment (Windows Server DC + Windows Clients)
- [ ] **Phase 5:** Blue Team telemetry stack (**Wazuh SIEM** + **Sysmon** + **Suricata**)
- [ ] **Phase 6:** First documented Purple Team attack & detection walkthroughs
- [ ] **Phase 7:** Wireless security lab with a dedicated vulnerable access point, Wi-Fi attack simulations, detection & hardening.
- [ ] **Phase 8:** SOAR & Autonomous Blue Team automation using **n8n** (automated Wazuh alert enrichment, active containment via OPNsense API, AI-assisted incident summaries & one-click Proxmox snapshot resets).
- [ ] **Phase 9:** Cyber Threat Intelligence (CTI) & OSINT environment (`vmbr3`) implementing strict OPSEC, Tor routing, and localized research personas to operationalize the CTI lifecycle—collecting real-world IoCs and TTPs to feed Wazuh SIEM detection rules and n8n SOAR enrichment workflows.


---

## 📂 Repository Structure

```text
purple-team-homelab/
├── README.md                  # Architecture overview, topology & roadmap
├── docs/                      # Step-by-step setup & hardening guides
├── attack-scenarios/          # Red Team walkthroughs paired with Blue Team detections
└── configs-and-scripts/       # Sanitized firewall rules, Sysmon configs & WoL scripts
```

---

## ⚠️ Disclaimer
*All systems, vulnerabilities, and attack simulations in this repository are strictly confined to a private, isolated hardware environment for educational and defensive research purposes only.*
