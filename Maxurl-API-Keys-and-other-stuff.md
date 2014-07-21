Public Key: EJJyvQmxApiyjm8MVRLj

Delete Key: g33qwGryoBF5YajM8KpY

Super-secret private key: dqqr0RXvmAIYA064gKaA

Vine App API: https://api.vineapp.com/timelines/popular

Vin grabbing code:
----------------------
```
function get(url)
{
	var ajaxreq = new XMLHttpRequest();
	ajaxreq.open("GET", url);
	ajaxreq.onreadystatechange = readystatechange;
	ajaxreq.send();
}

function readystatechange()
{
	var rawtext = this._getResponseKey("body");
	var body = JSON.parse(rawtext);
	var url = body.data.records[0].videoUrl;
	outlet(0, url);
}
```
---------------------------

# CNMAT Dream Stream Keys

Public: roo0RqEXw3HOG1JpNb7z

Delete: 2RR5GxMzK8haqNnrY167

Private: jkkqP7l1VntE6NpgDqjB

Format String: http://data.sparkfun.com/input/[publicKey]?private_key=[privateKey]&dream=[value]&feasibility=[value]&hope=[value]&status=[value]