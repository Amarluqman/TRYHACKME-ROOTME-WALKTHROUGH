# TryHackMe Walkthrough: RootMe

## Executive Summary
This repository documents the complete penetration testing walkthrough for the **RootMe** room on TryHackMe. The objective was to enumerate exposed services on the target machine, achieve initial access via a web application file upload vulnerability, and escalate local privileges to `root`.

During reconnaissance, an Apache web server running on port `80` was found exposing an unauthenticated upload portal at `/panel/`. Weak blacklist extension filtering allowed a PHP reverse shell renamed to `.php5` to bypass validation and execute from `/uploads/`, granting shell access as `www-data`. Local enumeration subsequently identified an SUID misconfiguration on `/usr/bin/python2.7`, enabling full privilege escalation to `root`.

---

## Engagement Overview
| Field | Details |
| :--- | :--- |
| **Target IP** | `10.48.128.237` (Ubuntu Linux) |
| **Attacker IP (VPN)** | `192.168.145.77` (`tun0`) |
| **Listener Port** | `4444` (Netcat) |
| **Initial Foothold** | File Upload Filter Bypass (`.php5`) on `/panel/` |
| **Privilege Escalation** | SUID Misconfiguration (`/usr/bin/python2.7`) |
| **User Flag** | `THM{y0u_g0t_a_sh3ll}` |
| **Root Flag** | `THM{pr1v1l3g3_3sc4l4t10n}` |

---

## 1. VPN Connection & Reconnaissance

### 1.1 Lab Network Connectivity
Connected to the TryHackMe private network via OpenVPN, establishing the `tun0` interface with IP `192.168.145.77`.

### 1.2 Service Enumeration & Directory Discovery
Scanned open TCP ports and service versions using `nmap`, followed by directory brute-forcing using `gobuster`:

```bash
nmap -Pn -sC -sV 10.48.128.237
gobuster dir -u [http://10.48.128.237](http://10.48.128.237) -w /usr/share/wordlists/dirb/common.txt -t 2 --timeout 25s --delay 300ms
