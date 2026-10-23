## [Module 9](https://github.com/sophialevasseur/SEC-335/wiki/Module-9)

## Learning Objectives: 
After completing this assignment, you will be able to...
   1. Identify native Linux binaries and utilities usable for host enumeration (the Linux equivalents of LOLBins)
   2. Execute enumeration commands on a Linux host and redirect their output to files
   3. Interpret command output and explain what each data field reveals to an attacker
   4. Document additional LOLBin-style commands in a structured research format
   5. Compress collected data using multiple Linux-native compression tools
   6. Record a repeatable enumeration workflow in a shell script

## Background
### Enumeration
Enumeration is the phase where an attacker maps out a compromised host. Before doing anything else, you need to know what is on the target: running processes, open sockets, user accounts, group memberships, firewall rules, and system configuration. This information tells you what is worth stealing and how to move laterally or escalate privileges - if that is the goal.
### Living Off the Land on Linux
Attackers use Living Off the Land binaries on Linux because the tools they need already exist on every Linux system. id, ps, ss, ip, uname, and the contents of /etc and /proc are part of normal system administration activity. Running them does not trigger antivirus or EDR the way uploading a custom enumeration script would. The attacker's shell itself, usually bash (or sh), is the primary LOLBin: it can read files, redirect output, and chain commands without ever writing a new executable to disk.

On Windows, LOLBins are documented in the LOLBAS project. On Linux (https://gtfobins.org/), the same concept applies to coreutils, procps, util-linux, and other preinstalled packages, plus interpretation abuse of standard interpreters.

## MITRE ATT&CK Reference:
* [T1033 - System Owner/User Discovery](https://attack.mitre.org/techniques/T1033/)
* [T1082 - System Information Discovery](https://attack.mitre.org/techniques/T1082/)
* [T1087 - Account Discovery](https://attack.mitre.org/techniques/T1087/)
* [T1049 - System Network Connections Discovery](https://attack.mitre.org/techniques/T1049/)
* [T1016 - System Network Configuration Discovery](https://attack.mitre.org/techniques/T1016/)
* [T1059.004 - Command and Scripting Interpreter: Unix Shell](https://attack.mitre.org/techniques/T1059/004/)

## Lab Environment Setup
Use your container VM on 192.168.3.205. You need a standard (non-root) lab user account AND a sudo user account and access to your GitHub repository for submissions.

### Compression Tools
Your lab environment provides some compression tools. You can use either of them in this assignment:

   * **tar** - creates .tar archives (optionally compressed with gzip, bzip2, or xz)
   * **gzip** - creates .gz archives for single files
   * **zip** (Info-ZIP) - creates .zip archives
   * **7z** (p7zip) - creates .7z archives

**Prerequisites - complete before starting Task 1:**
   1. Read the documentation (man pages) for the selected compression tool above
   2. Verify the tool is installed (which tar gzip zip 7z) and install it if is missing
   3. Read how to decompress the archive format you will create

<img width="475" height="107" alt="image" src="https://github.com/user-attachments/assets/752da7b8-e34a-4aa5-b7de-778bcc30e1ec" />

# Tasks

## Task 1: Enumeration (30 points)
### Objective
* Use Linux LOLBins to enumerate host information. Save the output of each command to a separate file.

### [Enumeration Commands](https://github.com/sophialevasseur/SEC-335/wiki/Enumeration-Commands)

### [Discover Commands](https://github.com/sophialevasseur/SEC-335/wiki/Discover-Commands)


### [Additional Research](https://github.com/sophialevasseur/SEC-335/wiki/Additional-Research)

### [Compression](https://github.com/sophialevasseur/SEC-335/wiki/Compression)




