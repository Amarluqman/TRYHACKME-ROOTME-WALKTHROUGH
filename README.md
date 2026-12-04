# TryHackMe Walkthrough: RootMe

## Overview
- **Target IP:** `10.48.128.237`
- **Attacker IP (VPN):** `192.168.145.77`
- **Reverse Shell Port:** `4444`
- **User Flag:** `THM{y0u_g0t_a_sh3ll}`
- **Root Flag:** `THM{pr1v1l3g3_3sc4l4t10n}`

---

## 1. VPN Connection & Reconnaissance
Connected to the TryHackMe network via OpenVPN (`tun0` assigned `192.168.145.77`), then enumerated open services and web directories using `nmap` and `gobuster`.

```bash
nmap -Pn -sC -sV 10.48.128.237
gobuster dir -u http://10.48.128.237 -w /usr/share/wordlists/dirb/common.txt -t 2 --timeout 25s --delay 300ms
