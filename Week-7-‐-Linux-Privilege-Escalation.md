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

### [V2: sudo NOPASSWD Wildcard (find)](https://github.com/sophialevasseur/SEC-335/wiki/V2:-sudo-NOPASSWD-Wildcard-(find))

### [V3: World-Writable Cron Script](https://github.com/sophialevasseur/SEC-335/wiki/V3:-World%E2%80%90Writable-Cron-Script)

### [V4: Missing Binary](https://github.com/sophialevasseur/SEC-335/wiki/V4:-Missing-Binary)

### [V5: PATH Hijack](https://github.com/sophialevasseur/SEC-335/wiki/V5:-PATH-Hijack)

### [V6: World-Writable MOTD Directory](https://github.com/sophialevasseur/SEC-335/wiki/V6:-World%E2%80%90Writable-MOTD-Directory)

### [V7: SUID Python](https://github.com/sophialevasseur/SEC-335/wiki/V7:-SUID-Python)