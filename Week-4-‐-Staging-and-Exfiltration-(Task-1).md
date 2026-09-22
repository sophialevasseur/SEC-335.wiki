## [Main Doc😱](https://github.com/sophialevasseur/SEC-335/wiki/Week-4-%E2%80%90-Staging-and-Exfiltration)

<img width="473" height="127" alt="image" src="https://github.com/user-attachments/assets/c95e6d47-b1a9-484b-a93c-2c6b1116fcf6" />

***

# 🌲Enumeration LOLBins🌲
Find the native Windows command to run the commands below, some are likely from the LOLBins assignment. Run each command as the champuser account. Redirect output to files in C:\temp\ (create this folder if it doesn’t exist.). Save all the commands to a script (.bat or Powershell, your choice).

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
<img width="461" height="353" alt="image" src="https://github.com/user-attachments/assets/03e310cf-b7e7-420f-a1dc-58663eee4118" />

***
### 🔨Troubleshoot🔨
* If PowerShell scripts are blocked on your machine, run this command to enable: 
   * `Set-ExecutionPolicy RemoteSigned`
<img width="377" height="179" alt="image" src="https://github.com/user-attachments/assets/5095b6ab-82f4-4b17-aabf-6b0112d056ac" />

***
* Your script should run smoothly from there!
<img width="573" height="291" alt="image" src="https://github.com/user-attachments/assets/4bf2a918-13ae-4ceb-8952-1f1916bfba14" />

***

# 🌲Additional Research🌲
* Research and document 5 additional LOLBin commands useful for host enumeration. For each, provide:
   * The command and its flags
   * What information it gathers
   * Why an attacker would want that information
 
| # | LOLBin | Command| Description | Attacker Desire | 
| -- | -- | -- | -- | -- |
| 1 | where.exe | `where.exe notepad` | Looks for all text files on the system | An attacker could search for sensitive files like passwords, configs, or keys |
| 2 | reg.exe | `reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` | Queries startup registry keys revealing persistence mechanisms | Querying startup registry keys shows an attacker what persistence mechanisms already exist |
| 3 | nslookup.exe | `nslookup google.com` | DNS resolution info revealing DNS server being used | Reveals the internal DNS server being used |
| 4 | wmic.exe | `wmic os get caption,version,buildnumber` | Queries OS information through WMI | Can be run remotely against other machines making it powerful for lateral movement |
| 5 | dsquery.exe | `dsquery user` | Queries Active Directory for all users and groups | Attacker can identify high value targets like Domain Admins |

### ⚡where.exe⚡
<img width="278" height="92" alt="image" src="https://github.com/user-attachments/assets/23d1da92-9764-46c3-9011-9d3d6037c568" />

### ⚡reg.exe⚡
<img width="594" height="188" alt="image" src="https://github.com/user-attachments/assets/111c440a-7745-423e-916b-2a2a9f9fcc3d" />

### ⚡nslookup.exe⚡
<img width="556" height="256" alt="image" src="https://github.com/user-attachments/assets/1f40b522-05cb-4ecc-be85-56c79f148447" />

### ⚡wmic.exe⚡
<img width="406" height="107" alt="image" src="https://github.com/user-attachments/assets/1eddc215-9fa8-43a5-a707-3d124e247bfe" />

### ⚡dsquery.exe⚡
**Because AD is not installed on the VMs, my command came back with an error response, but it would typically show users on the domain and is crucial information for attackers.**
<img width="687" height="152" alt="image" src="https://github.com/user-attachments/assets/f545876d-e714-4dfa-95a5-da9f0fcfa685" />

# 🌲Compressing & Archiving🌲
## 🌞Compression🌞
After completing all enumeration commands, compress all output files into one archive using each of these compression tools from the “Lab Environment Setup.” 

### ⚡Create your file path⚡  
* `mkdir C:\temp\archives`
<img width="396" height="100" alt="image" src="https://github.com/user-attachments/assets/2b8556bf-de73-4b2d-94fe-021e2d465edd" />


### ⚡Download your 7zip/tar⚡
* **7-zip**
   * `"C:\Program Files\7-zip\7z.exe" a -tzip C:\temp\archives\enum_out_7z.zip C:\temp\*.txt`
* **Tar**
   * `tar -czvf C:\temp\archives\enum_out.tar.gz -C C:\temp *.txt`
<img width="820" height="272" alt="image" src="https://github.com/user-attachments/assets/c7e0bf41-69ab-4f4c-a480-b389c3ca5e40" />
<img width="609" height="243" alt="image" src="https://github.com/user-attachments/assets/aa33bdb1-f2b1-473a-85f9-0e512cefc4ac" />

### ⚡Compress and Archive!⚡
* Switch to Windows PowerShell ISE and run this
   * `Compress-Archive -Path C:\temp\*.txt -DestinationPath C:\temp\archives\enum_out_pscompress.zip`
<img width="839" height="176" alt="image" src="https://github.com/user-attachments/assets/68fdcd2b-c2f2-4ffa-a364-375748246fe6" />

* Compress all the files into a .ddf file and save as enum.ddf
   * [enum.ddf](https://github.com/sophialevasseur/SEC-335/blob/main/Week%204/enum.ddf)

* Run the ddf file with this command
   * `makecab /f C:\temp\enum.ddf`
<img width="517" height="202" alt="image" src="https://github.com/user-attachments/assets/d43f074d-50ba-4394-b509-e2ca722a6f15" />

***
<img width="740" height="260" alt="image" src="https://github.com/user-attachments/assets/03311882-9e33-45ee-b9a3-d0ffb8e92117" />
