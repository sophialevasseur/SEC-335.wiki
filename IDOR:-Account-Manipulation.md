## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Week-11-%E2%80%90-Pentesting-Web-Applications)

### 1. Login to M.HOLLOWAY account and navigate to profile page
<img width="717" height="591" alt="image" src="https://github.com/user-attachments/assets/81d74b33-0386-4193-b992-eb4cbbaa84e8" />


***

### 2. Change something trivial on the page: (I appended the 2 from his address), save changes.
<img width="704" height="412" alt="image" src="https://github.com/user-attachments/assets/db6be20e-53c7-436a-b73b-f3321c1c967e" />

***

### 3. To see what was actually sent, open dev tools (F12) → Network tab and click submit again. Click the update row in the list. The request line reads:
```
GET /home/profile/update?id=1&name=Marcus+Holloway&email=m.holloway%40electra.lab&address=...&password=
```

<img width="1147" height="394" alt="image" src="https://github.com/user-attachments/assets/bfd6c944-7adf-4a8a-b81d-2e5caf5be78e" />

***

### 4. Right-click the form → Inspect to see where the id comes from: a hidden field <input type="hidden" name="id" value="1"> with your numeric user id. The server trusts it blindly.

<img width="427" height="139" alt="image" src="https://github.com/user-attachments/assets/6424005c-5ef5-4651-a898-5f61c79c93c0" />

***

### 5. Change the id to another number (try 3) and change address to something obvious like HACKED-BY-<you>. Either paste the edited URL straight into the address bar (issuing a GET directly is exactly what the form did), or edit it in Burp Repeater and press Send.

<img width="501" height="236" alt="image" src="https://github.com/user-attachments/assets/19790102-8e4d-465f-924c-40a1e9598299" />

***
<img width="834" height="517" alt="image" src="https://github.com/user-attachments/assets/b7c2727d-2577-4ae6-abfd-67213ea29b6e" />
