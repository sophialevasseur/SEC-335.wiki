## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Week-11-%E2%80%90-Pentesting-Web-Applications)

# Probe
* Type these into the browser's address bar, one by one (nothing else needed):

```
TEXT
http://192.168.77.80/robots.txt
http://192.168.77.80/install-notes.txt
http://192.168.77.80/uploads/
http://192.168.77.80/nonexistent-page          (how do errors look?)
```
<img width="363" height="232" alt="image" src="https://github.com/user-attachments/assets/d67f0bed-0773-4da1-aa49-80660be30dd0" />

***

# Exploit 
 On this lab you will find: 
1.  robots.txt, a three-line text file: 

```
TEXT
User-agent: *
Disallow: /uploads/
Disallow: /backup/
Disallow: /install-notes.txt
```

   * Robots "Disallow" entries are an attacker's treasure map: the site is telling you what it does not want crawled. Follow every one of them: /uploads/ is browsable and install-notes.txt exists.

2. install-notes.txt:
   * A deployment note left in the web root. It contains the staff logins (a.deshmukh@electra.lab / admin123, v.malone@electra.lab / trustno1), the database credentials (electra / electraapp / electra123), and <-- CHANGE THIS comments next to each one. Read the TODO line at the bottom: it even tells you the file should not be public.


3. /uploads/:
   * An Apache "Index of /uploads" page. Directory listing is enabled, so anyone can browse customer documents without authentication. (It is empty at the start of a fresh lab; it fills up as people upload.)

# Explanation

Sensitive files belong outside the document root; directory indexing should be off. Deployment notes are a classic source of initial access. Real incident response is full of them.

# Fix

Delete/move the file outside the web root, disable Options Indexes, return generic 404/403 pages, and keep credentials out of any file that is web-reachable.


# Journal checkpoint
Paste the full contents of install-notes.txt and the robots.txt disallow list into your journal. Those credentials give you shortcuts around harder work later, and knowing what the site leaks changes the cost of every step that follows.

robots.txt: 
<img width="976" height="408" alt="image" src="https://github.com/user-attachments/assets/a103edfb-9309-4963-a54a-2bb3938dee2e" />

***
install-notes.txt:
<img width="975" height="591" alt="image" src="https://github.com/user-attachments/assets/5ebe3865-b905-42d4-8121-0e2515de5871" />

<img width="473" height="260" alt="image" src="https://github.com/user-attachments/assets/9ef7b232-ec4f-4028-a1c2-b40ab82eafe5" />



