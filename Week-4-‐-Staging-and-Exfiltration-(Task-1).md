## [Main Doc😱](https://github.com/sophialevasseur/SEC-335/wiki/Week-4-%E2%80%90-Staging-and-Exfiltration)

<img width="473" height="127" alt="image" src="https://github.com/user-attachments/assets/c95e6d47-b1a9-484b-a93c-2c6b1116fcf6" />

***
# Commands 
| # | Description| Command |
| -- | -- | -- |
| 1 | Current user, groups, and privileges | `whoami /all` |
| 2 | Running processes | `tasklist /v` |
| 3 | Open network sockets and connections | `netstat -ano` |
| 4 | Running services | `sc.exe query` |
| 5 | All local user accounts | `net user` |
| 6 | All local groups | `net localgroup` |
| 7 | Users in the Administrators group | `net localgroup administrator` |
| 8 | Network configuration (IP, gateway, DNS) | `ipconfig /all` |
| 9 | Firewall policies | `netsh advfirewall firewall show rule name=all` |
| 10 | ARP table | `arp -a` |
| 11 | SMB sessions | `net session` |
| 12 | System information | `systeminfo` |

## [🫶Enumerate.ps1🫶](https://github.com/sophialevasseur/SEC-335/blob/main/Week%204/enumerate.ps1)

# 5 Additional LOLBins: 
| # | LOLBin | Command| Description | Attacker Desire | 
| -- | -- | -- | -- | -- |
| 1 | where.exe | `where /r C:\ *.txt` | Looks for all text files on the system | An attacker could search for sensitive files like passwords, configs, or keys |
| 2 | reg.exe | `reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` | Queries startup registry keys revealing persistence mechanisms | Querying startup registry keys shows an attacker what persistence mechanisms already exist |
| 3 | nslookup.exe | `nslookup google.com` | DNS resolution info revealing DNS server being used | Reveals the internal DNS server being used |
| 4 | wmic.exe | `wmic os get caption,version,buildnumber` | Queries OS information through WMI | Can be run remotely against other machines making it powerful for lateral movement |
| 5 | dsquery.exe | `dsquery user` | Queries Active Directory for all users and groups | Attacker can identify high value targets like Domain Admins |

