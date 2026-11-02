## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Week-10-%E2%80%90-Linux-Initial-Access)

# Reaching your container
* Log in with any account of the available users. Once you are on your container, set up EasyTier with the steps below so your container, the lab server, and your Kali VM are on the same private network.

1. Install EasyTier:
```
curl -fsSL "https://github.com/EasyTier/EasyTier/blob/main/script/install.sh?raw=true" | sudo bash -s install
```
<img width="668" height="311" alt="image" src="https://github.com/user-attachments/assets/0a498fbc-8dd0-487a-b473-cdaeef4c33cd" />

***

2. Then stop the current service:
```
sudo systemctl stop easytier@default
sudo systemctl disable easytier@default
sudo systemctl status easytier@default
```
<img width="949" height="420" alt="image" src="https://github.com/user-attachments/assets/5720f6fe-a311-43ac-9791-47ea393c7291" />

***

3. Remove it:
```
sudo rm -f /etc/systemd/system/easytier@default
```
<img width="845" height="307" alt="image" src="https://github.com/user-attachments/assets/5c81112e-af66-426f-918f-1aaf8f6739c5" />


***
 
4. Download your respective service file from https://tinyurl.com/vk3daf49.

5. Then copy it to your systemd folder (replace with your filename):
```
sudo cp sophia-levasseur-easytier.service /etc/systemd/system/easytier.service
```
**SCREENSHOT OF COMMAND**
***
 
<img width="778" height="111" alt="image" src="https://github.com/user-attachments/assets/93e92137-ff5a-4b47-b92a-6c6b07f2d8c5" />

***

```
sudo systemctl daemon-reload
```
**SCREENSHOT OF COMMAND**
***
 
6. Enable and start the service:
```
sudo systemctl enable easytier.service
sudo systemctl start easytier.service
```
**SCREENSHOT OF COMMAND**
***
 
7. Check that it is running:
```
sudo systemctl status easytier.service
```
**SCREENSHOT OF COMMAND**
***
 
8. You should see three peers:
```
sudo easytier-cli peer
```
**SCREENSHOT OF COMMAND**
***
 
<img width="789" height="143" alt="image" src="https://github.com/user-attachments/assets/c233c85f-ca2e-4315-974f-22191d8716b9" />

9. Be sure sshd is enabled on Kali:
```
ps -ef |grep sshd
```
**SCREENSHOT OF COMMAND**
***
 
### Accounts on every container
The same 10 course accounts exist on all 25 containers. Seven are standard users: bthomas, llyons, bcarver, zschultz, pgreen, ldekula, and ggeorge. Three can run sudo: tcarpenter, rnovelli, and nkatz. Everyone shares one password, ChamplainPickles1, and all 10 accounts belong to the lab group.

### Ground rules for a shared host
<img width="785" height="172" alt="image" src="https://github.com/user-attachments/assets/b93729aa-c27a-43d0-9e11-53df3667f729" />

### What this module covers
Initial access is the kill-chain stage where an attacker wins a first foothold on a system. Enumeration, privilege escalation, and persistence all start from that foothold. This module gives you three footholds on Linux: delivering a backdoored application, tampering with a .deb package, and reusing credentials (simulating stolen credentials or cracked passwords). You met the first two ideas in the Windows labs. Here the target is Linux, so the file formats and tools change while the goals do not.







