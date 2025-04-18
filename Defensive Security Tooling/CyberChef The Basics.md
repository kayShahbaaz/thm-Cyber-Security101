# CyberChef: The Basics — THM Cyber Security 101

**CyberChef** is a web-based data transformation tool developed by **GCHQ**, often called the **"Cyber Swiss Army Knife."** It handles encoding/decoding, encryption/decryption, data format conversion, compression, and extraction — all through a visual, drag-and-drop interface.

> **Key concept:** CyberChef works by chaining together **Operations** into a **Recipe** that is applied to your **Input** to produce an **Output**.
> **Analogy:** Think of it as a kitchen — your data is the ingredient, operations are cooking steps, and the recipe is the full method. The output is the finished dish.

> **Pro Tip:** When you don't know what encoding you're dealing with, use the **Magic** operation — it automatically detects and applies the most likely transformation. It's your first move when you're stuck.

---

## Accessing CyberChef

| Method | Details |
|--------|---------|
| **Online** | Access directly in a browser at the CyberChef web app |
| **Offline** | Download the standalone version from the CyberChef GitHub — best for sensitive data or air-gapped environments |

---

## The Interface — Four Panels

| Panel | Location | Purpose |
|-------|----------|---------|
| **Operations** ① | Left | Searchable list of all 440+ available operations, grouped by category |
| **Recipe** ② | Centre | Where you drag and drop operations to build your transformation chain |
| **Input** ③ | Top right | Where you paste, type, or upload your raw data |
| **Output** ④ | Bottom right | Displays the result after the recipe is applied to the input |

### Input Panel — Additional Features

- **Add a new input tab** — Run different inputs simultaneously without losing previous work
- **Open folder as input** — Upload an entire folder as the input value
- **Open file as input** — Upload a single file directly as input
- **Clear input and output** — Wipe both panels at once
- **Reset pane layout** — Restore the interface to its default window sizes

### Output Panel

Displays the processed result of whatever recipe has been applied to the input. Updates in real time when **Auto Bake** is enabled, or on demand when you press **BAKE!**

### Recipe Controls

| Button | Function |
|--------|---------|
| **BAKE!** | Manually run the recipe against the input |
| **STEP** | Execute the recipe one operation at a time — useful for debugging |
| **Auto Bake** | Automatically re-runs the recipe whenever the input or recipe changes |

---

## The Four-Step Thought Process

> Always follow this workflow when approaching a problem in CyberChef:

1. **Set a clear objective** — Know what you want to achieve before touching the tool.
2. **Put your data into the Input area** — Paste, type, or upload the raw data.
3. **Select the Operations you want to use** — Drag them into the Recipe panel and configure parameters.
4. **Check the Output** — If the result is correct, you're done. If not, repeat from Step 1 or Step 3.

This is an iterative loop — adjust and re-bake until the output matches your objective.

---

## Operation Categories and Key Operations

### Encoding / Decoding

| Operation | Description | Example |
|-----------|-------------|---------|
| **To Base64** | Encodes raw data into an ASCII Base64 string | `This is fun!` → `VGhpcyBpcyBmdW4h` |
| **From Base64** | Decodes an ASCII Base64 string back to raw format | `V2ZVsY29tZSB0byB0cnloYWNrbWUh` → `Welcome to tryhackme!` |
| **From Base85** | Decodes Base85 — more efficient than Base64; uses a broader alphabet | `BOu!rD]j7BEbo7` → `hello world` |
| **From Base58** | Decodes Base58 — like Base64 but removes easily misread characters (0, O, I, l) | `AXLU7qR` → `Thm58` |
| **To Base62** | Encodes using only alphanumeric characters — produces shorter strings than hex/decimal | `Thm62` → `6NiRkOY` |
| **URL Encode** | Converts problematic characters to percent-encoding for use in URIs | `https://tryhackme.com/r/room/cyberchefbasics` → `https%3A%2F%2F...` |
| **URL Decode** | Converts percent-encoded characters back to their raw values | `https%3A%2F%2Fqchq%2Egithub%2Eio%2FCyberChef%2F` → `https://gchq.github.io/CyberChef/` |
| **ROT13** | Caesar substitution cipher — rotates alphabet characters by 13 positions (default) | `Digital Forensics and Incident Response` → `Qvtvtny Sberafvpf naq Vapvqrag Erfcbafr` |
| **To Hex** | Converts input string to hexadecimal bytes, separated by a delimiter | `This Hex conversion is awesome!` → `54 68 69 73 20 48 65 78...` |
| **From Hex** | Converts hexadecimal bytes back to a string | Reverse of To Hex |
| **To Decimal** | Converts input to an ordinal integer array | `This Decimal conversion is awesome!` → `84 104 105 115 32 68...` |

### Encryption / Decryption

| Operation | Description |
|-----------|-------------|
| **AES Encrypt / Decrypt** | Applies AES symmetric encryption/decryption with configurable key and mode |
| **XOR** | Applies XOR bitwise operation — simple but common in CTFs and malware obfuscation |

### Compression

| Operation | Description |
|-----------|-------------|
| **Gzip / Gunzip** | Compress or decompress data using the Gzip format |
| **Zlib Compress / Decompress** | Compress or decompress using Zlib |

### Extractors

These operations parse input and pull out specific data types — useful for log analysis and OSINT.

| Operation | Description |
|-----------|-------------|
| **Extract IP addresses** | Extracts all IPv4 and IPv6 addresses from the input |
| **Extract URLs** | Extracts URLs — protocol (HTTP, FTP, etc.) must be present, otherwise false positives are too high |
| **Extract email addresses** | Extracts all email addresses from the input |

### Date and Time

| Operation | Description |
|-----------|-------------|
| **From UNIX Timestamp** | Converts a UNIX timestamp to a human-readable datetime string |
| **To UNIX Timestamp** | Parses a datetime string in UTC and returns the corresponding UNIX timestamp |

### Parsing and Extraction

| Operation | Description |
|-----------|-------------|
| **Extract Regular Expression** | Pull out data matching a custom regex pattern |
| **Parse JSON** | Format and parse JSON data |

### Other Notable Operations

| Operation | Description | Example |
|-----------|-------------|---------|
| **From Morse Code** | Translates Morse code into upper-case alphanumeric characters | `- .... .-. . .- -` → `THREATS` |
| **Magic** | Automatically detects encoding/format and applies the most likely transformation | Use when you don't know what you're dealing with |

---

## Practical Example — Decoding Base64

**Objective:** Decode the Base64 string `SGVsbG8gV29ybGQh`

1. Paste `SGVsbG8gV29ybGQh` into the **Input** panel.
2. Drag **From Base64** into the **Recipe** panel.
3. Press **BAKE!** (or let Auto Bake handle it).
4. **Output** displays: `Hello World!`

---

## Key Terms

| Term | Definition |
|------|-----------|
| **Operation** | A single transformation step (e.g. From Base64, To Hex, XOR) |
| **Recipe** | A saved, ordered chain of operations applied to the input |
| **Bake** | The act of running the recipe against the input to produce the output |
| **Auto Bake** | Setting that automatically re-runs the recipe whenever input or recipe changes |
| **Magic** | CyberChef's auto-detect operation — attempts to identify encoding and decode automatically |
| **Base64** | Encoding scheme that represents binary data as ASCII characters using 64 printable characters |
| **ROT13** | A Caesar cipher shifting letters by 13 — applying it twice returns the original text |
| **UNIX Timestamp** | Number of seconds elapsed since 1 January 1970 00:00:00 UTC |
| **Extractor** | Operation category for pulling specific data types (IPs, URLs, emails) from raw input |

---

## Quick Summary

| Topic | Key Points |
|-------|-----------|
| **What it is** | GCHQ-built web tool for data transformation, encoding, encryption, and extraction |
| **Access** | Online (browser) or Offline (GitHub download) |
| **Four panels** | Operations → Recipe → Input → Output |
| **Workflow** | Objective → Input → Select Operations → Check Output → Repeat |
| **Key encoding ops** | Base64, Base85, Base58, Base62, Hex, Decimal, ROT13, URL Encode/Decode |
| **Key encryption ops** | AES, XOR |
| **Extractor ops** | Extract IPs, URLs, Email addresses |
| **Date ops** | From/To UNIX Timestamp |
| **Magic operation** | Auto-detects encoding — use it when you don't know the format |
| **BAKE! vs STEP** | BAKE runs the full recipe; STEP runs one operation at a time for debugging |

---
_@kayShahbaaz_