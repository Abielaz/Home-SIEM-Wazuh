<div align="center">

# Home SIEM Lab
### Wazuh on Rocky Linux

A small endpoint monitoring lab built to learn SOC workflows.<br>
Collecting logs, reviewing vulnerabilities, and writing custom detection rules.

![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Server](https://img.shields.io/badge/Server-Rocky_Linux-green)
![Agents](https://img.shields.io/badge/Agents-CachyOS%2C_Arch_Linux%2C_%26_Windows_11-purple)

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
    A[Desktop<br>CachyOS] -->|agent #1| S
    B[Laptop<br>Arch Linux] -->|agent #2| S
    C[VM<br>Windows 11 Enterprise] -->|agent #3 + Sysmon| S
    S[Wazuh Server<br>Rocky Linux] -->|level 12+ alerts| P[Postfix relay] --> E[Email alert]
```

<div align="center">

| Role | System |
|---|---|
| **Wazuh server** | HP EliteDesk 800 G3 Mini, 16 GB RAM, Rocky Linux |
| **Agent #1** | Desktop, CachyOS |
| **Agent #2** | Laptop, Arch Linux |
| **Agent #3** | VM, Windows 11 Enterprise |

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

## Alerts & Fixes

### 1. AIOHTTP Package Vulnerabilities

<div align="center">

![Wazuh alert for aiohttp](images/aiohttp_wazuh.png)

| Type | Severity | Findings | Cause | Fixed in |
|---|---|---|---|---|
| Package | High | 11 CVEs | `python-aiohttp` 3.14.3 (Proton VPN dependency) | 3.14.4+ |


</div>

- **Host:** Agent #2
- **Triage:** Mainly denial of service, likely low exposure
- **Status:** Open, fix not yet in Arch stable repos
- **Decision:** Accept risk until an update is available

<div align="center">

[CVE-2026-111064](https://nvd.nist.gov/vuln/detail/CVE-2026-111064) | [CVE-2026-111066](https://nvd.nist.gov/vuln/detail/CVE-2026-111066) | [CVE-2026-123817](https://nvd.nist.gov/vuln/detail/CVE-2026-123817) | [CVE-2026-128124](https://nvd.nist.gov/vuln/detail/CVE-2026-128124) | [CVE-2026-128126](https://nvd.nist.gov/vuln/detail/CVE-2026-128126) |[CVE-2026-128127](https://nvd.nist.gov/vuln/detail/CVE-2026-128127) | [CVE-2026-128128](https://nvd.nist.gov/vuln/detail/CVE-2026-128128) [CVE-2026-128129](https://nvd.nist.gov/vuln/detail/CVE-2026-128129) | [CVE-2026-128130](https://nvd.nist.gov/vuln/detail/CVE-2026-128130) | [CVE-2026-128131](https://nvd.nist.gov/vuln/detail/CVE-2026-128131) | [CVE-2026-128132](https://nvd.nist.gov/vuln/detail/CVE-2026-128132) 

</div>
