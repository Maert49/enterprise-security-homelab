# Enterprise Security Homelab

**Foundation build · July 2026**

I built a small Windows domain and a separate Linux test network on Hyper-V. The first engineering question was whether a firewall policy could stop a selected type of traffic while leaving other services available.

[Follow the later build and troubleshooting work](https://github.com/Maert49/cybersecurity-homelab) · [Read the control validation notes](https://github.com/Maert49/cybersecurity-homelab/blob/main/docs/control-validation.md)

## Network design

```mermaid
flowchart TB
    U["Hyper-V upstream NAT"] --- F["FortiGate virtual firewall"]
    F --- T["Test network"]
    F --- C["Domain network"]
    T --- K["Kali Linux test client"]
    T --- L["Ubuntu Server test system"]
    C --- D["Windows Server 2022 with AD DS and DNS"]
```

This diagram shows the roles in the foundation build. FortiGate handled routed traffic. Two guests on the same virtual switch could communicate directly, so a gateway rule alone could not establish isolation between them.

## What I built and checked

| Area | Implementation | Evidence from the build |
| --- | --- | --- |
| Virtual networking | Separate test and domain networks connected to FortiGate | The test client reached the gateway and used outbound network address translation. |
| Firewall policy | An ICMP deny rule above the general outbound allow rule | A new ping failed and the firewall trace recorded a denial. DNS resolution and HTTPS still worked. |
| Identity | A Windows Server 2022 domain controller with Active Directory Domain Services and DNS | The forest and organisational units were created. The server could reach its gateway. |

## Why the first firewall test was ambiguous

An existing ping session initially continued after the rule changed. A fresh test produced a denial in the firewall trace. Checking DNS and HTTPS alongside that denial helped distinguish selective filtering from a connectivity failure.

The result applies to the tested flow. A review of the rule's match conditions also showed that its scope was broader than its label suggested.

## Progress after this milestone

The initial build log listed the Windows 11 domain join and Group Policy work as pending. [Later records](https://github.com/Maert49/cybersecurity-homelab) document the workstation join and PowerShell logging on a member server. Dropped-packet logging remained an open issue at the last recorded check.

Wazuh deployment, centralised monitoring and ISO 27001 control mapping were proposed follow-up work. This public summary omits host identifiers, addresses, account details, screenshots and raw configuration.
