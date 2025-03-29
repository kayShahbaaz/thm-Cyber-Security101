# OWASP Top 10 – 2021 — THM Cyber Security 101

The **OWASP Top 10** is a standard awareness document listing the most critical web application security risks. Updated in 2021 to reflect new trends including supply chain attacks and SSRF. Understanding these risks lets you defend proactively rather than react after the damage is done.

**Changes from OWASP 2017:**
- **New additions:** SSRF (A10), Insecure Design (A04), Software & Data Integrity Failures (A08)
- **Merged:** Broken Auth + Sensitive Data Exposure → now split as Cryptographic Failures (A02) & Authentication Failures (A07)
- **Renamed:** "Insufficient Logging & Monitoring" → Security Logging and Monitoring Failures (A09)

---

## A01:2021 – Broken Access Control

**What it is:** Access control ensures users can only access data and functions they are authorised for. When broken, attackers can act as other users or access restricted resources.

> Most exploited category — appeared in **94% of tested apps**.

**Examples:**
- Bypassing admin panels
- Viewing another user's data by changing a user ID in the URL (IDOR)
- Forced browsing — guessing hidden URLs
- Admin endpoints exposed to regular users

**Defenses:**
- Deny by default — block access unless explicitly allowed
- Enforce server-side authorisation checks
- Use Role-Based Access Control (RBAC)
- Log access failures

> **Analogy:** A locked door (admin area) that anyone can open because the access controls are missing or weak. A guest guessing their way into the manager's office.

---

## A02:2021 – Cryptographic Failures *(Formerly: Sensitive Data Exposure)*

**What it is:** Failing to properly protect sensitive data (passwords, credit cards, personal info) due to weak or missing encryption — both in transit and at rest.

**Examples:**
- Data sent over HTTP instead of HTTPS
- Storing passwords without hashing (plain text)
- Using outdated or weak cryptographic algorithms

**Defenses:**
- Use strong, modern encryption: AES-256, TLS 1.2+/1.3
- Hash passwords with bcrypt, scrypt, or Argon2
- Secure key storage (HSMs, environment variables)
- Enforce HTTPS with HSTS
- Never store sensitive data unless absolutely necessary

> **Analogy:** Sending a password on a postcard through the mail. Encryption is the lock on your treasure chest — if it's weak, anyone can open it.

---

## A03:2021 – Injection

**What it is:** Sending malicious input that tricks an interpreter (SQL, NoSQL, LDAP, OS commands) into executing unintended commands.

**Types:**
- SQL Injection
- Command Injection (e.g., `; rm -rf /`)
- NoSQL / LDAP / ORM Injection

**Example:**
```sql
SELECT * FROM users WHERE name = 'John' OR '1'='1';
-- Gives attacker access to the entire database
```

**Defenses:**
- Use parameterised queries / prepared statements
- Validate and sanitise all user inputs
- Avoid dynamic code execution (e.g., `eval()` in JS)
- Enforce least privilege on DB accounts

> **Analogy:** Inserting a foreign object into a machine to make it malfunction — putting the wrong key in a lock to access things you shouldn't.

---

## A04:2021 – Insecure Design

**What it is:** Security failures rooted in flawed **architecture and design decisions**, not just implementation bugs. Weaknesses introduced early in the design phase.

**Examples:**
- No rate limiting on login forms
- No threat modeling during planning
- Business logic flaws (e.g., skipping payment steps)
- Poor session management design (session IDs exposed in URLs)
- Lack of role-based access control by design

**Defenses:**
- Incorporate security early in the SDLC (shift-left)
- Use secure design principles: least privilege, fail secure
- Conduct threat modeling, design reviews, and abuse case analysis
- Think *"what if an attacker tries X?"* at every design stage

> **Analogy:** A house with no locks — doesn't matter how strong the door is if the design never accounted for security. Building on weak foundations means everything above it is vulnerable.

---

## A05:2021 – Security Misconfiguration

**What it is:** Systems left insecurely configured or with default settings — exposing unnecessary services, verbose errors, or permissive access.

**Examples:**
- Default admin credentials (`admin:admin`)
- Open S3 buckets
- Directory listing enabled
- Debug mode or verbose error messages left on in production
- Unnecessary features and services enabled

**Defenses:**
- Harden all configurations: OS, frameworks, servers, cloud services
- Use security headers (CSP, HSTS)
- Disable all unnecessary features and services
- Automate deployment and configuration scanning (e.g., Ansible, Terraform)

> **Analogy:** Leaving your Wi-Fi router as "Linksys" with no password — or leaving windows open in your house when you leave. Attackers just have to walk right in.

---

## A06:2021 – Vulnerable and Outdated Components

**What it is:** Using libraries, frameworks, or components with **known vulnerabilities** — including those no longer supported or patched.

**Examples:**
- Outdated jQuery, Log4j
- Unpatched servers (e.g., Apache Struts)
- Dependency confusion attacks
- Not updating a framework to its latest secure version

**Defenses:**
- Maintain a component inventory using a **Software Bill of Materials (SBOM)**
- Use Software Composition Analysis (SCA) tools (e.g., OWASP Dependency-Check, Snyk)
- Subscribe to CVE alerts and automate dependency updates

> **Analogy:** Driving a car with recalled airbags — or riding a broken bike. It will break down exactly when you need it most.

---

## A07:2021 – Identification and Authentication Failures *(Formerly: Broken Authentication)*

**What it is:** Weak or improper authentication mechanisms that attackers can bypass, brute force, or misuse — failing to correctly validate user identities.

**Examples:**
- Brute-forceable login pages with no lockout
- No Multi-Factor Authentication (MFA)
- Poor password storage (no hashing/salting)
- Session IDs exposed or predictable

**Defenses:**
- Enforce MFA
- Lock accounts on repeated failures; apply rate limiting
- Enforce strong password policies
- Hash + salt passwords properly
- Secure session handling: rotate tokens, set timeouts

> **Analogy:** A diary with a lock — but the key hidden underneath. A house with a weak door lock — anyone can get in with a bit of force.

---

## A08:2021 – Software and Data Integrity Failures *(NEW in 2021)*

**What it is:** Relying on insecure updates or untrusted code execution — particularly relevant to **supply chain and CI/CD pipeline** risks. Software or data tampered with during transfer or execution.

**Examples:**
- CI/CD pipelines running unsigned scripts
- Unverified or malicious plugin downloads
- Dependency tampering
- Malicious updates pushed to an application
- Unsigned code executed without verification

**Defenses:**
- Use digital signatures for code and builds
- Verify integrity of all dependencies (cryptographic hashes)
- Secure CI/CD pipeline with access control and signed builds
- Use trusted repositories only
- Monitor dependencies for tampering

> **Analogy:** Receiving a "security update" that is actually malware. Tampering with deliveries — an attacker replaces a legitimate package with a fake one before it reaches the recipient.

---

## A09:2021 – Security Logging and Monitoring Failures

**What it is:** Failure to detect, alert, and respond to security breaches effectively. Without proper logs and monitoring, attacks go unnoticed — often for long periods.

> *"If it happens and you don't know — you're already breached."*

**Examples:**
- No logging of login failures or critical events
- Logs not centralised or protected from tampering
- No alerting on suspicious behaviour
- Failure to monitor for unusual access patterns

**Defenses:**
- Enable detailed logging of all auth events, errors, and changes
- Centralise logs and use SIEM tools for alerting
- Regularly review logs and test alerting mechanisms
- Protect logs from tampering

> **Analogy:** A CCTV system with no storage — looks secure, useless in a crisis. Turning off your security cameras — you won't know if someone breaks in.

---

## A10:2021 – Server-Side Request Forgery (SSRF) *(NEW in 2021)*

**What it is:** When an app fetches a URL based on user input, allowing attackers to make the **server** send requests to internal systems or cloud metadata endpoints — bypassing firewalls.

**Examples:**
- SSRF to access AWS cloud metadata at `http://169.254.169.254/` (leaks cloud credentials)
- Internal port scanning via the server
- Bypassing firewalls by routing through the trusted server
- Exploiting web services to access local internal resources

**Defenses:**
- Sanitise and validate all outbound URLs
- Block internal IP ranges in outbound requests (denylist)
- Use allow-lists for permitted external resources
- Apply network segmentation

> **Analogy:** Tricking your butler into opening a restricted door inside the mansion on your behalf. Sending someone else to do your dirty work — they don't realise they're being used to access sensitive places.

---

## Quick Reference Cheat Sheet

| # | Risk | Core Idea | Key Defenses |
|---|------|-----------|--------------|
| A01 | Broken Access Control | Users access things they shouldn't | Deny by default, server-side checks, RBAC |
| A02 | Cryptographic Failures | Weak/no encryption for sensitive data | TLS 1.3, AES-256, bcrypt, HSTS |
| A03 | Injection | Malicious input executed as code | Prepared statements, input validation |
| A04 | Insecure Design | Flawed architecture from the start | Threat modeling, secure SDLC, abuse cases |
| A05 | Security Misconfiguration | Defaults, unnecessary features, verbose errors | Harden configs, disable unused services |
| A06 | Vulnerable Components | Libraries with known CVEs | SBOM, SCA tools, auto-update |
| A07 | Authentication Failures | Weak login/session handling | MFA, rate limiting, secure sessions |
| A08 | Software & Data Integrity | Supply chain / CI/CD tampering | Code signing, verify packages, secure CI/CD |
| A09 | Logging & Monitoring | Attacks go undetected | Centralised logs, SIEM, alerting |
| A10 | SSRF | Server fetches attacker-chosen internal resources | Validate URLs, block internal IPs, allow-lists |

---

## Grouped by Theme

| Theme | Risks |
|-------|-------|
| Access & Identity | A01 – Broken Access Control, A07 – Auth Failures |
| Data & Component Security | A02 – Crypto Failures, A06 – Outdated Components, A08 – Integrity Failures |
| Input / Output Issues | A03 – Injection, A10 – SSRF |
| Design & Config | A04 – Insecure Design, A05 – Misconfiguration |
| Visibility | A09 – Logging Failures |

---

## Mnemonic

**"All Cool Iguanas Dance, Making Old Authenticated Integrations Log Smoothly"**

A**c**cess → **C**rypto → **I**njection → **D**esign → **M**isconfig → **O**utdated → **A**uth → **I**ntegrity → **L**ogs → **S**SRF

---

## Quick Memory Hooks

| Code | Hook |
|------|------|
| A01 | Unlocked doors — anyone walks in |
| A02 | Broken lock on a treasure chest |
| A03 | Wrong key jammed in the lock |
| A04 | House built on weak foundations |
| A05 | Windows left open when you leave |
| A06 | Riding a broken bike |
| A07 | Diary lock with the key hidden underneath |
| A08 | Tampered delivery package |
| A09 | CCTV with no storage |
| A10 | Sending someone else to access sensitive places |

---

## Developer Best Practices

- **Shift-left** — build security into every phase of development from the start, not as an afterthought
- Use **automated scanners** and SCA tools in CI/CD pipelines
- Conduct **regular code reviews** and penetration testing
- **Educate teams** on secure coding practices
- **Know the risks** — awareness enables proactive prevention rather than reactive damage control
- **Secure by design** — avoid weaknesses from the very beginning of the development lifecycle

---
_@kayShahbaaz_