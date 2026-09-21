## [Module 4](https://github.com/sophialevasseur/SEC-335/wiki/Module-4)

Emoji Header Guide: 
| Emoji | Header | 
| -- | -- | 
| 🌲 | H1 | 
| 🌹 | H2 | 
| ⚡ | H3 | 
| ⭐ | Objectives | 
| 📜 | Prelab instructions |
| 


### 📜Learning Objectives📜
* After completing this assignment, you will be able to:

   1. Use Living Off the Land Binaries (LOLBins) to enumerate host information and collect data
   2. Compress collected data using multiple Windows-native and third-party tools
   3. Establish a reverse shell and exfiltrate compressed archives via Meterpreter
   4. Decompress archives on the c2 server and verify data integrity
   5. Exfiltrate data using non-standard protocols (ICMP, DNS, SMTP) to evade detection
   6. Document each technique with screenshots and explain its value to an attacker

## 🌹Background🌹
### 🌞Enumeration🌞
Enumeration is the phase where an attacker maps out a compromised host. Before exfiltrating data, you need to know what is on the target: running processes, network connections, user accounts, group memberships, firewall rules, and system configuration. This information tells you what data is worth stealing and how to move laterally or how to enumerate privileges - if that is their goal.

Attackers use LOLBins for enumeration because these binaries are already on the system and signed by Microsoft. Running net user or tasklist does not trigger antivirus the way uploading nmap.exe would. The goal is to look like normal system activity while gathering intelligence.

### 🌞Exfiltration🌞
Exfiltration is the unauthorized transfer of data from a target network to an attacker-controlled system. Once you have collected and staged data, you need to move it off the target without triggering alerts.

* Common exfiltration methods include:
   * **File transfer over C2 channels**: Using Meterpreter's download command or similar tools to pull files through an established command-and-control connection
   * **Standard protocols**: Transferring data over HTTP, HTTPS, FTP, or SMB, which may blend with legitimate traffic
   * **Non-standard protocols**: Hiding data in protocols not typically used for file transfer, such as ICMP (ping), DNS queries, or SMTP (email)

Non-standard protocol exfiltration is harder to detect because network monitoring tools often allow these protocols through firewalls. A ping packet can carry a few bytes of data. A DNS query can encode data in subdomain labels. An email can attach a file. Defenders must inspect payload content, not just protocol headers, to catch these techniques.

### 🌞Compression🌞
Before exfiltration, attackers compress collected files to reduce transfer size and bundle multiple files into a single archive. Password-protected archives add a layer of protection: even if intercepted, the archive contents remain encrypted.

* Windows provides several native compression tools:

   * **makecab**: Creates .cab files, used by Windows Update and installer packages
   * **PowerShell Compress-Archive**: Creates .zip files using .NET compression

* Third-party tools like 7-Zip and tar offer additional format support and password protection.

## 💻Lab Environment Setup💻
Use your Windows 10 VM on Proxmox. You need standard user access as champuser and access to your Kali/C2 server.
Prerequisites
* Complete these steps before starting Task 1:
   1. Download the command-line version of 7-Zip to your Windows VM
   2. Use the native Windows version of the tar command 
   3. Read the documentation for PowerShell's Compress-Archive cmdlet
   4. Read how to use makecab to create compressed files
   5. Read how to decompress each of the compressed file types you create
<img width="474" height="79" alt="image" src="https://github.com/user-attachments/assets/b73563a2-6a18-4e80-ad66-fd028552e70b" />

# 🌲Task 1: Enumeration🌲
### ⭐Objective⭐
Use LOLBins to enumerate host information. Save the output of each command to a separate file.

Find the native Windows command to run the commands below, some are likely from the LOLBins assignment. Run each command as the champuser account. Redirect output to files in C:\temp\ (create this folder if it doesn’t exist.). Save all the commands to a script (.bat or Powershell, your choice).

## [Task 1](https://github.com/sophialevasseur/SEC-335/wiki/Week-4-%E2%80%90-Staging-and-Exfiltration-(Task-1))

### Additional Research:
* Research and document 5 additional LOLBin commands useful for host enumeration. For each, provide:
   * The command and its flags
   * What information it gathers
   * Why an attacker would want that information

### Compression:
After completing all enumeration commands, compress all output files into one archive using each of these compression tools from the “Lab Environment Setup.”

<img width="473" height="127" alt="image" src="https://github.com/user-attachments/assets/c95e6d47-b1a9-484b-a93c-2c6b1116fcf6" />

***

# 🌲Task 2: Exfiltration via C2 Channel🌲
### ⭐Objective⭐ 
Establish a reverse shell and exfiltrate the compressed archives to your C2 server.

## [Task 2](https://github.com/sophialevasseur/SEC-335/wiki/Week-4-%E2%80%90-Staging-and-Exfiltration-(Task-2))

### Part A: Reverse Shell Setup 

1. Generate a Meterpreter payload for your Windows VM and don’t use port 4444.
2. Start a listener on your Kali/C2 server:
3. Run the payload on your Windows VM and verify you get a Meterpreter session

### Part B: File Exfiltration 

1. Read the Meterpreter documentation on exfiltration commands
2. Use the download command to transfer each archive from C:\temp\ to your c2 server.
3. Verify each file transferred completely to your c2.


# 🌲Task 3: Archive Decompression and Verification🌲
### ⭐Objective⭐
Decompress each archive on Linux and verify data integrity.

   1. Decompress each archive on your Kali/C2 server:
   2. For each decompressed archive, open one file and verify its contents match the original output
   3. Create a video showing:
      * Each decompression command running
      * The extracted files
      * One file from each archive opened and readable

## [Task 3](https://github.com/sophialevasseur/SEC-335/wiki/Week-4-%E2%80%90-Staging-and-Exfiltration-(Task-3))



# 🌲Task 4: Non-Standard Protocol Exfiltration🌲 
### ⭐Objective⭐ 
Exfiltrate data using protocols not typically used for file transfer.

Standard exfiltration over HTTP or Meterpreter's download channel can be detected by monitoring outbound connections to unusual ports or IPs. Non-standard protocol exfiltration hides data in traffic that firewalls and IDS systems typically allow.

**Common Non-Standard Exfiltration Methods:**

| Protocol | How It Works | Detection Difficulty | 
| -- | -- | -- | 
| ICMP | Data is encoded in the payload field of ping packets. Tools like ptunnel or icmpsh tunnel TCP traffic over ICMP. | High - many firewalls allow |  ICMP for network diagnostics | 
| DNS | Data is encoded in DNS queries (subdomain labels) or responses. Tools like dnscat2 or iodine create tunnels over DNS. | Medium - requires DNS traffic inspection to detect
| SMTP | Data is sent as email attachments or embedded in email bodies. | Low-Medium - email filtering may catch this
| HTTP/HTTPS | Data is hidden in HTTP headers, cookies, or POST bodies to look like normal web traffic. | Low - but harder to distinguish from legitimate web traffic |


### Your Task:

1. Research two non-standard exfiltration methods (choose from ICMP, DNS, SMTP, or others)
2. Set up the tools on your C2 server - the tools may already be on Kali like dnscat2
3. Exfiltrate one of your archives from the Windows VM to your Kali server using each method
4. Decompress the exfiltrated archive and verify the contents are readable by showing the contents of 1 file.


## [Task 4](https://github.com/sophialevasseur/SEC-335/wiki/Week-4-%E2%80%90-Staging-and-Exfiltration-(Task-4))