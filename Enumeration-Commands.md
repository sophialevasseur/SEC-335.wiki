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
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
   * Commands such as `id` are useful to attackers because they reveal active users on the system that they can then use other enumeration commands to gather more information about the listed users. 
4. The MITRE ATT&CK technique ID\
   * **T1033** – System Owner/User Discovery 
      * Tactic: Discovery
   * **T1087.001** – Account Discovery: Local Account 
      * Tactic: Discovery

### 2: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID
   * **T1057**
   * 


### 3: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

* What the flags mean: 
   * -t: Displays TCP sockets.
   * -u: Displays UDP sockets.
   * -p: Shows the process name and PID utilizing the socket (requires sudo).
   * -n: Shows numeric port numbers and IP addresses instead of resolving names.
   * -a: Displays all sockets (both listening and established connections).


### 4: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID


### 5: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID


### 6: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID


### 7: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID


### 8: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID


### 9: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 10: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 11: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 12: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID
