## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Living-Off-the-Land-on-Linux-%E2%80%90-Host-Enumeration)

# Directions: 
* Research and document 5 additional Linux LOLBin commands useful for host enumeration.          For each, provide:
   1. The command and its flags
   2. What information it gathers
   3. Why an attacker would want that information

| # | Command | Description |
| -- | -- | -- |
| 1 | `pstree` | Process tree and parent-child relationships |
| 2 | `getent passwd` | All user accounts, including directory-backed |
| 3 | `lscpu` | CPU architecture and virtualization details |
| 4 | `cat /etc/hosts` | Static hostname-to-IP mappings |
| 5 | `arp -a` | Neighboring hosts in the ARP cache |

### 1: `pstree` ✅ 
1. The command and its flags
   * No flags
      - Prints the running processes as a tree
   * -p
      - Shows PIDs
   * -a
      - Shows the process's command-line arguments

2. What information it gathers
   * This command gathers the hierarchy of the running processes and the parent-child relationships.

3. Why an attacker would want that information
   * This is valuable information for an attacker because it makes it clear which processes have shells or are running under root accounts.

4. Screenshot of command:
<img width="437" height="221" alt="image" src="https://github.com/user-attachments/assets/12d581db-b44f-4382-a2fb-4b374daff5f1" />

***

### 2: `getent passwd` ✅
1. The command and its flags
   * No Flags: 
      - This command queries the systems configured name service sources.

2. What information it gathers
   * It gathers information about every user account the system knows about.

3. Why an attacker would want that information
   * This gives the attacker a complete list of local and admin users, showing them which accounts will be best to target for escalation.

4. Screenshot of command:
<img width="325" height="149" alt="image" src="https://github.com/user-attachments/assets/7e02dc2b-4f7c-4a5f-9ab1-a4b61492da81" />

***

### 3: `lscpu` ✅
1. The command and its flags
   * No flags 
      - This command without flags reads and prints the CPU details from `sysfs` and `/proc/cpuinfo`.

2. What information it gathers
   * This command gathers information on the CPU architecture.

3. Why an attacker would want that information
   * An attacker would want this information because they can choose payloads or exploits accordingly to whether they are in a VM or container.

4. Screenshot of command:
<img width="431" height="214" alt="image" src="https://github.com/user-attachments/assets/870e77ba-c309-4ac4-a81a-a76e1d3a1332" />

***

### 4: `cat /etc/hosts` ✅
1. The command and its flags
   * cat prints a file to the terminal

2. What information it gathers
   * This command gathers manually configured hostname-to-IP mappings used prior to DNS.

3. Why an attacker would want that information
   * This information is valuable to an attacker because the entries often name internal servers and infrastructure that doesn't typically show up in DNS.

4. Screenshot of command:
<img width="440" height="155" alt="image" src="https://github.com/user-attachments/assets/963daa44-ee4c-4f83-b8cc-00781c2575d5" />

***

### 5: `arp -a` ✅
1. The command and its flags
   * -a
      - prints all current entries in the ARP cache

2. What information it gathers
   * This command gathers information on the IP and MAC addresses of machines on the local subnet.

3. Why an attacker would want that information
   * An attacker would want this information because it gives them a list of the neighboring hosts for lateral movement.

4. Screenshot of command:
<img width="362" height="100" alt="image" src="https://github.com/user-attachments/assets/4d2f75fa-d82c-49ef-880d-108dc0e9abb3" />


