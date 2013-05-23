FAQ
===
Where is the data stored?
---
Since extensions of Opera do not have the permission to read or write in local drives, all the scripts are stored in the extension storage. Scripts can be exported to a zip file in Options > Advanced.

Global excludes
---
Works just like `@exclude` but for all scripts. Check [Greasemonkey docs](http://wiki.greasespot.net/Include_and_exclude_rules) for more details.
e.g.: `*.163.com/*`  (wild card expression) or `/\.163\.com\//` (regular expression) matches all pages in site 163.com.

Data export
---
When exported, a zip file will be generated and causes a download. Just save it to local drives instead of downloading it using a download tool. This file can be loaded by compressors like 7-zip, after renaming it to xxx.zip, in which are the user scripts exported as well as a config file for Violentmonkey. The exported zip file can be imported by Violentmonkey (both Opera and Maxthon versions).