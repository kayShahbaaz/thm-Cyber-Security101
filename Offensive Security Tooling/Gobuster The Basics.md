# Gobuster: The Basics — THM Cyber Security 101

Gobuster is a tool for **brute-forcing hidden content** on web targets — directories, files, DNS subdomains, and virtual hosts. Written in **Go (Golang)**, it is fast, lightweight, and widely used in penetration testing and CTFs.

> **Analogy:** Gobuster is like trying every key on a giant keyring against a locked door — systematically, at speed, until something opens.

---

## What Gobuster Finds

- Hidden directories and files on websites
- Admin panels and API endpoints
- DNS subdomains
- Virtual host names
- AWS S3 buckets

---

## How It Works

1. Takes a **wordlist** — a large list of possible names/paths
2. Sends an **HTTP request or DNS query** for each word
3. Analyses the **response code** to determine what exists:

| Response Code | Meaning |
|---------------|---------|
| `200 OK` | Directory or file exists and is accessible |
| `403 Forbidden` | Exists but access is blocked |
| `404 Not Found` | Does not exist |

> **Watch out for custom 404 pages** — some sites return `200` even for missing pages. Check the target's 404 behaviour before running Gobuster or results will be polluted.

---

## Modes

| Mode | Purpose | Use When |
|------|---------|----------|
| `dir` | Brute-force directories and files over HTTP/S | Hunting hidden paths, files, admin panels |
| `dns` | Brute-force DNS subdomains | Enumerating subdomains of a domain |
| `vhost` | Brute-force virtual host names (Host header fuzzing) | Finding hidden vhosts on a shared IP |
| `s3` | Brute-force AWS S3 bucket names | Cloud recon |
| `fuzz` | Raw custom fuzzing mode | Wild/custom attack patterns |

---

## Basic Syntax

```bash
gobuster [mode] -u [URL] -w [wordlist] [options]
```

**Directory brute-force:**
```bash
gobuster dir -u http://example.com -w /path/to/wordlist.txt
```

**DNS subdomain enumeration:**
```bash
gobuster dns -d example.com -w /path/to/subdomains.txt
```

---

## Key Flags

| Flag | Purpose |
|------|---------|
| `-u` | Target URL or domain |
| `-w` | Path to wordlist file |
| `-t` | Number of threads (increases speed) |
| `-o` | Save output to a file |
| `-x` | File extensions to append (e.g., `.php`, `.html`, `.asp`) |
| `-s` | Only show specified status codes (e.g., `200,403`) |
| `-b` | Hide specified status codes (e.g., hide `404`) |
| `-e` | Expanded mode — prints full URLs in output |
| `-k` | Skip SSL certificate verification |

---

## Pro Example Commands

**Find hidden PHP pages:**
```bash
gobuster dir -u https://example.com -w /usr/share/wordlists/dirb/common.txt -x php
```

**Brute-force subdomains:**
```bash
gobuster dns -d example.com -w /usr/share/wordlists/dns/namelist.txt
```

**Show only useful hits (filter out 404 noise):**
```bash
gobuster dir -u http://example.com -w wordlist.txt -s 200,403
```

---

## Wordlists — Choosing the Right One

| Wordlist | Size | Best For |
|----------|------|---------|
| `/usr/share/wordlists/dirb/common.txt` | Small | Quick scans, CTFs |
| `/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt` | Medium-large | More thorough recon |
| `/usr/share/seclists/Discovery/Web-Content/` | Varies | Production-grade enumeration |

> Bigger wordlist = more potential finds, but longer run time. Start small, go bigger if needed.

---

## Common Errors & Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| "Too many open files" | Too many threads | Lower with `-t 10` or raise OS file limits |
| SSL certificate failure | Broken/self-signed HTTPS cert | Use `-k` to skip cert verification |
| Getting blocked / firewall triggers | Too many rapid requests | Lower thread count (`-t`); note Gobuster has no built-in delay feature |

---

## Memorable Tips

- **Speed vs Stealth** — More threads (`-t`) = faster scan, but higher chance of detection or being blocked. Lower threads for quieter operation.
- **Use `-x` for file hunting** — Always append extensions when looking for files (`.php`, `.asp`, `.html`, `.txt`, `.bak`).
- **Filter smartly** — `-s 200,403` cuts the noise and shows only actionable results.
- **SSL errors** — Always try `-k` first before troubleshooting HTTPS issues further.
- **Custom 404s** — Inspect the target manually before running. If their 404 page returns a `200`, all results will appear as hits.

---

## Quick Reference

| Mode | Example Command |
|------|----------------|
| `dir` | `gobuster dir -u http://site.com -w list.txt` |
| `dns` | `gobuster dns -d domain.com -w list.txt` |
| `vhost` | `gobuster vhost -u http://10.10.10.1 -w list.txt` |
| `s3` | `gobuster s3 -b bucketname` |
| `fuzz` | `gobuster fuzz -u http://url -w list.txt` |

---

## Mnemonic

**"Gobuster: URL, Wordlist, Go!"**

- **U** — URL (target)
- **W** — Wordlist (ammunition)
- **G** — Go (run it fast and smart)

---
_@kayShahbaaz_