## [Main DOC😱](https://github.com/sophialevasseur/SEC-335/wiki/Week-3-%E2%80%90-Living-off-the-Land)

### 1: 🌻`ipconfig`🌻
* The exact command you ran:
   *  `ipconfig /all`
* a screenshot of YOUR output:
<img width="542" height="431" alt="image" src="https://github.com/user-attachments/assets/ee65cd47-0560-4090-9e52-51db177608ec" />

***

* An explanation paragraph describing what the output reveals to an attacker (reference specific fields from your output):
    * An attacker can use `inconfig` in the discovery portion of their attack, learning crucial information about a users system such as ipv4/6, subnet mask, default gateway, DNS servers, etc. 
* The MITRE ATT&CK technique ID:
   * ipconfig: **S0100**
   * System Network Configuration Discovery: **T1016**

***


### 2: 🌻`Cmdkey`🌻
* The exact command you ran:
   *  `cmdkey /list`
* a screenshot of YOUR output:

<img width="369" height="230" alt="image" src="https://github.com/user-attachments/assets/948d2d1b-d53d-4434-aa6c-98377615a9e7" />

***

* An explanation paragraph describing what the output reveals to an attacker (reference specific fields from your output):
   * By running the `cmdkey` lolbin, attackers expose the contents of the _Windows Credential Manager_ for the current user session.
* The MITRE ATT&CK technique ID:
   * Credentials from Password Stores: **T1555**
   * Windows Credential Manager: **T1555.004**
* [Source](https://lolbas-project.github.io/lolbas/Binaries/Cmdkey/)

***

### 3: 🌻`arp`🌻
* The exact command you ran:
   *  `arp -a`
* a screenshot of YOUR output:

<img width="372" height="511" alt="image" src="https://github.com/user-attachments/assets/6abe1dca-e630-499f-942f-8ba85bcd8871" />

***

* An explanation paragraph describing what the output reveals to an attacker (reference specific fields from your output):
   * This command shows attackers all the hosts on the same subnet as their victim. It can be used to find neighboring machines without sending any network traffic out.
* The MITRE ATT&CK technique ID:
   * ARP cache poisoning: **T1557.002**
   * Adversary-in-the-Middle: **T1557**
   * arp: **S0099**

***

### 4: 🌻`Psr`🌻
* The exact command you ran:
   *  `psr.exe /start /output C:\Windows\Temp\file.zip /sc 1 /gui 0`
* a screenshot of YOUR output:

<img width="572" height="59" alt="image" src="https://github.com/user-attachments/assets/61ddd8fe-4709-43cc-82dc-e57b5fbbe119" />

***

* An explanation paragraph describing what the output reveals to an attacker (reference specific fields from your output):
   * Attackers use silent command-line switches to record user screen actions, mouse clicks, and keyboard inputs into an encrypted ZIP file containing an MHTML report.
* The MITRE ATT&CK technique ID:
   * Screen Capture: **T1113**
   * Archive via Utility: **T1560.001**
* [Source](https://lolbas-project.github.io/lolbas/Binaries/Psr/)

### 5: 🌻`systeminfo`🌻
1. The exact command you ran:
   *  `systeminfo`
2. a screenshot of YOUR output:

<img width="466" height="240" alt="image" src="https://github.com/user-attachments/assets/f39ae764-cf7e-4ddd-bdfe-2034bb2b4626" />

***

3. An explanation paragraph describing what the output reveals to an attacker (reference specific fields from your output):
    * The `systeminfo` command gives an attacker access to the Windows OS config, hardware architecture, and patch level. This kind of information is ideal for an attacker to find in the discovery phase because they have obtained all necessary info to plan privilege escalation and lateral movement. 
4. The MITRE ATT&CK technique ID:
    * System Information Discovery: **T1082**
    * Software ID: **S0096** 

***

### 6: 🌻`tasklist`🌻
1. The exact command you ran:
   *  `tasklist /v`
2. a screenshot of YOUR output:

<img width="774" height="232" alt="image" src="https://github.com/user-attachments/assets/00ae6292-d2f9-4cfe-a1d7-9f21c59d4407" />

***

3. An explanation paragraph describing what the output reveals to an attacker (reference specific fields from your output):
    * Running the `tasklist` command will give an attacker a map of all the running processes and system architecture on their target machine.
4. The MITRE ATT&CK technique ID:
    * Process Discovery: **T1057**
    * Software ID: **S0057**

***

### 7: 🌻`net.exe`🌻
1. The exact command you ran:
   * `net user`
2. a screenshot of YOUR output:
<img width="502" height="163" alt="image" src="https://github.com/user-attachments/assets/6d310106-5d72-42c1-8f5d-8e510345eb03" />

***

3. An explanation paragraph describing what the output reveals to an attacker (reference specific fields from your output):
    * The command `net.exe` is useful to attackers because it displays user accounts on the system.
4. The MITRE ATT&CK technique ID:
    * Software ID: **S0039**


### 8: 🌻`gpresult`🌻
1. The exact command you ran:
   *  `gpresult /r`
2. a screenshot of YOUR output:
<img width="473" height="91" alt="image" src="https://github.com/user-attachments/assets/c9eca856-8390-4d23-b523-12fd6408c01d" />

***

3. An explanation paragraph describing what the output reveals to an attacker (reference specific fields from your output):
    * The `gpresult` command essentially gives attackers a list of the organizations AD security policies and the network architecture of the compromised machine. 
4. The MITRE ATT&CK technique ID:
    * Group Policy enumeration: **T1615**