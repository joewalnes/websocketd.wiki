Server Works well on Raspberry Pi (Model B)
Server messages do not respond to web browser client Firefox v27 in Ubuntu using JavaScript alone.
All you will receive is blank messages from websocketd in web browser.

###Firefox
Your web page must use **JQuery** (tested with **JQuery v1.10.2**) with **Firefox v27+**. otherwise you will receive blank messages from websocketd

###Chrome
Does not need JQuery. Works OK with javascript.

`Chromium v32.0.1700.107, Ubuntu 13.10, JavaScript V8 3.22.24.17`

###Files Modified for Firefox Client
**count.sh** (same as example provided in Ten Minute Tutorial)

**count.html** (adjustments from Ten Minute Tutorial version)

1. Add to head in html

`<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js"></script>`

2. Comment line 26

`document.getElementById('count').innerText = event.data;`

Add to line 27
`$('#count').html(event.data);`

P.S. this is just what I was looking for. Lightweight on Raspberry Pi, NGnix, PHP5-FPM