# FlareVM: Arsenal of Tools — THM Cyber Security 101

**FlareVM** (Forensics, Logic Analysis, and Reverse Engineering Virtual Machine) is a **Windows-based** malware analysis environment curated by the **FLARE Team at FireEye**. Unlike REMnux (Linux-based), FlareVM runs on Windows — making it ideal for analysing Windows binaries in their native environment. It is tailored for malware analysts, reverse engineers, incident responders, forensic investigators, and penetration testers.

> **Key concept:** FlareVM is a curated toolkit installed on top of Windows, giving analysts a familiar OS while providing all the specialist tools needed to dissect executables, inspect processes, and observe network behaviour.
> **Analogy:** Think of FlareVM as a fully-equipped forensics workbench — you bring the suspicious specimen, and the bench already has every instrument laid out, from scalpels (static analysis) to microscopes (memory forensics) to network sniffers.

> **Pro Tip:** Always start with **static analysis** before executing anything. Tools like PEStudio and FLOSS tell you a great deal about a binary without ever running it — reducing risk substantially.

---

## Tool Categories Overview

FlareVM organises its tools across several disciplines. The core investigative tools used for initial analysis are:

| Tool | Investigative Value |
|------|-------------------|
| **Procmon** (Process Monitor) | Tracks real-time file system, registry, and process/thread activity — essential for malware behaviour analysis, troubleshooting, and forensic investigations |
| **Process Explorer** | Shows the parent-child process relationship, loaded DLLs, and the binary's path on disk |
| **HxD** | Hex editor — malicious files can be examined or altered at the byte level |
| **Wireshark** | Observes and investigates network traffic to identify unusual or suspicious activity |
| **CFF Explorer** | Generates file hashes for integrity verification, authenticates source of system files, and validates PE file structure |
| **PEStudio** | Performs static analysis — studies executable file properties without running the file |
| **FLOSS** | Extracts and de-obfuscates all strings from malware binaries using advanced static analysis techniques |

---

## Full Tool Arsenal by Category

### Reverse Engineering & Debugging

| Tool | Description |
|------|-------------|
| **Ghidra** | Open-source reverse engineering suite developed by the NSA |
| **x64dbg** | Debugger for 64-bit and 32-bit Windows binaries |
| **OllyDbg** | Classic debugger for analysing binary code at the assembly level |
| **Radare2** | Advanced command-line reverse engineering framework |
| **Binary Ninja** | User-friendly disassembler and decompiler |
| **PEiD** | Detects packers, cryptors, and compilers used on executables |

> **Memory aid:** **GxORBP** — Ghidra, x64dbg, OllyDbg, Radare2, Binary Ninja, PEiD

### Disassemblers & Decompilers

| Tool | Description |
|------|-------------|
| **CFF Explorer** | PE (Portable Executable) editor for analysing and editing executable files |
| **Hopper Disassembler** | Disassembler and decompiler for macOS and Linux binaries |
| **RetDec** | Open-source machine-code decompiler |

> **Memory aid:** **CHaR** — CFF Explorer, Hopper, RetDec

### Static & Dynamic Analysis

| Tool | Description |
|------|-------------|
| **Process Hacker** | Advanced tool for viewing and manipulating system processes |
| **PEview** | Lightweight viewer for PE file headers and sections |
| **Dependency Walker** | Analyses module dependencies of Windows applications |
| **DIE (Detect It Easy)** | Identifies packers, cryptors, and compilers used on a binary |

> **Memory aid:** **PPDD** — Process Hacker, PEview, Dependency Walker, DIE

### Forensics & Incident Response

| Tool | Description |
|------|-------------|
| **Volatility** | Memory forensics framework for analysing RAM dumps |
| **Rekall** | Memory analysis framework for incident response |
| **FTK Imager** | Acquires and analyses forensic disk/memory images |

> **Memory aid:** **VRF** — Volatility, Rekall, FTK Imager

### Network Analysis

| Tool | Description |
|------|-------------|
| **Wireshark** | Network protocol analyser for capturing and inspecting packets |
| **Nmap** | Network scanner for discovering hosts and services |
| **Netcat** | Utility for reading and writing data across network connections |

> **Memory aid:** **WNN** — Wireshark, Nmap, Netcat

### File Analysis

| Tool | Description |
|------|-------------|
| **FileInsight** | Binary file editor with scripting capabilities |
| **Hex Fiend** | Fast and lightweight hex editor |
| **HxD** | Hex editor for viewing and editing raw disk and memory content |

> **Memory aid:** **FHH** — FileInsight, Hex Fiend, HxD

### Scripting & Automation

| Tool | Description |
|------|-------------|
| **Python** | Versatile scripting language for automation and tool development |
| **PowerShell Empire** | Post-exploitation framework for PowerShell-based automation |

> **Memory aid:** **PP** — Python, PowerShell Empire

### Sysinternals Suite

| Tool | Description |
|------|-------------|
| **Autoruns** | Displays all programs configured to run at system startup |
| **Process Explorer** | Detailed view of system processes, hierarchies, and resource usage |
| **Process Monitor (Procmon)** | Monitors real-time file system, registry, and process/thread activity |

> **Memory aid:** **APP** — Autoruns, Process Explorer, Procmon

---

## Task 4: Analysing Malicious Files — Practical Walkthrough

The scenario: a suspicious `windows.exe` file was downloaded on 09/24/2024 at 3:43 AM, flagged as a potential threat. The sample folder at `C:\Users\Administrator\Desktop\Sample` also contains `cobaltstrike.exe`, `cryptominer.exe`, and `possible_medusa.txt`. Initial approach: **static analysis first**.

---

### Analysis using PEStudio

**What it is:** PEStudio performs **static analysis** on PE (Portable Executable) files — extracting metadata, hashes, strings, imports, and indicators of compromise without executing the binary.

#### Key Findings — `windows.exe`

| Property | Value | Significance |
|----------|-------|-------------|
| **MD5** | `9FDD4767DE5AEC8E577C1916ECC3E1D6` | Submit to VirusTotal for known detections |
| **SHA1** | `A1BC55A7931BFCD24651357829C460FD3DC4828F` | Cross-reference with threat intel databases |
| **SHA256** | `E9627EBAAC562067759681DCEBA8DDE8D83B1D813AF8181948C549E342F67C0E` | Most reliable hash for verification |
| **File size** | 2004480 bytes | — |
| **Entropy** | **7.999** | Extremely high — indicates the file is likely **packed or encrypted** |
| **Description** | REGEDIT | Disguised as the Windows Registry Editor — a **deception tactic** |
| **File type** | Executable | — |
| **CPU** | 64-bit | — |
| **Subsystem** | GUI | — |
| **Manifest** | `requireAdministrator` | Requests **elevated privileges** on execution |
| **Signature** | Microsoft .NET | Built on the .NET framework |
| **Internal name** | `etc-50-100=new.exe` | Suspicious — does not match the claimed identity |
| **Original filename** | `etc-50-100=new.exe` | Further confirms disguise |
| **CompanyName** | Microsoft Corporation (in Russian metadata) | Russian-language metadata (`Редактор реестра`, `Операционная система Microsoft® Windows®`) is suspicious if the org does not operate in a Russian-speaking environment |

#### Red Flags Summary

- **Entropy of 7.999** — near maximum possible; strongly suggests packing or encryption to evade static analysis
- **No rich header** — the rich header is a PE structure generated by the Microsoft linker; its absence suggests the file was **packed or obfuscated** to hide its true origin and evade detection
- **Fake description** — claims to be REGEDIT (`C:\Windows\System32`), but was downloaded to the user's desktop — legitimate REGEDIT lives only in `C:\Windows\System32`
- **Russian metadata** — potentially indicates origin or targeting

#### Blacklisted API Functions (from the Functions/IAT tab)

PEStudio highlights **blacklisted** API calls in the Import Address Table (IAT). Blacklisted functions are moved to the top to surface suspicious behaviour quickly.

| Function | Significance |
|----------|-------------|
| `set_UseShellExecute` | Allows the process to use the OS shell to **spawn additional processes** — commonly abused by malware |
| `CryptoStream`, `RijndaelManaged`, `CipherMode`, `CreateDecryptor` | Indicate use of **Rijndael/AES cryptographic functions** — malware may use these to encrypt communications, files, or implement **ransomware** functionality |

---

### Analysis using FLOSS

**What it is:** **FLOSS** (FireEye Labs Obfuscated String Solver) extracts and **de-obfuscates** strings from malware binaries using static analysis — going further than the standard `strings` utility by attempting to unpack obfuscated or encoded strings.

**Why it matters:** Malware authors deliberately obfuscate strings (URLs, commands, keys) to evade string-based detection. FLOSS attempts to reverse this.

#### Usage

```powershell
# Navigate to the sample directory and run FLOSS, outputting to a text file
FLOSS.exe .\windows.exe > windows.txt
```

#### Important Warnings

```
WARNING: floss: .NET language-specific string extraction is not supported yet
WARNING: floss: FLOSS does NOT attempt to deobfuscate any strings from .NET binaries
INFO: floss: disabled string deobfuscation
INFO: floss: extracting static strings
INFO: floss: finished execution after 0.34 seconds
```

> **Note:** FLOSS cannot deobfuscate .NET binaries. For .NET, it falls back to static string extraction only.

#### Key Strings Found in Output (`windows.txt`)

The FLOSS output confirmed the same cryptographic functions spotted in PEStudio:

- `System.Security.Cryptography`, `RijndaelManaged`, `CryptoStream`, `CipherMode`, `CreateDecryptor`, `SymmetricAlgorithm` — confirms AES/Rijndael encryption capability
- `set_WorkingDirectory`, `set_UseShellExecute` — process spawning behaviour
- `REGEDIT` — the fake identity string
- `$131e14cc-f38c-4324-a4b4-f9f47d8f4690` — a GUID potentially used as a C2 identifier or mutex
- XML assembly manifest data — confirms .NET binary

> **Takeaway:** FLOSS output matched PEStudio's IAT findings, **corroborating the analysis across two independent tools** — a key best practice.

---

### Analysis using Process Explorer & Process Monitor (Procmon)

**Scenario:** Analyse the network behaviour of `cobaltstrike.exe` located at `C:\Users\Administrator\Desktop\Sample`.

#### Step 1 — Process Explorer

Run `cobaltstrike.exe`, then open **Process Explorer** (desktop or taskbar).

| Finding | Value |
|---------|-------|
| **Parent process** | `explorer.exe` (PID < 0.01) |
| **cobaltstrike.exe PID** | `4756` |
| **cobaltstrike.exe size** | 1,984 KB |

- The parent being `explorer.exe` could indicate **user-initiated execution** or a masquerading technique.
- Right-click the process → **Properties** → **TCP/IP tab** → check network connections.

#### TCP/IP Tab Finding

| Protocol | Local Address | Remote Address | State |
|----------|--------------|---------------|-------|
| TCP | win-7bs0gh8qp51.eu-west-1.compute.internal:49956 | **47.120.46.210:hosts2-ns** | SYN_SENT |

> The binary is actively attempting to connect to **`47.120.46.210`** on **port 81** (hosts2-ns) — an unknown external IP consistent with C2 (Command & Control) communication. IP is defanged as `47[.]120[.]46[.]210` in threat reporting to prevent accidental clicks.

#### Step 2 — Process Monitor (Procmon)

Process Explorer gives one view — Procmon is used to **corroborate and add detail**. Never rely on a single tool.

**Opening and filtering in Procmon:**

1. Open Procmon (desktop or taskbar)
2. Open the **filter** (toolbar icon or `CTRL + L`)
3. Set the filter conditions:
   - Column: **Process Name**
   - Relation: **contains**
   - Value: **cobalt**
   - Action: **Include**
4. Click **Add**, then **Apply**

#### Procmon Results

| Time | Process | PID | Operation | Remote Address | Result |
|------|---------|-----|-----------|---------------|--------|
| 8:29:25 | cobaltstrike.exe | 1120 | TCP Reconnect | 47.120.46.210:hosts2-ns | SUCCESS |
| 8:29:38 | cobaltstrike.exe | 1120 | TCP Disconnect | 47.120.46.210:hosts2-ns | SUCCESS |
| 8:29:41 | cobaltstrike.exe | 1120 | TCP Reconnect | 47.120.46.210:hosts2-ns | SUCCESS |
| *(repeated)* | cobaltstrike.exe | 1120 | TCP Reconnect | 47.120.46.210:hosts2-ns | SUCCESS |

> **Confirmed:** `cobaltstrike.exe` is repeatedly connecting to `47.120.46.210` — consistent with **C2 beacon behaviour** (regular reconnect/disconnect cycles). Two independent tools (Process Explorer + Procmon) confirm the same destination.

#### Key Findings — `possible_medusa.txt` (via CFF Explorer)

| Property | Value |
|----------|-------|
| **MD5 hash** | `646698572AFBBF24F50EC5681FEB2DB7` |
| **e_magic value** | `5A4D` |

> `e_magic = 5A4D` is the standard **DOS header signature** (`MZ`) for PE files — meaning `possible_medusa.txt` is actually a **PE executable disguised with a `.txt` extension**.

---

## Key Terms

| Term | Definition |
|------|-----------|
| **FlareVM** | Windows-based malware analysis VM built by FireEye's FLARE team |
| **PE file** | Portable Executable — the standard Windows executable file format (.exe, .dll) |
| **IAT** | Import Address Table — lists all external API functions a PE file imports; key for understanding behaviour |
| **Entropy** | Measure of randomness in a file; values near 8.0 suggest packing or encryption |
| **Packed binary** | An executable compressed or encrypted to hide its true code and evade detection |
| **Rich header** | PE structure added by the Microsoft linker; its absence suggests obfuscation or packing |
| **PEStudio** | Static analysis tool for PE files; surfaces hashes, imports, strings, and indicators |
| **FLOSS** | FireEye tool that extracts and de-obfuscates strings from malware binaries |
| **CFF Explorer** | PE editor; generates file hashes and inspects PE structure including the `e_magic` DOS header |
| **e_magic / MZ** | First two bytes of a PE file (`5A4D` = "MZ"); confirms a file is a Windows executable regardless of its extension |
| **Process Explorer** | Sysinternals tool showing live process tree, parent-child relationships, DLLs, and TCP/IP connections |
| **Procmon** | Sysinternals tool logging all real-time file system, registry, and network events per process |
| **C2 (Command & Control)** | Server that malware "phones home" to receive instructions; identified here as `47.120.46.210:81` |
| **Rijndael / AES** | Symmetric encryption algorithm; its presence in imports suggests file/comms encryption or ransomware capability |
| **`set_UseShellExecute`** | API call allowing a process to spawn child processes via the OS shell — commonly abused |
| **Defanging** | Writing IPs/URLs as `47[.]120[.]46[.]210` to prevent accidental clicks in threat reports |
| **`requireAdministrator`** | Manifest entry requesting elevated privileges at execution |

---

## Quick Summary

| Topic | Key Points |
|-------|-----------|
| **What FlareVM is** | Windows-based VM by FireEye's FLARE team; pre-loaded with reverse engineering, forensics, and analysis tools |
| **vs REMnux** | FlareVM = Windows host (native for analysing Windows malware); REMnux = Linux host |
| **Core investigative tools** | PEStudio, FLOSS, CFF Explorer, Process Explorer, Procmon, HxD, Wireshark |
| **PEStudio** | Static PE analysis — hashes, entropy, IAT imports, manifest, metadata; no execution needed |
| **Entropy 7.999** | Near-maximum randomness — file is almost certainly packed or encrypted |
| **No rich header** | Indicates obfuscation; legitimate compiler-built binaries have one |
| **FLOSS** | Extracts/de-obfuscates strings; confirms same APIs as PEStudio IAT (corroboration) |
| **FLOSS + .NET** | FLOSS cannot deobfuscate .NET strings — falls back to static extraction only |
| **Process Explorer** | Revealed `cobaltstrike.exe` (PID 4756) parent = `explorer.exe`; TCP/IP tab showed C2 connection |
| **Procmon filter** | Process Name → contains → cobalt → Include → Add → Apply |
| **C2 finding** | `cobaltstrike.exe` repeatedly reconnects to `47[.]120[.]46[.]210` on port 81 |
| **CFF Explorer** | `possible_medusa.txt` has `e_magic = 5A4D` (MZ) — it's a PE executable disguised as a text file |
| **Analysis pipeline** | Static first (PEStudio → FLOSS) → Dynamic (Process Explorer → Procmon) → Never rely on one tool |

---
_@kayShahbaaz_