## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Week-11-%E2%80%90-Pentesting-Web-Applications)

# Goal: log in as a staff user without knowing their password, using a SQL injection in the login

### 1. Open http://192.168.77.80/login (nav: Login). The form has E-Mail Address (a plain text box), Password, a Remember Me checkbox and a Login button. Type a single quote into the Email field and anything into Password:

<img width="707" height="559" alt="image" src="https://github.com/user-attachments/assets/de7f96be-d8b2-4d04-a73c-49ca2fffeb5d" />


***
<img width="803" height="525" alt="image" src="https://github.com/user-attachments/assets/9b3f8246-81fe-427f-a2e7-7b972a6681e0" />



### 2. Fill in the login form (this is not a URL trick; you just type into the box):

<img width="776" height="426" alt="image" src="https://github.com/user-attachments/assets/fdc95161-0ff8-4c55-8c2e-8f92483113b0" />

***

<img width="826" height="540" alt="image" src="https://github.com/user-attachments/assets/bee3e7f3-4889-497f-b08a-2d1cdd88103a" />

### 3. Logout and go to http://192.168.77.80/login
* username: ' OR email='g.lindqvist@electra.lab'#
* password: anything

<img width="879" height="422" alt="image" src="https://github.com/user-attachments/assets/245c8ece-0eee-4760-85da-7f1d69f5d6e6" />


***


### 4. Logout and go to http://192.168.77.80/admin/login
* username: ' OR '1'='1'# 
* password: anything
<img width="1041" height="672" alt="image" src="https://github.com/user-attachments/assets/0e6d9c61-cb9c-4de5-a55a-b964ba3abd7f" />

***

# Submission: 
1. Screenshots of the customer dashboard as Marcus Holloway and the staff Billing Console after the bypass (no password used).
<img width="1198" height="607" alt="image" src="https://github.com/user-attachments/assets/468d9b5d-487c-4396-bff9-217fdf7c2f6e" />

