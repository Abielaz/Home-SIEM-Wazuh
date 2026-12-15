<div align="center">

# Home SIEM Lab
### Wazuh on Rocky Linux

A small endpoint monitoring lab built to learn SOC workflows:<br>
collecting logs, reviewing vulnerabilities, and writing custom detection rules.

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-3585F9?style=flat-square)
![Rocky Linux](https://img.shields.io/badge/Server-Rocky_Linux-10B981?style=flat-square&logo=rockylinux&logoColor=white)
![Arch Linux](https://img.shields.io/badge/Agent-Arch_Linux-1793D1?style=flat-square&logo=archlinux&logoColor=white)
![CachyOS](https://img.shields.io/badge/Agent-CachyOS-00AA88?style=flat-square)
![Windows 11](https://img.shields.io/badge/Agent-Windows_11-0078D4?style=flat-square)

</div>

---

## Goals

- Get hands-on experience with a widely used SIEM
- Practice patching vulnerabilities on machines I own
- Build and test custom detection rules
- Document the process

## Architecture

```mermaid
flowchart LR
    A[Desktop<br>CachyOS] -->|agent| S
    B[Laptop<br>Arch Linux] -->|agent| S
    C[VM<br>Windows 11 Enterprise] -->|agent + Sysmon| S
    S[Wazuh Server<br>Rocky Linux] -->|level 12+ alerts| P[Postfix relay] --> E[Email]
```
<div align="center">
    
| Role | System |
|---|---|
| **Wazuh server** | HP EliteDesk 800 G3 Mini, 16 GB RAM, Rocky Linux |
| **Agent** | Desktop, CachyOS |
| **Agent** | Laptop, Arch Linux |
| **Agent** | VM, Windows 11 Enterprise |
| **Network** | LAN only |
</div>

## Working

- [x] Wazuh server and dashboard
- [x] Agents installed and reporting to the server
- [x] Email alerts for level 12+ events via Postfix relay
- [x] Sysmon event alerting on the Windows 11 VM

## What's Next

- [ ] Exploit a lab VM and observe the effects in the SIEM
- [ ] Integrate ClamAV logs
- [ ] Write custom alert rules
