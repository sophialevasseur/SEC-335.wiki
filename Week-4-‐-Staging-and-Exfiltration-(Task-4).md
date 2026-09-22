## [Main Doc😱](https://github.com/sophialevasseur/SEC-335/wiki/Week-4-%E2%80%90-Staging-and-Exfiltration)

<img width="631" height="145" alt="image" src="https://github.com/user-attachments/assets/c5049554-5b38-41ff-99aa-4678b14e7207" />

***
# 🌹Background🌹 
Standard exfiltration over HTTP or Meterpreter's download channel can be detected by monitoring outbound connections to unusual ports or IPs. Non-standard protocol exfiltration hides data in traffic that firewalls and IDS systems typically allow.

**Common Non-Standard Exfiltration Methods:**

| Protocol | How It Works | Detection Difficulty | 
| -- | -- | -- | 
| ICMP | Data is encoded in the payload field of ping packets. Tools like ptunnel or icmpsh tunnel TCP traffic over ICMP. | High - many firewalls allow |  ICMP for network diagnostics | 
| DNS | Data is encoded in DNS queries (subdomain labels) or responses. Tools like dnscat2 or iodine create tunnels over DNS. | Medium - requires DNS traffic inspection to detect
| SMTP | Data is sent as email attachments or embedded in email bodies. | Low-Medium - email filtering may catch this
| HTTP/HTTPS | Data is hidden in HTTP headers, cookies, or POST bodies to look like normal web traffic. | Low - but harder to distinguish from legitimate web traffic |

# 🌲Your Task🌲

## 🌹1. Research two non-standard exfiltration methods (choose from ICMP, DNS, SMTP, or others)🌹
### ⚡Steganography⚡
   * "Attackers hide sensitive data inside seemingly benign files, such as images, videos, or audio files. To a security filter, the file appears to be a standard JPEG or MP4, but it contains hidden, encrypted information."

### ⚡DNS Tunneling⚡
   * "This method encodes data into Domain Name System (DNS) queries. Since DNS is required for almost all internet activity, it is rarely blocked, allowing attackers to "tunnel" data out via a single request at a time."

## 🌹2. Set up the tools on your C2 server - the tools may already be on Kali like dnscat2🌹
### ⚡Steganography⚡

### ⚡DNS Tunneling⚡

## 🌹3. Exfiltrate one of your archives from the Windows VM to your Kali server using each method🌹
### ⚡Steganography⚡

### ⚡DNS Tunneling⚡

## 🌹4. Decompress the exfiltrated archive and verify the contents are readable by showing the contents of 1 file🌹
### ⚡Steganography⚡

### ⚡DNS Tunneling⚡


# Resources: 
* [Invisible Data Exfiltration Paths](https://www.threatngsecurity.com/glossary/invisible-data-exfiltration-paths)