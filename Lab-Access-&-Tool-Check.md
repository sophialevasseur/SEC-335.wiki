## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Attacking-AD)

### Lab Network Diagram: 

| Host | IP (mesh) | Role | 
| -- | -- | -- | 
| kali | 192.168.77.60 | Your attacker box (Proxmox VM). impacket, Metasploit, john, hashcat, faketime. All attacker commands start here. | 
| ws08-win11 | 192.168.77.100 | Windows 11 client — the only Windows workstation. Initial-access target and pivot host for lateral movement. | 
| ws08-dc | 192.168.77.53 | Domain Controller (Server 2025 Core): AD DS + DNS + KDC. Holds every account's keys. | 

# Task 1 Steps: 
### 1. Login into the Kali VM and RDP into the network via terminal.
```
xfreerdp3 /v:192.168.77.100 /u:docker /p:admin /cert:ignore
```
<img width="936" height="342" alt="image" src="https://github.com/user-attachments/assets/2f665b89-256a-4c7d-81da-59b897fdbb95" />

***
<img width="536" height="199" alt="image" src="https://github.com/user-attachments/assets/6ab7080c-e386-43c5-bc5e-8216f6257764" />


### 2. Open a terminal and run the nc commands:
```
hostname -I
ping -c 2 -W 2 192.168.77.53
nc -z -v -w 3 192.168.77.53 88
nc -z -v -w 3 192.168.77.53 389
nc -z -v -w 3 192.168.77.53 445
```
<img width="567" height="329" alt="image" src="https://github.com/user-attachments/assets/9a1e6617-80b3-4a38-896e-1d93a0f40c75" />

*** 
<img width="503" height="251" alt="image" src="https://github.com/user-attachments/assets/304d2c4f-a1bb-4e9f-bbe0-6f66e1590b38" />

### 3. Create the Kerberos client config for the lab:
```
cat > /tmp/krb5.conf <<'EOF'
[libdefaults]
    default_realm = WS08.LOCAL
    dns_lookup_kdc = false
    dns_lookup_realm = false
    rdns = false
    ticket_lifetime = 24h
    forwardable = true
[realms]
    WS08.LOCAL = {
        kdc = 192.168.77.53
        admin_server = 192.168.77.53
    }
[domain_realm]
    .ws08.local = WS08.LOCAL
    ws08.local = WS08.LOCAL
EOF
```
<img width="393" height="375" alt="image" src="https://github.com/user-attachments/assets/a0ab86c2-5796-4bd6-9bbf-416bc602e77a" />

***

### 4. Cat the file to make sure it was created: 
```
cat /tmp/krb5.conf
```
<img width="323" height="374" alt="image" src="https://github.com/user-attachments/assets/624d86f8-5eed-491e-8b15-8823eac19628" />

*** 

### 5. To get your mesh IP address run the following command: 
```
ip -br addr
```
<img width="669" height="183" alt="image" src="https://github.com/user-attachments/assets/a2ee0eaf-0583-4624-909b-aa7a6b0c49d1" />

*** 

# TASK 1: Lab Access & Tool Check
### Submit probe output showing 88/389/445 reachable and your mesh IP, plus your hand-drawn map.







