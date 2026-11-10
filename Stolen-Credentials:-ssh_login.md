## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Week-10-%E2%80%90-Linux-Initial-Access)

# Credentials you already hold

Password reuse is one of the quietest ways into a network. People repeat passwords across accounts and machines, so a credential from one place often opens another. Attackers sweep harvested logins across every SSH port they can find and keep whatever sticks. This task plays that role against your own container, using the course account and password you already have.

The tooling is your choice. Metasploit has a built-in module for this job: auxiliary/scanner/ssh/ssh_login, which takes a host, a port, and a set of credentials and tries SSH logins for you. Any SSH client or script does the same work. Metasploit simply carries modules that expedite many of the manual tasks you would run by hand.

# The show options habit
Every Metasploit module ships with its own settings, and each one demands different values. Run show options as soon as a module is loaded. It lists what is required, what is optional, and which defaults are in play. Most failed module runs trace back to a setting nobody filled in.

# Log in with the module
<img width="791" height="267" alt="image" src="https://github.com/user-attachments/assets/0bb33789-37e2-4325-892b-f5487e680882" />

```
use auxiliary/scanner/ssh/ssh_login
show options
set RHOSTS 192.168.77.50
set RPORT 22
set USERNAME tcarpenter
set PASSWORD ChamplainPickles1
run
sessions
```


<img width="1262" height="512" alt="image" src="https://github.com/user-attachments/assets/9316ef32-508d-4837-b85e-a267381b4ef1" />










