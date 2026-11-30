## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Attacking-AD)

## Lab Network Diagram: 

| Host | IP (mesh) | Role | 
| -- | -- | -- | 
| kali | 192.168.77.60 | Your attacker box (Proxmox VM). impacket, Metasploit, john, hashcat, faketime. All attacker commands start here. | 
| ws08-win11 | 192.168.77.100 | Windows 11 client — the only Windows workstation. Initial-access target and pivot host for lateral movement. | 
| ws08-dc | 192.168.77.53 | Domain Controller (Server 2025 Core): AD DS + DNS + KDC. Holds every account's keys. | 


# TASK 1 Submission: Lab Access & Tool Check
### Submit probe output showing 88/389/445 reachable and your mesh IP, plus your hand-drawn map.








