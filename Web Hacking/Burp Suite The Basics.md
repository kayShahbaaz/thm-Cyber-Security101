# Burp Suite: The Basics — THM Cyber Security 101

Burp Suite is a powerful **web application security testing tool** designed to find vulnerabilities in web applications. It is widely used by pen testers, bug bounty hunters, and security professionals to identify flaws like **SQL Injection**, **Cross-Site Scripting (XSS)**, **Broken Authentication**, and more.

> **Analogy:** Burp Suite is like a **cyber detective toolkit** — each tool plays a specific role in uncovering weaknesses in a target application.

---

## Core Tools of Burp Suite

### 1. Proxy

**What it does:**
- Intercepts HTTP/S traffic between your browser and the target server.
- Allows you to **inspect**, **modify**, and **forward** requests.

**Why you need it:**
- Manipulate data *before* it reaches the server.
- Ideal for testing input fields, cookies, and other web traffic.

**Workflow:**
1. Turn Intercept On — capture requests between your browser and the target.
2. Modify Requests — tweak headers, parameters, and data before sending.
3. Forward Requests — send the modified request and observe the server's response.

> **Analogy:** The Proxy is your **spyglass** (or traffic spy) — you observe and control everything passing between the browser and the server before it goes through.

---

### 2. Intruder

**What it does:**
- Automates attacks like **brute-forcing**, **fuzzing**, and **payload testing**.
- Sends multiple requests with varying data to test for vulnerabilities (e.g., login brute-forcing).

**Why you need it:**
- Tests weak points quickly — password fields, input parameters, and more.

**Workflow:**
1. Set Up an Attack — choose the target (e.g., a login form), select the attack type (e.g., brute force), and define payloads.
2. Run the Attack — Intruder automatically sends requests to test multiple input combinations.

> **Analogy:** Intruder is your **attack dog** / **robotic attacker** — it doesn't stop until it has tested every possibility.

---

### 3. Scanner

**What it does:**
- Automatically scans for common vulnerabilities like **XSS**, **SQL Injection**, and more.
- Detects security issues in both the **structure** and **functionality** of the web application.

**Why you need it:**
- Saves time by finding vulnerabilities that are easy to overlook during manual testing.

**Workflow:**
1. Start the Scan — select the target and run an automated vulnerability scan.
2. Analyse Results — the scanner identifies issues like XSS, SQL Injection, and more.

> **Analogy:** The Scanner is your **assistant detective** / **auto-sleuth** — it automatically finds clues (vulnerabilities) you might miss.

---

### 4. Spider

**What it does:**
- Automatically crawls a website to **map its structure** and discover hidden resources.
- Follows links, submits forms, and identifies new pages and parameters.

**Why you need it:**
- Helps you discover every part of a site — especially useful for mapping out targets before attacking.

**Workflow:**
1. Crawl the Site — Spider maps out the site by following links and submitting forms.
2. Discover Hidden Resources — finds hidden URLs or files not directly visible.

> **Analogy:** The Spider is your **web explorer** / **web crawler** — it digs deep and uncovers every hidden corner of the site.

---

### 5. Repeater

**What it does:**
- Allows you to **manually modify and resend** HTTP requests.
- Ideal for testing how the server responds to specific inputs (e.g., SQL Injection payloads).

**Why you need it:**
- Fine-tune your attacks and test specific parts of the application in detail.

**Workflow:**
1. Send Requests — manually modify HTTP requests and observe the server's response.
2. Test Specific Exploits — ideal for testing SQL Injection, XSS, and other targeted attacks.

> **Analogy:** Repeater is your **testing lab** / **hands-on investigator** — you experiment with data to see what breaks.

---

## Burp Suite Setup in 3 Steps

1. **Download & Install**
   - Get the Free or Professional version from the official site and install it on your system.

2. **Configure Proxy**
   - Set your browser's proxy to route traffic through Burp Suite.
   - Default address: `localhost:8080`
   - This allows Burp to intercept and analyse all browser requests.

3. **Install SSL Certificate**
   - Install Burp Suite's SSL certificate in your browser to intercept HTTPS traffic without triggering security warnings.
   - Without this certificate, HTTPS traffic will cause SSL errors.

---

## Quick Reference

| Tool       | Primary Function              | Analogy                          |
|------------|-------------------------------|----------------------------------|
| Proxy      | Intercept & modify traffic    | Spyglass / traffic spy           |
| Intruder   | Automate attacks              | Attack dog / robotic attacker    |
| Scanner    | Detect vulnerabilities        | Assistant detective / auto-sleuth|
| Spider     | Map the website               | Web explorer / web crawler       |
| Repeater   | Manual testing & fine-tuning  | Testing lab / hands-on investigator |

---

## Why Burp Suite is Essential

- **Comprehensive** — an all-in-one solution for web application security testing.
- **Powerful Automation** — automates repetitive tasks like scanning and brute-forcing.
- **Flexible** — gives you manual control for in-depth, customised testing.
- **Extensible** — supports plugins to add custom payloads, scanners, and more functionality.

---
_@kayShahbaaz_