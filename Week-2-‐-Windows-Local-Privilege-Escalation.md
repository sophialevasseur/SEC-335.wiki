## [Module 2](https://github.com/sophialevasseur/SEC-335/wiki/Module-2)

# Instructions
### Learning Objectives
* After completing this assignment, you will be able to:
   1. Run WinPEAS to enumerate a Windows 10 system for misconfigurations
   2. Interpret WinPEAS output to identify privilege escalation vectors
   3. Analyze common Windows privilege escalation paths
   4. Understand remediation strategies for identified vulnerabilities
   5. Exploit local privilege escalation vulnerabilities

### Background
* WinPEAS (Windows Privilege Escalation Awesome Scripts) is an open-source auditing tool that automates the process of identifying privilege escalation paths on Windows systems. It checks for:
   * Kernel vulnerabilities
   * Misconfigured services
   * Unquoted service paths
   * Insecure file/folder permissions
   * Stored credentials
   * AlwaysInstallElevated registry settings
   * Scheduled tasks
   * Insecure GUI applications
   * And more

### Lab Environment Setup
*** Use your Windows 10 VM on Proxmox ***

* Run these commands as Administrator on your Windows 10 VM from the command prompt. 
* You’ll be working extensively within the command prompt in this class.

***
<img width="475" height="232" alt="image" src="https://github.com/user-attachments/assets/6eaf288a-408a-4697-a7dc-a2e3d1c24208" />

***

# Tasks
## Task 1: WinPEAS Enumeration (25 points)
* **Objective**: Download, verify, and execute WinPEAS on the target system.

***
<img width="473" height="57" alt="image" src="https://github.com/user-attachments/assets/4ef11356-1c11-4646-8d45-aa725836ab4b" />

***

### Steps:

1. Download the WinPEAS PowerShell script from the official GitHub repository
2. Open an non-elevated Powershell prompt which is your “champuser” account
3. Change to the directory of the WinPeas Powershell script file.
4. Verify the file hash before execution
5. Set the PowerShell execution policy so it bypasses the Current User. Do not enable global “Unrestricted” policies. Using “Bypass” is a technique used by threat actors to run scripts quickly.
6. Perform the step above before running the script below.
7. Run WinPEAS and capture the output

***
<img width="785" height="370" alt="image" src="https://github.com/user-attachments/assets/0fe10478-ad5d-4120-9035-cca5d7399ba9" />

***



### Task 1 Deliverables: 
***
<img width="475" height="200" alt="image" src="https://github.com/user-attachments/assets/a872806c-58ac-4b96-9640-1c32abd8e99d" />

***

* Screenshot of WinPEAS banner and initial execution
***
<img width="432" height="326" alt="image" src="https://github.com/user-attachments/assets/8619f7d5-15a4-48b6-8fc9-19e6e0c6c062" />

***

* Screenshot of the color-coded output summary
***
<img width="725" height="154" alt="image" src="https://github.com/user-attachments/assets/c32ee36a-6711-4036-be79-fff4e625e76f" />

***

* Output file saved as winpeas_output_[yourname].txt
***
<img width="562" height="307" alt="image" src="https://github.com/user-attachments/assets/c74114a9-2b5a-4aa9-9170-cae5515c029e" />

***

* Document the command(s) used to run WinPEAS in your Tech Journal
  > 

* What hash algorithm does WinPEAS use for verification? What is the file hash?
  > 

* What does the RED/YELLOW/GREEN color coding indicate?
  > 

* How long did the full scan take? What factors affect scan duration?
  > 



### Task 2: Setup Vulnerable VM (25 points)
**Objective**: Setup insecure settings on Windows 10 VM that allow local privilege escalation.

* Download the winlocalpriv_escalation.zip file from Canvas. Password for the archive is: _password_
* Unzip the file and open an elevated Powershell prompt, change to the directory of the unzipped file.
  * Run:
    * `.\Setup-Lab.ps1 -BenignServicePath “./benign-service/benign-service.exe” -ExploitPayloadPath "exploit-payload/exploit-payload.exe" -LabUser "champuser"`

***

<img width="590" height="462" alt="image" src="https://github.com/user-attachments/assets/d829fe1a-89ca-4b67-86ba-8416f88e36ce" />

***
<img width="625" height="113" alt="image" src="https://github.com/user-attachments/assets/908be958-1619-4de2-a0d9-39f6f72024e8" />
<img width="623" height="80" alt="image" src="https://github.com/user-attachments/assets/e0910063-349e-4c05-a63f-6e40a9843630" />

***

1. Document the bypass method.
2. Document the 10 vulnerabilities to explain how it elevates privileges. This should explain what specific weakness is being exploited.
3. Provide links to  resources that show how to exploit the vulnerabilities.
4. Write a short summary on how to exploit each vulnerability.
5. Write a short summary on how to fix each vulnerability.






