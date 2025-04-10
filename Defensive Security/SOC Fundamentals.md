# SOC Fundamentals — THM Cyber Security 101

A **Security Operations Center (SOC)** is a centralised team and facility that monitors, detects, analyses, and responds to cybersecurity threats **24/7**.

> **Analogy:** The SOC is cybersecurity's **Emergency Room** — always open, always watching, ready to respond the moment something goes wrong.

---

## Purpose of a SOC

| Function | Description |
|----------|-------------|
| **Monitoring** | Constantly watch systems, traffic, and logs |
| **Detection** | Identify abnormal or malicious behaviour |
| **Analysis** | Investigate alerts and determine if they are real threats |
| **Response** | Act quickly to stop or limit damage |
| **Recovery** | Help systems return to a safe operational state |

---

## SOC Roles

| Role | Responsibility |
|------|---------------|
| **Tier 1 SOC Analyst** | First responder — monitor alerts, perform basic triage |
| **Tier 2 SOC Analyst** | Deeper investigation, complex threat analysis |
| **SOC Manager** | Oversees SOC operations, staffing, and strategy |
| **Threat Hunter** | Proactively searches for hidden threats and zero-days |
| **Incident Responder** | Leads containment, eradication, and recovery actions |

> **Analogy:**
> - Tier 1 = Patrol Officer — first on scene
> - Tier 2 = Detective — digs deeper
> - Threat Hunter = Tracker — finds what others miss
> - Incident Responder = Firefighter — puts out the fire

---

## What Does a SOC Monitor?

- **Network Traffic** — who connects where, and what's moving across the wire
- **Endpoint Logs** — activity on PCs, laptops, and servers
- **Firewall Activity** — blocked and allowed connections
- **Authentication Logs** — successful and failed login attempts
- **Cloud Services Logs** — events in AWS, Azure, GCP environments
- **Threat Intelligence Feeds** — global data on known bad actors, IPs, and malware

---

## Core SOC Tools

| Tool | Purpose | Examples |
|------|---------|---------|
| **SIEM** | Aggregate and analyse logs/events from across the environment | Splunk, ELK Stack, IBM QRadar |
| **EDR** | Monitor and defend endpoints in real time | CrowdStrike Falcon, SentinelOne |
| **IDS/IPS** | Detect and/or prevent network intrusions | Snort, Suricata |
| **Firewall** | Control incoming and outgoing network access | pfSense, Cisco ASA |
| **SOAR** | Automate and orchestrate incident response workflows | Palo Alto Cortex XSOAR |

> **Mnemonic:** **SEIFS** = **S**IEM, **E**DR, **I**DS/IPS, **F**irewall, **S**OAR

---

## SOC Incident Workflow

Every security event follows this lifecycle:

1. **Alert Raised** — an event triggers an alert (e.g., unusual login, malware detection)
2. **Triage** — is this a real threat or a false positive?
3. **Investigation** — gather context, logs, and evidence
4. **Containment** — isolate the threat to stop it spreading
5. **Eradication** — remove the malware, patch the vulnerability
6. **Recovery** — restore systems, monitor for reinfection
7. **Post-Incident Review** — document lessons learned; improve processes

> **Mnemonic:** **ATICERP** — Alert → Triage → Investigate → Contain → Eradicate → Recover → Post-mortem

---

## Common Threats SOCs Handle

- **Malware Infections** — ransomware, worms, trojans
- **Phishing / Spear-Phishing** — credential theft via deceptive emails
- **Insider Threats** — malicious or negligent employees
- **DDoS Attacks** — flooding services to cause outages
- **Privilege Escalation** — low-level user gaining admin/root access
- **Zero-Day Exploits** — attacks targeting unknown, unpatched vulnerabilities

---

## SOC KPIs (Key Performance Indicators)

| KPI | What It Measures |
|-----|-----------------|
| **MTTD** (Mean Time to Detect) | How quickly threats are identified |
| **MTTR** (Mean Time to Respond) | How quickly threats are neutralised |
| **False Positive Rate** | Detection accuracy — lower is better |
| **Incidents Handled** | Volume and efficiency of responses |

> **Shortcut:** A good SOC must be **FAST** to detect, **FAST** to respond, and **ACCURATE** (low false positives).

---

## Typical SOC Environment

- **24/7 Shift Work** — round-the-clock coverage, no gaps
- **Ticketing System** — track, assign, and manage incidents
- **Playbooks** — predefined step-by-step response guides for known threat types
- **Knowledge Bases** — documented lessons, techniques, and past incident records
- **Dashboards** — real-time visibility into the threat landscape

---

## Modern Trends in SOCs

- **SOAR Automation** — faster, hands-off initial responses to common alert types
- **AI/ML Integration** — smarter anomaly detection with fewer false positives
- **Cloud-Native Security** — securing AWS, Azure, and GCP environments natively
- **Threat Intelligence Fusion** — combining multiple global threat feeds for richer context
- **Virtual SOCs (vSOCs)** — remote SOC operations without a centralised physical facility

---

## Mega Quick Recap

| Concept | Short Version |
|---------|--------------|
| SOC | Cybersecurity Emergency Room — 24/7 monitoring and response |
| Roles | Analysts (T1/T2), Threat Hunters, Incident Responders, SOC Manager |
| Key Tools | **SEIFS** — SIEM, EDR, IDS/IPS, Firewall, SOAR |
| Workflow | **ATICERP** — Alert → Triage → Investigate → Contain → Eradicate → Recover → Post-mortem |
| KPIs | MTTD, MTTR, False Positive Rate, Incidents Handled |
| Threats | Malware, Phishing, Insider Threats, DDoS, Privilege Escalation, Zero-Days |
| Trends | Automation, AI/ML, Cloud Security, Threat Intel, vSOCs |

---

## Final Mnemonics

| Mnemonic | What It Covers |
|----------|---------------|
| **SOC = Cybersecurity ER** | Core identity of the SOC |
| **SEIFS** | The five core tool categories |
| **ATICERP** | The full incident response workflow |
| **Fast + Accurate** | The two qualities KPIs measure |

---
_@kayShahbaaz_