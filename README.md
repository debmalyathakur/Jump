# TryHackMe – Jump

## Room Overview

**Jump** is a Linux-based privilege-escalation challenge on TryHackMe that focuses on Linux enumeration, initial access, lateral movement, and privilege escalation.

The room involves investigating exposed services, analysing automated processes, examining file permissions, and identifying security misconfigurations to gain access to multiple user accounts and ultimately achieve root-level access.

### Room Information

| Details | Description |
|---|---|
| Platform | TryHackMe |
| Room Name | Jump |
| Difficulty | Easy |
| Category | Linux Privilege Escalation |
| Operating System | Linux |

### Learning Objectives

- Perform network and service enumeration.
- Investigate FTP access and exposed files.
- Understand Bash scripting and reverse shells.
- Identify potentially vulnerable automated processes.
- Analyse Linux file permissions and ownership.
- Investigate scheduled tasks and script execution.
- Perform lateral movement between Linux users.
- Identify sudo permission misconfigurations.
- Understand Linux privilege-escalation techniques.

## Prerequisites

### Technical Knowledge

A basic understanding of the following topics is recommended:

- Linux fundamentals and command-line operations.
- Networking fundamentals (IP addresses, ports, and TCP).
- FTP service enumeration.
- Bash scripting.
- Reverse-shell concepts.
- Linux users, groups, and file permissions.
- Cron jobs and automated task execution.
- Linux privilege escalation and sudo permissions.

### Tools Required

| Tool | Purpose |
|---|---|
| Nmap | Network scanning and service enumeration |
| FTP | FTP service investigation |
| Netcat | Receiving reverse-shell connections |
| Bash | Shell scripting |
| pspy64 | Monitoring Linux processes |
| Linux Terminal | System enumeration and privilege investigation |
| GTFOBins | Reference for Unix binary privilege escalation |

### Lab Requirements

- An active TryHackMe account.
- A deployed Jump room target machine.
- Kali Linux or TryHackMe AttackBox.
- Connection to the TryHackMe lab network.

**Note:** All activities documented in this repository were performed within the authorised TryHackMe lab environment.

---

**Author:** Debmalya Thakur

**Purpose:** Hands-on cybersecurity practice and technical documentation.

**Disclaimer:** This write-up is intended for educational purposes only. The techniques discussed should only be performed in authorised lab environments.
