# 🔐 Cybersecurity Home Lab Environment

A complete virtual penetration testing lab built from scratch for hands-on security training and certification preparation.

![Lab Architecture](screenshots/01-lab-setup/57-final-lab-architecture.png)

## 📋 Overview

Built using VMware Workstation Pro on EndeavourOS Linux with NAT isolation from the host network (internally a single flat subnet, not segmented).

## 🏗️ Architecture

**Host System:**
- OS: EndeavourOS Linux (Arch-based) + KDE Plasma
- Virtualization: VMware Workstation Pro 17.6.4
- Hardware: AMD Ryzen 7 9800X3D, 64GB DDR5-6400
- Network: NAT (192.168.161.0/24)

**Virtual Machines:**

| VM | OS | Role | IP | Specs |
|----|----|------|-----|-------|
| Kali Linux | Kali 2025.4 | Attack Platform | .128 | 4GB RAM, 2 cores |
| Metasploitable 2 | Ubuntu 8.04 | Vulnerable Target | .129 | 512MB RAM, 1 core |
| WIN10-PC1 | Windows 10 Pro | Domain Client | .130 | 4GB RAM, 2 cores |
| WIN10-PC2 | Windows 10 Pro | Domain Client | .132 | 4GB RAM, 2 cores |
| WIN10-PC3 | Windows 10 Pro | Domain Client | .133 | 4GB RAM, 2 cores |
| Security Onion | Ubuntu-based | SIEM/IDS | .20 | 8GB RAM, 4 cores |
| DC01 | Windows Server 2022 | Domain Controller | .10 | 4GB RAM, 2 cores |

## 🎯 Scenarios Completed

### 1. Metasploitable 2 Exploitation
**Objective:** Compromise target and obtain root access

**Attack Chain:**
- Reconnaissance: `nmap -sV` discovered vsftpd 2.3.4
- Exploitation: Metasploit Framework (CVE-2011-2523)
- Post-Exploitation: Root shell access, system enumeration

**Result:** ✅ Full system compromise

**Tools:** nmap, Metasploit Framework, meterpreter

[📄 Full Documentation](docs/scenarios/scenario-1.txt)

![Exploitation Success](screenshots/03-exploitation/02-exploit-configured.png)

---

### 2. Windows SMB Enumeration
**Objective:** Discover and access network shares

**Attack Chain:**
- Port Scanning: Identified SMB ports (139, 445)
- Share Discovery: `smbclient` enumeration
- Access: Authenticated with weak credentials
- File Operations: Upload/download capability

**Result:** ✅ File-level access to shares

**Tools:** nmap, smbclient, PowerShell

[📄 Full Documentation](docs/scenarios/scenario-2.txt)

![SMB Access](screenshots/03-exploitation/06-smb-authenticated.png)

---

### 3. Network Traffic Analysis
**Objective:** Capture and analyze attack signatures

**Activities:**
- Traffic Capture: Wireshark on attack interface
- Attack Re-execution: vsftpd exploitation while capturing
- Analysis: FTP protocol inspection, backdoor connection identification
- Signature Detection: TCP stream analysis

**Result:** ✅ Attack patterns identified

**Tools:** Wireshark, tcpdump, display filters

[📄 Full Documentation](docs/scenarios/scenario-3.txt)

![Wireshark Analysis](screenshots/05-Network-analysis/04-tcp-stream.png)

## 🛠️ Skills Demonstrated
---

### 4. Kerberoasting Attack
**Objective:** Extract and crack Kerberos service tickets from Active Directory

**Attack Chain:**
- Setup: Service account (sqlsvc) created with SPN, added to Domain Admins
- Ticket Extraction: impacket-GetUserSPNs, executed as jsmith — an ordinary domain user with no special rights
- Password Cracking: Hashcat with rockyou.txt wordlist

**Result:** ✅ Password cracked — `Password@123`

**Tools:** impacket-GetUserSPNs, hashcat

[📄 Full Documentation](docs/scenarios/scenario-4.txt)

![Kerberoasting](screenshots/08-kerberoasting/03-password-cracked.png)

---

### 5. Pass-the-Hash Attack
**Objective:** Authenticate to Domain Controller using NTLM hash

**Attack Chain:**
- Privilege Use: cracked sqlsvc password used to authenticate (sqlsvc is a Domain Admin)
- Domain Dump (DCSync — T1003.006): impacket-secretsdump via DRSUAPI replication, dumped all domain hashes
- Authentication: crackmapexec used the Administrator hash without knowing the password

**Result:** ✅ Pwn3d! — Full domain compromise

**Tools:** impacket-secretsdump, crackmapexec

[📄 Full Documentation](docs/scenarios/scenario-5.txt)

![Pass-the-Hash](screenshots/09-pass-the-hash/02-pth-success.png)

---

### 6. SIEM Deployment & Attack Detection
**Objective:** Deploy Splunk SIEM and detect AD attacks in real-time

**Attack Chain:**
- SIEM Setup: Splunk Universal Forwarder on all domain machines
- Detection: Kerberoasting via Event ID 4769 (RC4-filtered)
- Detection: DCSync via Event ID 4662 (allowlist rule)
- Detection: Pass-the-Hash via Event ID 4624 (false positive found and corrected)
- Dashboard: SOC Detection Dashboard with real-time alerts

**Result:** ✅ Three detection rules built and validated against normal traffic

**Tools:** Splunk Enterprise, Splunk Universal Forwarder, impacket, crackmapexec

[📄 Full Documentation](docs/scenarios/scenario-6.txt)

![SIEM Detection](screenshots/10-splunk-siem/10-splunk-dashboard-live-data.png)

---

### 7. Incident Response & Network Forensics
**Objective:** Simulate a full domain compromise and conduct forensic investigation

**IR Chain:**
- Attack Simulation: Kerberoasting + DCSync + Pass-the-Hash on lab.local domain
- Splunk Analysis: Event ID 4769 (Kerberoasting) + 4662 (DCSync) + 4624 (Pass-the-Hash)
- Wireshark Analysis: NTLMSSP traffic capture and analysis
- IR Report: Full incident timeline and containment steps
- IR Playbook: Built response playbook for AD compromise

**Result:** ✅ Full forensic investigation completed

**Tools:** Splunk, Wireshark, impacket, crackmapexec

[📄 Full Documentation](docs/scenarios/scenario-7.txt)
[📄 IR Playbook](docs/ir-playbook.txt)

![IR Forensics](screenshots/12-phase4-ir/09-ir-wireshark-ntlm-capture.png)

---

**Offensive Security:**
- Network reconnaissance and enumeration
- Vulnerability exploitation (Metasploit Framework)
- Post-exploitation techniques
- Credential harvesting
- Lateral movement preparation

**Defensive Security:**
- Network traffic analysis
- Attack signature identification
- SIEM deployment (Security Onion)
- Incident detection methodology

**System Administration:**
- Linux administration (Arch/Debian-based)
- Windows 10 configuration
- VMware virtualization
- NAT-based network isolation

**OPSEC Implementation:**
- MAC address randomization
- Tor integration
- Command history obfuscation
- Timezone masking (UTC)

## 🔍 Key Findings

**Vulnerabilities Identified:**
- [CRITICAL] vsftpd 2.3.4 Backdoor (CVE-2011-2523)
- [HIGH] Weak SMB share permissions
- [MEDIUM] Plaintext protocol usage (FTP)
- [MEDIUM] Windows Firewall disabled

**Security Recommendations:**
- Update vulnerable services
- Implement strong authentication
- Enable SMB signing
- Deploy network monitoring (IDS/SIEM)
- Use encrypted protocols (SFTP/SSH)

[📄 Complete Findings Report](docs/findings.txt)

## 📚 Documentation

- [Lab Architecture](docs/architecture.txt)
- [Security Findings](docs/findings.txt)
- [Scenario 1: Metasploitable](docs/scenarios/scenario-1.txt)
- [Scenario 2: Windows SMB](docs/scenarios/scenario-2.txt)
- [Scenario 3: Traffic Analysis](docs/scenarios/scenario-3.txt)
- [Scenario 4: Kerberoasting](docs/scenarios/scenario-4.txt)
- [Scenario 5: Pass-the-Hash](docs/scenarios/scenario-5.txt)
- [Scenario 6: SIEM Detection](docs/scenarios/scenario-6.txt)
- [Scenario 7: Incident Response](docs/scenarios/scenario-7.txt)
- [IR Playbook](docs/ir-playbook.txt)

## 🎓 Certification Preparation

This lab supports preparation for:
- ✅ eCIR (EC-Council Certified Incident Responder)
- ✅ eCDFP (Certified Digital Forensics Professional)
- ✅ eCTHP (Certified Threat Hunting Professional)
- ✅ CEH (Certified Ethical Hacker)
- ✅ OSCP (Offensive Security Certified Professional)

**Skills align with:**
- SOC Analyst Level 1
- Junior Penetration Tester
- Security Operations roles

## 🔧 Tools Used

**Offensive:**
- Kali Linux 2025.4
- Metasploit Framework
- nmap
- smbclient
- meterpreter

**Defensive:**
- Wireshark
- Security Onion
- tcpdump
- Splunk Enterprise (SIEM)
- Splunk Universal Forwarder
- impacket (secretsdump, GetUserSPNs)
- crackmapexec

**Infrastructure:**
- VMware Workstation Pro 17.6.4
- EndeavourOS Linux

## 📊 Statistics

- **VMs Deployed:** 7
- **Scenarios Completed:** 7
- **Systems Compromised:** 2/2 targets (100%)
- **Screenshots:** 57+
- **Documentation Pages:** 10
- **PCAP Files:** 1

## 📦 Evidence Files

- [phase4-ir-capture.pcapng](captures/phase4-ir-capture.pcapng) — Phase 4 Incident Response network capture

## 🚀 Project Status

✅ All 4 phases completed successfully.
This lab is now a complete cybersecurity training environment covering offensive security, Active Directory attacks, SIEM detection, and incident response.

## 📝 License

This project is for educational purposes only. Do not use these techniques on systems you don't own or have explicit permission to test.

## 🤝 Connect

**LinkedIn:** [https://www.linkedin.com/in/bandar-amer/]
**GitHub:** [https://github.com/bandaramergit/]
**Portfolio:** [https://bandaramer.com/]

---

Built with 🔒 for cybersecurity education and hands-on learning.
