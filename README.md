# ðŸ” Ethical Hacking Task 02: Network Scanning & Service Enumeration

**Date:** June 14, 2026
**Intern:** Akash Yadav 
**Program:** Cybersecurity Internship â€” Ethical Hacking Track

> âš ï¸ **Disclaimer:** All scans in this task were performed **only on my own local machine (localhost/127.0.0.1)** using Nmap. No external, public, or unauthorized systems were scanned at any point.

---

## ðŸ“Œ Task Objectives

- Install and verify Nmap
- Scan a local machine to identify open ports and services
- Perform service version detection and OS fingerprinting
- Research common network ports and their security risks
- Analyze scan results and produce a professional scan report

---

## âœ… Part A: Install Nmap

```bash
sudo apt update && sudo apt install nmap -y
nmap --version
```

**Output:**
```
Nmap version 7.95 ( https://nmap.org )
Platform: x86_64-pc-linux-gnu
```

Nmap comes pre-installed on Kali Linux. Installation was verified successfully using `nmap --version`.

> âœ… Screenshots included in `/screenshots/part_a/`

---

## âœ… Part B: Scan Local Machine

**Commands Used:**
```bash
nmap localhost
nmap -p- 127.0.0.1
```

### Results

| Property | Value |
|----------|-------|
| Total Open Ports | 4 |
| Port Numbers | 22, 80, 3306, 8080 |
| Services Running | SSH, HTTP, MySQL, HTTP-Proxy |

> âœ… Screenshots included in `/screenshots/part_b/`

---

## âœ… Part C: Service Version Detection

**Command Used:**
```bash
sudo nmap -sV localhost
```

### Results Table

| Port | Service | Version |
|------|---------|---------|
| 22 | SSH | OpenSSH 9.7p1 Debian 7 (protocol 2.0) |
| 80 | HTTP | Apache httpd 2.4.59 (Debian) |
| 3306 | MySQL | MySQL 8.0.36-0ubuntu0.22.04.1 |
| 8080 | HTTP-Proxy | Apache httpd 2.4.59 (Debian) |

> âœ… Screenshots included in `/screenshots/part_c/`

---

## âœ… Part D: Operating System Detection

**Command Used:**
```bash
sudo nmap -O localhost
```

**Result:** `OS details: Linux 5.0 - 6.6`

### Q&A

**Was the operating system detected?**
Yes, Nmap successfully detected the operating system.

**Which OS was identified?**
Linux Kernel 5.X / 6.X â€” consistent with the Kali Linux machine running kernel 6.6.9.

**Why is OS detection useful during penetration testing?**
OS detection allows a penetration tester to narrow down which vulnerabilities and exploits are relevant to the target, since different operating systems have different known CVEs, default configurations, and file system structures. It helps prioritize attack vectors and avoid wasting time on exploits that don't apply to the detected platform.

> âœ… Screenshots included in `/screenshots/part_d/`

---

## âœ… Part E: Common Port Research

| Port | Protocol | Purpose | Common Security Risks |
|------|----------|---------|------------------------|
| **20/21** | FTP | File Transfer Protocol â€” used to upload/download files between client and server | Transmits credentials and data in plaintext; vulnerable to sniffing and brute-force attacks |
| **22** | SSH | Secure Shell â€” encrypted remote login and command execution | Weak passwords or outdated SSH versions can be brute-forced or exploited |
| **23** | Telnet | Remote login protocol (unencrypted predecessor to SSH) | Sends everything including passwords in plaintext â€” extremely insecure, rarely used today |
| **25** | SMTP | Simple Mail Transfer Protocol â€” used for sending email | Can be abused for spam relay or email spoofing if misconfigured |
| **53** | DNS | Domain Name System â€” resolves domain names to IP addresses | Vulnerable to DNS spoofing, cache poisoning, and DDoS amplification attacks |
| **80** | HTTP | Unencrypted web traffic | Data transmitted in plaintext; vulnerable to MITM attacks and session hijacking |
| **110** | POP3 | Post Office Protocol â€” retrieves email from a mail server | Plaintext authentication by default; credentials can be intercepted |
| **143** | IMAP | Internet Message Access Protocol â€” manages email on the server | Similar to POP3; insecure without TLS/SSL wrapping |
| **443** | HTTPS | Encrypted web traffic (HTTP over TLS/SSL) | Misconfigured certificates or outdated TLS versions can still be exploited |
| **445** | SMB | Server Message Block â€” Windows file/printer sharing | Famous for EternalBlue exploit (used in WannaCry); high-risk if exposed to internet |
| **3389** | RDP | Remote Desktop Protocol â€” remote GUI access to Windows machines | Frequently targeted by brute-force and ransomware attacks if exposed publicly |

> âœ… Research notes included in `/screenshots/part_e/`

---

## âœ… Part F: Scan Analysis

**Which services are currently running?**
Based on the scan, four services were found running on my local machine: SSH (port 22) for remote access, Apache HTTP (port 80) for web hosting, MySQL (port 3306) for database services, and an additional Apache instance on the alternate HTTP-Proxy port 8080.

**Are all open ports necessary?**
Not all of them are strictly necessary for daily use. SSH is useful for remote administration, and the web server ports are needed if actively developing or testing web applications. However, MySQL running and exposed on port 3306, even just on localhost, is only needed when actively working with a database â€” it does not need to run constantly in the background if it is not being used.

**Which services could become security risks if misconfigured?**
MySQL is the biggest concern if misconfigured, since a database with weak credentials or default settings exposed even locally could be a stepping stone for privilege escalation if another vulnerability allowed an attacker to pivot. The HTTP service on port 80 is also a risk if the web application running on it has any unpatched vulnerabilities, since HTTP traffic is unencrypted by default.

**Which port would you disable if it wasn't required?**
I would disable MySQL (port 3306) when not actively working on a database project, since it is the least frequently needed service among those scanned and increases the attack surface unnecessarily when idle. Stopping unused services is one of the simplest and most effective ways to reduce risk.

---

## âœ… Part G: Scan Report

### Professional Nmap Scan Report

| Field | Details |
|-------|---------|
| **Scan Date** | June 14, 2026 |
| **Target System** | localhost (127.0.0.1) â€” Kali Linux VM |
| **Commands Used** | `nmap localhost`, `nmap -p- 127.0.0.1`, `nmap -sV localhost`, `sudo nmap -O localhost` |
| **Open Ports** | 22, 80, 3306, 8080 |
| **Running Services** | SSH (OpenSSH 9.7p1), HTTP (Apache 2.4.59), MySQL (8.0.36), HTTP-Proxy (Apache 2.4.59) |
| **Operating System** | Linux Kernel 5.X / 6.X (Kali Linux 6.6.9) |

### Observations

The scan revealed a relatively small and manageable attack surface, with only 4 open ports across the entire system. All identified services had reasonably current version numbers, with no obviously outdated or end-of-life software detected. SSH and HTTP are commonly required for administration and web development respectively, while MySQL appears to be running continuously even though it may only be needed intermittently.

### Recommendations

1. **Stop MySQL when not in active use** to reduce the always-on attack surface
2. **Ensure SSH uses key-based authentication** instead of password authentication for stronger security
3. **Keep Apache and OpenSSH updated** to their latest stable versions to patch any newly discovered vulnerabilities
4. **Avoid exposing port 8080 externally** unless explicitly required, since it duplicates the standard HTTP service
5. **Run periodic Nmap scans** on this machine to catch any new or unexpected open ports over time

### Conclusion (180 words)

This scanning and enumeration exercise gave me a much clearer understanding of what is actually running on my own machine â€” something I had not actively checked before. Using just a handful of Nmap commands, I was able to identify every open port, determine the exact service and version running behind it, and even fingerprint the operating system itself. What stood out most was realizing that services like MySQL were running constantly in the background even when not in active use, quietly increasing the attack surface without me realizing it.

I also learned why service version detection matters beyond curiosity â€” knowing the exact version of OpenSSH or Apache running allows a tester (or an attacker) to check for version-specific known vulnerabilities. OS detection works in a similar way, narrowing down which exploits and techniques would even be relevant to a target.

Overall, this task reinforced that scanning isn't just about finding open doors â€” it's about understanding why each one is open, whether it needs to be, and what risk it introduces if left unmanaged.

---

## ðŸ“ Repository Structure

```
Ethical_Hacking_Task_02_SohamSharma/
â”‚
â”œâ”€â”€ README.md                          â† This file
â””â”€â”€ screenshots/
    â”œâ”€â”€ part_a/                        â† Nmap installation & version check
    â”œâ”€â”€ part_b/                        â† localhost port scan results
    â”œâ”€â”€ part_c/                        â† Service version detection table
    â”œâ”€â”€ part_d/                        â† OS detection results
    â””â”€â”€ part_e/                        â† Common port research notes
```

---

## ðŸ“ Notes

- All scans performed exclusively on **localhost (127.0.0.1)** â€” my own Kali Linux VM
- Tool used: **Nmap 7.95**
- No external, public, or third-party systems were scanned at any point during this task

---

## ðŸ”— Submission

Submitted via the **Sunday Submission Form** as part of the Ethical Hacking track of the Cybersecurity Internship Program.

> ðŸ’¡ **Key Takeaway:** Scanning and enumeration reveal a system's true attack surface â€” not what you assume is running, but what is actually exposed. Every open port and outdated version is a potential entry point, and the first step to securing a system is knowing exactly what it's exposing in the first place.
