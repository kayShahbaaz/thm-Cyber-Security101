# Introduction to SIEM — THM Cyber Security 101

**SIEM = Security Information and Event Management**

A SIEM collects, aggregates, normalises, and correlates security events from across an organisation's entire IT environment — then alerts, visualises, and supports response.

> **Analogy:** SIEM is the **security control tower** — it sees everything happening across the network, connects the dots between events, and raises the alarm when danger is detected.

> **SIEM is the primary tool SOC analysts use for visibility, investigation, and compliance.**

---

## Core Components of SIEM

| Component | What It Does | Memory Hook |
|-----------|-------------|-------------|
| **Log Collection** | Gathers logs from all devices and sources | "Vacuum cleaner" of logs |
| **Normalisation** | Converts different log formats into a common standard | "Universal translator" |
| **Correlation Engine** | Links related events to detect threats using rules and logic | "Puzzle solver" |
| **Alerting** | Notifies security teams when suspicious patterns are found | "Fire alarm" |
| **Dashboards & Reporting** | Visualises data for analysis and compliance reporting | "Security dashboard" |
| **Retention & Storage** | Stores logs for audits, forensics, and historical analysis | "Library of evidence" |

---

## How SIEM Works — Step by Step

1. **Data Collection** — Pull logs from firewalls, antivirus, servers, endpoints, cloud services, etc.
2. **Data Aggregation** — Centralise all logs into one platform
3. **Normalisation** — Convert everything into a common, searchable format
4. **Correlation** — Apply rules and logic to connect events:
   > *Failed logins × 10 + unusual location + privileged account = Possible breach*
5. **Alerting** — Generate an alert when suspicious behaviour is detected
6. **Analysis** — Security teams investigate using dashboards, timelines, and event tracing
7. **Response** — Take action: block IPs, disable accounts, launch incident response

---

## SIEM Workflow (SOC Diagram)

```
Collect data from sources
        ↓
  Aggregate data
        ↓
Discover and detect threats
        ↓
Identify breaches and investigate alerts
```

**SIEM sits at the centre of the SOC**, feeding into:
- Ticketing systems
- Reporting
- Threat Intelligence
- Aggregation and Correlation
- Knowledge Base
- Research and Development

---

## Log Sources SIEM Ingests

### Host-Centric Log Sources
Events that occur **within or directly related to a host machine**.

Sources: Windows Event Logs, Sysmon, Osquery

Examples:
- User accessing a file
- User attempting to authenticate
- Process execution activity
- Process adding/editing/deleting a registry key or value
- PowerShell execution

### Network-Centric Log Sources
Events generated when **hosts communicate with each other or access the internet**.

Protocols: SSH, VPN, HTTP/S, FTP

Examples:
- SSH connection established
- File accessed via FTP
- Web traffic (HTTP requests/responses)
- User accessing company resources through VPN
- Network file sharing activity

### Key Linux Log Locations (SIEM-Relevant)

| Path | Contents |
|------|---------|
| `/var/log/httpd` | HTTP request/response and error logs |
| `/var/log/cron` | Cron job execution events |
| `/var/log/auth.log` / `/var/log/secure` | Authentication-related logs |
| `/var/log/kern` | Kernel-related events |

---

## SOC Analyst Responsibilities with SIEM

- **Monitoring and investigating** alerts from the SIEM
- **Identifying false positives** — not every alert is a real threat
- **Tuning rules** that generate noise or excessive false positives
- **Reporting and compliance** — generating audit-ready reports
- **Identifying blind spots** in network visibility and covering them

---

## Key Use Cases

| Use Case | Example |
|----------|---------|
| **Threat Detection** | Detect ransomware spreading via lateral movement |
| **Compliance** | Auto-generate GDPR/PCI-DSS audit reports |
| **Forensics** | Trace how an attacker gained access months later |
| **Behaviour Monitoring** | Flag a user suddenly accessing sensitive files at midnight |
| **Real-Time Monitoring** | See attacks as they happen, live |
| **Threat Hunting** | Hunt for threats not yet covered by existing detection rules |

---

## Benefits of SIEM

- **Early Threat Detection** — identify attacks before serious damage occurs
- **Central Visibility** — unified view across the entire IT environment (host + network)
- **Compliance Support** — easy generation of regulatory reports
- **Faster Incident Response** — prioritise and act on the most critical threats
- **Historical Analysis** — trace breaches weeks or months after the fact

---

## Challenges and Limitations

| Challenge | Impact |
|-----------|--------|
| **High Cost** | Licensing, hardware, and ongoing maintenance are expensive |
| **Complex Setup** | Requires skilled personnel to configure and fine-tune properly |
| **False Positives** | Too many alerts cause alert fatigue — analysts miss real threats |
| **Data Overload** | Handling massive log volumes efficiently is difficult |
| **Constant Tuning** | Threats evolve; SIEM rules must be updated continuously |

> **Without tuning, SIEM becomes a noisy, useless machine.**

---

## Traditional vs Modern SIEM

| Feature | Traditional SIEM | Modern / Next-Gen SIEM |
|---------|-----------------|----------------------|
| **Data Sources** | Mostly on-premises | Cloud, hybrid, multi-source |
| **Analytics** | Rule-based only | AI/ML-powered anomaly detection |
| **Scalability** | Hard to scale | Cloud-native, elastic |
| **Response** | Manual | Automated via SOAR integration |

---

## Popular SIEM Solutions

| Tool | Notes |
|------|-------|
| **Splunk** | Industry leader; highly flexible |
| **IBM QRadar** | Enterprise-grade; strong correlation |
| **Microsoft Sentinel** | Azure-native; cloud-first |
| **Elastic SIEM** | Open-source friendly; ELK stack based |
| **ArcSight** (Micro Focus) | Mature enterprise solution |
| **LogRhythm** | Strong for compliance-heavy environments |

Each has strengths depending on organisation size, complexity, and budget.

---

## Important Terms

| Term | Meaning |
|------|---------|
| **Event** | A single piece of security-relevant data from a source |
| **Incident** | A confirmed breach or active attack |
| **Log** | A record of events generated by a device or application |
| **False Positive** | An alert triggered by harmless activity |
| **Correlation Rule** | Logic that links multiple events into a meaningful alert |
| **SOAR** | Security Orchestration, Automation, and Response — automates response actions |

---

## Real-World Example

| Step | Event |
|------|-------|
| 1 | User fails login **10 times** |
| 2 | User **successfully logs in** |
| 3 | User **downloads 10GB** of sensitive files |

- **Without SIEM** → No one notices until it's too late
- **With SIEM** → Correlation rule triggers immediately: *"Suspicious behaviour detected"*

---

## Quick Summary

| Topic | Key Points |
|-------|-----------|
| **Definition** | Collect, normalise, correlate, alert, and support response across all log sources |
| **Core function** | Security control tower — sees everything, connects the dots |
| **Log types** | Host-centric (files, auth, processes) + Network-centric (SSH, VPN, HTTP, FTP) |
| **SOC analyst tasks** | Monitor, investigate, tune rules, report, identify blind spots |
| **Benefits** | Early detection, central visibility, compliance, fast response, historical analysis |
| **Limitations** | Cost, complexity, false positives, data overload, constant tuning needed |
| **Key principle** | Without proper tuning, SIEM becomes noise — skilled analysts make it valuable |

---
_@kayShahbaaz_