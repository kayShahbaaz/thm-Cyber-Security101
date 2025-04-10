# Digital Forensics Fundamentals — THM Cyber Security 101

**Digital Forensics** is the investigation of digital devices (computers, phones, networks) to find evidence of a crime, policy violation, or suspicious activity.

**Core goal:** Identify, Preserve, Analyse, and Present digital evidence.

> **Memory hook:** "Forensics = Facts!" — everything must be documented, verified, and defensible.

---

## Investigation Phases

| # | Phase | What Happens |
|---|-------|-------------|
| 1 | **Identification** | Recognise potential evidence — emails, logs, USB drives, devices |
| 2 | **Preservation** | Protect evidence from being altered; create bit-for-bit forensic images |
| 3 | **Collection** | Legally gather evidence; maintain chain of custody throughout |
| 4 | **Examination** | Extract, recover, and surface hidden or deleted data |
| 5 | **Analysis** | Interpret evidence, find patterns, reconstruct events |
| 6 | **Presentation** | Report findings clearly for court proceedings or internal review |

> **Mnemonic:** **"I Pick Cool Evidence And Present"**
> Identify → Preserve → Collect → Examine → Analyse → Present

---

## Types of Digital Evidence

| Type | Examples |
|------|---------|
| **File Artifacts** | Documents, spreadsheets, images |
| **Logs** | System logs, access logs, firewall logs |
| **Network Traffic** | Packet captures (PCAPs) |
| **Memory Data** | RAM dumps (volatile memory) |
| **Metadata** | Timestamps, author info, GPS coordinates hidden inside files |

> **Mnemonic:** **FLTRM** — Files, Logs, Traffic, RAM, Metadata

---

## Key Tools

| Tool | Purpose |
|------|---------|
| **FTK** (Forensic Toolkit) | Full-featured forensic analysis platform |
| **Autopsy / Sleuth Kit** | Open-source disk and file system forensics |
| **Wireshark** | Network traffic capture and analysis |
| **Volatility** | Memory (RAM) forensics |
| **EnCase** | Industry-standard forensic investigation suite |
| **dd** | Create raw bit-for-bit forensic disk images |

> **Mnemonic:** **"FAt WiVo EnDD"** — FTK, Autopsy, Wireshark, Volatility, EnCase, dd

---

## Best Practices

**Maintain Chain of Custody**
Document every step — who handled the evidence, when, where, and how. Any gap can make evidence inadmissible.

**Use Write-Blockers**
Hardware or software tools that prevent any modification to storage devices being examined.

**Hash Everything**
Use MD5, SHA-1, or SHA-256 to verify that evidence hasn't been altered. Hash before and after imaging — they must match.

**Work on Copies, Not Originals**
The original evidence stays untouched and preserved for court. All analysis is done on forensic copies.

> **Catchphrase:** "Document, Block, Hash, Copy!"

---

## Legal Standards — Evidence Must Be

| Standard | Meaning |
|----------|---------|
| **Authentic** | Real and unchanged from original |
| **Admissible** | Collected and handled following legal procedures |
| **Reliable** | Trustworthy and consistent |
| **Complete** | No missing pieces or gaps |

> **Mnemonic:** **AARC** — Authentic, Admissible, Reliable, Complete

---

## Challenges in Digital Forensics

| Challenge | Why It's Difficult |
|-----------|-------------------|
| **Encryption** | Data is inaccessible without the correct keys |
| **Anti-Forensic Techniques** | Tools specifically designed to hide, wipe, or destroy evidence |
| **Volume of Data** | Investigators may face terabytes of data to sift through |
| **Rapid Technology Changes** | Constant need to update skills, tools, and techniques |

> **Mnemonic:** **EAVR** — Encryption, Anti-forensics, Volume, Rapid changes

---

## Subfields of Digital Forensics

| Field | Focus |
|-------|-------|
| **Computer Forensics** | PCs, laptops, and storage media |
| **Mobile Forensics** | Smartphones and tablets |
| **Network Forensics** | Network traffic and connection logs |
| **Cloud Forensics** | Cloud storage, services, and applications |
| **Memory Forensics** | RAM and other volatile memory |

> **Mnemonic:** **CMNCM** — Computer, Mobile, Network, Cloud, Memory

---

## Real-World Example Scenario

**Case:** A company laptop was used to leak confidential files.

**Investigation steps:**
1. Identify and preserve the laptop — do not power it off carelessly
2. Create a forensic image using `dd` or FTK
3. Examine deleted files, emails, and USB connection history
4. Analyse metadata for timestamps linking activity to a user
5. Present findings in a report connecting the user to the leak

---

## Master Quick-Reference Sheet

| Topic | Mnemonic / Key Points |
|-------|-----------------------|
| Core Goal | Identify, Preserve, Analyse, Present — **IPAP** |
| Investigation Phases | **"I Pick Cool Evidence And Present"** (6 phases) |
| Evidence Types | **FLTRM** — Files, Logs, Traffic, RAM, Metadata |
| Key Tools | **"FAt WiVo EnDD"** — FTK, Autopsy, Wireshark, Volatility, EnCase, dd |
| Best Practices | Document, Block, Hash, Copy |
| Legal Standards | **AARC** — Authentic, Admissible, Reliable, Complete |
| Challenges | **EAVR** — Encryption, Anti-forensics, Volume, Rapid changes |
| Subfields | **CMNCM** — Computer, Mobile, Network, Cloud, Memory |

---
_@kayShahbaaz_