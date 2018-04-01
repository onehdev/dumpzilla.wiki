# Dumpzilla Manual

1. Introduction.
1. Requirements.
1. Install dumpzilla in Windows.
1. Install dumpzilla in GNU / Linux.
1. Sintax.
1. Options.
1. Examples of use.
1. Integrate dumpzilla output into ElasticSearch / Kibana.

# 1 Introduction

Dumpzilla application is developed in Python 3.x and has as purpose extract all forensic interesting information of Firefox, Iceweasel and Seamonkey browsers to be analyzed. Due to its Python 3.x developement, might not work properly in old Python versions, mainly with certain characters. Works under Unix and Windows 32/64 bits systems. Works in command line interface, so information dumps could be redirected by pipes with tools such as grep, awk, cut, sed... Native python regular expressions can also be used. Dumpzilla allows to visualize following sections, search customization and extract certain content.

 - Cookies + DOM Storage (HTML 5).
 - User preferences (Domain permissions, Proxy settings...).
 - Downloads.
 - Web forms (Searches, emails, comments..).
 - History.
 - Bookmarks.
 - Cache and HTML5 (Offline cache) cache Visualization / Extraction.
 - visited sites "thumbnails" Visualization / Extraction .
 - Addons / Extensions and used paths or urls.
 - Browser saved passwords.
 - SSL Certificates added as a exception.
 - Session data (Webs, reference URLs and text used in forms).
 - Visualize live user surfing, Url used in each tab / window and use of forms. 
 - Python Regular Expressions support to search.
 - Possibility of obtaining output in JSON files, one per section.

Dumpzilla will show SHA256 hash of each file to extract the information and finally a summary with totals.
Sections which date filter is not possible: DOM Storage, Permissions / Preferences, Addons, Extensions, Passwords/Exceptions, Thumbnails and Session 

Cache (no html5): Dumpzilla extracts the files from the normal browser cache (Images, javascript, xml, videos, etc). The cache files of the mozilla browsers, like other applications, are not within the user profile, they have their own directory. To find out where the current directory of the caches is located, you can type the URL "about: cache". These are the most common routes.

* Linux: /home/busi/.cache/mozilla/firefox/czgxbzqe.default/
* Windows: C:\Users<user>\AppData\Local\Mozilla\Firefox\Profiles\czgxbzqe.default\

Dumpzilla will show all the files in cache ordered by dates and their metadata (source URL, size, expiration date, etc) whenever the browser profile uses version 2 of the Mozilla cache (year 2016). For older versions, extracting metadata from the files in the cache is not supported by dumpzilla.

Other applications to interact with the Mozilla browser cache:

* **MozCache**: http://mozcache.sourceforge.net/
* **MozCache (Bash script)**: https://github.com/Busindre/MozCache

# 2 Requirements:

* Python 3.x.
* Python Magic Module: https://github.com/ahupp/python-magic (Optional).

# 3 Install dumpzilla in Windows.

## Install Magic Module in Windows (optional).

* Install Magic Module: https://github.com/ahupp/python-magic (`python setup.py install`).
* Get the GnuWin32 File utility (Binaries and Dependencies): http://gnuwin32.sourceforge.net/packages/file.htm
* Place magic1.dll from the Binaries package into your C:\windows\system32 directory. 
* Put "magic" from the Binaries package into your C:\windows\system32 directory.
* Place zlib1.dll and regex2.dll from the Dependencies package into your system32 directory.


## Windows Console Tips:

In Windows command line:
```bash
set PYTHONIOENCODING=UTF-8
```
Read: http://wiki.python.org/moin/PrintFails#Windows

Ok, but I still see strange characters in the console !!

* **Solution 1**: Redirect output to a file (>)
* **Solution 2**: Unix is Sexy

### Execute / Install dumpzilla manually.
```{r, engine='bash'}
tar -zxvf dumpzilla-XX.XX.XX-X.tgz
cp dumpzilla-XX.XX.XX-X

# Execute the script dumpzilla.py
# python dumpzilla.py

# Installation.
mv dumpzilla.py /usr/bin/
chmod 755 /usr/bin/dumpzilla
mv dumpzilla /usr/share/bash-completion/completions/
. /usr/share/bash-completion/completions/dumpzilla
```

# 4 Install dumpzilla in Debian, Ubuntu, LinuxMint, etc

```{r, engine='bash'}
########## Option 1.

sudo dpkg -i dumpzilla_26.11.2014-1.deb
# sudo apt-get install -f
 
########## Option 2. (apt)

# The .deb package must be in /var/cache/apt/archives/
apt-get install dumpzilla
```

### Install dumpzilla in RedHat, Fedora, CentOS, Mageia, etc.
```{r, engine='bash'}
# CentOS / Redhat / Fedora.
yum install dumpzilla.XX.XX.XX-X.rpm

# Fedora.
dnf localinstall dumpzilla.XX.XX.XX-X.rpm

# Mageia.
rpmi.update -a
urpmi --auto-select dumpzilla.XX.XX.XX-X.rpm
```

### Install dumpzilla in Arch.
```{r, engine='bash'}
# yaourt package manager.
yaourt dumpzilla

# Creating a package and installing it from the PKGBUILD file.
yaourt -P ./dumpzilla_arch -i
```

# 5 Sintax.

## Dumpzilla command line.

Locate the profile browser directory which will for audit:
```
* Windows: `C:\Documents and Settings\xx\Application Data\Mozilla\Firefox\Profiles\xxxx.default`
* Unix: `$HOME/.mozilla/firefox/xxxx.default/`
```

**Sintax**: `python dumpzilla.py browser_profile_directory [Options]`

# 6 Options.
```
 --Addons   Show browser used Addons / Extensions and paths / URLs.


 --Bookmarks    Show stored sites in bookmarks. 
  -bm_create_range <start> <end>    Filter the installation by date range (YYYY-MM-DD HH:MM:SS).
  -bm_last_range <start> <end>      Filter last update by date range (YYYY-MM-DD HH:MM:SS).


 --Certoverride     Show added SSL certificates.


 --Cookies      Show cookies and DOM storage if is specified.
  -showdom                      Show DOM stored data and cookies.
  -domain <string>              Filter by domain name (Wildcards support).
  -name <string>                Filter by cookie name (Wildcards support).
  -hostcookie <string>          Filter by Vhost (Wildcards support).
  -access <date>                Filter by access date (Wildcards support).
  -create <date>                Filter by creation date (Wildcards support).
  -secure <0/1>                 Filter by cookies with secure flag secure enabled 0:Yes / 1:No.
  -httponly <0/1>               Filter by HttpOnly type 1:Yes / 0:No.
  -last_range <start> <end>     Filter last access date by range (YYYY-MM-DD HH:MM:SS).
  -create_range <start> <end>   Filter the create date by range (YYYY-MM-DD HH:MM:SS).

  NOTE: Date wildcards: ('%' '_' '/') and Date format: YYYY-MM-DD hh:mi:ss
        Examples: "2016%", "2017-1%-%"
        Wildcards should not be used in date ranges !!

 --Downloads    Show the downloads, also history stored, and list directories download.
   -range <start> <end>     Filter by download initialization dates (YYYY-MM-DD HH:MM:SS).


 --Export <directory>   Output to JSON files.


 --Forms     Show used forms data and written text in them (Email, comments, searches,...).
   -value <string>          	Filter written text in a form (Wildcards support).   
   -forms_range <start> <end>   Filter form used date by range (YYYY-MM-DD HH:MM:SS).


 --Help     Display this help and exit

 --History  Show visualized webs.
   -url <string>                        Filter by URL (Wildcards support).  
   -title <string>                      Filter by web "title" (Wildcards support).
   -date <date>                         Filter by access date (Wildcards support).
   -history_range <start> <end>         Filter visualization date by range (YYYY-MM-DD HH:MM:SS).
   -frequency                           Show most visited sites first.

 --Keypinning     Show HPKP and HSTS settings for domains.
   -entry_type <HPKP|HSTS>   Filter type HPKP or HSTS.

 --OfflineCache     Show which domains store offline data (html5) and allow extract their data.
   -cache_range <start> <end>   Filter stored date by range (YYYY-MM-DD HH:MM:SS).
   -extract <directory>     	Extract offline cache content to specified directory.


 --Preferences      Show user preferences.


 --Passwords    Show and decode stored users and passwords (No master password).


 --Permissions      Show permissions set on certain webs.
   -host <string>               Filter by domain (Wildcards support).
   -modif <date>                Filter by modification date (Wildcards support).
   -modif_range <start> <end>   Filter modification date by range (YYYY-MM-DD HH:MM:SS).


 --RegExp   Activate Python regular expressions support.


 --Session  Show last and next-to-last session data. Last Webs and used forms.


 --Summary  Shows as output a summarization of the results.


 --Thumbnails   Extract browser start or new tab/window thumbnails.
   -extract_thumb <directory>   Extract thumbnails pictures (If exist) to specified directory.


 --Verbosity    Log level in output: DEBUG|INFO|WARNING|ERROR|CRITICAL.


 --Watch    Show in daemon mode the URLs and text form in real time. To finish: Ctrl + C.
   -text <string>   Filter text.
```
You do not need to write the full command options, using the first few letters is enough. These two commands are the same (Passwords and strings cached in web forms).
```
python dumpzilla.py $HOME/.mozilla/firefox/1n2szpb1.default/ --Passwords --Forms
python dumpzilla.py $HOME/.mozilla/firefox/1n2szpb1.default/ --Pa --F
```

# 7. Dumpzilla command examples.

## Cookies with Wildcards and data range:

```bash
dumpzilla 8wkejxi8.default/ --Cookies -httponly 0 -name ST-1%  -create 2016%

Domain: youtube.com
Host: .youtube.com
Name: ST-1sga82r
Value: csn=Pqo9WIHqHoTPiAbs1YCwDQ&itct=CEcQ3DAYASITCIH4hrnNzt0CFYQnwgod7CoA1ik0JFIQcmFwIHJlY3BtaWxhdGlvbg
Path: /
Expiry: 2019-11-29 19:43:40
Last Access: 2016-11-29 19:43:35
Creation Time: 2016-11-29 19:43:35
Secure: No
HttpOnly: No
```
This command displays domains and their DOM + data the Cookies accessed between two given dates.
```bash
dumpzilla .mozilla/firefox/8wkejxi8.default/ --Cookies -domain google%  -last_range "2016-03-04 01:28:09" "2016-11-04 01:28:51" -secure 0 -httponly 0 -showdom | less

Domain: googleusercontent.com
Host: webcache.googleusercontent.com
Name: spu_box_1453
Value: true
Path: /
Expiry: 2016-11-29 23:57:01
Last Access: 2016-10-30 23:57:01
Creation Time: 2016-10-30 23:57:01
Secure: No
HttpOnly: No

====================================================================================================
DOM Storage          [SHA256 hash: 9a5c525784821eaa9ccf694aff0e2f159cbdef2078e67f0d07550dbb9c83c63c]
====================================================================================================

Domain: accounts.firefox.com
DOM data: 1

Domain: self-repair.mozilla.org
DOM data: {"flows":{},"lastRun":0}

Domain: accounts.firefox.com
DOM data: "4a1235a1-335b-48d9-ad43-cdf7bb8146bd"

```

## Use of regular expresions (regex)

**Use regular expressions to detect SQL Code injection**.
```bash
dumpzilla 8wkejxi8.default --RegExp --History  -url  "(union.*select|\;.SELECT|\;.DECLARE|FROM*DUAL|and.true|and.false|/\*/\*|select.char|\).or.\(|@@|AND.ISNULL|WAITFOR.DELAY|\'.\|\|.\'|load_file|INTO_OUTFILE|INTO_DUMPFILE|\.\./\.\./)"

Last Access: 2012-01-22 15:29:11
Title: XXX Entertainment: The Official Site of the Porn Star - XXX - Node: Search
URL: http://www.XXX.com/guests/NSpage.php?node=Search&Performer=Abella%20Danger%20and+false--&offset=10&p=2+and+false--

Last Access: 2012-01-20 19:46:31
Title: XXX - News Details - Arbeiterwohlfahrt Bezirksverband XXX e.V.
URL: http://www.XXX.de/main/index.php?webcode=news_details&news_id=124+and+false--
Frequency: 1

```

**Use LIKE MySQL syntax to filter URLs in browser history: "\", "%" y "_")**.
```bash
dumpzilla .mozilla/firefox/8wkejxi8.default/ --History  -url "%cater_ell_donna%\/guests\/co%"

Last Access: 2013-05-12 14:27:50
Title: contentThumb.jpg (Imagen JPEG, 1280 × 720 píxeles)
URL: http://www.caterbelladonna.com/guests/content2/contentThumb.jpg
Frequency: 1
```

## Audit real time surfing filtering Yahoo, hotmail and Gmail content:

Remember that "-text" option of "--Watch" can use grep wildcards. This command prints all the windows / tabs that contain "-text".

```bash
$ dumpzilla yle8qt6e.default --Watch -text  "yahoo\|live\|gmail"

	Title: Redactar - luser1985@gmail.com - Gmail
	URL: https://mail.google.com/mail/?shva=1#drafts/13d4aa3d5e74265e


	Title: (29 no leídos) - Karl Müller - Yahoo! Mail
	URL: http://es-mg42.mail.yahoo.com/neo/launch?.rand=4vhbkln5s409p#mail


	Title: Yahoo! - 404 Not Found
	URL: http://es-mg42.mail.yahoo.com/app/minty/options/general
	Form: {'s1p': 'Big Butt'}


	Title: Una contraseña no es suficiente
	URL: https://account.live.com/Proofs/Manage?ru=https://login.live.com/login.srf%3flc%3d3082%26sf%3d1%26id%36%26cbcxt%3dmai%2mspp_shared%3d1%26seclog%3d0%26wa%3dwsignin1.0%26wp%6ru%3dhttp://mail.live.com/default.aspx&mkt=ES-ES&uiflavor=web&id=6455&lqsp=ntprob%3d-1&mpcxt=AFP&oru=http://mail.live.com/default.aspx&lmif=100
	Form: {'Question': {'selectedIndex': 0, 'value': '0'}, 'DisplayPhoneNumber': '650457892', 'EmailAddress': 'recuperacion@hotmail.com', 'DisplayPhoneCountryISO': {'selectedIndex': 60, 'value': 'ES'}}
```

# Show the passwords stored by Mozilla browsers (No master password).

```bash
dumpzilla .mozilla/firefox/8wkejxi8.default/ --Passwords

====================================================================================================
Decode Passwords     [SHA256 hash: fece23c455925a79b94ff79e4a309d62ea7706525979468dc9b6137b109cd60c]
====================================================================================================

Web: https://www.slideshare.net
Username: ihmeXXXu
Password: Uhj6Fv

Web: https://holzdesign.de:1848
Username: admin
Password: 12345678

====================================================================================================
Passwords            [SHA256 hash: fece23c455925a79b94ff79e4a309d62ea7706525979468dc9b6137b109cd60c]
====================================================================================================

Web: https://www.slideshare.net
User field: user_login
Password field: user_password
User login (crypted): MDoEEPgAAAAAAAAAAAAAAAAAAAEwFAYIKoZIhvcNAwcECGi0vhSdn9AzBBCLEYTjkzTxzdXGN2K72AG+
Password login (crypted): MDoEEPgAAAAAAAAAAAAAAAAAAEwFAYIKoZIhvcNAwcECJDMY3QwzW0MBBBqphK8Cha19aAwka4u4DQK
Created: 2016-05-26 19:27:59
Last used: 2016-05-26 19:27:59
Change: 2016-05-26 19:27:59
Frequency: 1

Web: https://holzdesign.de:1848
User field: j_username
Password field: j_password
User login (crypted): MDIEEPgAAAAAAAAAAAAAAAAAEwFAYIKoZIhvcNAwcECJOXTuLu7sA+BAjsVj1mz8mrxw==
Password login (crypted): MDoEEPgAAAAAAAAAAAAAAAAAEwFAYIKoZIhvcNAwcECCIqE+xHexn6BBCCac48NRz9ojBd6IIIqREu
Created: 2016-08-20 13:15:52
Last used: 2016-08-20 13:15:52
Change: 2016-08-20 13:15:52
Frequency: 1
```
## Dumpzilla with grep pipe.
Show installed extensions and paths in C:\ (Windows) used by them. 
```bash
$ dumpzilla .yle8qt6e.default --Addons | grep -A 1 -B 1 -i "C:" 

	Type: theme
	Descriptor: C:\Program Files\Mozilla Firefox\extensions\{972ce4c6-7e08-4474-a285-3208198ce6fd}
	Version: 19.0
	--
	Type: extension
	Descriptor: C:\Documents and Settings\jasminpc\Application Data\Mozilla\Firefox\Profiles\5s28qo2r.default\extensions\exif_viewer@mozilla.doslash.org.xpi
	Version: 2.00
	--
	APP: chrome://exif/content/exif.xul#history-loc-1
	URL/PATH: C:\DocumentsandSettings\AllUsers\Documents\Porn\Sandra_2011\beach.jpg"
	--
	APP: chrome://exif/content/exif.xul#history-loc-1
	URL/PATH: C:\DocumentsandSettings\AllUsers\Documents\Porn\Sandra_2011\ricorico.jpg"
```
# 8. Display information with Kibana easily.

We simply need to get the output in JSON format, install in ElasticSearch the "templates" provided in the repository and adapt the JSON dumpzilla files to be able to insert them into ElasticSearch.

``` bash
# 1 .- JSON output (/tmp/8wkejxi8.default.XXX/).

dumpzilla .mozilla/firefox/8wkejxi8.default/ --Export /tmp/

# Display dumpzilla json files in a readable format.
# cat /tmp/8wkejxi8.default.20170424221339/cookies.json | python -m json.tool;

# 2.- Download and install "dumpzilla_templates" from Git repository.

curl -XPUT localhost:9200/_template/addinfo -d @addinfo.json 
curl -XPUT localhost:9200/_template/addons -d @addons.json
curl -XPUT localhost:9200/_template/bookmarks -d @bookmarks.json
curl -XPUT localhost:9200/_template/cert_override -d @cert_override.json
curl -XPUT localhost:9200/_template/cookies -d @cookies.json
curl -XPUT localhost:9200/_template/downloads_dir -d @downloads_dir.json
curl -XPUT localhost:9200/_template/downloads_history -d @downloads_history.json
curl -XPUT localhost:9200/_template/exceptions -d @exceptions.json
curl -XPUT localhost:9200/_template/extensions -d @extensions.json
curl -XPUT localhost:9200/_template/forms -d @forms.json
curl -XPUT localhost:9200/_template/history -d @history.json
curl -XPUT localhost:9200/_template/offlinecache -d @offlinecache.json
curl -XPUT localhost:9200/_template/passwords -d @passwords.json
curl -XPUT localhost:9200/_template/permissions -d @permissions.json
curl -XPUT localhost:9200/_template/session -d @session.json
curl -XPUT localhost:9200/_template/thumbnails -d @thumbnails.json
```

This script is supported by "jq" (command-line JSON processor) to modify the json files obtained with dumpzilla.
```bash
#!/bin/bash

json_dir=$1*json
for f in $json_dir
do
json_file=$(basename $f .json)

	sed -ie 's/{\".*\": \[//' $f
	sed -ie 's/\]}$//' $f
	sed -ie 's/},/}/g' $f
	cat $f | jq -c '{ "index" : { "_index" : "dumpzilla_'$json_file'", "_type" : "type1" }}, .' > $f'_elasticsearch'
	echo "curl -XPOST localhost:9200/_bulk --data-binary @"$f"_elasticsearch" | grep -v sha256
	rm -f $f $f'e'
done
```

```bash
bash json2elastic.sh /tmp/8wkejxi8.default.20161210025344/
# The script transforms the json files and provides on the screen the commands to perform the bulk of indexes to ElasticSearch

# Index names (dumpzilla_XX): dumpzilla_passwords, dumpzilla_cookies, dumpzilla_downloads_history, ....

# If you simply want to have the indexes with date fields, these would be the indexes to select.

curl -XPOST localhost:9200/_bulk --data-binary @/tmp/8wkejxi8.default.20161210025344/bookmarks.json_elasticsearch
curl -XPOST localhost:9200/_bulk --data-binary @/tmp/8wkejxi8.default.20161210025344/cookies.json_elasticsearch
curl -XPOST localhost:9200/_bulk --data-binary @/tmp/8wkejxi8.default.20161210025344/downloads_dir.json_elasticsearch
curl -XPOST localhost:9200/_bulk --data-binary @/tmp/8wkejxi8.default.20161210025344/downloads_history.json_elasticsearch
curl -XPOST localhost:9200/_bulk --data-binary @/tmp/8wkejxi8.default.20161210025344/extensions.json_elasticsearch
curl -XPOST localhost:9200/_bulk --data-binary @/tmp/8wkejxi8.default.20161210025344/forms.json_elasticsearch
curl -XPOST localhost:9200/_bulk --data-binary @/tmp/8wkejxi8.default.20161210025344/history.json_elasticsearch
curl -XPOST localhost:9200/_bulk --data-binary @/tmp/8wkejxi8.default.20161210025344/preferences.json_elasticsearch
curl -XPOST localhost:9200/_bulk --data-binary @/tmp/8wkejxi8.default.20161210025344/session.json_elasticsearch
```

Now you could use in Kibana the indices to perform searches, statistics, correlate data, etc.

# CopyLeft
```
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.  There is NO WARRANTY, to the extent permitted by law.
```