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

### 1: 
1. The exact command you ran
   * `id`
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * Commands such as `id` are useful to attackers because they reveal active users on the system that they can then use other enumeration commands to gather more information about the listed users. 

4. The MITRE ATT&CK technique ID\
   * **T1033** – System Owner/User Discovery 
      * Tactic: Discovery
   * **T1087.001** – Account Discovery: Local Account 
      * Tactic: Discovery

### 2: 
1. The exact command you ran
   * `ps aux`
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * The `ps aux` command is useful to attackers because it reveals a list of all running processes on Linux and Unix systems. It shows information about the running processes, applications, and the user accounts that are executing them. 

4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1057** 
   * Technique Name: **Process Discovery**
   * Tactic: **Discovery**


### 3: 
1. The exact command you ran
   * `sudo ss -tupna`
2. Screenshot of command:


***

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

### 4: 
1. The exact command you ran
   * `systemctl list-units --type=service --state=running`
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * The output of `systemctl list-units --type=service --state=running` reveals to an attacker a map of all background running processes. and helps to figure out what software or security tools are actively running on the host.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1007**
   * Technique Name:  System Service Discovery

### 5: 
1. The exact command you ran
   * `cat /etc/passwd`
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * The output of `cat /etc/passwd` reveals to an attacker user accounts, user IDs (UIDs), group IDs (GIDs), home directories, and default shells. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1087.001**
   * Technique Name: **Account Discovery**

### 6: 
1. The exact command you ran
   * `cat /etc/group`
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * Attackers use the command `cat /etc/group` because they can get a complete list of local user groups and their member accounts directly from the config file. This will then help them identify privileged groups and the members bringing them one step closer to lateral movement.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1069.001**
   * Technique Name: **Permission Groups Discovery**
   * Tactic: **Discovery**

### 7: 
1. The exact command you ran
   * `members sudo`
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * The output of `members sudo` shows attackers which accounts have admin privileges, so they know which users to target for credential theft or impersonation to escalate to root. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1069.001**
   * Technique Name: **Permission Groups Discovery**
   * Tactic: **Discovery**

### 8: 
1. The exact command you ran
   * `ip address show`
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * The output of `ip address show` reveals to attackers the host network interfaces, IP addresses, and subnets, telling them what internal networks the machine can reach and where to look for other targets. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1016**
   * Technique Name: **System Network Configuration Discovery**
   * Tactic: **Discovery**


### 9: 
1. The exact command you ran
   * `sudo firewall-cmd --list-all`
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * The command `sudo firewall-cmd --list-all` reveals to an attacker which ports, services, and rules the host firewall allows or blocks, so they know which traffic will get through and what traffic will look suspicious. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1518.001**
   * Technique Name: **Software Discovery**
   * Tactic: **Discovery**

### 10: 
1. The exact command you ran
   * `ip neigh show`
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * The command `ip neigh show` dumps the ARP/ neighbor cache, which reveals to an attacker the IP and MAC addresses of other machines on the local network that the host has recently talked to. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1018**
   * Technique Name: **Remote System Discovery**
   * Tactic: **Discovery**

### 11: 
1. The exact command you ran
   * `sudo smbstatus`
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * The output of the command `sudo smbstatus` reveals to an attacker who is currently connected to the Samba server, from which machines, which shares they are using, and which files they have locked.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1049**
   * Technique Name: **System Network Connections Discovery**
   * Tactic: **Discovery**

### 12: 
1. The exact command you ran
   * `uname -a`
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * The output of `uname -a` reveals to attackers the hostname, kernel version, architecture, and OS build, allowing them to look up kernel exploits that work against the version so they can escalate privileges. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1082**
   * Technique Name: **System Information Discovery**
   * Tactic: **Discovery**
