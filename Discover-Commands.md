## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Living-Off-the-Land-on-Linux-%E2%80%90-Host-Enumeration)

# Directions
The 12 commands above are the baseline. Real threat actors enumerating a Linux host, from commodity web-shell operators to state-sponsored groups, go further, hunting for escalation paths, stolen credentials, persistence mechanisms, and the defenses in their way. 
* For each item below, research and find the Linux command (or system file / proc path) an attacker would use, run it, and save its output to its own file in /tmp/enumeration/ using the same naming scheme as the first 12.


| # | Command | Description |
| -- | -- | -- |
| 13 | `sudo -l` | Sudo privileges granted to the current account, including NOPASSWD entries |
| 14 | `who` | Logged-in users, active sessions, and login history |
| 15 | `cat ~/.bash_history` | Shell command history left behind by local users |
| 16 | `env` | Environment variables of the current shell and running processes |
| 17 | `find / -perm -4000 -o -perm -2000` | SUID and SGID binaries on the filesystem |
| 18 | `getcap -r /` | File capabilities assigned to installed binaries |
| 19 | `crontab -l` | Scheduled tasks: cron jobs and systemd timers |
| 20 | `systemctl list-units --type=service` | Installed security tools and EDR agents, and whether they are running |
| 21 | `dpkg -l` | Installed software package inventory |
| 22 | `uname -a` | Kernel version and build information |
| 23 | `mount` | Mounted filesystems and free disk space |
| 24 | `cat /etc/ssh/sshd_config` | SSH keys, authorized_keys files, and SSH client/server configuration |
| 25 | `cat /etc/shadow` | Password hash store - permissions and readability |
| 26 | `journalctl -u ssh` | Authentication events and failed login attempts recorded in system logs |
| 27 | `docker ps` | Running containers and container runtime socket permissions |
| 28 | `sestatus` | SELinux or AppArmor status |
| 29 | `showmount -e` | Exported NFS / network file shares |
| 30 | `hostnamectl` | Hostname, FQDN, and configured domain membership |
| 31 | `find / -perm -0002 -type f` | World-writable files and directories in system locations |
| 32 | `lsof` | Files opened by running processes, including deleted-but-still-open files |

### 13: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 14: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 15: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 16: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 17: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 



### 18: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 19: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 20: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 21: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 



### 22: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 23: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 24: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 25: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 26: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 27: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 

### 28: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 29: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 30: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 31: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 


### 32: 
1. The exact command you ran
   * ``
2. Screenshot of command:


***

3. What the output reveals to an attacker:
   * 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: 
   * Technique Name: 
   * Tactic: 

