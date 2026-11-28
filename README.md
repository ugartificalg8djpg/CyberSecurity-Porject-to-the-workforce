<div align="center">

# OS Hardening: Security Incident Report

**A network security investigation into a brute force attack and malware redirect, analysed with tcpdump as part of the Google Cybersecurity Professional Certificate**

![tcpdump](https://img.shields.io/badge/tcpdump-Traffic_Analysis-1E90FF?style=for-the-badge&logo=gnubash&logoColor=white)
![HTTP](https://img.shields.io/badge/Protocol-HTTP_Port_80-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![DNS](https://img.shields.io/badge/Protocol-DNS_UDP_53-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![NIST](https://img.shields.io/badge/Focus-Incident_Response-A22846?style=for-the-badge&logo=springsecurity&logoColor=white)
![Google](https://img.shields.io/badge/Google-Cybersecurity_Certificate-34A853?style=for-the-badge&logo=google&logoColor=white)

---

</div>

## The Incident

A former employee of **yummyrecipesforme.com** executed a brute force attack against the site's administrative account, which was still using a **default password**. Once inside, the attacker:

1. Embedded JavaScript in the source code prompting visitors to download a malicious executable disguised as a browser update
2. Changed the admin password, locking the legitimate owner out
3. Redirected anyone who ran the file to a spoofed site, **greatrecipesforme.com**, hosting malware

Customers reported the website address changing and their computers slowing down after running the file. My job: investigate in a sandbox, trace the attack through captured network traffic, and produce a formal incident report.

---

## Investigation Approach

| Step | Action |
|---|---|
| 1 | Created a sandboxed virtual machine to safely observe the suspicious behaviour |
| 2 | Ran **tcpdump** to capture DNS and HTTP traffic while visiting the site |
| 3 | Accepted the malicious download to replicate the customer experience |
| 4 | Analysed the traffic log to reconstruct the full attack chain |

---

## Attack Chain from the Traffic Log

| Time | Event |
|---|---|
| `14:18:32` | DNS request (port 52444) resolves yummyrecipesforme.com → `203.0.113.22` |
| `14:18:36` | TCP handshake `[S]` / `[S.]` with the site over **port 80**, then `HTTP GET / HTTP/1.1` — the likely malware download |
| `14:20:32` | Sudden second DNS request resolves greatrecipesforme.com → `192.0.2.17` — the redirect has triggered |
| `14:25:29` | New TCP connection (source port 56378) and HTTP traffic to the **spoofed website** |

The mid-session change in destination and source ports confirmed the downloaded file contained code redirecting browsers from the legitimate site to the attacker-controlled spoof.

### TCP Flags Reference

| Flag | Meaning |
|---|---|
| `[S]` | Connection Start (SYN) |
| `[S.]` | Connection acknowledged (SYN-ACK) |
| `[P.]` | Data Push |
| `[F]` | Connection Finish |
| `[R]` | Connection Reset |

---

## Protocols Identified

- **HTTP (port 80)** — the application layer protocol used to communicate with both the legitimate and spoofed websites, and the channel through which the malicious file was delivered
- **DNS (UDP port 53)** — used to resolve both domains during the attack chain, and where the redirect first became visible in the logs

---

## Recommendations

The attack succeeded because the admin password was never changed from the default and no brute force protections existed.

| Control | Why |
|---|---|
| **Strong password policy** | Longer passwords with special characters, numbers, and capitals; mandatory change from defaults |
| **Multi-factor authentication (MFA)** | A guessed password alone is no longer enough to gain access |
| **Login attempt controls** | Account lockouts and rate limiting stop repeated password guessing at the source |

---

## Skills Demonstrated

![Skill](https://img.shields.io/badge/tcpdump_Log_Analysis-informational?style=flat-square)
![Skill](https://img.shields.io/badge/TCP_Flag_Interpretation-informational?style=flat-square)
![Skill](https://img.shields.io/badge/DNS_%26_HTTP_Identification-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Sandbox_Analysis-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Incident_Documentation-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Brute_Force_Remediation-informational?style=flat-square)

---

## Full Report

The complete incident report is in this repository: [`OS_Hardening_Security_Incident_Report.pdf`](./OS_Hardening_Security_Incident_Report.pdf)

---

<div align="center">

Made with tcpdump, a sandbox VM and a suspicious download

</div>

---

<div align="center">

Part of my portfolio: **[ugartificalg8djpg.github.io](https://ugartificalg8djpg.github.io/)**

</div>
