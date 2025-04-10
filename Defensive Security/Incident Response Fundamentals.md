# Incident Response Fundamentals — THM Cyber Security 101

**Incident Response (IR)** is the structured process for detecting, investigating, and responding to security incidents — minimising damage, reducing recovery time and costs, and improving defences for the future.

> **Analogy:** IR is "Digital Firefighting" — quick, smart, coordinated action when things go wrong. Like a fire drill: preparation, detection, response, recovery.

---

## What is a Security Incident?

Any event that threatens the **Confidentiality, Integrity, or Availability (CIA)** of data or systems.

**Examples:**
- Unauthorised access — a hacker breaks in
- Malware infection — ransomware or virus spreading
- Data breach — sensitive information leaked
- Denial of Service (DoS/DDoS) — services flooded and unavailable
- Phishing attacks
- Insider threats

> **Important:** Not every alert equals an incident — but every confirmed incident demands action.

---

## The NIST Incident Response Lifecycle

*(NIST = National Institute of Standards and Technology)*

The standard IR framework has **4 high-level phases**, which expand into 6 practical steps:

> **Mnemonic (NIST 4-phase):** **"Please Don't Cry Post-incident"**
> Preparation → Detection & Analysis → Containment/Eradication/Recovery → Post-Incident Activity

> **Mnemonic (6-step practical):** **P.I.C.E.R.L.**
> Preparation → Identification → Containment → Eradication → Recovery → Lessons Learned

---

## Phase 1 — Preparation

*Before anything happens — build your defences.*

- Create and maintain an **Incident Response Plan (IRP)** and playbooks (what to do when X happens)
- Establish a **communication plan** (who to call, escalation paths)
- Deploy tools: SIEMs, IDS/IPS, EDR, antivirus, forensic toolkits
- Train staff — awareness training and **tabletop exercises**
- Define clear security policies and escalation paths

> **Mantra:** "Train before the flames." / "Fail to prepare — prepare to fail."

---

## Phase 2 — Identification (Detection & Analysis)

*Detect, confirm, and understand the incident.*

**Detection sources:**
- Automated alerts from SIEM, EDR, IDS/IPS
- User/staff reports
- System anomalies noticed during routine checks

**Questions to answer immediately:**
- What happened?
- When did it happen?
- Where did it occur?
- Who is affected?
- How was it detected?
- How bad is it?

**Artifacts to examine:**
- Logs (system, auth, firewall)
- Network traffic captures
- Files and registry changes
- Memory snapshots

> **Mantra:** "See it. Name it." — Gather facts first, not guesses. Don't jump the gun.

---

## Phase 3 — Containment

*Stop the bleeding — limit damage now.*

**Short-term containment** (fast but may leave traces):
- Isolate/disconnect compromised systems from the network
- Apply emergency firewall rules
- Disable compromised user accounts

**Long-term containment** (slower but cleaner):
- Create safe environments for recovery and deeper investigation
- Maintain business continuity while the threat is neutralised

> **Mantra:** "Lock the doors before cleaning the mess." / "Isolate like a sick patient."

---

## Phase 4 — Eradication

*Remove the threat completely — no traces left behind.*

- Remove malware, backdoors, and malicious files
- Patch the exploited vulnerabilities
- Update and harden configurations
- Verify no remnants of the threat remain

> **Mantra:** "Kill the roots, not just the weeds."

---

## Phase 5 — Recovery

*Restore systems safely and monitor for reinfection.*

- Restore from **clean, verified backups**
- Bring systems back **gradually** — not all at once
- Perform vulnerability scanning before returning to production
- Validate system integrity post-restoration
- Monitor closely for signs of lingering threats

> **Mantra:** "Heal carefully, watch closely."

---

## Phase 6 — Lessons Learned (Post-Incident Activity)

*Every incident is a learning opportunity.*

- **Debrief:** What worked? What failed? What was missed?
- **Improve:** Update the IR plan, playbooks, and security controls
- **Document:** Record a full timeline from first alert to final resolution
- **Report:** Notify authorities if legally required (e.g., GDPR breach notification)
- **Train:** Address skill gaps identified during the incident

> **Mantra:** "Every burn teaches." / "Turn mistakes into lessons."

---

## Incident Response Team (IRT) Roles

| Role | Responsibility |
|------|---------------|
| **Incident Manager / Team Leader** | Oversees the entire IR process; keeps things coordinated |
| **Technical Lead / Investigators** | Directs technical efforts — containment, eradication, analysis |
| **Communications Lead** | Handles internal updates and external notifications (media, customers) |
| **Forensic Analysts** | Deep-dive evidence analysis — disk images, memory, logs |
| **Legal Counsel / Advisor** | Manages legal compliance, liabilities, and regulatory obligations |
| **HR Representative** | Addresses personnel issues, especially in insider threat cases |

> **Mnemonic:** **IM-TL-CL-FA-LA-HR**

---

## Essential Tools

| Tool | Purpose |
|------|---------|
| **SIEM** | Correlate and analyse logs across the environment |
| **EDR** | Monitor endpoints; detect and investigate threats at host level |
| **Firewall / IDS/IPS** | Detect and prevent network-level intrusions |
| **Forensics Tools** | Analyse evidence — disk images, memory captures, artefacts |

---

## Communication During IR

- **Internal:** Fast, clear, and through secure channels — no information silos
- **External:** Follow legal obligations (e.g., GDPR requires breach notification within 72 hours)
- **Golden Rule:** Never speculate — only share **verified facts**

---

## Real-World Example Flow

1. **Alert** — SIEM flags an unusual login at 3 AM
2. **Verify** — Analyst checks logs, confirms unauthorised access
3. **Contain** — Disable the compromised account; isolate affected systems
4. **Eradicate** — Find and remove malware installed by the attacker
5. **Recover** — Patch the exploited vulnerability; reset credentials; restore from backup
6. **Post-Incident** — Review the full timeline; update defences; brief leadership

---

## Best Practices

- Keep the IR Plan updated — a stale plan is almost as bad as no plan
- Test regularly with **tabletop exercises** and simulations
- **Preserve evidence** from the start — it may be needed for legal proceedings
- **Document everything** — from the first alert to the final fix
- Prioritise communication — confusion during an incident costs time and money

---

## Master Quick-Reference Sheet

| Concept | Key Points / Mnemonic |
|---------|----------------------|
| **Definition** | Structured process to detect, respond to, and recover from incidents |
| **Security Incident** | Any event threatening CIA — Confidentiality, Integrity, Availability |
| **NIST 4 Phases** | **"Please Don't Cry Post-incident"** — Prepare, Detect, Contain/Eradicate/Recover, Post-Incident |
| **6 Practical Steps** | **P.I.C.E.R.L.** — Preparation, Identification, Containment, Eradication, Recovery, Lessons |
| **Team Roles** | **IM-TL-CL-FA-LA-HR** — Manager, Technical, Comms, Forensics, Legal, HR |
| **Comms Rule** | Never speculate — verified facts only |
| **Golden Mindset** | "Hope for the best, prepare for the worst." |
| **Final Principle** | Contain quickly → Recover slowly → Learn always |

---
_@kayShahbaaz_