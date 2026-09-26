## [😱Main DOC 😱](https://github.com/sophialevasseur/SEC-335/wiki/Week-5-%E2%80%90-Initial-Access-and-Execution)

<img width="471" height="122" alt="image" src="https://github.com/user-attachments/assets/6f1e8532-d8dd-4503-a30c-4ef5be1c2b9a" />

## 💻Pre-lab Setup💻 
1. Enable Remote Desktop on your Windows 10 VM through System Properties or Group Policy
2. Verify RDP is listening on port 3389 using the command below on Windows 10: 
   * `netstat -an | findstr 3389`

* If no output, double-check that you enabled RDP.

# 🌲Steps🌲 
1. From your attack VM, use xfreerdp3 or equivalent RDP client to connect to the Windows 10 VM
2. Authenticate using the champuser credentials
3. Verify successful connection by viewing the Windows desktop remotely
4. Record the entire RDP session from connection to logout of the RDP session

# 💯Submission💯 
<img width="474" height="250" alt="image" src="https://github.com/user-attachments/assets/5c6ba66f-f2bb-4f4d-88ed-50a615f7b1cc" />

* Submit the following: 
   1. a video of the RDP client connection command from the attack VM through to the desktop appearing with a brief exploration of the remote desktop to prove interactive access, 
   2. an explanation of how RDP is used by threat actors for initial access and lateral movement, and 
   3. the MITRE ATT&CK technique ID. 

### ❓Questions❓ 
1. How does an RDP session differ from a Meterpreter session in terms of attacker capabilities?
2. Why is RDP a preferred method for attackers who want to interact with a graphical environment? 
3. What network monitoring indicators would suggest unauthorized RDP access?
4. How can organizations restrict RDP access to reduce the attack surface?

