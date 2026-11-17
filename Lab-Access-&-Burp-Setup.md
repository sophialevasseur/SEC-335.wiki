## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Week-11-%E2%80%90-Pentesting-Web-Applications)


# 1.1 Map the application

You cannot attack what you do not know exists. Spend 20 minutes building a picture before testing anything.

1. Click through every page and feature in both roles you have (anonymous, customer, staff if you can get it). Note every form, every parameter in the URL, every hidden field, every cookie, every field name.

2. Watch Burp's Proxy history while you browse. Every request that scrolls past is a future attack surface. Keep Burp open beside the browser the whole time you work.

3. Look for leftovers: robots.txt, sitemap.xml, install-notes.txt, README, readme.txt, .git/, backup files (web.zip, db.sql), directory listings. These exist on real targets far more often than you think. ([§2.1](https://github.com/sophialevasseur/SEC-335/wiki/Lab-Access-%26-Burp-Setup/_edit#lesson-3)).

4. Fingerprint the stack: response headers (X-Powered-By, Server in the Burp response), cookie names (laravel_session = Laravel), error page style (Whoops / Ignition = PHP framework in debug mode), URL patterns. Framework knowledge tells you which weaknesses are plausible (e.g. Laravel routes commonly map 1:1 to controller functions).

5. Map the roles: which pages can anonymous users reach? Which require a login? Which are staff-only? Authorization bugs live exactly at those boundaries. On this lab the navigation bar itself is a map: anonymous visitors see Bill Lookup, Quick Check, Login, Register and a Staff link; customers additionally see My Dashboard, My Account, Upload Documents; staff see Admin Dashboard, Customers, Diagnostics.

On this lab, the map you should end up with looks like this (discover it yourself first, then compare):

<img width="517" height="278" alt="image" src="https://github.com/user-attachments/assets/02fceb33-91c4-470f-a77a-2c901c76221a" />

***

# 1.2 Probe every input: the "quote" test

Injection lives wherever user input is concatenated into code (SQL, HTML, shell commands). The single most useful habit: whenever you see a parameter, throw break-characters at it and watch what happens. Type the probe into the form field (or the URL in the address bar), or edit it in Burp Repeater and press Send.

<img width="500" height="175" alt="image" src="https://github.com/user-attachments/assets/8accdf60-aa40-40d0-8c57-d0119e6f3ae9" />

***

### The golden signal is a difference
Not just HTTP 500. Compare response status, length and content between normal and probe input. In Repeater, send the normal value and the probe value and compare the two responses side by side. A page that says "No results" for x and blows up with a database error for x' is telling you exactly where the weakness is.


***

# 1.3 Test authentication and session handling

1. Try to log in with SQL injection payloads (see [§2.3](https://github.com/sophialevasseur/SEC-335/wiki/Lab-Access-%26-Burp-Setup/_edit#lesson-5)) on every login form you find: customer login, staff login, password reset, API basic auth.

2. After logging in, inspect cookies: dev tools → Application → Cookies (or look at any request in Burp). Is the session cookie marked HttpOnly? Secure? If HttpOnly is missing, any XSS becomes account takeover ([§3.5](https://github.com/sophialevasseur/SEC-335/wiki/Lab-Access-%26-Burp-Setup/_edit#lesson-12)). On this lab laravel_session has no HttpOnly; that is the flaw that powers [§3.5](https://github.com/sophialevasseur/SEC-335/wiki/Lab-Access-%26-Burp-Setup/_edit#lesson-12).

3. Replay a request from a different account and see if the data changes. That is the fastest IDOR test there is.

4. Log out and replay a "logged-in" request from Burp (select it in Proxy history → right-click → Send to Repeater → Send). Sessions that survive logout, or state-changing requests without session checks, are findings.

***

# 1.4 Tamper with data and identifiers (IDOR hunting)

Applications pass object references everywhere: id=3, customerId=4100237811, bill numbers in forms. The habit:

1. Write down every identifier your own account legitimately produces.

2. Change one at a time: other values, other accounts, small integers, large integers, negatives, another role's IDs. The address bar and Repeater are both fine places to change them.

3. Watch what changes. If you can see or modify someone else's object, that is Insecure Direct Object Reference (CWE-639).

4. Extra marks for checking whether identifiers are guessable (sequential integers are) and whether method matters (state changes over GET are doubly broken: no CSRF token possible).

***

# 1.5 Test file uploads on three axes

Every upload feature is tested the same way, because filters fail at different layers:

1. **Filename/extension**: what is blocked? Try: double extensions (x.php.jpg), alternative executable extensions (.phtml, .php5, .pht, .phar, .asp, .jsp), case tricks (.PhP), trailing characters (x.php., x.php%00.jpg), no extension, and .htaccess.

2. **Declared content type**: the Content-Type header of the file part is set by your browser from the file's real type, but it is just a header, and with Burp you can rewrite it to anything before the server sees it. If the server trusts that header, any file passes.

3. **File content**: magic bytes. A file starting with GIF89a can still be full of PHP.

Then find where the file lands (the response usually tells you, e.g. "Document uploaded successfully: /uploads/name") and whether the server executes it (request the file; if PHP executes, you have code execution). Error messages that name blocked extensions ("File type not allowed: .php") are a gift: they enumerate the blacklist for you.


***

# 1.6 Review client-side behaviour (XSS hunting)

1. Every parameter whose value is echoed back is an XSS candidate. Find reflections with a canary first (type xssTEST123, then Ctrl+U and search for it), then check the context (between tags? inside an attribute? inside JavaScript?) and craft for that context.

2. Stored XSS is found by comparing perspectives: input you control (name, address, profile fields) × views that someone else (staff, admin) sees. If a privileged user's page renders your field raw, you have a stored XSS with privilege attached.

3. Check output-escaping by looking for your input in the raw HTML: if <script> comes back as &lt;script&gt;, the framework escaped it (safe); if it comes back byte-for-byte, it will execute.


***

# 1.7 The loop

Finding → confirming → exploiting → documenting is iterative. Every shell, cookie or dump you obtain is a new vantage point: log in as the new identity and go back to [§1.1](https://github.com/sophialevasseur/SEC-335/wiki/Lab-Access-%26-Burp-Setup/_edit#lesson-2). That is how a single parameter leads to full compromise.


*** 

# BURP SUITE SETUP

1. Search burpsuite in the kali menu, make a temporary project in memory, and click next, start. 
<img width="697" height="546" alt="image" src="https://github.com/user-attachments/assets/042b8232-6ef2-42f6-ad68-55cc66b0907d" />

***

2. Then open up a Firefox browser, in the address bar search in about:preferences -> network settings -> Manual Proxy -> configuration -> HTTP Proxy Set ip and port to 127.0.0.1:8080 use this also for HTTPS

<img width="585" height="409" alt="image" src="https://github.com/user-attachments/assets/8e4eece5-49a5-402f-95da-f56ce19eabcd" />

*** 

3. 

<img width="957" height="595" alt="image" src="https://github.com/user-attachments/assets/4b82b2fb-8762-468f-899f-ea822e52893a" />













