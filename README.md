# Lab 5 – TryHackMe Vulnversity Walkthrough

## 1. Introduction

This lab focuses on identifying and exploiting vulnerabilities in a Linux-based machine through the TryHackMe Vulnversity room. The practical exercise covers reconnaissance, directory enumeration, web application exploitation and privilege escalation within a controlled environment.

## 2. Objectives

- Identify open ports and running services using Nmap.
- Discover hidden web directories using Gobuster.
- Investigate file upload vulnerabilities.
- Understand reverse shell connections.
- Identify insecure SUID permissions.
- Retrieve the user and root flags.

## 3. Target Information

| Information | Details |
|---|---|
| Platform | TryHackMe |
| Room | Vulnversity |
| Target IP | 10.49.147.49 |
| AttackBox IP | 10.49.107.238 |
| Operating System | Ubuntu Linux |
| Web Server Port | 3333 |

## 4. Tools Used

- Nmap
- Gobuster
- Netcat
- Mozilla Firefox
- Linux Terminal

## 5. Methodology

The penetration testing process was divided into four main phases:

1. Reconnaissance
2. Directory Enumeration
3. Web Application Exploitation
4. Privilege Escalation

## 6. Step-by-Step Walkthrough

### Step 1: Machine Deployment

The vulnerable machine and AttackBox were successfully deployed through the TryHackMe platform to establish the testing environment.

### Step 2: Reconnaissance

Nmap was used to identify active services and open ports on the target machine.

| Port | Service | Version |
|---|---|---|
| 21 | FTP | vsftpd 3.0.5 |
| 22 | SSH | OpenSSH 8.2p1 |
| 139 | NetBIOS | Samba 4.6.2 |
| 445 | NetBIOS | Samba 4.6.2 |
| 3128 | HTTP Proxy | Squid 4.10 |
| 3333 | HTTP | Apache 2.4.41 |

A total of six open ports were discovered.

### Step 3: Directory Enumeration

Gobuster was used to discover hidden directories within the web application.

The following directories were identified:

- /images
- /css
- /js
- /internal

The internal directory contained a file upload functionality that became the main focus of further testing.

### Step 4: Webserver Exploitation

The file upload functionality was found to have insufficient file validation. A reverse shell connection was successfully established within the authorized lab environment.

The webserver session was running under the www-data account, and the user flag was successfully retrieved from Bill's home directory.

### Step 5: Privilege Escalation

An examination of SUID permissions revealed an insecure configuration involving the /bin/systemctl binary.

The misconfiguration allowed privileged execution within the vulnerable machine, resulting in successful retrieval of the root flag.

## 7. Key Findings

| Finding | Result |
|---|---|
| Open Ports | 6 |
| Squid Proxy Version | 4.10 |
| Web Server Port | 3333 |
| Upload Directory | /internal/ |
| Blocked Extension | .php |
| Accepted Extension | .phtml |
| Webserver User | bill |
| Vulnerable SUID Binary | /bin/systemctl |

## 8. Lab Completion

- Tasks Completed: 5/5
- Points Earned: 104
- User Flag: Successfully retrieved
- Root Flag: Successfully retrieved
- Room Status: Completed

## 9. Full Walkthrough and Screenshot Evidence

The complete report contains detailed explanations, terminal outputs, screenshot evidence and the retrieved flags.

**[View Full Lab 5 Report (PDF)](./Lab5_Vulnversity.pdf)**

## 10. Conclusion

This lab provided practical experience in identifying security weaknesses within a vulnerable Linux system. It demonstrated how insufficient file upload validation and improper file permissions can lead to unauthorized access and privilege escalation.

The exercise also highlighted the importance of secure application development, proper access control and regular security assessments.

## 11. Reference

- [TryHackMe – Vulnversity](https://tryhackme.com/room/vulnversity)

---

*This walkthrough was completed for educational purposes within an authorized TryHackMe laboratory environment.*
