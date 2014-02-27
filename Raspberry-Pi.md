Websocketd ARM server works well on Raspberry Pi (Model B).

###Chrome
Does not need JQuery. Works with javascript alone.

Tested on...
`Chromium v32.0.1700.107, Ubuntu 13.10, JavaScript V8 3.22.24.17`

###Firefox
But server messages do not show on web browser client Firefox v27 in Ubuntu using JavaScript alone.
All you will receive is blank messages or no messages at all from websocketd in a Firefox browser.

Your web page must use **JQuery** (tested with **JQuery v1.10.2**) with **Firefox v27+**. otherwise you will receive blank/no messages from websocketd

###Files Modified
**count.sh** - NO CHANGES (same as example provided in Ten Minute Tutorial).

**count.html** CHANGES MADE (adjustments from Ten Minute Tutorial version)

1. Add to head in html

`<script src="http://code.jquery.com/jquery-1.11.0.min.js"></script>`

2. Comment Out Javscript, add JQuery.

`// document.getElementById('count').innerText = event.data;`
`$('#count').html(event.data);`

P.S. This is just what I was looking for, Thanks Joe. Lightweight on Raspberry Pi, NGnix, PHP5-FPM.
I Hope this helps someone.