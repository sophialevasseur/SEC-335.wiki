## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Week-11-%E2%80%90-Pentesting-Web-Applications)

### 1. Open http://192.168.77.80/lookup. You see one text field (placeholder e.g. 4100237811) and a submit button. Type a canary first:
```
xssTEST123
```
<img width="828" height="262" alt="image" src="https://github.com/user-attachments/assets/d2f97a67-67de-4bd4-85ae-261475dc365d" />

### 2. Now press Ctrl+U to view the page source and search
<img width="1227" height="579" alt="image" src="https://github.com/user-attachments/assets/39b35ba1-8c37-4611-953f-454e636f9093" />

### 3. test again searching with <b>canary</b>
* If the test appeared as canary, it conforms the submission is taken as HTML:
<img width="973" height="457" alt="image" src="https://github.com/user-attachments/assets/27ad93e7-fab5-4eda-b3fb-ad3d917998c6" />

### 4. Enter the payload into the address bar: 
* http://192.168.77.80/lookup?connection=<script>alert(1)</script>

<img width="972" height="549" alt="image" src="https://github.com/user-attachments/assets/39656897-268b-44b5-8128-62e19211973c" />


***

<img width="806" height="279" alt="image" src="https://github.com/user-attachments/assets/487cfb6a-ed5b-4b3a-ac99-46d7a3fdbb0b" />






