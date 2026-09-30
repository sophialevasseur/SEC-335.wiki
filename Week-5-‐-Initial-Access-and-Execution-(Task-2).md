## [😱Main DOC 😱](https://github.com/sophialevasseur/SEC-335/wiki/Week-5-%E2%80%90-Initial-Access-and-Execution)

<img width="471" height="107" alt="image" src="https://github.com/user-attachments/assets/ddbddccd-a363-4596-81e3-4e84122a0e3f" />

# 🌲Steps🌲
1. Download several legitimate Windows executables you would use regularly (e.g., PuTTY, WinSCP, or apps from PortableApps.com)
   * Download PuTTy 




2. Locate a resource on backdooring EXE files with msfvenom to understand the technique
3. Use msfvenom to embed a Meterpreter payload into the executable
4. Set up your Metasploit listener to receive the connection
5. Execute the backdoored program on your Windows 10 VM
6. Verify that a Meterpreter session is established
7. Verify that the original program still functions normally for the end user
8. Kill the session and restart the listener for subsequent tasks

<img width="474" height="91" alt="image" src="https://github.com/user-attachments/assets/e27aab2a-c043-4b1e-92e5-1031036ce308" />

# 💯Submission 💯
<img width="476" height="222" alt="image" src="https://github.com/user-attachments/assets/a46bfa20-3f98-4f7c-9fe0-c44139df3a50" />

* Submit a video showing:
   * the Metasploit commands used to embed the payload, 
   * the Meterpreter session being established when executing the backdoored program, 
   * the original program still functions correctly (for example, if you backdoor putty, then show that it can still connect to an SSH server). 
   * an explanation of how this technique achieves persistence and evasion, and 
   * the MITRE ATT&CK technique ID. 

### ❓Questions to Answer❓
1. Why is it difficult for antivirus software to detect backdoored executables? 
   * 
2. How could an attacker distribute a backdoored executable at scale?
   * 
3. What is the risk of using unsigned or unverified software from third-party sources?
   * 

