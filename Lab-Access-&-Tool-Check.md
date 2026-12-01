## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Attacking-AD)

### Lab Network Diagram: 

| Host | IP (mesh) | Role | 
| -- | -- | -- | 
| kali | 192.168.77.60 | Your attacker box (Proxmox VM). impacket, Metasploit, john, hashcat, faketime. All attacker commands start here. | 
| ws08-win11 | 192.168.77.100 | Windows 11 client — the only Windows workstation. Initial-access target and pivot host for lateral movement. | 
| ws08-dc | 192.168.77.53 | Domain Controller (Server 2025 Core): AD DS + DNS + KDC. Holds every account's keys. | 

# Task 1 Steps: 
### 1. Login into the Kali VM and RDP into the network via terminal.
```
xfreerdp3 /v:192.168.77.100 /u:student01 /p:ChamplainWaze! /cert:ignore
```
<img width="936" height="342" alt="image" src="https://github.com/user-attachments/assets/2f665b89-256a-4c7d-81da-59b897fdbb95" />

***
<img width="536" height="199" alt="image" src="https://github.com/user-attachments/assets/6ab7080c-e386-43c5-bc5e-8216f6257764" />

# TASK 1: Lab Access & Tool Check
### Submit probe output showing 88/389/445 reachable and your mesh IP, plus your hand-drawn map.







