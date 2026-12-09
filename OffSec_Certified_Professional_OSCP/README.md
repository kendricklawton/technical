# OffSec Certified Professional (OSCP / PEN-200) — Complete Mastery Curriculum

## Overview & Exam Blueprint

The **OffSec Certified Professional (OSCP)** is the premier hands-on penetration testing certification. Unlike multiple-choice exams, the OSCP requires you to compromise live target machines across a simulated enterprise network within a **23-hour and 45-minute practical exam window**, followed by **24 hours to submit a professional penetration test report**.

### Official Exam Scoring (OSCP+, 100 Raw Points; Scaled Pass Mark 400/500)
- **Active Directory Set (40 Points — 3 Machines, Assumed Breach):**
  - You start with a **provided low-privilege domain username and password**. Points are awarded per machine: **10 + 10 + 20** (the Domain Controller is worth 20), so partial progress through the set still scores.
- **Standalone Machines (60 Points — 3 Machines @ 20 Points Each):**
  - Each standalone machine awards **10 points** for initial low-privilege access (`local.txt`) and **10 points** for privilege escalation to `root` or `NT AUTHORITY\SYSTEM` (`proof.txt`).
- **Pass Mark — Scaled Scoring:** For exams starting on or after **1 December 2026 (08:00 GMT)**, raw points are equated to a **100–500 scale and 400 passes**. The raw points needed depend on the difficulty of the exam set you receive (it can be above or below 70), and you only ever see the scaled score; results arrive within 15 business days. Exams taken before that date used the fixed 70/100 raw threshold. There are **no bonus points** (removed 1 November 2024).
- **Proof Rules:** Show `local.txt`/`proof.txt` with `type`/`cat` from an **interactive shell** (not a web shell) and include `ip a`/`ipconfig` in the same screenshot.
- **Report:** PDF inside a `.7z` archive named `OSCP-OS-XXXXX-Exam-Report.7z` (≤200 MB), uploaded at upload.offsec.com within 24 hours after the exam ends.
- **Exam Restrictions:**
  - **Strictly Prohibited:** spoofing of any kind (IP, ARP, DNS, NBNS/LLMNR — so `Responder` poisoning is out), commercial tools (Metasploit Pro, Burp Suite Pro), automatic exploitation tools (`db_autopwn`, `browser_autopwn`, `sqlmap`, SQLninja), mass vulnerability scanners (Nessus, NeXpose, OpenVAS, Canvas, Core Impact, SAINT), and AI chatbots/LLMs (OffSec KAI, ChatGPT, Gemini, DeepSeek and similar).
  - **Allowed examples:** Nmap with NSE scripts, Nikto, Burp Suite Community, DirBuster/feroxbuster-style content discovery, and machine reverts (24 per exam, with one reset of the counter).
  - **Metasploit Usage Restriction:** `msfconsole` (`exploit/*`, `auxiliary/*`, `post/*`, and `meterpreter` payloads) may only be used against **ONE single target machine** of your choice (no Metasploit pivoting through other hosts). `msfvenom` payload generation and `exploit/multi/handler` for catching shells are allowed against all targets.

---

## Curriculum Architecture

- [OSCP Master Cheat Sheet](./OSCP_Master_Cheat_Sheet.md) — Rapid-reference command bible for Enumeration, Web Exploitation, Active Directory, PrivEsc, and Tunneling.
- **Domain 1: Active Information Gathering, Service Enumeration & Web Exploitation**
  - [Study Guide](./Domain_1_Enumeration_Web_Exploitation/Study_Guide.md)
  - [Hands-On Lab Exercises](./Domain_1_Enumeration_Web_Exploitation/Exercises.md)
  - [Reference White Papers](./Domain_1_Enumeration_Web_Exploitation/White_Papers.md)
  - [Quiz 1: Service Enumeration & Web Exploitation Mastery](./Domain_1_Enumeration_Web_Exploitation/Quiz_1.md)
  - [Quiz 2: LFI, RFI, File Upload & SSTI Chains](./Domain_1_Enumeration_Web_Exploitation/Quiz_2.md)
  - [Quiz 3: Manual SQL Injection & Command Injection](./Domain_1_Enumeration_Web_Exploitation/Quiz_3.md)
- **Domain 2: Linux Privilege Escalation & Post-Exploitation**
  - [Study Guide](./Domain_2_Linux_Privilege_Escalation/Study_Guide.md)
  - [Hands-On Lab Exercises](./Domain_2_Linux_Privilege_Escalation/Exercises.md)
  - [Reference White Papers](./Domain_2_Linux_Privilege_Escalation/White_Papers.md)
  - [Quiz 1: SUID, Capabilities & Sudo Exploitation](./Domain_2_Linux_Privilege_Escalation/Quiz_1.md)
  - [Quiz 2: Cron Jobs, PATH Hijacking & Wildcard Injection](./Domain_2_Linux_Privilege_Escalation/Quiz_2.md)
  - [Quiz 3: Containers, NFS & Kernel Escalation](./Domain_2_Linux_Privilege_Escalation/Quiz_3.md)
- **Domain 3: Windows Privilege Escalation & Token Manipulation**
  - [Study Guide](./Domain_3_Windows_Privilege_Escalation/Study_Guide.md)
  - [Hands-On Lab Exercises](./Domain_3_Windows_Privilege_Escalation/Exercises.md)
  - [Reference White Papers](./Domain_3_Windows_Privilege_Escalation/White_Papers.md)
  - [Quiz 1: Token Privileges (`SeImpersonate`, `SeBackup`)](./Domain_3_Windows_Privilege_Escalation/Quiz_1.md)
  - [Quiz 2: Service Misconfigurations, Unquoted Paths & DLL Hijacking](./Domain_3_Windows_Privilege_Escalation/Quiz_2.md)
  - [Quiz 3: Registry Abuse, Credential Harvesting & UAC Bypass](./Domain_3_Windows_Privilege_Escalation/Quiz_3.md)
- **Domain 4: Active Directory Enumeration, Lateral Movement & Domain Dominance**
  - [Study Guide](./Domain_4_Active_Directory_Exploitation/Study_Guide.md)
  - [Hands-On Lab Exercises](./Domain_4_Active_Directory_Exploitation/Exercises.md)
  - [Reference White Papers](./Domain_4_Active_Directory_Exploitation/White_Papers.md)
  - [Quiz 1: BloodHound, Kerberoasting & AS-REP Roasting](./Domain_4_Active_Directory_Exploitation/Quiz_1.md)
  - [Quiz 2: Lateral Movement (Pass-the-Hash, Overpass-the-Hash, WinRM/WMI/DCOM)](./Domain_4_Active_Directory_Exploitation/Quiz_2.md)
  - [Quiz 3: ACL Abuse, Delegation, ADCS & DCSync](./Domain_4_Active_Directory_Exploitation/Quiz_3.md)
- **Domain 5: Network Pivoting, Port Forwarding, Client-Side Attacks & Exploit Modification**
  - [Study Guide](./Domain_5_Pivoting_Tunneling_Exploit_Dev/Study_Guide.md)
  - [Hands-On Lab Exercises](./Domain_5_Pivoting_Tunneling_Exploit_Dev/Exercises.md)
  - [Reference White Papers](./Domain_5_Pivoting_Tunneling_Exploit_Dev/White_Papers.md)
  - [Quiz 1: Ligolo-ng, Chisel & Dynamic SOCKS Proxies](./Domain_5_Pivoting_Tunneling_Exploit_Dev/Quiz_1.md)
  - [Quiz 2: Client-Side Attacks, File Transfers & Living Off The Land](./Domain_5_Pivoting_Tunneling_Exploit_Dev/Quiz_2.md)
  - [Quiz 3: Public Exploit Adaptation, Shellcode Fixing & Cross-Compilation](./Domain_5_Pivoting_Tunneling_Exploit_Dev/Quiz_3.md)
- **Full-Length Mock Exam Simulations**
  - [Practice Exams Overview](./Practice_Exams/README.md)
  - [Practice Exam 1: Complete 24-Hour Enterprise AD + 3 Standalone Simulation](./Practice_Exams/Practice_Exam_1.md)
  - [Practice Exam 2: Multi-Pivot Hybrid AD Forest & Hardened Standalone Simulation](./Practice_Exams/Practice_Exam_2.md)
  - [Practice Exam 3: Web-Heavy Initial Access, ADCS Escalation & Container Escape Simulation](./Practice_Exams/Practice_Exam_3.md)
