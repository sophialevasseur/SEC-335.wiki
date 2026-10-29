## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Living-Off-the-Land-on-Linux-%E2%80%90-Host-Enumeration)

# Directions: 
* Find the native Linux command to run each item below; some are likely tools you have already used in earlier labs. 
* Run each command as your standard lab user. 
* Redirect output to files in /tmp/enumeration/ (create this folder if it doesn't exist). 
* Save all the commands to a shell script (bash).


| # | Command | Description |
| -- | -- | -- |
| 1 | `id` | Current user, groups, and privileges |
| 2 | `ps aux` | Running processes |
| 3 | `sudo ss -tupna` | Open network sockets and connections |
| 4 | `systemctl list-units --type=service --state=running` | Running services |
| 5 | `cat /etc/passwd` | All local user accounts |
| 6 | `cat /etc/group` | All local groups |
| 7 | `members sudo`| Users in the sudo (administrators) group |
| 8 | `ip address show` or `ip a` | Network configuration (IP, gateway, DNS) |
| 9 | `sudo firewall-cmd --list-all` | Firewall policies |
| 10 | `ip neigh show` | ARP table |
| 11 | `sudo smbstatus` | SMB sessions |
| 12 | `uname -a` | System information |

### 1: Current user, groups, and privileges ✅ 
1. The exact command you ran
   * `id`
2. Screenshot of command:
<img width="501" height="196" alt="image" src="https://github.com/user-attachments/assets/73061288-9285-4fa8-b9db-cb070c67ae05" />

3. What the output reveals to an attacker:
   * Commands such as `id` are useful to attackers because they reveal active users on the system that they can then use other enumeration commands to gather more information about the listed users. 

4. The MITRE ATT&CK technique ID\
   * **T1033** – System Owner/User Discovery 
      * Tactic: Discovery
   * **T1087.001** – Account Discovery: Local Account 
      * Tactic: Discovery

***

### 2: Running processes ✅  
1. The exact command you ran
   * `ps aux`
2. Screenshot of command:
<img width="515" height="246" alt="image" src="https://github.com/user-attachments/assets/b04d5218-a1a8-4b21-8cb9-bf02e9726d47" /> 

3. What the output reveals to an attacker:
   * The `ps aux` command is useful to attackers because it reveals a list of all running processes on Linux and Unix systems. It shows information about the running processes, applications, and the user accounts that are executing them. 

4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1057** 
   * Technique Name: **Process Discovery**
   * Tactic: **Discovery**

***

### 3: Open network sockets and connections ✅ 
1. The exact command you ran
   * `sudo ss -tupna`
2. Screenshot of command:
<img width="578" height="322" alt="image" src="https://github.com/user-attachments/assets/30ab15dd-57b3-474a-8709-2cc0871fd96d" />

3. What the output reveals to an attacker:
   * The linux enumeration command `sudo ss -tupna` reveals a list of all TCP and UDP sockets with their owning processes. Essentially attackers will be able to see all the active connections and listening services on a host. 

```
What the flags mean: 
   * -t: Displays TCP sockets.
   * -u: Displays UDP sockets.
   * -p: Shows the process name and PID utilizing the socket (requires sudo).
   * -n: Shows numeric port numbers and IP addresses instead of resolving names.
   * -a: Displays all sockets (both listening and established connections).
```
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1049**
   * Technique Name: **System Network Connections Discovery**
   * Tactic: **Discovery**

***

### 4: Running services ✅ 
1. The exact command you ran
   * `systemctl list-units --type=service --state=running`
2. Screenshot of command:
<img width="504" height="218" alt="image" src="https://github.com/user-attachments/assets/bfb7984a-bab5-49ce-90dd-5428826f45d7" />

3. What the output reveals to an attacker:
   * The output of `systemctl list-units --type=service --state=running` reveals to an attacker a map of all background running processes. and helps to figure out what software or security tools are actively running on the host.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1007**
   * Technique Name:  System Service Discovery

***

### 5: All local user accounts ✅ 
1. The exact command you ran
   * `cat /etc/passwd`
2. Screenshot of command:
<img width="386" height="201" alt="image" src="https://github.com/user-attachments/assets/645730f0-fec5-4500-a9aa-3f1344f066e3" />

3. What the output reveals to an attacker:
   * The output of `cat /etc/passwd` reveals to an attacker user accounts, user IDs (UIDs), group IDs (GIDs), home directories, and default shells. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1087.001**
   * Technique Name: **Account Discovery**

***

### 6: All local groups ✅ 
1. The exact command you ran
   * `cat /etc/group`
2. Screenshot of command:
<img width="272" height="227" alt="image" src="https://github.com/user-attachments/assets/118cdf3a-fb68-4b2f-bfbf-64086fa341e9" />

3. What the output reveals to an attacker:
   * Attackers use the command `cat /etc/group` because they can get a complete list of local user groups and their member accounts directly from the config file. This will then help them identify privileged groups and the members bringing them one step closer to lateral movement.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1069.001**
   * Technique Name: **Permission Groups Discovery**
   * Tactic: **Discovery**

***

### 7: Users in the sudo (administrators) group ✅ 
1. The exact command you ran
   * `members sudo`
2. Screenshot of command:
<img width="212" height="73" alt="image" src="https://github.com/user-attachments/assets/69572578-4201-4791-b033-63eeea2207a3" />

3. What the output reveals to an attacker:
   * The output of `members sudo` shows attackers which accounts have admin privileges, so they know which users to target for credential theft or impersonation to escalate to root. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1069.001**
   * Technique Name: **Permission Groups Discovery**
   * Tactic: **Discovery**

***

### 8: Network configuration (IP, gateway, DNS) ✅ 
1. The exact command you ran
   * `ip address show`
2. Screenshot of command:
<img width="614" height="338" alt="image" src="https://github.com/user-attachments/assets/208ea273-2f5c-4aa0-bc51-f1ad5c65ce34" />

3. What the output reveals to an attacker:
   * The output of `ip address show` reveals to attackers the host network interfaces, IP addresses, and subnets, telling them what internal networks the machine can reach and where to look for other targets. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1016**
   * Technique Name: **System Network Configuration Discovery**
   * Tactic: **Discovery**

***

### 9: Firewall policies ✅ 
1. The exact command you ran
   * `sudo firewall-cmd --list-all`
2. Screenshot of command:
<img width="467" height="71" alt="image" src="https://github.com/user-attachments/assets/5ca68751-9d60-4fbb-95fa-c7ad8d8bb987" />

3. What the output reveals to an attacker:
   * The command `sudo firewall-cmd --list-all` reveals to an attacker which ports, services, and rules the host firewall allows or blocks, so they know which traffic will get through and what traffic will look suspicious. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1518.001**
   * Technique Name: **Software Discovery**
   * Tactic: **Discovery**

***

### 10: ARP table ✅ 
1. The exact command you ran
   * `ip neigh show`
2. Screenshot of command:
<img width="414" height="83" alt="image" src="https://github.com/user-attachments/assets/86eb0985-9b01-48ba-b75f-dd5b61e96a9d" />

3. What the output reveals to an attacker:
   * The command `ip neigh show` dumps the ARP/ neighbor cache, which reveals to an attacker the IP and MAC addresses of other machines on the local network that the host has recently talked to. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1018**
   * Technique Name: **Remote System Discovery**
   * Tactic: **Discovery**

***

### 11: SMB sessions ✅ 
1. The exact command you ran
   * `sudo smbstatus`
2. Screenshot of command:
<img width="620" height="267" alt="image" src="https://github.com/user-attachments/assets/34ee7caa-6a76-43c6-afa3-b7abd682d241" />

3. What the output reveals to an attacker:
   * The output of the command `sudo smbstatus` reveals to an attacker who is currently connected to the Samba server, from which machines, which shares they are using, and which files they have locked.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1049**
   * Technique Name: **System Network Connections Discovery**
   * Tactic: **Discovery**


***

### 12: System Information ✅ 
1. The exact command you ran
   * `uname -a`
2. Screenshot of command:
<img width="648" height="59" alt="image" src="https://github.com/user-attachments/assets/6f714c83-abaa-4b98-9941-4105d6542c9e" />

3. What the output reveals to an attacker:
   * The output of `uname -a` reveals to attackers the hostname, kernel version, architecture, and OS build, allowing them to look up kernel exploits that work against the version so they can escalate privileges. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1082**
   * Technique Name: **System Information Discovery**
   * Tactic: **Discovery**
