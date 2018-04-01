# Manual de Dumpzilla.

1. Introducción.
1. Instalar dependencias.
1. Instalar dumpzilla en Windows.
1. Instalar dumpzilla en GNU/Linux.
1. Sintaxis.
1. Opciones.
1. Ejemplos de uso.
1. Volcar información en ElasticSearch para usar Kibana.

# 1. Introducción.

La aplicación dumpzilla está desarrollada en Python 3 y tiene como finalidad extraer toda la información de interés forense de los navegadores Firefox, Iceweasel y Seamonkey para su posterior análisis. Esta información incluye el historial, Cookies, formularios usados, ficheros temporales, passwords, etc. Al haberse desarrollado de forma compatible con la rama 3 de Python, puede no funcionar correctamente en versiones antiguas de Python, sobre todo al encontrarse con determinados caracteres. Corre bajo sistemas Unix y windows 32/64 bits.

La aplicación funciona bajo linea de comandos y por lo tanto el volcado de información puede ser retomado mediante tuberías por herramientas como grep, awk, cut, sed,... Las expresiones regulares de python pueden ser también utilizadas desde dumpzilla. Dumpzilla permite visualizar los siguientes apartados, personalizar las búsquedas y extraer determinados contenidos.

* Cookies + DOM Storage (HTML 5).
* Preferencias del usuario (Permisos de dominios, configuración de proxys, certificados revocados...).
* Descargas realizadas.
* Uso de formularios web (Búsquedas, correos electrónicos, comentarios,..).
* Historial.
* Marcadores.
* Visualización / Extracción de la Cache normal y la cache HTML5 (Offline cache).
* Visualización / Extracción de los "thumbnails" de sitios visitados.
* Addons / Extensiones y las rutas o urls que han utilizado.
* Descifrado de passwords guardados en el navegador (Solicita clave si se usa contraseña maestra).
* Certificados SSL añadidos como excepciones.
* Datos de sesiones (Webs, URLs de referencia y texto usado en los formularios).
* Visualizar la navegación del usuario en tiempo real, URL usada en cada pestaña / ventana y uso de formularios. 
* Posibilidad de obtener la salida en ficheros JSON. Se facilita también la integración con ElasticSearch / Kibana.
* Uso de expresiones regulares para filtrar por campos.De no especificar el uso de RegEx se usa la sintaxis LIKE de MySQL (%, _, \).

Dumpzilla muestra el hash SHA256 de cada fichero utilizado para extraer la información y al final de la extracción, un resumen con los totales. Apartados que no pueden ser filtrados por fechas: DOM Storage, Permisos / Preferencias, Addons, Extensions, Passwords/Exceptions, Thumbnails y Session.

Cache (no html5): Dumpzilla extrae también los ficheros de la cache normal del navegador. Los ficheros de la cache de los navegadores mozilla, al igual que otras aplicaciones, no se encuentra dentro del perfil de usuario, si no que suele tener su propio directorio. Para averiguar donde se encuentra el actual directorio de las caches se puede escribir como URL "about:cache"

* Linux: /home/busi/.cache/mozilla/firefox/czgxbzqe.default/
* Windows: C:\Users\<user>\AppData\Local\Mozilla\Firefox\Profiles\czgxbzqe.default\ 

Dumpzilla mostrará todos los ficheros en cache ordenado por fechas y sus metadatos (URL origen, tamaño, fecha de expiración, etc) si se están usando la versión 2 de la cache de Mozilla (año 2016). Para versiones antiguas la obtención de metadatos no está soportada.

Otras aplicaciones para interactuar con la cache de navegadores Mozilla:

* **MozCache**: http://mozcache.sourceforge.net/
* **MozCache (Bash script)**: https://github.com/Busindre/MozCache

# 2. Dependencias

* Python 3.x (Repositorios o http://www.python.org/download/)
* Sistemas Unix con locales en UTF-8 / Sistema Micorosoft Windows.
* Python Magic Module: https://github.com/ahupp/python-magic (opcional).

El módulo "Magic" no es obligatorio, pero si se quiere usar la opción de extracción de la cache offline sin tenerlo instalado, esta fallará.

# 3. Instalar dumpzilla en Windows.

## Instalar el módulo Magic en Windows

* Instalar "Magic Module": https://github.com/ahupp/python-magic (# python3.3 setup.py install)
* Descargar "GnuWin32 File utility" (Binaries y Dependencies): http://gnuwin32.sourceforge.net/packages/file.htm
* Colocar los ficheros "magic1.dll" y "magic" del paquete "Binaries" en "C:\windows\system32".
* Colocar los ficheros "zlib1.dll" y "regex2.dll" del paquete "Dependencies" en "C:\windows\system32".

## Consejos de uso en Windows.

**Enlace de interés**: http://wiki.python.org/moin/PrintFails#Windows.

En windows CMD: 
```bash
set PYTHONIOENCODING=UTF-8
```

El CMD de windows no puede representar determinados carateres y mostrará otros en su lugar.

* Solución 1: Redirigir la salida a un fichero (>) y posteriormente visualizarlo.
* Solución 2: Usar Linux (Unix es Sexy).

En la sección releases hay paquetes .deb, rpm y PKGBBUILD para su descarga.

# 4. Instalar dumpzilla en GNU/Linux.

### Ejecutar / Instalar dumpzilla manualmente.
```{r, engine='bash'}
tar -zxvf dumpzilla-XX.XX.XX-X.tgz
cp dumpzilla-XX.XX.XX-X

# Ejecutar el script dumpzilla.py
# python dumpzilla.py

# Instalar si se desea.
mv dumpzilla.py /usr/bin/
chmod 755 /usr/bin/dumpzilla
mv dumpzilla /usr/share/bash-completion/completions/
. /usr/share/bash-completion/completions/dumpzilla
```

### Instalar dumpzilla en Debian, Ubuntu, LinuxMint, y demás distribuciones con paquetes DEB.

```{r, engine='bash'}
########## Opción 1.

sudo dpkg -i dumpzilla_26.11.2014-1.deb
# Si se quieren instalar posibles dependencias incumplidas.
# sudo apt-get install -f
 
########## Opción 2. (apt)

# Mover el paquete .deb a /var/cache/apt/archives/
apt-get install dumpzilla
```

### Instalar dumpzilla en RedHat, Fedora, CentOS, Mageia y otras distribuciones con paquetes RPM.
```{r, engine='bash'}
# CentOS / Redhat / Fedora.
yum install dumpzilla.XX.XX.XX-X.rpm

# Fedora.
dnf localinstall dumpzilla.XX.XX.XX-X.rpm

# Mageia.
rpmi.update -a
urpmi --auto-select dumpzilla.XX.XX.XX-X.rpm
```

### Instalar dumpzilla en Arch y derivadas.
```{r, engine='bash'}
# Usando directamente yaourt.
yaourt dumpzilla

# Creando un paquete e instalándolo a partir del fichero PKGBUILD.
yaourt -P ./dumpzilla_arch -i
```

# 5. Sintaxis.

## Linea de comandos de dumpzilla.

Localizar el directorio del perfil del navegador a auditar:

* Windows: `C:\Documents and Settings\xx\Application Data\Mozilla\Firefox\Profiles\xxxx.default`
* Unix: `$HOME/.mozilla/firefox/xxxx.default/`

**Sintaxis**: `python dumpzilla.py browser_profile_directory [Options]`

# 6. Opciones
```
 --Addons   Muestra los Addons / Extensiones usados en el navegador junto las rutas y URLs usadas por los mismos.


 --Bookmarks    Muestra los sitios almacenados en Marcadores. 
  -bm_create_range <start> <end>    Filtra por rango de fechas la creación del marcador (YYYY-MM-DD HH:MM:SS).
  -bm_last_range <start> <end>      Filtra usando las fechas de la última actualización del marcador (YYYY-MM-DD HH:MM:SS).


 --Certoverride     Listado de certificados añadidos por el usuario.


 --Cookies      Muestra las cookies y el almacenamiento DOM si se especifica.
  -showdom                      Muestra los datos almacenados DOM y las cookies.
  -domain <string>              Filtra por nombre de dominio (Soporta Wildcards).
  -name <string>                Filtra por nombre de la cookie (Soporta Wildcards).
  -hostcookie <string>          Filtra por Vhost (Soporta Wildcards).
  -access <date>                Filtra la fecha de acceso (Soporta Wildcards).
  -create <date>                Filtra por fecha de creación (wildcards '%' '_' '/' Formato: YYYY-MM-DD hh:mi:ss).
  -secure <0/1>                 Filtra por cookies con la flag secure activada 1:Sí / 0:No.
  -httponly <0/1>               Filtra por tipo HttpOnly 1:Sí / 0:No.
  -last_range <start> <end>     Filtra mediante rango de fecha del último acceso a la cookie (YYYY-MM-DD HH:MM:SS).
  -create_range <start> <end>   Filtra mediante rango de fecha de creación de la cookie (YYYY-MM-DD HH:MM:SS).

  NOTA: No se deben utilizan wildcards en rangos de fechas !!

 --Downloads    Lista las descargas, también las almacenadas en en el historial y enumera los directorios de descarga.
   -range <start> <end>     Filtra por fechas de inicialización de la descarga (YYYY-MM-DD HH:MM:SS).


 --Export <directory>   Exporta la salida en forma de ficheros JSON, uno por sección.


 --Forms     Muestra datos de formularios utilizados y texto escrito en los mismos (Email, comentarios, búsquedas,...).
   -value <string>          	Filtra el texto escrito en un formulario (Soporta Wildcards).   
   -forms_range <start> <end>   Filtra la fecha de uso del formulario por rango de fechas (YYYY-MM-DD HH:MM:SS).


 --Help     Visualiza la ayuda.

 --History  Muestra el historial de navegación.
   -url <string>                        Filtra por la URL (Soporta Wildcards).  
   -title <string>                      Filtra por "title" de la web (Soporta Wildcards).
   -date <date>                         Filtra la fecha de acceso (Soporta Wildcards).
   -history_range <start> <end>         Filtra la fecha de visualización por rango de fechas (YYYY-MM-DD HH:MM:SS).
   -frequency                           Muestra los sitios más visitados primero.

 --Keypinning   Muestra la configuración HPKP y HSTS de los dominios visitados.
   -entry_type <HPKP|HSTS>   Filtra información de políticas HPKP o HSTS.

 --OfflineCache     Muestra los dominios que almacenan datos offline (html5) y permite extraer sus datos.
   -cache_range <start> <end>   Filtra la fecha de almacenamiento por rango de fechas (YYYY-MM-DD HH:MM:SS).
   -extract <directory>     	Extrae el contenido de la cache offline al directorio especificado.


 --Preferences      Muestra en pantalla las preferencias del usuario.


 --Passwords    Muestra y decodifica las contraseñas. Solicita clave si necesitan de contraseña maestra.


 --Permissions      Lista los permisos concedidos a páginas web (geolocalización, popups, notificaciones de escritorio, etc).
   -host <string>               Permite filtrar por nombre de host.
   -modif <date>                Filtra por fecha de modificación de permisos.
   -modif_range <start> <end>   Filtra por rango de fechas las modificaciones sobre permisos.


 --RegExp   Permite el uso de expresiones regulares nativas de python.


 --Session  Muestra los datos de la última y penúltima sesión. Últimas Webs y formularios utilizados.


 --Summary  Muestra únicamente un resumen estadístico de los datos recabados.


 --Thumbnails   Lista los thumbnails que muestra el navegador al arrancar o abrir una nueva pestaña / ventana.
   -extract_thumb <directory>   Extrae los thumbnails que muestra el navegador al arrancar o abrir una nueva pestaña / ventana.


 --Verbosity    Permite especificar un nivel de log para la salida (DEBUG|INFO|WARNING|ERROR|CRITICAL).


 --Watch    Se queda en primer plano mostrando las URLs y formularios de Ventanas / Pestañas según va navegando el usuario, para terminar: Ctrl + C
   -text <string>   Permite filtrar cadenas de texto.
```
 
No es necesario escribir las opciones al completo si no se desea, estos dos comandos obtienen la misma salida (Passwords y cadenas cacheadas en formularios web).
```
python dumpzilla.py $HOME/.mozilla/firefox/1n2szpb1.default/ --Passwords --Forms
python dumpzilla.py $HOME/.mozilla/firefox/1n2szpb1.default/ --Pa --F
```

# 7. Ejemplos de uso.

## Cookies con Wildcards y rangos de fechas:

Buscar Cookies filtrando el año de creación, nombre y uso del flag httponly.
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
Este comando visualiza los dominios y sus datos DOM junto con las Cookies accedidas entre dos fechas dadas.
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

## Uso de expresiones regulares para buscar contenido

**Usar expresiones regulares para detectar inyecciones sql**.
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

**Usando la sintaxis del LIKE de MySQL para filtrar URLs del historial: "\", "%" y "_")**.
```bash
dumpzilla .mozilla/firefox/8wkejxi8.default/ --History  -url "%cater_ell_donna%\/guests\/co%"

Last Access: 2013-05-12 14:27:50
Title: contentThumb.jpg (Imagen JPEG, 1280 × 720 píxeles)
URL: http://www.caterbelladonna.com/guests/content2/contentThumb.jpg
Frequency: 1
```

## Auditar navegación en tiempo real filtrando contenidos de Yahoo, hotmail y Gmail:

Recordemos que la opción "-text" de "--Watch" puede usar las wildcards del comando egrep. Este comadno mostrará toda ventana / pestaña que contenga dichas cadenas de texto.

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

## Obtener passwords.

Dumpzilla puede decodificar las passwords no cifradas mediante una "master password".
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
Dumpzilla con tubería a grep: Muestra las extensiones instaladas y las rutas en C:\ (Windows) utilizadas por ellas.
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
# 8. Visualizar la información con Kibana fácilmente.
Para tener la salida de dumpzilla en un sistema ElasticSearch y poder ser analizada con herramientas como Kibana. Simplemente necesitamos obtener la salida en formato JSON, instalar en ElasticSearch los "templates" que se facilitan en el repositorio y adaptarla un poco los ficheros JSON de dumpzilla para poder insertarlos en ElasticSearch.

``` bash
# 1 .- Se genera el reporte de dumpzilla en formato JSON. Este comando crea un fichero JSON por sección (cookies, historial, passwords,..) con el formato /tmp/XXX.fecha/sección.json (ej. /tmp/8wkejxi8.default.20161210025344/)

dumpzilla .mozilla/firefox/8wkejxi8.default/ --Export /tmp/

# Si se quiere leer fácilmente de manera tabulada los ficheros json se puede utilizar la siguiente tubería.
# cat /tmp/8wkejxi8.default.20170424221339/cookies.json | python -m json.tool;

# 2.- Descargar el directorio "dumpzilla_templates" del repositorio con los templates para los índices e instalarlos en ElasticSearch. De esta manera se instalarían todos los templates.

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
Ahora se deben adaptar los ficheros JSON de dumpzilla al formato de ElasticSearch. Para ello se puede utilizar este sencillo script. Requiere como dependencia el comando "jq".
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
# El script transforma los ficheros json y facilitará en pantalla los comandos para realizar el "bulk" de los indices a ElasticSearch. 

# Nombres de los ìndices (dumpzilla_XX): dumpzilla_passwords, dumpzilla_cookies, dumpzilla_downloads_history, ....

# Si simplemente interesa tener los indices con campos de fechas, estos serían los índices a seleccionar.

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
Ahora ya se podrían utilizar en Kibana los indices para realizar búsquedas, estadísticas, correlacionar datos, etc. Muy útil a la hora tratar con muchos perfiles simultáneamente o incluso comparar logs de servidores web con la información que muestre el perfil analizado.



# CopyLeft
```
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.  There is NO WARRANTY, to the extent permitted by law.
```