# REMnux: Getting Started — THM Cyber Security 101

**REMnux** is a specialised Linux distribution designed for **malware analysis and reverse engineering**. It comes pre-installed with tools like Volatility, YARA, Wireshark, oledump, and INetSim, offering a **sandbox-like environment** to safely dissect potentially malicious software without risking your primary system.

> **Key concept:** REMnux covers the full malware analysis pipeline — from **static analysis** of suspicious files, to **fake network simulation** for observing live behaviour, to **memory forensics** for deep post-infection investigation.
> **Analogy:** Think of REMnux as a forensics lab — you bring in the suspicious specimen, and the lab's tools let you examine it under every lens without it ever escaping into the wild.

> **Pro Tip:** Never analyse malware on your primary machine. REMnux exists precisely so you don't have to. Keep your investigation inside the VM.

---

## Task 1: Introduction to REMnux

REMnux is built for analysts who need a ready-to-go environment without manually installing and configuring dozens of tools. Key pre-installed tools include:

| Tool | Purpose |
|------|---------|
| **oledump.py** | Analyse OLE2/Compound Binary Format files (e.g. malicious Office documents) |
| **INetSim** | Simulate internet services to observe malware network behaviour safely |
| **Volatility 3** | Memory forensics — extract process, DLL, and injection data from memory dumps |
| **Strings** | Extract human-readable ASCII and Unicode text from binary files |
| **YARA** | Pattern-matching tool for identifying and classifying malware |
| **Wireshark** | Network packet capture and analysis |

---

## Task 3: File Analysis with `oledump.py`

**What it is:** `oledump.py` is a Python tool for analysing **OLE2 files** (also called Structured Storage or Compound File Binary Format) — the format underlying most Microsoft Office documents (`.doc`, `.xls`, `.xlsm`, etc.).

**Why it matters:** Malware is frequently delivered inside weaponised Office files containing hidden macros.

### Basic Usage

```bash
oledump.py agenttesla.xlsm
```

This lists all **data streams** inside the file. Each stream is indexed (A1, A2, A3…).

### Identifying Macros

- Streams labelled with **`M`** contain macros — these are your primary targets.
- Example output line: `A4: M 688 'VBA/ThisWorkbook'` — the `M` flags a macro in stream 4.

### Extracting Macro Content

```bash
# View the raw stream (hex dump by default)
oledump.py agenttesla.xlsm -s 4

# Decompress and make VBA readable
oledump.py agenttesla.xlsm -s 4 --vbadecompress
```

| Flag | Meaning |
|------|---------|
| `-s 4` | Select stream number 4 (`-s` = select) |
| `--vbadecompress` | Decompress compressed VBA macros into readable source code |

### Decoding Obfuscated Macros with CyberChef

If the extracted macro output is still obfuscated, copy the value of variables like `Sqtnew` into **CyberChef** and use **Find / Replace** operations to strip out junk characters and reconstruct the original payload string.

- Use **Find / Replace** (Simple String mode) to remove `*` and `^` characters that replace meaningful content with empty strings.
- After cleanup, the readable PowerShell command becomes visible in the Output panel.

### Key Findings — `agenttesla.xlsm`

The macro contained a **PowerShell script** that:

- Runs with `-WindowStyle hidden` — the PowerShell window is **invisible to the user**
- Uses `-executionpolicy bypass` — **temporarily ignores** execution policy restrictions, allowing the script to run without restriction
- Uses `Invoke-WebRequest` to **download** a file named `Doc-3737122pdf.exe` from `http://193.203.203.67/rt/`
- Stores the downloaded file in the `$TempFile` variable using `-OutFile`
- Executes the downloaded binary using `Start-Process $TempFile`

> **Summary:** When `agenttesla.xlsm` is opened, the macro silently downloads and executes a binary disguised as a PDF — a classic technique to evade detection.

### Analysing a Second File — `possible_malicious.docx`

| Property | Value |
|----------|-------|
| Total data streams | 16 |
| Stream containing macro | Stream 8 |

---

## Task 4: Simulating a Fake Network with INetSim

**What it is:** **INetSim** (Internet Services Simulation Suite) simulates common internet services (HTTP, HTTPS, DNS, FTP, SMTP, etc.) locally, so malware can "phone home" to a fake server you control — revealing its network behaviour without real internet access.

**Why it matters:** Many malware samples make network calls on execution. INetSim lets you capture what those calls look like in a safe, contained environment.

### Basic Usage

```bash
sudo inetsim
```

INetSim starts and listens for connections on standard service ports.

### Downloading a File via the Fake Server

```bash
sudo wget https://MACHINE_IP/flag.txt --no-check-certificate
```

- `--no-check-certificate` is needed because INetSim uses a self-signed certificate.
- INetSim logs all requests and generates a **report** showing what HTTP methods were used and which files were requested.

### Example Finding

| Detail | Value |
|--------|-------|
| Flag obtained | `Tryhackme{remnux_edition}` |
| HTTP method logged | `GET` |
| File requested | `flag.txt` |

---

## Task 5: Memory Investigation with Volatility and Strings

### Volatility 3

**What it is:** **Volatility 3** is the leading open-source memory forensics framework. It analyses **memory dumps** (`.mem` files) to reconstruct what was running on a system at the time of capture.

**Why it matters:** Malware often hides from disk-based scans by running only in memory. Volatility lets you find it there.

### Common Volatility Plugins

| Plugin | What It Does |
|--------|-------------|
| `windows.pstree.PsTree` | Lists processes as a tree showing **parent-child relationships** |
| `windows.pslist.PsList` | Lists all **active processes** |
| `windows.cmdline.CmdLine` | Shows **command-line arguments** used to launch each process |
| `windows.filescan.FileScan` | Scans for **file objects** present in memory |
| `windows.dlllist.DllList` | Lists **loaded DLLs** for each process |
| `windows.malfind.Malfind` | Detects **injected code** in process memory — key for finding malware |
| `windows.psscan.PsScan` | Scans for **hidden or terminated processes** that PsList might miss |

### Example Usage

```bash
vol3 -f wcry.mem windows.pstree.PsTree
```

Replace the plugin name at the end to run different analyses against the same memory dump.

### Key Findings — `wcry.mem` (WannaCry)

| Finding | Detail |
|---------|--------|
| **Malfind** | Detected suspicious **code injections** in `csrss.exe` and `winlogon.exe` |
| **DllList** | Revealed binary `@WanaDecryptor@.exe` at path `C:\Intel\ivecuqmanpnirkt615` |

---

### Strings Utility

**What it is:** `strings` is a standard Linux utility that extracts **human-readable text** from binary files. On a memory dump, this can surface URLs, file paths, registry keys, ransom notes, and more.

**Why it matters:** Even without understanding the binary structure, `strings` can quickly surface indicators of compromise (IoCs) buried in a dump.

### Usage — Three Encoding Types

```bash
# Extract ASCII strings (default — 7-bit characters)
strings wcry.mem > wcry.strings.ascii.txt

# Extract 16-bit little-endian Unicode strings (common in Windows)
strings -e l wcry.mem > wcry.strings.unicode_little_endian.txt

# Extract 16-bit big-endian Unicode strings
strings -e b wcry.mem > wcry.strings.unicode_big_endian.txt
```

| Flag | Encoding |
|------|---------|
| *(none)* | ASCII (default) |
| `-e l` | 16-bit little-endian (Windows Unicode) |
| `-e b` | 16-bit big-endian |

> **Tip:** Always extract all three types. Malware strings are frequently stored in Unicode, which ASCII-only extraction will miss entirely.

---

## Task 6: Conclusion

REMnux provides a complete, self-contained malware analysis environment. The three core workflows are:

| Phase | Tool | Purpose |
|-------|------|---------|
| **Static Analysis** | `oledump.py` | Inspect Office documents for embedded macros without executing them |
| **Dynamic / Network Analysis** | `INetSim` | Simulate internet services and observe malware's network behaviour safely |
| **Memory Forensics** | `Volatility 3` + `strings` | Analyse memory dumps for hidden processes, injected code, and IoCs |

---

## Key Terms

| Term | Definition |
|------|-----------|
| **REMnux** | Specialised Linux distro pre-loaded with malware analysis tools |
| **OLE2** | Compound Binary File Format used by Microsoft Office; can harbour embedded macros |
| **oledump.py** | Python tool to parse and extract streams (including VBA macros) from OLE2 files |
| **Stream** | A data component inside an OLE2 file; streams marked `M` contain macros |
| **VBA** | Visual Basic for Applications — macro language embedded in Office files |
| **`--vbadecompress`** | oledump flag to decompress and display compressed VBA macro source code |
| **INetSim** | Fake internet service simulator — lets malware make network calls to a controlled local server |
| **Volatility 3** | Memory forensics framework for analysing RAM dumps from Windows/Linux systems |
| **Malfind** | Volatility plugin that detects memory-injected malicious code |
| **Strings** | Utility to extract readable text from binary/memory files |
| **Memory Dump** | A snapshot of a system's RAM, captured for forensic investigation |
| **IoC** | Indicator of Compromise — artefact (URL, hash, file path) that signals malicious activity |
| **`Invoke-WebRequest`** | PowerShell command to download files from the internet — commonly abused by malware |
| **`-executionpolicy bypass`** | PowerShell flag that overrides script execution restrictions temporarily |
| **`-WindowStyle hidden`** | PowerShell flag that runs a script invisibly, with no window shown to the user |

---

## Quick Summary

| Topic | Key Points |
|-------|-----------|
| **What REMnux is** | Specialised Linux distro; sandboxed malware analysis environment |
| **Pre-installed tools** | oledump, INetSim, Volatility 3, strings, YARA, Wireshark |
| **oledump.py** | Analyses OLE2 Office files; `-s` selects stream; `--vbadecompress` reads VBA macros |
| **Macro red flags** | Stream labelled `M`; PowerShell with hidden window, bypass policy, Invoke-WebRequest |
| **INetSim** | Simulates HTTP/HTTPS/DNS/FTP locally; logs all malware network calls safely |
| **Volatility 3** | Memory forensics; key plugins: PsTree, Malfind, DllList, CmdLine, FileScan |
| **Malfind** | Detects code injection — found in `csrss.exe` and `winlogon.exe` in WannaCry sample |
| **Strings** | Extract ASCII (`default`), Unicode little-endian (`-e l`), big-endian (`-e b`) from dumps |
| **Analysis pipeline** | Static (oledump) → Dynamic/Network (INetSim) → Memory (Volatility + strings) |

---
_@kayShahbaaz_