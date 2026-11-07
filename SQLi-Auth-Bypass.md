## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Week-11-%E2%80%90-Pentesting-Web-Applications)

# Probe
1. Log in (if necessary repeat the [§2.3](https://github.com/sophialevasseur/SEC-335/wiki/SQLi-Auth-Bypass/_edit#lesson-5) bypass), open My Account, change something trivial (e.g. append 2 to your address) and click submit. You land back on My Dashboard with "Account details updated successfully."

2. Now look at the address bar: it shows just /home. Your data never appears in it, and that is the first clue. The form answered with a redirect (HTTP 302), so the URL that carried your data was on screen for only a fraction of a second. Never judge a request by the address bar alone.

3. To see what was actually sent, open dev tools (F12) → Network tab and click submit again. Click the update row in the list. The request line reads:
```
HTTP
GET /home/profile/update?id=1&name=Marcus+Holloway&email=m.holloway%40electra.lab&address=...&password=
```

A GET request, every parameter (including the record id) in the query string. (Burp's Proxy history records the same request if you prefer working there.)

4. Right-click the form → Inspect to see where the id comes from: a hidden field <input type="hidden" name="id" value="1"> with your numeric user id. The server trusts it blindly.

5. Change the id to another number (try 3) and change address to something obvious like HACKED-BY-<you>. Either paste the edited URL straight into the address bar (issuing a GET directly is exactly what the form did), or edit it in Burp Repeater and press Send.

6. Did anything change for another customer? Verify by logging in as that customer (the SQLi bypass with ' OR email='d.okafor@electra.lab'#) and opening their My Account.


***

# Exploit

```
TEXT
http://192.168.77.80/home/profile/update?id=3&name=Daniel%20Okafor&email=d.okafor@electra.lab&address=1%20Attacker%20Way&password=pwned123
```
You just edited customer 3's account. With password set, you can now log in as them with the normal login form. Full account takeover. Try changing the email too and observe the uniqueness constraint and its database error: errors leak schema details.

Note the compounding design flaw: this is a state change over GET with no CSRF token. It can be triggered cross-site with a simple <img src="http://192.168.77.80/home/profile/update?id=3&address=..."> embedded in any page the victim visits. That is a drive-by attack when any customer visits an attacker's page ([§4.5](https://github.com/sophialevasseur/SEC-335/wiki/SQLi-Auth-Bypass/_edit#lesson-18)).


***

# Explanation
Two bugs: 
1. authorization: 
   * the record to update must come from Auth::user(), not from client input
2. Transport: 
   * writes over GET, no CSRF protection.

*** 

# Fix
Derive the record from the authenticated session, use POST/PUT with CSRF tokens for writes, re-authorize on the server for every object access.










