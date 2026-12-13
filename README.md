<div align="center">

# SEGMENTED HOME NETWORK

**pfSense · VLANs · Firewall rules · VPN**

![Status](https://img.shields.io/badge/status-planned-555555?style=flat-square)
![Stack](https://img.shields.io/badge/stack-pfSense%20%C2%B7%20VLANs%20%C2%B7%20VPN-111111?style=flat-square)

</div>

---

### 01 · Problem
A home or small office mixes trusted computers, lab machines, IoT and guests on one flat network. Each group needs its own segment, with deliberate firewall rules between them.

### 02 · Environment
| Item | Detail |
|:--|:--|
| Firewall | pfSense on an N100 mini PC (4 × Intel i226) |
| Switching | TP-Link Omada SG2008P managed switch, EAP650 access point |
| Tools | Omada controller, draw.io, nmap, Cisco Packet Tracer |

### 03 · Architecture
<sub>Diagram goes in `docs/architecture.png`.</sub>

### 04 · Build
<sub>Configuration steps and screenshots, added as the work happens. Screenshots live in `docs/screenshots/`.</sub>

### 05 · Testing
<sub>How it was proven, including what failed first.</sub>

### 06 · Lessons learned
<sub>What would change in production.</sub>

### 07 · Files
| Path | Contents |
|:--|:--|
| `configs/` | Exported policies and configs |
| `scripts/` | PowerShell and automation |
| `docs/` | Diagrams and screenshots |

---

### Progress
Each phase is an [issue](../../issues) with its own checklist.

| Phase | Status |
|:--|:--|
| Plan | Open |
| Document | Open |
| Build | Open |
| Test | Open |
| Debrief | Open |

---

<div align="center">
<sub>Lab-built. No employer data.</sub>
</div>
