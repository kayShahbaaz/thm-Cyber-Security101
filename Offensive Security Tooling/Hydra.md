# Hydra — THM Cyber Security 101

Hydra is a **fast and flexible network login cracker** used to perform brute-force attacks on various protocols. It is a core tool for penetration testers and security professionals assessing the strength of authentication mechanisms.

> **Analogy:** Hydra is like its mythological namesake — a **multi-headed** beast. Each head targets a different protocol simultaneously, and it doesn't stop until it finds a way in.

---

## Key Features

- **Protocol Support** — SSH, FTP, HTTP/HTTPS, Telnet, SMB, RDP, and many more
- **Parallelised Attacks** — Multi-threaded operations for faster cracking
- **Customisable Modules** — Easily extendable for different protocols
- **Flexible Input** — Accepts username and password wordlists for comprehensive testing

---

## Command Structure & Flags

The structure of Hydra commands is consistent across protocols — learn the flags once, apply them everywhere.

| Flag | Meaning |
|------|---------|
| `-l <username>` | Single known username |
| `-L <list>` | Username list (for unknown usernames) |
| `-p <password>` | Single password |
| `-P <list>` | Password list / wordlist |
| `-t <n>` | Number of parallel threads |
| `-v` / `-V` | Verbose output (show attempts) |

---

## Common Usage

### 1. Brute-Forcing SSH

```bash
hydra -l <username> -P <password_list> ssh://<target_ip>
```

- `-l` — specifies the known username
- `-P` — path to the password wordlist
- `ssh://<target_ip>` — target protocol and IP

**Example:**
```bash
hydra -l admin -P /usr/share/wordlists/rockyou.txt ssh://10.10.10.1
```

---

### 2. Brute-Forcing HTTP POST Login Forms

```bash
hydra -l <username> -P <password_list> <target_ip> http-post-form "/login:username=^USER^&password=^PASS^:F=incorrect"
```

Breaking down the form string:

| Part | Meaning |
|------|---------|
| `/login` | Path to the login form on the server |
| `username=^USER^` | Form field for username; `^USER^` is Hydra's placeholder |
| `password=^PASS^` | Form field for password; `^PASS^` is Hydra's placeholder |
| `F=incorrect` | **Failure condition** — the string Hydra looks for to identify a failed login attempt |

> The failure condition is critical — Hydra needs to know what a *failed* response looks like so it can recognise when it has *succeeded*.

---

## Practical Workflow (TryHackMe Room)

1. **Reconnaissance** — Use Nmap to identify open ports:
   - Port 22 → SSH
   - Port 80/443 → HTTP/HTTPS login form

2. **Web Login Brute-Force** — Target the login form at `http://<target_ip>/login` with the `http-post-form` module.

3. **SSH Brute-Force** — Once credentials are found (or a username is known), use the SSH module to brute-force access.

4. **Access** — Log in via SSH with the discovered credentials to retrieve the flag.

---

## Memorisation Tips

- **Multi-headed tool** — like the mythological Hydra, it attacks multiple protocols at once and keeps going until something gives.
- **Consistent command structure** — the flag pattern (`-l`, `-P`, protocol://IP) stays the same regardless of protocol; just swap the protocol module.
- **Failure condition is everything** — for HTTP form attacks, inspect the app's failed login response first (e.g., "incorrect", "invalid", "wrong password") and use that exact string as your `F=` value. Get this wrong and Hydra can't distinguish success from failure.

---

## Quick Reference

```bash
# SSH brute-force
hydra -l admin -P rockyou.txt ssh://10.10.10.1

# HTTP POST form brute-force
hydra -l admin -P rockyou.txt 10.10.10.1 http-post-form "/login:username=^USER^&password=^PASS^:F=incorrect"
```

---
_@kayShahbaaz_