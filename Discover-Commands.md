## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Living-Off-the-Land-on-Linux-%E2%80%90-Host-Enumeration)

# Directions
The 12 commands above are the baseline. Real threat actors enumerating a Linux host, from commodity web-shell operators to state-sponsored groups, go further, hunting for escalation paths, stolen credentials, persistence mechanisms, and the defenses in their way. 
* For each item below, research and find the Linux command (or system file / proc path) an attacker would use, run it, and save its output to its own file in /tmp/enumeration/ using the same naming scheme as the first 12.


| # | Command | Description |
| -- | -- | -- |
| 13 | -- | Sudo privileges granted to the current account, including NOPASSWD entries |
| 14 | -- | Logged-in users, active sessions, and login history |
| 15 | -- | Shell command history left behind by local users |
| 16 | -- | Environment variables of the current shell and running processes |
| 17 | -- | SUID and SGID binaries on the filesystem |
| 18 | -- | File capabilities assigned to installed binaries |
| 19 | -- | Scheduled tasks: cron jobs and systemd timers |
| 20 | -- | Installed security tools and EDR agents, and whether they are running |
| 21 | -- | Installed software package inventory |
| 22 | -- | Kernel version and build information |
| 23 | -- | Mounted filesystems and free disk space |
| 24 | -- | SSH keys, authorized_keys files, and SSH client/server configuration |
| 25 | -- | Password hash store - permissions and readability |
| 26 | -- | Authentication events and failed login attempts recorded in system logs |
| 27 | -- | Running containers and container runtime socket permissions |
| 28 | -- | SELinux or AppArmor status |
| 29 | -- | Exported NFS / network file shares |
| 30 | -- | Hostname, FQDN, and configured domain membership |
| 31 | -- | World-writable files and directories in system locations |
| 32 | -- | Files opened by running processes, including deleted-but-still-open files |

### 13: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 14: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 15: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 16: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 17: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID


### 18: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 19: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 20: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 21: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID


### 22: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 23: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 24: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 25: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 26: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 27: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 28: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 29: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 30: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 31: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

### 32: 
1. The exact command you ran
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
4. The MITRE ATT&CK technique ID

