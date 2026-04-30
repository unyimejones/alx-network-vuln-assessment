# Network Vulnerability Assessment Lab
**ALX Cybersecurity Specialist Programme | Project Lab**
---
## 📌 Overview
A hands-on network vulnerability assessment conducted as part of the 
ALX Cybersecurity Specialist Programme (in partnership with 
Mastercard Foundation). The goal was to simulate a real-world 
network audit — discovering hosts, identifying open ports and 
services, analysing traffic, and documenting findings with 
actionable remediation steps.
---
## 🎯 Objectives
- Perform network discovery and host enumeration
- Identify open ports and running services on target systems
- Analyse network traffic for suspicious patterns
- Document vulnerabilities and recommend remediation steps
---
## 🛠️ Tools Used
| Tool | Purpose |
|---|---|
| Nmap | Network discovery, port scanning, service enumeration |
| Wireshark | Packet capture and traffic analysis |
| Kali Linux | Security testing environment |
| VirtualBox | Virtualised lab environment |
---
## 🔬 Methodology
### Phase 1 — Network Discovery
- Used Nmap to perform host discovery across the target subnet
- Identified live hosts and mapped the network topology
### Phase 2 — Port & Service Enumeration
- Ran full port scans to identify open TCP/UDP ports
- Enumerated service versions running on each open port
- Flagged outdated or vulnerable service versions
### Phase 3 — Traffic Analysis
- Captured live network traffic using Wireshark
- Analysed packets for cleartext credentials, unusual patterns,
  and potential man-in-the-middle (MitM) indicators
- Identified unencrypted protocols in use (e.g. HTTP, Telnet)
### Phase 4 — Reporting
- Documented all findings in a structured technical report
- Assigned risk ratings to each identified vulnerability
- Provided specific, prioritised remediation recommendations
---
## 📋 Key Findings
| Finding | Risk Level | Recommendation |
|---|---|---|
| Open port with outdated service | High | Update service / disable if unused |
| Unencrypted protocol in use | Medium | Replace with encrypted alternative |
| Unnecessary open ports identified | Medium | Close unused ports via firewall rules |
| Suspicious traffic pattern detected | High | Investigate and isolate affected host |

> ⚠️ All testing was performed in a controlled, isolated lab 
> environment. No real-world systems were targeted.
---
## 📄 Report
The full technical assessment report including detailed findings,
evidence screenshots, and remediation steps is documented in
[REPORT.md](./REPORT.md)

---
## 🧠 Key Learnings
- How to systematically approach a network audit from discovery
  to reporting
- Practical use of Nmap flags for different scan types
  (SYN scan, version detection, OS fingerprinting)
- How to read and interpret Wireshark packet captures
- The importance of documentation and clear communication
  of technical findings to non-technical stakeholders
---
## 🔗 Related Projects
- [Linux System Hardening Lab](../alx-linux-hardening)
- [SOC Home Lab — Cyberster Internship](../cyberster-soc-lab)
---

*Part of the ALX Cybersecurity Specialist Programme —  
in partnership with Mastercard Foundation, 2026*
