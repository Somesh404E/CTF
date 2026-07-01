# 🛡️ WestWild Boot2Root CTF Writeup

A complete walkthrough of the **WestWild Boot2Root Capture The Flag (CTF)** machine demonstrating the penetration testing lifecycle from reconnaissance to privilege escalation and root compromise.

> ⚠️ This project is intended for **educational purposes only** and was performed in a controlled lab environment.

---

## 📖 Overview

This repository documents the exploitation of the **WestWild Boot2Root** machine using industry-standard penetration testing techniques.

The assessment covers:

- Information Gathering
- Network Enumeration
- SMB Enumeration
- Credential Discovery
- SSH Access
- Privilege Escalation
- Root Access
- System Enumeration
- Post Exploitation
- Flag Capture

---

## 🎯 Objectives

- Perform network reconnaissance
- Enumerate available services
- Identify vulnerable configurations
- Gain initial system access
- Escalate privileges
- Obtain root access
- Capture all challenge flags
- Document the complete attack chain

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Nmap | Network Scanning |
| SMBClient | SMB Enumeration |
| SSH | Remote Login |
| Linux Commands | Enumeration & Exploitation |
| Nano | Configuration Editing |
| Apache2 | Web Service Verification |
| Base64 | Flag Decoding |

---

## 📂 Attack Flow

```text
Reconnaissance
      │
      ▼
Nmap Scan
      │
      ▼
SMB Enumeration
      │
      ▼
Anonymous File Access
      │
      ▼
Credential Discovery
      │
      ▼
SSH Login
      │
      ▼
Writable Directory Enumeration
      │
      ▼
Privilege Escalation
      │
      ▼
Root Access
      │
      ▼
Capture Flags
```

---

## 🔍 Methodology

### Phase 1 — Reconnaissance

- Network scanning
- Service detection
- Version detection
- Host identification

---

### Phase 2 — Enumeration

- SMB Share Enumeration
- Anonymous Login
- File Discovery
- Base64 Analysis

---

### Phase 3 — Initial Access

- SSH Authentication
- User Enumeration
- Home Directory Analysis

---

### Phase 4 — Privilege Escalation

- Writable Directory Discovery
- Script Analysis
- Credential Extraction
- User Switching
- Sudo Privilege Escalation

---

### Phase 5 — Post Exploitation

- Root File Enumeration
- Web Server Inspection
- Apache Service Verification
- User Management
- Password Management
- Configuration File Review

---

## 📁 Repository Structure

```
WestWild-Boot2Root/
│
├── README.md
├── Report.pdf
├── screenshots/
│   ├── recon/
│   ├── smb/
│   ├── ssh/
│   ├── privilege-escalation/
│   └── flags/
└── notes/
```

---

## 🔐 Skills Demonstrated

- Penetration Testing
- Linux Enumeration
- SMB Enumeration
- SSH Exploitation
- Privilege Escalation
- Bash Analysis
- Service Enumeration
- Network Scanning
- Vulnerability Assessment
- Post Exploitation

---

## 🎓 Learning Outcomes

After completing this challenge, I gained experience in:

- Reconnaissance techniques
- Service enumeration
- Credential discovery
- Lateral movement
- Linux privilege escalation
- Root compromise methodology
- CTF documentation
- Security reporting

---

## ⚠️ Security Lessons Learned

This machine demonstrates several common security misconfigurations:

- Anonymous SMB shares
- Weak credential management
- Exposed sensitive scripts
- Misconfigured sudo permissions
- Predictable passwords

---

## 📸 Screenshots

This repository includes screenshots of:

- Nmap Scan
- SMB Enumeration
- SSH Login
- Privilege Escalation
- Root Access
- Flag Capture
- System Enumeration

---

## 📚 Report

The complete technical report is available in:

```
Report.pdf
```

---

## 🚀 Technologies

- Kali Linux
- Ubuntu 14.04
- Nmap
- SMBClient
- OpenSSH
- Apache2
- Bash
- Linux CLI

---

## 📄 Disclaimer

This repository is created **strictly for educational and ethical hacking purposes**.

Do not use these techniques against systems you do not own or have explicit permission to test.

---

## 👨‍💻 Author

**Somesh Yadahalli**

- 🎓 MCA Student
- 🔐 Cybersecurity Enthusiast
- 💻 Ethical Hacker
- 🛡️ CTF Player

---

⭐ If you found this repository helpful, consider giving it a **Star**.
