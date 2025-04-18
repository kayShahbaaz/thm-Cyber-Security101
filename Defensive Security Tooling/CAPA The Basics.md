# CAPA: The Basics — THM Cyber Security 101

**CAPA** (Common Analysis Platform for Artifacts) is an open-source tool developed by the **FireEye Mandiant** team. It identifies capabilities present in executable files — PE files, ELF binaries, .NET modules, shellcode, and sandbox reports — by applying a set of predefined YAML rules that describe common malware behaviours.

> **Key distinction:** CAPA performs **static analysis** — it inspects code without executing it. It tells you *what a file is capable of doing*, not what it actually did.
> **Analogy:** CAPA is like reading a criminal's skill set from their CV before they commit a crime — you can see they're capable of picking locks, hacking systems, and evading cameras, even before any offence occurs.

> **Pro Tip:** CAPA output is organised into three layers — **ATT&CK Tactic/Technique**, **MBC (Malware Behaviour Catalogue)**, and **Capabilities with Namespaces**. Read all three to build a full picture of what the sample can do.

---

## How CAPA Works

1. **Input** — Feed it an executable file (PE, ELF, .NET module, shellcode, or sandbox report).
2. **Rule Matching** — CAPA applies hundreds of YAML rules against the binary's code patterns, strings, and API calls.
3. **Output** — Produces a structured report mapping detected capabilities to ATT&CK tactics, MBC behaviours, and named capability namespaces.

> **Memory hook:** Feed → Match Rules → Map to ATT&CK/MBC → Report Capabilities

---

## Running CAPA — Commands

**Basic analysis:**
```
capa.exe .\cryptbot.bin
```

**Command-line options:**

| Option | Description | Sample Syntax |
|--------|-------------|---------------|
| `-h` or `--help` | Show help message and exit | `capa -h` |
| `-v` or `--verbose` | Enable verbose result document | `capa.exe .\cryptbot.bin -v` |
| `-vv` or `--vverbose` | Enable very verbose result document (more detail, longer runtime) | `capa.exe .\cryptbot.bin -vv` |

> Run from the CAPA directory: `C:\Users\Administrator\Desktop\capa`. Analysis can take several minutes — the loading bar shows progress as rules are applied.

---

## Understanding the Output — Three Sections

Every CAPA result contains three distinct output sections:

### 1. File Metadata (Header)

```
| md5      | 3b9d26d2e7433749f2c32edb13a2b0a2
| sha1     | 969437df8f4ad08542ce8fc9831fc49a7765b7c5
| sha256   | ae7bc6b6f6ecb206a7b957e4bb86e0d11845c5b2d9f7a00a482bef63b567ce4c
| analysis | static
| os       | windows
| format   | pe
| arch     | i386
| path     | /home/strategos/Room-CAPA/cryptbot.bin
```

This confirms what type of file was analysed and how.

---

### 2. ATT&CK Tactic / Technique Table

Maps detected capabilities directly to the **MITRE ATT&CK framework**:

| ATT&CK Tactic | ATT&CK Technique |
|---------------|-----------------|
| DEFENSE EVASION | Obfuscated Files or Information [T1027] |
| DEFENSE EVASION | Obfuscated Files or Information::Indicator Removal from Tools [T1027.005] |
| DEFENSE EVASION | Virtualization/Sandbox Evasion::System Checks [T1497.001] |
| DISCOVERY | File and Directory Discovery [T1083] |
| EXECUTION | Command and Scripting Interpreter::PowerShell [T1059.001] |
| EXECUTION | Shared Modules [T1129] |
| IMPACT | Resource Hijacking [T1496] |
| PERSISTENCE | Scheduled Task/Job::At [T1053.002] |
| PERSISTENCE | Scheduled Task/Job::Scheduled Task [T1053.005] |

---

### 3. MBC (Malware Behaviour Catalogue) Table

MBC is a structured catalogue of malware-specific behaviours, organised into **Objectives** and **Behaviours**, each with a unique **identifier**.

**MBC Output columns:** `MBC Objective | MBC Behavior`

Example from cryptbot.bin:

| MBC Objective | MBC Behavior |
|---------------|-------------|
| ANTI-BEHAVIORAL ANALYSIS | Virtual Machine Detection [B0009] |
| ANTI-STATIC ANALYSIS | Executable Code Obfuscation::Argument Obfuscation [B0032.020] |
| ANTI-STATIC ANALYSIS | Executable Code Obfuscation::Stack Strings [B0032.017] |
| COMMUNICATION | HTTP Communication [C0002] |
| COMMUNICATION | HTTP Communication::Read Header [C0002.014] |
| DATA | Check String [C0019] |
| DATA | Encode Data::Base64 [C0026.001] |
| DATA | Encode Data::XOR [C0026.002] |
| DEFENSE EVASION | Obfuscated Files or Information::Encoding-Standard Algorithm [E1027.m02] |
| DISCOVERY | File and Directory Discovery [E1083] |
| EXECUTION | Command and Scripting Interpreter [E1059] |
| FILE SYSTEM | Create Directory [C0046] / Delete File [C0047] / Read File [C0051] / Writes File [C0052] |
| MEMORY | Allocate Memory [C0007] |
| PROCESS | Create Process [C0017] |

> **Note:** In the final CAPA output, Objective and Micro-Objective are shown under the **Objective column**. Behavior and Micro-Behavior are shown under the **Behavior column**.

---

## MBC Deep Dive — Objectives, Behaviors, and Methods

### Objectives (High-Level Goals)

Objectives are based on ATT&CK tactics but extended to cover malware-specific use cases including Anti-Behavioral Analysis and Anti-Static Analysis.

| Objective | Explanation |
|-----------|-------------|
| **Anti-Behavioral Analysis** | Malware tries to hinder behavioural analysis tools like sandboxes and debuggers |
| **Anti-Static Analysis** | Malware obstructs static analysis, making it harder to identify malicious intent |
| **Collection** | Identifies and gathers information from the target machine or network |
| **Command and Control** | Establishes communication with compromised systems to execute commands, exfiltrate data, or carry out malicious activities |
| **Credential Access** | Steals stored credentials such as usernames and passwords |
| **Defense Evasion** | Bypasses detection and security mechanisms |
| **Discovery** | Collects detailed info about system config, hardware, software, and network infrastructure |
| **Execution** | Executes unauthorised commands or code without user consent |
| **Exfiltration** | Infiltrates systems to steal and extract sensitive data |
| **Impact** | Manipulates, disrupts, or damages systems — financial loss, privacy breaches, instability |
| **Lateral Movement** | Spreads through the network via machine access or malicious emails |
| **Persistence** | Remains undetected and operational on a compromised system for extended periods |
| **Privilege Escalation** | Gains elevated permissions then accesses sensitive info or control of system resources |

### Micro-Objectives (Low-Level Behaviour Categories)

Micro-objectives capture actions that aren't necessarily malicious on their own but are commonly abused by malware.

| Micro-Objective | Description |
|-----------------|-------------|
| **PROCESS** | Creating processes, setting thread context, terminating processes, checking mutex |
| **MEMORY** | Allocating memory, changing memory protection, freeing memory |
| **COMMUNICATION** | DNS, FTP, HTTP, ICMP, SMTP network traffic |
| **DATA** | Checking strings, compressing, decoding, and encoding data |

> **Key warning:** Just because a behaviour is categorised as low-level does not mean it is harmless — it may still be part of a larger malicious scheme.

### Behaviours and Identifiers

| Objective | Behavior | Identifier | Explanation |
|-----------|----------|-----------|-------------|
| ANTI-BEHAVIORAL ANALYSIS | Virtual Machine Detection | B0009 | Checks if running in a VM by examining user/system artifacts |
| ANTI-STATIC ANALYSIS | Executable Code Obfuscation | B0032 | Code intentionally obscured to prevent static analysis |
| EXECUTION | Command and Scripting Interpreter | E1059 | Exploits cmd.exe, PowerShell, Bash, Python, Perl, or JavaScript |
| DISCOVERY | File and Directory Discovery | E1083 | Searches specific files in specific locations via directory enumeration |
| ANTI-STATIC / DEFENSE EVASION | Obfuscated Files or Information | E1027 | Obfuscates files/info via encoding or encryption |

### Micro-Behaviors and Identifiers

| Micro-Objective | Micro-Behavior | Identifier | Explanation |
|-----------------|---------------|-----------|-------------|
| MEMORY | Allocate Memory | C0007 | Used to unpack itself and execute malicious activities |
| PROCESS | Create Process | C0017 | Creates processes via WMI or shellcode; can create suspended processes |
| COMMUNICATION | HTTP Communication | C0002 | Capable of initiating HTTP communications |
| DATA | Check String | C0019 | Inspects strings for specific characteristics (ASCII content, credit card numbers, string length) |
| DATA | Encode Data | C0026 | Encodes data using Base64 and XOR |
| FILE SYSTEM | Create Directory | C0046 | Can create directories |
| FILE SYSTEM | Delete File | C0047 | Can delete files |
| FILE SYSTEM | Read File | C0051 | Can read files |
| FILE SYSTEM | Writes File | C0052 | Can write to files |

### Methods (Sub-Techniques)

Methods are the most granular layer — tied directly to specific behaviours.

| Behavior | Method / Sub-Technique | Identifier | Explanation |
|----------|----------------------|-----------|-------------|
| Executable Code Obfuscation | Argument Obfuscation | B0032.020 | API call arguments calculated at runtime — harder to analyse |
| Executable Code Obfuscation | Stack Strings | B0032.017 | Builds and decrypts strings on the stack at each use to avoid obvious references |
| HTTP Communication | Read Header | C0002.014 | Reads HTTP response headers |
| Encode Data | Base64 | C0026.001 | Encodes data using Base64 |
| Encode Data | XOR | C0026.002 | Encodes data using XOR |
| Obfuscated Files or Information | Encoding-Standard Algorithm | E1027.m02 | Uses a standard encoding algorithm (e.g. Base64) on files or information |

---

## Capabilities and Namespaces

### Capabilities

Capabilities are the specific, granular behaviours CAPA detects — they are the lowest-level named findings in the output. Each capability maps to a **Top-Level Namespace (TLN)**, a **Namespace**, and a **Rule YAML file**.

**Reading a Capability entry:**

```
| Capability                | Namespace                         |
| reference Base64 string   | data-manipulation/encoding/base64 |
```

| Label | Value | Explanation |
|-------|-------|-------------|
| **Capability** | `reference base64 string` | Malware has the capability to encode data using a Base64 scheme |
| **Top-Level Namespace** | `data-manipulation` | Rules that govern data-alteration behaviours within executables |
| **Namespace** | `encoding/base64` | Rules specifically for encoding/decoding data using Base64 and XOR |
| **Rule YAML File** | `reference-base64-string.yml` | The capability name becomes the rule filename (spaces replaced with dashes) |

> **Rule:** The capability name is also the rule's YAML filename — spaces become dashes. e.g. `reference base64 string` → `reference-base64-string.yml`

---

### Top-Level Namespaces (TLNs)

CAPA uses namespaces to group rules with the same purpose. TLNs are the top of that hierarchy.

| TLN | Purpose |
|-----|---------|
| `anti-analysis` | Rules detecting evasion of analysis — obfuscation, packing, anti-debugging |
| `collection` | Data-gathering rules — enumerate and collect for exfiltration |
| `communication` | Network communication behaviours — C2, HTTP, DNS, SMTP |
| `compiler` | Identifies build environments and compilers used to generate the executable |
| `data-manipulation` | Rules for data transformation — string encryption, encoding (Base64, XOR) |
| `executable` | Attributes of the executable file itself — PE sections, debug info |
| `host-interaction` | Interactions with the host OS — file read/write/delete, directory creation, process creation |
| `impact` | Potential consequences — remote access, data exfiltration, destruction, modification |
| `internal` | Internal CAPA rules; not for analysts or reporting — behind-the-scenes rule execution |
| `lib` | Building blocks used to construct other rules |
| `linking` | Dynamically loading external libraries or code during execution |
| `load-code` | Dynamically loading or executing code at runtime — runtime code injection |
| `malware-family` | Rules identifying signatures of specific known malware families |
| `nursery` | Staging ground for unpolished rules not yet ready for production |
| `persistence` | Maintaining access within a compromised system over an extended period |
| `runtime` | Identifies the language or platform the program runs on |
| `targeting` | Behaviours exhibited by programs that interact with ATMs |

### Namespace Hierarchy Example

```
TLN: Anti-Analysis
  └── Namespace: anti-vm/vm-detection
        ├── reference-anti-vm-strings-targeting-virtualbox.yml
        └── reference-anti-vm-strings-targeting-virtualpc.yml
  └── Namespace: obfuscation
        ├── obfuscated-with-dotfuscator.yml
        └── obfuscated-with-smartassembly.yml
```

---

## MAEC Output

CAPA also includes a **MAEC (Malware Attribute Enumeration and Characterisation)** classification:

```
| MAEC Category    | MAEC Value |
| malware-category | launcher   |
```

This categorises the malware type at a high level — in this case, the file is classified as a **launcher** (a dropper that loads or executes other malicious components).

---

## Key Terms

| Term | Definition |
|------|-----------|
| **CAPA** | Common Analysis Platform for Artifacts — static malware capability identifier |
| **Static Analysis** | Inspecting a file without executing it |
| **YAML Rule** | The rule file that defines what pattern CAPA looks for to detect a capability |
| **ATT&CK** | MITRE's framework of adversary tactics and techniques |
| **MBC** | Malware Behaviour Catalogue — structured catalogue of malware-specific objectives and behaviours |
| **Objective** | High-level goal of the malware (e.g. Persistence, Exfiltration, Defense Evasion) |
| **Micro-Objective** | Low-level behaviour category (e.g. PROCESS, MEMORY, COMMUNICATION, DATA) |
| **Behavior** | Specific named action mapped to an MBC Objective with a unique identifier |
| **Micro-Behavior** | Granular low-level action — not necessarily malicious alone, but commonly abused |
| **Method** | Sub-technique tied to a behaviour — the most granular analysis layer |
| **Capability** | A specific detected behaviour in the binary, named and mapped to a namespace and YAML rule |
| **Namespace** | Hierarchical grouping of rules by purpose (e.g. `data-manipulation/encoding/base64`) |
| **TLN** | Top-Level Namespace — the broadest category in the namespace hierarchy |
| **MAEC** | Malware Attribute Enumeration and Characterisation — high-level malware type classification |
| **Nursery** | TLN for staging unpolished, work-in-progress CAPA rules |

---

## Quick Summary

| Topic | Key Points |
|-------|-----------|
| **What CAPA does** | Static analysis of executables to detect capabilities — does NOT execute the file |
| **Supported formats** | PE, ELF, .NET modules, shellcode, sandbox reports |
| **Developer** | FireEye Mandiant (open-source) |
| **Basic command** | `capa.exe .\<file>` |
| **Verbose flags** | `-v` for verbose; `-vv` for very verbose |
| **Output section 1** | File metadata: hashes, OS, format, architecture |
| **Output section 2** | ATT&CK Tactic → Technique mappings |
| **Output section 3** | MBC Objective → Behavior / Capability → Namespace |
| **MBC layers** | Objective → Behavior → Micro-Objective → Micro-Behavior → Method |
| **Namespace structure** | TLN → Namespace → Rule YAML file |
| **YAML rule naming** | Capability name with spaces replaced by dashes |
| **MAEC** | High-level malware classification (e.g. launcher, ransomware) |
| **Key TLNs** | anti-analysis, communication, host-interaction, persistence, load-code, data-manipulation |

---
_@kayShahbaaz_