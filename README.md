# Enterprise Security Homelab

A practical **enterprise-style cybersecurity homelab** built with **Microsoft Hyper-V, FortiGate, Windows Server, Active Directory, Kali Linux, Ubuntu Server, and (future) Wazuh SIEM**.

The purpose of this project is to **design, deploy, secure, monitor, test, and document** a realistic enterprise infrastructure while developing hands-on experience in:

- Enterprise Networking
- Systems Administration
- Identity & Access Management
- Network Security
- Security Monitoring
- Incident Detection & Response
- ISO 27001 Governance

---

# 🚀 Project Status

**Current Phase**

> Active Directory Deployment & Corporate Network Configuration

## ✅ Completed

- [x] Created the Hyper-V virtual environment
- [x] Deployed and configured a FortiGate virtual firewall
- [x] Created separate Hyper-V virtual switches
- [x] Configured separate Corporate and Sandbox networks
- [x] Deployed Kali Linux
- [x] Deployed Ubuntu Server
- [x] Configured static IP addressing
- [x] Tested communication between virtual machines
- [x] Tested Internet routing through FortiGate
- [x] Created and tested FortiGate firewall policies
- [x] Created a Windows Server 2022 virtual machine
- [x] Configured Windows Server with a static corporate IP address
- [x] Installed Active Directory Domain Services
- [x] Installed DNS Server
- [x] Promoted the server to a Domain Controller
- [x] Created the **lab** Active Directory forest
- [x] Created the initial Organizational Unit structure

## 🔄 In Progress

- [ ] Creating Active Directory users
- [ ] Creating security groups
- [ ] Configuring Group Policy Objects
- [ ] Joining Windows 11 to the domain
- [ ] Expanding enterprise security controls
- [ ] Improving documentation

## 📅 Planned

- [ ] Deploy Wazuh SIEM
- [ ] Install Windows & Linux agents
- [ ] Centralize log collection
- [ ] Simulate cyberattacks
- [ ] Detect authentication & network attacks
- [ ] Implement vulnerability management
- [ ] Incident response documentation
- [ ] ISO 27001 control mapping
- [ ] Asset inventory
- [ ] Risk register

---

# 🎯 Lab Objectives

The primary objectives of this homelab are to:

- Build an enterprise-style virtual network
- Implement network segmentation using FortiGate
- Deploy Microsoft Active Directory
- Centralize identity and access management
- Secure Windows and Linux systems
- Apply enterprise Group Policy
- Deploy centralized security monitoring
- Simulate realistic cyberattacks
- Detect and investigate security incidents
- Produce professional technical documentation
- Map technical controls to ISO 27001

---

# 🏗 Current Architecture

FortiGate connects the upstream network to the test and domain networks. Kali Linux and Ubuntu Server are test systems. Windows Server 2022 provides directory and DNS services.

# 🏢 Active Directory Environment

Windows Server 2022 hosts Active Directory Domain Services and DNS. The initial organisational units cover administration, workstations, groups, servers and users.

The Domain Controller remains in the default **Domain Controllers** OU.

---

# 🔥 FortiGate Configuration

Current functionality:

- WAN connectivity
- Routing between internal networks
- Corporate/Sandbox segmentation
- Network Address Translation (NAT)
- Firewall policy enforcement
- Traffic logging
- Controlled inter-zone communication

## Validation Tests

- [x] Kali → FortiGate connectivity
- [x] Internet connectivity
- [x] ICMP blocking policy
- [x] FortiGate debug verification
- [x] Kali ↔ Ubuntu communication
- [x] Windows Server → Gateway communication

---

# 💻 Virtual Machines

| Virtual Machine | Operating System | Role | Status |
|-----------------|------------------|------|--------|
| Virtual firewall | FortiOS | Firewall & Router | ✅ Operational |
| Domain controller | Windows Server 2022 | AD & DNS | ✅ Operational |
| Kali Linux | Kali Linux | Security Workstation | ✅ Operational |
| Ubuntu test system | Ubuntu Server | Linux Test Server | ✅ Operational |
| Windows 11 Client | Windows 11 | Corporate Workstation | 🚧 Domain Join Pending |
| OpenWrt Router | OpenWrt | Previous Routing Experiment | Available |

---

# 🛡 Security Design

## Corporate Zone

Production-like infrastructure:

- Domain Controllers
- Windows workstations
- Corporate servers
- Administrative systems
- Future Wazuh infrastructure

## Sandbox Zone

Controlled attack environment:

- Kali Linux
- Ubuntu systems
- Vulnerable applications
- Future intentionally vulnerable machines

FortiGate applies policy to traffic routed through it.

---

# 🗺 Project Roadmap

<details>
<summary><strong>Phase 1 — Virtual Infrastructure</strong></summary>

- Hyper-V
- Virtual switches
- FortiGate
- Kali Linux
- Ubuntu Server
- Internal addressing
- Connectivity validation

</details>

<details>
<summary><strong>Phase 2 — Network Security</strong></summary>

- FortiGate interfaces
- Routing
- Internet policies
- Firewall testing
- Logging
- Inter-zone policies

</details>

<details>
<summary><strong>Phase 3 — Active Directory</strong></summary>

- Windows Server
- Active Directory
- DNS
- Domain Controller
- Users
- Groups
- Group Policy
- Windows 11 Domain Join

</details>

<details>
<summary><strong>Phase 4 — Security Hardening</strong></summary>

- Windows Security Baselines
- Defender
- Firewall
- Password Policy
- Audit Policy
- Linux Hardening

</details>

<details>
<summary><strong>Phase 5 — Wazuh SIEM</strong></summary>

- Wazuh Manager
- Indexer
- Dashboard
- Agents
- AD Logs
- FortiGate Logs
- Alerts

</details>

<details>
<summary><strong>Phase 6 — Attack & Detection</strong></summary>

- Authentication attacks
- SSH brute-force
- PowerShell abuse
- Privilege escalation
- Lateral movement
- Incident reports

</details>

<details>
<summary><strong>Phase 7 — ISO 27001 Governance</strong></summary>

- ISMS Scope
- Asset Inventory
- Risk Register
- Statement of Applicability
- Security Objectives
- Incident Management

</details>

---

# 📁 Planned Repository Structure

```text
enterprise-security-homelab/
│
├── README.md
├── docs/
│   ├── architecture/
│   ├── fortigate/
│   ├── active-directory/
│   ├── wazuh/
│   ├── attack-simulations/
│   └── iso27001/
│
├── diagrams/
├── screenshots/
├── scripts/
└── templates/
```

---

# 📚 Documentation

| Document | Status |
|-----------|--------|
| Network Architecture | 🚧 |
| IP Addressing | 🚧 |
| FortiGate | 🚧 |
| Active Directory | 🚧 |
| Group Policy | 🚧 |
| Wazuh | ⏳ |
| Attack Simulations | ⏳ |
| ISO 27001 | ⏳ |

Documentation will be progressively expanded throughout the project.

---

# 🧠 Current and planned areas of study

| Infrastructure | Security | Governance |
|---------------|----------|------------|
| Hyper-V | FortiGate | ISO 27001 |
| Windows Server | Wazuh | Risk Management |
| Active Directory | SIEM | Security Documentation |
| DNS | Detection Engineering | Security Policies |
| Linux | Incident Response | Git & GitHub |
| Networking | Vulnerability Management | Professional Documentation |

---

# 🔒 Security & Privacy

> [!IMPORTANT]
> This repository is public.

The following information will **never** be committed:

- Passwords
- DSRM recovery passwords
- API keys
- Private keys
- Authentication tokens
- Licence keys
- Sensitive configuration backups
- Personal information

All screenshots and configuration examples are reviewed and sanitized before publication.

---

# 🎓 Learning Outcomes

By completing this project I aim to demonstrate the ability to:

- Design an enterprise network
- Deploy Active Directory
- Configure Windows and Linux infrastructure
- Administer a FortiGate firewall
- Implement enterprise identity management
- Configure centralized security monitoring
- Detect and investigate cyberattacks
- Document security controls professionally
- Map technical controls to ISO 27001
- Communicate technical work clearly

---

# ⚠ Disclaimer

This homelab is intended **solely for education, cybersecurity training, and authorized testing**.

All attack simulations are performed inside an isolated virtual environment owned and controlled by the project author.
