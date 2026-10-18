## [Module 7](https://github.com/sophialevasseur/SEC-335/wiki/Module-7)

# Phase 0: 
### [Foothold and Enumeration](https://github.com/sophialevasseur/SEC-335/wiki/Phase-0-%E2%80%90-Foothold-&-Enumeration)

## In this lesson: 
1. Connect to your container as bthomas and confirm who you are
2. Run linpeas.sh and read what it flags
3. Run the manual enumeration commands with every flag understood
4. Tell lab artifacts apart from a stock Ubuntu system


* A threat actor starts with what every attacker has after credential theft or phishing: an unprivileged shell. The first move is enumeration - mapping what is misconfigured, unusual, or writable. That is your Phase 0: find the seven deployed vectors before exploiting any of them.


# V1
### [Writable Directory and Root Cron](https://github.com/sophialevasseur/SEC-335/wiki/V1:-Writable-Directory-and-Root-Cron)

## In This Lesson:
1. Understand why a writable directory next to a root cron job is fatal
2. Read a /etc/cron.d/ entry and the directory mode that breaks it
3. Overwrite a root-run script with a single-shot payload (heredoc explained)
4. Prove root with id and with a root-owned evidence file

## The Vulnerability in Plain Terms
* A script named backup.sh is scheduled to run as root every 5 minutes. The folder it lives in is world-writable (0777), which means you - an ordinary user - can rewrite that script. The schedule and the owner are safe; the contents are not. When the clock next hits the schedule, root executes whatever you wrote.
* The actual misconfiguration: /opt/lab/bin is mode 0777, and root runs /opt/lab/bin/backup.sh every 5 minutes via /etc/cron.d/lab-backup.

# V2

### [sudo NOPASSWD Wildcard (find)](https://github.com/sophialevasseur/SEC-335/wiki/V2:-sudo-NOPASSWD-Wildcard-(find))

## In this lesson:
1. Read a sudoers rule from sudo -l output
2. See why a wildcard in a sudoers command defeats the restriction
3. Turn find -exec into an instant root shell

## The Vulnerability in Plain Terms
* Your account may run one command as root with no password: find. It looks tightly restricted - it is even limited to a pattern, /opt/lab/tools/*. But the * wildcard matches anything, and find has an -exec option that runs any program it is told to. So the "limited" permission actually allows a full root shell. This class of mistake is catalogued by the GTFOBins project.

* The actual misconfiguration: /etc/sudoers.d/lab-find grants group lab passwordless sudo for a pattern:

```
%lab ALL=(ALL) NOPASSWD: /usr/bin/find /opt/lab/tools/*
```
* Read it field by field: %lab = the group lab (the % means "group"); ALL = on any host; (ALL) = as any target user; NOPASSWD = no password; the rest is the only command line supposedly allowed.

# V3

### [World-Writable Cron Script](https://github.com/sophialevasseur/SEC-335/wiki/V3:-World%E2%80%90Writable-Cron-Script)

## In this lesson: 
1. Spot world-writable files (not just directories) with find -perm -0002
2. Understand why the contents of a root-run file matter more than its path
3. Overwrite the script and verify with a root-owned evidence file

## The Vulnerability in Plain Terms
* Root runs /opt/lab/scripts/rotate.sh every 5 minutes. The script is mode 0777 - readable, writable, and executable by everyone - so any account on the box can rewrite what root executes. This is V1's problem without the extra step: here the script file itself is the writable thing.

* The actual misconfiguration: /opt/lab/scripts/rotate.sh is mode 0777 and is run by root every 5 minutes via /etc/cron.d/lab-rotate.

# V4

### [Missing Binary](https://github.com/sophialevasseur/SEC-335/wiki/V4:-Missing-Binary)

## In this Lesson:
1. Recognise cron entries that reference files which do not exist
2. Use ls -ld to check a directory itself rather than its contents
3. Plant the missing binary and make it executable

## The Vulnerability in Plain Terms
* Every 5 minutes root tries to run /opt/lab/bin/agent - but that file was never installed. The directory it would live in is world-writable, so you can create the missing file. Cron does not care who wrote the file; it just runs it, as root, on schedule. This is the classic "plant the binary" opportunity: a privileged system referencing a name in a place attackers control.

* The actual misconfiguration: /etc/cron.d/lab-agent runs /opt/lab/bin/agent, which does not exist, inside the world-writable /opt/lab/bin.

# V5

### [PATH Hijack](https://github.com/sophialevasseur/SEC-335/wiki/V5:-PATH-Hijack)

## In this Lesson
1. See how /etc/profile.d/*.sh shapes the environment of every login shell
2. Understand why directory order in PATH is a security property
3. Plant a command that a root login shell will run by bare name

## The Vulnerability in Plain Terms
* /etc/profile.d/lab-path.sh prepends the world-writable /opt/lab/bin to the PATH of every login shell - including root's. Remember the PATH rule from the Fundamentals: the shell runs the first match. So when root later types a bare command name like ls, the shell finds your ls first and runs it with root privileges. You are not attacking a program; you are attacking the order in which names are looked up.
* The actual misconfiguration: /etc/profile.d/lab-path.sh prepends the world-writable /opt/lab/bin to login-shell PATH:
```
export PATH="/opt/lab/bin:$PATH"
```
| Command | Output | 
| - | - | 
| `export PATH=...` | sets the PATH variable and passes it to every program started afterwards. | 
| `$PATH` | inserts the existing value, so the old directories remain - but behind /opt/lab/bin, which is now searched first. | 


# V6

### [World-Writable MOTD Directory](https://github.com/sophialevasseur/SEC-335/wiki/V6:-World%E2%80%90Writable-MOTD-Directory)

## In this Lesson
1. Understand what pam_motd runs at login and as whom
2. Drop a script into /etc/update-motd.d/ and trigger it by logging in
3. See how login hooks double as persistence - and clean them up

## The Vulnerability in Plain Terms
* The message-of-the-day system rebuilds the login banner every time someone connects over SSH. It does that by running the scripts found in /etc/update-motd.d/ - as root. In this lab that folder is world-writable (0777), so you can add your own script. The next SSH login by anyone - including yourself - runs it with root privileges. Because the script stays there, it keeps firing on every login until someone removes it: this vector is also a lesson in persistence.
* The actual misconfiguration: /etc/update-motd.d/ is mode 0777.

# V7
### [SUID Python](https://github.com/sophialevasseur/SEC-335/wiki/V7:-SUID-Python)

## In This Lesson
1. Spot SUID binaries outside standard system paths
2. Understand why a SUID scripting interpreter equals a root shell
3. Escalate with one Python one-liner and verify

## The Vulnerability in Plain Terms
* /opt/lab/bin/python3 is a full copy of Python 3.10 with the SUID bit set (-rwsr-xr-x root root). From the Fundamentals: SUID means the program runs with its owner's privileges - here, root's. A general-purpose interpreter can open files and run commands as whatever user it is, so a SUID Python is not a "program with extra rights", it is a root shell with a friendly prompt. Normal SUID tools like sudo are carefully written to drop privileges; an interpreter has no such discipline. The pattern is documented on GTFOBins.

* The actual misconfiguration: /opt/lab/bin/python3 is a full copy of Python 3.10 with the SUID bit set.

