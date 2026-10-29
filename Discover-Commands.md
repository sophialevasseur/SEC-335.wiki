## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Living-Off-the-Land-on-Linux-%E2%80%90-Host-Enumeration)

# Directions
The 12 commands above are the baseline. Real threat actors enumerating a Linux host, from commodity web-shell operators to state-sponsored groups, go further, hunting for escalation paths, stolen credentials, persistence mechanisms, and the defenses in their way. 
* For each item below, research and find the Linux command (or system file / proc path) an attacker would use, run it, and save its output to its own file in /tmp/enumeration/ using the same naming scheme as the first 12.


| # | Command | Description |
| -- | -- | -- |
| 13 | `sudo -l` | Sudo privileges granted to the current account, including NOPASSWD entries |
| 14 | `w` | Logged-in users, active sessions, and login history |
| 15 | `cat ~/.bash_history` | Shell command history left behind by local users |
| 16 | `env` | Environment variables of the current shell and running processes |
| 17 | `find / -perm -4000 -type f 2>/dev/null` | SUID and SGID binaries on the filesystem |
| 18 | `getcap -r / 2>/dev/null` | File capabilities assigned to installed binaries |
| 19 | `systemctl list-timers --all` | Scheduled tasks: cron jobs and systemd timers |
| 20 | `ssystemctl list-units --type=service --state=running` | Installed security tools and EDR agents, and whether they are running |
| 21 | `dpkg -l` | Installed software package inventory |
| 22 | `uname -a` | Kernel version and build information |
| 23 | `df -h` | Mounted filesystems and free disk space |
| 24 | `cat ~/.ssh/authorized_keys` | SSH keys, authorized_keys files, and SSH client/server configuration |
| 25 | `ls -l /etc/shadow` | Password hash store - permissions and readability |
| 26 | `cat /var/log/auth.log` | Authentication events and failed login attempts recorded in system logs |
| 27 | `docker ps` | Running containers and container runtime socket permissions |
| 28 | `sestatus` | SELinux or AppArmor status |
| 29 | `showmount -e localhost` | Exported NFS / network file shares |
| 30 | `hostnamectl` | Hostname, FQDN, and configured domain membership |
| 31 | `find / -xdev -type f -perm -0002 2>/dev/null` | World-writable files and directories in system locations |
| 32 | `lsof` | Files opened by running processes, including deleted-but-still-open files |

### 13: Sudo privileges granted to the current account, including NOPASSWD entries ✅ 
1. The exact command you ran
   * `sudo -l`
2. Screenshot of command:
<img width="605" height="239" alt="image" src="https://github.com/user-attachments/assets/fff22e8d-ea26-42d2-9ae8-78b4bc2034ef" />

3. What the output reveals to an attacker:
   * The output of `sudo -l` reveals to an attacker which commands the current user can run as root.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1069.001**
   * Technique Name: **Permission Groups Discovery**
   * Tactic: **Discovery**

*** 

### 14: Logged-in users, active sessions, and login history ✅ 
1. The exact command you ran
   * `w`
2. Screenshot of command:
<img width="520" height="92" alt="image" src="https://github.com/user-attachments/assets/3fb5dde1-25dc-49f9-bce7-21fab40f95dc" />

3. What the output reveals to an attacker:
   * The output of `w` show an attacker who is logged in at the moment and what they are doing.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1033**
   * Technique Name: **System Owner/User Discovery**
   * Tactic: **Discovery**

*** 

### 15: Shell command history left behind by local users ✅ 
1. The exact command you ran
   * `history`
2. Screenshot of command:
<img width="284" height="188" alt="image" src="https://github.com/user-attachments/assets/5b84ffcb-6548-4172-81f5-f9f7a269e483" />


3. What the output reveals to an attacker:
   * The `history` command reveals to an attacker commands previously typed, gathering information like passwords, API keys, host names, and paths typed.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1552.003**
   * Technique Name: **Unsecured Credentials**
   * Tactic: **Credential Access**

*** 

### 16: Environment variables of the current shell and running processes ✅ 
1. The exact command you ran
   * `env`
2. Screenshot of command:
<img width="436" height="244" alt="image" src="https://github.com/user-attachments/assets/fcf3b1b3-71fb-4cf1-938b-8f2bfa70a49f" />

3. What the output reveals to an attacker:
   * The output of `env` shows an attacker the current shells environment variables, which can hold information such as database passwords, tokens, and cloud credentials. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1082**
   * Technique Name: **System Information Discovery**
   * Tactic: **Discovery**

*** 

### 17: SUID and SGID binaries on the filesystem ✅ 
1. The exact command you ran
   * `find / -perm -4000 -type f 2>/dev/null`
2. Screenshot of command:
<img width="356" height="215" alt="image" src="https://github.com/user-attachments/assets/49676b86-dd81-4abd-b993-9407430d7942" />

3. What the output reveals to an attacker:
   * The output of `find / -perm -4000 -type f 2>/dev/null` shows an attacker a list of SUID files.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1083**
   * Technique Name: **File and Directory Discovery**
   * Tactic: **Discovery**

*** 

### 18: File capabilities assigned to installed binaries ✅ 
1. The exact command you ran
   * `getcap -r / 2>/dev/null`
2. Screenshot of command:
<img width="509" height="109" alt="image" src="https://github.com/user-attachments/assets/3dfce7bd-e124-427c-9df9-6b68c7c3f40a" />

3. What the output reveals to an attacker:
   * The output of `getcap -r / 2>/dev/null` shows an attacker binaries carry file capabilities. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1083**
   * Technique Name: **File and Directory Discovery**
   * Tactic: **Discovery**

*** 

### 19: Scheduled tasks: cron jobs and systemd timers ✅ 
1. The exact command you ran
   * `systemctl list-timers --all`
2. Screenshot of command:
<img width="477" height="176" alt="image" src="https://github.com/user-attachments/assets/e8400fc7-b691-41a3-93dc-d47d35d7ff44" />


3. What the output reveals to an attacker:
   * The output of `systemctl list-timers --all` shows an attacker scheduled jobs and timers on the host, revealing recurring tasks that they could infect. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1053.003**
   * Technique Name: **Scheduled Task/Job**
   * Tactic: **Discovery**

*** 

### 20: Installed security tools and EDR agents, and whether they are running ✅ 
1. The exact command you ran
   * `systemctl list-units --type=service --state=running`
2. Screenshot of command:
<img width="618" height="342" alt="image" src="https://github.com/user-attachments/assets/276728d5-f0e5-4493-bd67-b5cf6f0a162c" />

3. What the output reveals to an attacker:
   * The output of `systemctl list-units --type=service --state=running` shows an attacker which services are active so they can plan to evade or disable them. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1518.001**
   * Technique Name: **Software Discovery**
   * Tactic: **Discovery**

*** 

### 21: Installed software package inventory ✅ 
1. The exact command you ran
   * `dpkg -l`
2. Screenshot of command:
<img width="617" height="273" alt="image" src="https://github.com/user-attachments/assets/172d6c3c-d8c5-4757-af10-c4e82d8b5ad1" />

3. What the output reveals to an attacker:
   * The output of `dpkg -l` reveals to an attacker every installed package and its version.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1518**
   * Technique Name: **Software Discovery**
   * Tactic: **Discovery**

*** 

### 22: Kernel version and build information ✅ 
1. The exact command you ran
   * `uname -a`
2. Screenshot of command:
<img width="615" height="71" alt="image" src="https://github.com/user-attachments/assets/8f78fa25-abb4-4555-8389-b63720b134ab" />

3. What the output reveals to an attacker:
   * The output of `uname -a` shows an attacker the kernel version, architecture, and build. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1082**
   * Technique Name: **System Information Discovery**
   * Tactic: **Discovery**

*** 

### 23: Mounted filesystems and free disk space ✅ 
1. The exact command you ran
   * `df -h`
2. Screenshot of command:
<img width="515" height="155" alt="image" src="https://github.com/user-attachments/assets/1256867a-91db-41ef-aadf-5e9376b31d70" />

3. What the output reveals to an attacker:
   * The output of `df -h` shows an attacker what file systems are mounted and how much space is free.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1082**
   * Technique Name: **System Information Discovery**
   * Tactic: **Discovery** 

*** 

### 24: SSH keys, authorized_keys files, and SSH client/server configuration ✅ 
1. The exact command you ran
   * `cat ~/.ssh/authorized_keys`
2. Screenshot of command:
<img width="453" height="89" alt="image" src="https://github.com/user-attachments/assets/dfe382ff-76bc-45c4-95f1-b99c679bf68b" />


3. What the output reveals to an attacker:
   * The output of `cat ~/.ssh/authorized_keys` shows an attacker which keys can log into accounts on the host.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1552.004**
   * Technique Name: **Unsecured Credentials**
   * Tactic: **Credential Access**

*** 

### 25: Password hash store - permissions and readability ✅ 
1. The exact command you ran
   * `ls -l /etc/shadow`
2. Screenshot of command:
<img width="361" height="60" alt="image" src="https://github.com/user-attachments/assets/d389a9a7-480e-49b5-996a-f7e5da1c2f25" />

3. What the output reveals to an attacker:
   * The output of `ls -l /etc/shadow` shows an attacker the permissions on the password hash file.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1003.008**
   * Technique Name: **OS Credential Dumping**
   * Tactic: **Credential Access**

*** 

### 26: Authentication events and failed login attempts recorded in system logs ✅ 
1. The exact command you ran
   * `cat /var/log/auth.log`
2. Screenshot of command:
<img width="326" height="64" alt="image" src="https://github.com/user-attachments/assets/2aaba3b3-aedb-4044-bc6a-8d8e0997113d" />

3. What the output reveals to an attacker:
   * The output of `cat /var/log/auth.log` reveals to an attacker authentication events and failed logins.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1654**
   * Technique Name: **Log Enumeration**
   * Tactic: **Discovery**

*** 

### 27: Running containers and container runtime socket permissions ✅
1. The exact command you ran
   * `sudo docker ps`
2. Screenshot of command:
<img width="466" height="72" alt="image" src="https://github.com/user-attachments/assets/b043cb6a-c787-4219-b1ec-911355cd2dc1" />

3. What the output reveals to an attacker:
   * The output of `docker ps` reveals to an attacker running containers and if the docker socket is accessible.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1613**
   * Technique Name: **Container and Resource Discovery**
   * Tactic: **Discovery**

*** 

### 28: SELinux or AppArmor status ✅ 
1. The exact command you ran
   * `sestatus`
2. Screenshot of command:
<img width="274" height="61" alt="image" src="https://github.com/user-attachments/assets/c6efb1d7-dc60-417e-a37c-cbd9fd1ebb0f" />

3. What the output reveals to an attacker:
   * The output of `sestatus` reveals to an attacker whether mandatory access controls are enforcing, permissive, or off.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1518.001**
   * Technique Name: **Software Discovery**
   * Tactic: **Discovery**

*** 

### 29: Exported NFS / network file shares ✅
1. The exact command you ran
   * `showmount -e localhost`
2. Screenshot of command:
<img width="209" height="68" alt="image" src="https://github.com/user-attachments/assets/48d85148-ed6a-4bb8-b7c7-4580440f5e54" />

3. What the output reveals to an attacker:
   * The output of `showmount -e localhost` reveals to an attacker which directories the host shares over NFS and to who. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1135**
   * Technique Name: **Network Share Discovery**
   * Tactic: **Discovery**

*** 

### 30: Hostname, FQDN, and configured domain membership ✅ 
1. The exact command you ran
   * `hostnamectl`
2. Screenshot of command:
<img width="407" height="278" alt="image" src="https://github.com/user-attachments/assets/5ea3fb9b-1fc6-40ca-ae93-cfaa6a577116" />

3. What the output reveals to an attacker:
   * The output of `hostnamectl` reveals to an attacker the hostname and OS details.
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1082**
   * Technique Name: **System Information Discovery**
   * Tactic: **Discovery**

*** 

### 31: World-writable files and directories in system locations ✅ 
1. The exact command you ran
   * `find / -xdev -type f -perm -0002 2>/dev/null`
2. Screenshot of command:
<img width="322" height="71" alt="image" src="https://github.com/user-attachments/assets/932535c3-ee19-4a20-ace9-4b119813e7e5" />

3. What the output reveals to an attacker:
   * The output of `find / -xdev -type f -perm -0002 2>/dev/null` reveals to an attacker files anyone can write to. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1083**
   * Technique Name: **File and Directory Discovery**
   * Tactic: **Discovery**

*** 

### 32: Files opened by running processes, including deleted-but-still-open files ✅ 
1. The exact command you ran
   * `lsof`
2. Screenshot of command:
<img width="427" height="188" alt="image" src="https://github.com/user-attachments/assets/1ab4206b-16fe-4d41-b743-d4a231264d1c" />

3. What the output reveals to an attacker:
   * The output of `lsof` reveals to an attacker which files each process has open. 
 
4. The MITRE ATT&CK technique ID
   * MITRE technique ID: **T1083**
   * Technique Name: **File and Directory Discovery**
   * Tactic: **Discovery**

