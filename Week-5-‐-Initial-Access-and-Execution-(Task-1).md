## [😱Main DOC 😱](https://github.com/sophialevasseur/SEC-335/wiki/Week-5-%E2%80%90-Initial-Access-and-Execution)

<img width="475" height="92" alt="image" src="https://github.com/user-attachments/assets/01ecbfa8-3d53-4ddf-86ff-8d3facfcb93c" />



# 🌲Steps🌲 

1. Open Word and navigate to View > Macros > View Macros
2. Enter "AutoOpen" as the Macro Name and click Create
3. In the VBA editor, delete the default content and paste the provided macro code
4. Replace the placeholder IP address (YOUR_ACTUAL_IP) with the IP address of your attack VM
5. Set up your Metasploit listener to receive the connection
6. Click the Play button in the VBA editor to execute the macro
7. Verify that a shell session is established in Metasploit
8. Kill the Metasploit session and restart the listener for subsequent tasks

<img width="473" height="92" alt="image" src="https://github.com/user-attachments/assets/a869ba29-dd2d-4c98-8082-b05011fb366b" />

***

# Submission💯 
<img width="473" height="185" alt="image" src="https://github.com/user-attachments/assets/eabdc6df-e60b-4ab2-a827-b14b855b0653" />

   1. a video showing the VBA editor with your macro code being pasted, ❌ 
   2. a video of the macro executing and the download occurring, ❌
   3. a video of the Meterpreter session being established in Metasploit, ❌
   4. an explanation of how this macro achieves code execution, and 
   5. the MITRE ATT&CK technique ID. 

### ❓Questions❓ 
1. Why is the "AutoOpen" macro name significant? 
   * The AutoOpen macro name is significant because it automatically runs after you open a document. 
2. What defensive measures can organizations implement to block macro-based attacks?
   * Deactivating default macros that are not needed
   * Make sure that users can't re-enable macros that were manually turned off
   * Macro privileges
   * Ensure macros can't contain sensitive information

# Resources: 
* [Word Macros: The Risk](https://makeofficework.com/word_macros_the_risk.htm)
* [How to protect your organization from malicious macros - ITSAP.00.200](https://www.cyber.gc.ca/en/guidance/how-protect-your-organization-malicious-macros-itsap00200)



