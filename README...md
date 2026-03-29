# OSS Audit — Python
**Open Source Software Capstone Project | VIT | OSS NGMC Course**

---

| Field | Details |
|---|---|
| **Student Name** | [ Nandini Chaudhari] |
| **Registration Number** | [24BHI10104] |
| **Slot** | [C11] |
| **Chosen Software** | Python (PSF License) |
| **Course** | Open Source Software (OSS NGMC) |

---

## About This Project

This repository is my capstone submission for the Open Source Software course. I audited **Python** — one of the most widely-used open-source programming languages in the world — examining its origin story, its PSF license, its Linux footprint, its FOSS ecosystem, and how it compares to proprietary alternatives.

The repository contains five shell scripts that demonstrate practical Linux skills and connect to the philosophy of open source: transparency, automation, and sharing.

---

## Repository Structure

```
oss-audit-24BHI10104
├── script1_system_identity.sh       # System welcome screen with OS & license info
├── script2_package_inspector.sh     # FOSS package checker with case statement
├── script3_disk_permission_auditor.sh  # Directory permissions and disk usage report
├── script4_log_analyzer.sh          # Log file keyword counter with summary
├── script5_manifesto_generator.sh   # Interactive open source manifesto generator
└── README.md                        # This file
```

---

## Scripts — Description and Usage

### Script 1 — System Identity Report
**Concepts used:** Variables, `echo`, command substitution `$()`, output formatting

Displays a formatted welcome screen showing the Linux distribution, kernel version, logged-in user, home directory, system uptime, current date/time, and the open-source license covering the OS and Python.

**Run:**
```bash
chmod +x script1_system_identity.sh
./script1_system_identity.sh
```
**Dependencies:** `lsb_release` (pre-installed on most distros), `uname`, `whoami`, `uptime`

---

### Script 2 — FOSS Package Inspector
**Concepts used:** `if-then-else`, `case` statement, `dpkg`/`rpm`, pipe with `grep`

Checks whether a given package is installed on the system (supports both `dpkg` and `rpm` based distros), prints its version and license details, then uses a `case` statement to display a philosophy note about that software.

**Run:**
```bash
chmod +x script2_package_inspector.sh
./script2_package_inspector.sh python3      # Check Python
./script2_package_inspector.sh git          # Check Git
./script2_package_inspector.sh              # Defaults to python3
```
**Dependencies:** `dpkg` (Debian/Ubuntu) or `rpm` (RHEL/Fedora), `grep`, `awk`

---

### Script 3 — Disk and Permission Auditor
**Concepts used:** `for` loop, arrays, `ls -ld`, `du -sh`, `awk`, `cut`, `command -v`

Loops through a list of key system directories (`/etc`, `/var/log`, `/home`, `/usr/bin`, `/tmp`, `/usr/lib`) and reports the permissions, owner, group, and disk size of each. Then runs a Python-specific check on Python's install and config directories.

**Run:**
```bash
chmod +x script3_disk_permission_auditor.sh
./script3_disk_permission_auditor.sh
```
**Dependencies:** `ls`, `du`, `awk`, `cut`, `python3` (for the Python check section)

---

### Script 4 — Log File Analyzer
**Concepts used:** `while read` loop, `if-then`, counter variables, command-line arguments (`$1`, `$2`), `grep`, `tail`, retry loop pattern

Reads a log file line by line and counts how many lines contain a given keyword (default: `error`). Includes a retry mechanism if the file is empty, and prints the last 5 matching lines.

**Run:**
```bash
chmod +x script4_log_analyzer.sh
./script4_log_analyzer.sh /var/log/syslog error
./script4_log_analyzer.sh /var/log/auth.log warning
./script4_log_analyzer.sh /var/log/messages         # Defaults to keyword 'error'
```
**Dependencies:** `grep`, `tail`, `wc` — all standard Linux utilities

> **Note:** You must have read permission on the log file. Try `sudo ./script4_log_analyzer.sh /var/log/syslog` if you get a permission error.

---

### Script 5 — The Open Source Manifesto Generator
**Concepts used:** `read` for interactive input, string concatenation, writing to file with `>` and `>>`, `date` command, shell functions (alias concept demonstrated)

Asks the user three interactive questions and generates a personalised open source philosophy statement, saved to a uniquely named `.txt` file in the current directory.

**Run:**
```bash
chmod +x script5_manifesto_generator.sh
./script5_manifesto_generator.sh
```
**Dependencies:** `date`, `whoami`, `cat` — all standard Linux utilities

---

## Running All Scripts (Quick Test)

```bash
# Make all scripts executable at once
chmod +x *.sh

# Run each script
./script1_system_identity.sh
./script2_package_inspector.sh python3
./script3_disk_permission_auditor.sh
./script4_log_analyzer.sh /var/log/syslog error
./script5_manifesto_generator.sh
```

---

## System Requirements

- **OS:** Any Linux distribution (tested on Ubuntu 22.04 / Debian 12 / Fedora 38)
- **Shell:** Bash (version 4.0+) — check with `bash --version`
- **Permissions:** Standard user permissions for scripts 1–3 and 5; may need `sudo` for script 4 depending on log file permissions
- **Python3:** Required for Script 3's Python directory check — install with `sudo apt install python3` or `sudo dnf install python3`

---

## About Python (Chosen Software)

Python was created by **Guido van Rossum** in 1991 as a hobby project during the Christmas holidays — a response to the limitations he found in the ABC programming language. He wanted something readable, simple, and free for anyone to use and modify.

Python is licensed under the **PSF (Python Software Foundation) License**, which is a permissive open-source license. It grants all four of the FSF's fundamental freedoms: to use, study, modify, and distribute the software. Unlike the GPL, it does not require derivative works to remain open source — making it commercially friendly while remaining genuinely free.

Today Python powers machine learning, web development, scientific computing, automation, and education — on every major platform, entirely for free.

---

## References

- Python Software Foundation: [python.org](https://python.org)
- PSF License text: [docs.python.org/3/license.html](https://docs.python.org/3/license.html)
- GNU Free Software Definition: [gnu.org/philosophy/free-sw.html](https://gnu.org/philosophy/free-sw.html)
- The Linux Command Line (Shotts): [linuxcommand.org](http://linuxcommand.org)
- SPDX License List: [spdx.org/licenses](https://spdx.org/licenses)

---

*This project is submitted in partial fulfilment of the Open Source Software (OSS NGMC) course at VIT.*
