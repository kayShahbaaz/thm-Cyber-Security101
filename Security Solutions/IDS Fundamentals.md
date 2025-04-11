# IDS Fundamentals — THM Cyber Security 101

An **Intrusion Detection System (IDS)** is a tool that monitors network traffic and system activity to detect suspicious behaviour, policy violations, and potential attacks — then **alerts** security teams.

> **Key distinction:** IDS = **Detection only**. It does NOT block traffic (that's the IPS).
> **Analogy:** IDS is like a CCTV camera system — it watches everything and raises the alarm, but doesn't physically stop anyone.

> **Pro Tip:** "A well-tuned IDS is like an early warning radar. It's not about eliminating attacks — it's about seeing them before they explode."

---

## How IDS Works — Step by Step

1. **Traffic Collection** — Captures network packets or system log files
2. **Analysis** — Compares data against known threat signatures or detects behavioural anomalies
3. **Alerting** — Sends notifications (dashboard alert, email, SMS) when something suspicious is found
4. **Logging** — Records event data for further investigation and forensics

---

## Detection Methods

| | Signature-Based IDS | Anomaly-Based IDS |
|-|--------------------|--------------------|
| **How it works** | Matches traffic against a database of known threat patterns | Detects behaviour that deviates from an established baseline |
| **Strengths** | Accurate for known attacks; low false positives | Can detect new/unknown (zero-day) attacks |
| **Weaknesses** | Cannot detect new/unknown attacks; needs constant updates | High false positives; requires a "normal" baseline to compare against |
| **Example** | Detecting a specific malware by its byte pattern | Noticing sudden unusual login times or unexpected data spikes |

---

## Types of IDS

| Type | What It Monitors | Examples |
|------|-----------------|---------|
| **NIDS** (Network-based IDS) | Network traffic flowing across links and between devices | Snort, Suricata |
| **HIDS** (Host-based IDS) | Individual devices — OS logs, file integrity, local events | OSSEC, Wazuh |

> **Memory trick:** NIDS = **N**etwork, HIDS = **H**ost

---

## IDS vs IPS

| | IDS | IPS |
|-|-----|-----|
| **Action** | Detects and alerts | Detects and **blocks** |
| **Role** | Passive — monitoring only | Active — can modify/drop traffic |
| **Focus** | Visibility and awareness | Prevention |

> **Memory hook:** IDS = **D**etect. IPS = **P**revent.

---

## Placement in a Network

Ideally positioned at critical points:
- **Behind the firewall** — to catch threats that slip through
- **In front of key servers** — protecting high-value assets
- **Inside DMZs** (Demilitarised Zones) — monitoring exposed services

Goal: Catch threats early without creating bottlenecks or slowing legitimate traffic.

---

## Common IDS Alerts

- Port scans detected (reconnaissance activity)
- Suspicious or repeated login attempts (brute-force)
- Known exploit attempts (e.g., SQL injection patterns)
- File system changes on critical servers (HIDS)
- Unexpected outbound connections

---

## Popular IDS Tools

| Tool | Type | Key Notes |
|------|------|----------|
| **Snort** | NIDS | Very popular; open-source; signature-based; widely deployed |
| **Suricata** | NIDS | Multi-threaded; can act as IDS **or** IPS; faster than Snort |
| **OSSEC** | HIDS | Host-based; file integrity checking; rootkit detection |
| **Wazuh** | HIDS | OSSEC fork; enterprise-ready; better UI and integrations |

---

## Snort — Deep Dive

Snort is the most commonly referenced IDS tool in THM. It has three operating modes:

### Snort Modes

| Mode | Description | Use Case |
|------|-------------|---------|
| **Packet Sniffer Mode** | Reads and displays network packets without performing detection or analysis. Can output to console or file. | Network monitoring, troubleshooting, observing traffic flow |
| **Packet Logging Mode** | Performs real-time detection and logs all network traffic as a PCAP file. Includes all detections. | Forensic investigation — log traffic for later root cause analysis |
| **NIDS Mode** | Primary IDS mode — monitors traffic in real time, applies signature rules, generates alerts on matches. | Proactive threat monitoring; the core IDS function |

> The most relevant use of Snort as an IDS comes from its **NIDS mode**. The other modes support it.

---

### Snort Rule Format

Snort rules follow a specific structure. Here is a complete example:

```
alert icmp any any -> $HOME_NET any (msg:"Ping Detected"; sid:10001; rev:1;)
```

Breaking down every component:

| Component | Value in Example | Meaning |
|-----------|-----------------|---------|
| **Action** | `alert` | What to do when rule matches — alert, log, drop, etc. |
| **Protocol** | `icmp` | Protocol to match — icmp, tcp, udp, ip |
| **Source IP** | `any` | IP address traffic originates from (`any` = all) |
| **Source Port** | `any` | Port traffic originates from (`any` = all) |
| **Direction** | `->` | Traffic direction (source → destination) |
| **Destination IP** | `$HOME_NET` | Target IP — `$HOME_NET` is a variable defined in snort.conf representing your network |
| **Destination Port** | `any` | Port the traffic reaches |
| **msg** | `"Ping Detected"` | Human-readable alert message displayed when rule fires |
| **sid** | `10001` | Signature ID — unique identifier for this rule |
| **rev** | `1` | Revision number — incremented every time the rule is modified |

---

### Snort Practical Commands

**Edit custom rules file:**
```bash
sudo nano /etc/snort/rules/local.rules
```

**Example rule to add (detect loopback pings):**
```
alert icmp any any -> 127.0.0.1 any (msg:"Loopback Ping Detected"; sid:10003; rev:1;)
```

**Run Snort for live detection:**
```bash
sudo snort -q -l /var/log/snort -i lo -A console -c /etc/snort/snort.conf
```

| Flag | Meaning |
|------|---------|
| `-q` | Quiet mode — suppress banner output |
| `-l /var/log/snort` | Log directory |
| `-i lo` | Network interface to monitor (`lo` = loopback; replace with correct interface) |
| `-A console` | Output alerts to the console |
| `-c /etc/snort/snort.conf` | Snort configuration file |

**Test your rule by pinging:**
```bash
ping 127.0.0.1
```

Expected Snort output:
```
[**] [1:10001:1] Loopback Ping Detected [**] [Priority: 0] {ICMP} 127.0.0.1 -> 127.0.0.1
```

**Run Snort against a PCAP file (forensic/offline analysis):**
```bash
sudo snort -q -l /var/log/snort -r Task.pcap -A console -c /etc/snort/snort.conf
```

> Replace `Task.pcap` with the path to your PCAP file. Used when analysing historical captured traffic rather than live traffic.

---

## Key Terms

| Term | Definition |
|------|-----------|
| **Alert** | Notification generated when suspicious activity is detected |
| **False Positive** | Benign/harmless activity incorrectly flagged as malicious |
| **False Negative** | Malicious activity that the IDS fails to detect (missed) |
| **Baseline** | A profile of normal network/system behaviour used by anomaly-based IDS for comparison |
| **Signature** | A known pattern (byte sequence, traffic pattern) associated with a specific threat |
| **sid** | Signature ID — unique rule identifier in Snort |
| **PCAP** | Packet CAPture file — standard format for storing captured network traffic |

---

## Quick Summary

| Topic | Key Points |
|-------|-----------|
| **What IDS does** | Monitors, detects suspicious activity, alerts — does NOT block |
| **Detection methods** | Signature (known threats) + Anomaly (deviations from baseline) |
| **IDS types** | NIDS (network-wide) and HIDS (per host) |
| **IDS vs IPS** | IDS detects; IPS prevents |
| **Key tools** | Snort, Suricata (NIDS); OSSEC, Wazuh (HIDS) |
| **Snort modes** | Packet Sniffer → Packet Logging → NIDS (primary) |
| **Snort rule anatomy** | Action Protocol SrcIP SrcPort -> DstIP DstPort (msg; sid; rev;) |
| **Snort live command** | `sudo snort -q -l /var/log/snort -i <iface> -A console -c /etc/snort/snort.conf` |
| **Snort PCAP command** | `sudo snort -q -l /var/log/snort -r <file.pcap> -A console -c /etc/snort/snort.conf` |

---
_@kayShahbaaz_