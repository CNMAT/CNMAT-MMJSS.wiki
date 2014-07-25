Public Key: EJJyvQmxApiyjm8MVRLj

Delete Key: g33qwGryoBF5YajM8KpY

Super-secret private key: dqqr0RXvmAIYA064gKaA

Vine App API: https://api.vineapp.com/timelines/popular

Vine grabbing code:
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

# Dream Stream Writer

<pre><code>
----------begin_max5_patcher----------
871.3ocyWssaaiCD8Y6uBAAj7jWEdQhjp.AK1hVrKZAZWrOTTfff.ZIZalHS
oPRkF2h9uujTVowwIsxAIN8EaOCuLGdNblg9aiGEOs9ZgIN5UQmDMZz2FOZT
vk2wn01ihWxutnhaBSKVI9R8zyimzMjUbsM3tQKZDpxn4Ba+Xp1kRUkvFVGb
syFtsXgTM+Lsnv1EWHDmfwLDIcRDhRSPPBiwlDQyR.NOfDPzo+XKqas2cOkk
AH3f0efY8QeVsxp3KEgg9KsjW0OR2NXW0H5heb7M6ueQF4WCC.QI.u2uOdr+
iICjeVJLF9bwVDzBqs4UGcTI2xSLMb8EyZUIE0KORpZZsGoqqA+2ku8yeA+O
e7uguq4CSoe8Oazxq3VwYWHVc74Wbwk+KsB9Ik8sjOzL+MWd9qOrTK3KO18Q
whCP.dYakcQcc4gyDbibprRZWcbVBLEigzCWT2H5sHGZrbaq4XGBZbrgnrGv
URknntUEPM59jRz.kRDKICyvThSJI4dsDC2Isj96pVtEoMT9gPYIfTB.Ac7C
NIKOC.nShHDO6.Y6D6j8RyNlJYoPuqY6oo3j7LFcSFvewglkCA4gL9TFlvH6
.YfiuIhZGUXE5yDJ9zpv4CL.5nplaci6REucHtggbEg5CfVXDJWxirV8KOV9
kEEJfs23WjKUKklyPrmTBF87SvOgInaUQbWSTg.OGwRoHGc4xNoLRN1yhzGQ
lJ3kNS0UuZo6N6t1S5jl1oUxh2KVc5FshNYsgef0sfN4JdUq3zMZ7z6Kz2o2
Xcam0lCuoCbXZ0sRCyx88hntVOtFO3GTv.aKXo+Z8Zld9zvpuotvSfL8.Osx
3nakcVzy3KHNvrgxcvrNQy88Z85.y8JU36SpRGlTQnIDFH0+K.xmUkR2krJz
KcR0CnVt4zpq142.CnI437Lj+xJLOIiB.DVGm7SeCLZalA9HXlRYgugFWuJd
x.4ovbBWGty+eHb7792j7L0s5h930+V8nebtJEFqTE5qdqIA2XNKjkkB0sSa
KkFeWnvo+9UwACG5.fycv7yIdPCANdLC2OzS1.viGy38CbvCDNn8CbPCDN6I
wBLP37XtJ2k3yaZtRnMq2x.Rb09NuV6MISBlRUmYnvm6QYWI6mOM3gqc0Ast
hfs5thTWyHwi8w46i+e.LQaA9B
-----------end_max5_patcher-----------
</code></pre>

# Actual vine tutorial

https://www.youtube.com/watch?v=VDQfwODQc48