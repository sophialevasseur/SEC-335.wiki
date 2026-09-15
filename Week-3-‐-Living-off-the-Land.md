## [Module 3](https://github.com/sophialevasseur/SEC-335/wiki/Module-3)

# Task 1: LOLBin Identification and Documentation (25 points)
### Objective: 
Read both advisories and extract every LOLBin referenced. Update your Tech Journal mapping each binary to its legitimate purpose, abuse capability, and MITRE ATT&CK technique ID.

<img width="726" height="100" alt="image" src="https://github.com/user-attachments/assets/890c2161-24c7-47c5-ad62-2eec2db5495e" />

***
### Steps:
1. Open both advisories (ACSC and NSA/CISA PDF).
2. Scan for every Windows binary mentioned as abused by threat actors.
3. For each binary, record:
   * Binary name and full path (e.g., C:\Windows\System32\certutil.exe)
   * Its legitimate, intended function
   * How threat actors abuse it
   * The applicable MITRE ATT&CK technique and sub-technique ID (Search for the binary on the Mitre ATT&CK site)
4. Document at least 12 distinct LOLBins. Prioritize binaries that appear in both advisories.

| # | Binary | Path | Legitimate Purpose | Abuse Method | MITRE ATT&CK ID | MITRE ATT&CK technique | 
| - | - | - | - | - | - | - | 
| 1️⃣ | `powershell.exe` | C:\Windows\System32 \WindowsPowerShell\v1.0\powershell.exe | "Opens a new instance of the command prompt" | - | - | - | 
| 2️⃣ | `wmic.exe` | C:\Windows\System32\ntdsutil.exe | WMI command-line interface for system management | - | - | 
| 4️⃣ | `netsh.exe` | C:\Windows\System32\netsh.exe | Network configuration utility | - | - | -
| 5️⃣ | `vssadmin.exe` | C:\Windows\System32\vssadmin.exe | Network configuration utility| - | - | - |
| 6️⃣ | `certutil.exe`  | C:\Windows\System32\certutil.exe | Volume Shadow Copy Service admin tool | - | - | - |
| 7️⃣ | `reg.exe` | C:\Windows\System32\reg.exe | Certificate Services CLI (manage certs, encode/decode) | - | - | - |
| 8️⃣ | `netstat.exe` | C:\Windows\System32\netstat.exe | Registry editor CLI | - | - | - |
| 9️⃣ | `tasklist.exe`  | C:\Windows\System32\tasklist.exe | Displays active TCP/UDP connections and owning PIDs | - | - | - |
| 1️⃣0️⃣ | `net.exe` | C:\Windows\System32\net.exe | Lists running processes | - | - | - |
| 1️⃣1️⃣ | `quser.exe` | C:\Windows\System32\quser.exe | Manages user accounts, groups, and network shares | - | - | - |
| 1️⃣2️⃣ | `whoami.exe` | C:\Windows\System32\whoami.exe | - | - | - | - |
