# Logs Fundamentals — THM Cyber Security 101

**Logs** are records of events or activities on a system, device, or application — the story of what happened on a machine.

> **Analogy:** Logs = your system's **black box**. Like an aircraft's flight recorder, they capture everything so you can reconstruct events after the fact.

> **Key principle:** "No logs = no proof, no defence, no accountability!"

---

## Why Are Logs Important?

| Purpose | What It Enables |
|---------|----------------|
| **Security** | Detect suspicious behaviour, unauthorised access, and breaches |
| **Forensics** | Reconstruct an attacker's steps and timeline after an incident |
| **Troubleshooting** | Find out why something broke or a service failed |
| **Accountability** | Show who did what and when |
| **Compliance** | Required by regulations — GDPR, HIPAA, PCI-DSS |
| **Performance** | Identify bottlenecks and system errors |

---

## Types of Logs

| Type | Purpose | Linux Example |
|------|---------|--------------|
| **Authentication Logs** | Tracks logins, sudo use, SSH access, failed attempts | `/var/log/auth.log` |
| **System Logs** | OS events, services starting/stopping, general activity | `/var/log/syslog`, `/var/log/messages` |
| **Application Logs** | App-specific behaviour, errors, HTTP requests | `/var/log/apache2/` |
| **Audit Logs** | Security-related changes — file access, config changes | `/var/log/audit/audit.log` |
| **Kernel Logs** | Hardware and kernel-level messages | `/var/log/kern.log` |
| **Network Logs** | Router/switch traffic, communication between systems | Firewall and IDS/IPS logs |
| **Security Logs** | Firewall allow/deny events, IDS/IPS alerts | Varies by tool |

---

## Critical Information in Every Log Entry

When reading any log, always check these five fields first:

| Field | What It Tells You |
|-------|------------------|
| **Timestamp** | When the event happened |
| **Source IP / Hostname** | Where the event originated |
| **Destination IP / Hostname** | Where it was going |
| **Username / User ID** | Who triggered it |
| **Action / Event Type** | What was done (login, file access, command run) |
| **Status / Result** | Success, failure, or error |

> **Memory tip:** "**Time, Who, What, Where, Result**" — check these first in every investigation.

---

## Common Log Formats

### Syslog (Linux/Unix default)
```
<Priority>Timestamp Hostname Application: Message
```

### Windows Event Logs
- Proprietary format; viewed via **Event Viewer**
- Categories: Application, Security, System

### Apache Access Log
```
127.0.0.1 - frank [10/Oct/2024:13:55:36 -0700] "GET /apache_pb.gif HTTP/1.0" 200 2326
```
Fields: Client IP — Username — Timestamp — Request — Status Code — Response Size

---

## Where Logs Live (Linux)

All system-wide logs live under `/var/log/`. Most require `sudo` to view.

### Key Log Files to Memorise

| Log File | What It Contains |
|----------|-----------------|
| `/var/log/auth.log` | Authentication events — SSH, sudo, su, login attempts |
| `/var/log/syslog` | General system events and service messages |
| `/var/log/kern.log` | Kernel messages |
| `/var/log/dmesg` | Boot and hardware events |
| `/var/log/boot.log` | Boot-related messages |
| `/var/log/faillog` | Failed login attempts |
| `/var/log/btmp` | Binary log of failed logins (read with `lastb`) |
| `/var/log/wtmp` | Binary log of all login records (read with `last`) |
| `/var/log/lastlog` | Last login time per user (read with `lastlog`) |

> **Key phrase:** "If it happened, it's probably in `/var/log/`. If it's about users, check `auth.log`. If it's about the system, check `syslog`."

---

## Essential Linux Commands for Log Analysis

### Reading Logs

| Command | What It Does | Example |
|---------|-------------|---------|
| `cat` | Display entire file contents | `cat /var/log/syslog` |
| `less` | View file page by page (best for long logs) | `less /var/log/auth.log` |
| `tail` | Show the last few lines of a log | `tail /var/log/syslog` |
| `tail -f` | **Live monitoring** — watch log update in real time | `tail -f /var/log/syslog` |
| `grep` | Search inside a log for a keyword or pattern | `grep "error" /var/log/syslog` |
| `dmesg` | View kernel ring buffer (boot/hardware messages) | `dmesg` |

### Special Tools for Binary Logs

| Tool | Purpose | Command |
|------|---------|---------|
| `last` | Show login history from `/var/log/wtmp` | `last` |
| `lastb` | Show failed login attempts from `/var/log/btmp` | `sudo lastb` |
| `lastlog` | Show last login time for each user | `lastlog` |

### Combining Commands (Power Searching)

Find failed SSH login attempts:
```bash
grep "Failed password" /var/log/auth.log
```

Search for errors in syslog:
```bash
grep "error" /var/log/syslog
```

Watch auth log live for incoming attempts:
```bash
tail -f /var/log/auth.log
```

---

## Spotting Suspicious Activity in Logs

| Pattern | What It Suggests |
|---------|-----------------|
| Multiple failed login attempts | Possible brute-force attack |
| Logins from unknown/foreign IPs | Possible unauthorised access |
| Unexpected new services starting | Could be malware establishing persistence |
| Missing logs or sudden log clearing | Very bad — assume compromise |
| Sudden log spike (flooding) | Attacker trying to hide malicious events in noise |

---

## How Attackers Abuse Logs

- **Log Deletion** — covering their tracks after an intrusion
- **Log Flooding** — generating thousands of fake events to bury the malicious ones
- **Log Manipulation** — altering entries to mislead defenders and forensic investigators

> **Defensive rule:** "If logs disappear or suddenly spike — assume compromise!"

---

## Common Problems with Logs

| Problem | Cause / Impact |
|---------|---------------|
| **Log Overflow** | Too many logs generated; difficult to manage |
| **Log Tampering** | Attacker deletes or modifies logs to hide activity |
| **Time Sync Issues** | Incorrect timestamps make timeline reconstruction impossible — use **NTP** |
| **Storage Limits** | Not enough disk space; old logs get overwritten |
| **No Centralisation** | Logs scattered across systems; hard to correlate attacks |

---

## Log Rotation

Logs grow indefinitely without management. Linux uses **logrotate** to automatically compress, rotate, and delete old logs.

- Configuration files: `/etc/logrotate.conf` and `/etc/logrotate.d/`
- Check configuration:
```bash
cat /etc/logrotate.conf
```

---

## Best Practices

- **Secure logs** — protect from unauthorised access and modification
- **Sync time with NTP** — accurate timestamps are essential for forensics
- **Centralise with a SIEM** — aggregate all logs in one searchable place
- **Set a retention policy** — keep logs as long as legal/business requirements demand
- **Monitor actively** — don't just store logs; review and alert on them
- **Rotate logs** — archive or delete old logs safely to manage storage

---

## Quick Summary

| Topic | Key Points |
|-------|-----------|
| **Definition** | Records of events on a system — the system's black box |
| **Why important** | Security, forensics, troubleshooting, compliance, accountability |
| **Critical fields** | Time, Who, What, Where, Result |
| **Key log files** | `auth.log`, `syslog`, `kern.log`, `btmp`, `wtmp`, `faillog` |
| **Essential commands** | `tail -f`, `grep`, `less`, `cat`, `dmesg`, `last`, `lastb`, `lastlog` |
| **Attacker abuse** | Deletion, flooding, manipulation |
| **Best practices** | Secure, sync time, centralise, rotate, monitor actively |
| **Golden rule** | "No logs = no proof, no defence, no accountability" |

---
_@kayShahbaaz_