# Manual de Dumpzilla

1. Introducción.
1. Instalar dependencias y consejos para su uso en sistemas Microsoft Windows.
1. Sintaxis.
1. Opciones.
1. Ejemplos de uso.

## Introducción

La aplicación dumpzilla está desarrollada en Python 3.x y tiene como finalidad extraer toda la información de interés forense de los navegadores Firefox, Iceweasel y Seamonkey para su posterior análisis. Al haberse desarrollado de forma compatible con la rama 3.x de Python, puede no funcionar correctamente en versiones antiguas de Python, sobre todo al encontrarse con determinados caracteres. Corre bajo sistemas Unix y windows 32/64 bits.

La aplicación funciona bajo linea de comandos y por lo tanto el volcado de información puede ser retomado mediante tuberías por herramientas como grep, awk, cut, sed,... Las expresiones regulares de python pueden ser también utilizadas desde dumpzilla. Dumpzilla permite visualizar los siguientes apartados, personalizar las búsquedas y extraer determinados contenidos.

* Cookies + DOM Storage (HTML 5).
* Preferencias del usuario (Permisos de dominios, configuración de proxys, certificados revocados...).
* Descargas realizadas.
* Uso de formularios web (Búsquedas, correos electrónicos, comentarios,..).
* Historial.
* Marcadores.
* Visualización / Extracción de la Cache HTML5 (Offline cache).
* Visualización / Extracción de los "thumbnails" de sitios visitados.
* Addons / Extensiones y las rutas o urls que han utilizado.
* Descifrado de passwords guardados en el navegador (Solicita clave si se usa contraseña maestra).
* Certificados SSL añadidos como excepciones.
* Datos de sesiones (Webs, URLs de referencia y texto usado en los formularios).
* Visualizar la navegación del usuario en tiempo real, URL usada en cada pestaña / ventana y uso de formularios. 
* Posibilidad de obtener la salida en ficheros JSON, uno por sección.
* Uso de expresiones regulares para filtrar por campos.

Dumpzilla muestra el hash SHA256 de cada fichero utilizado para extraer la información y al final de la extracción, un resumen con los totales. Apartados que no pueden ser filtrados por fechas: DOM Storage, Permisos / Preferencias, Addons, Extensions, Passwords/Exceptions, Thumbnails y Session.

Para completar el análisis forense del navegador se recomiendo usar una aplicación de extracción de datos de la cache, como por ejemplo MozCache.

**MozCache**: http://mozcache.sourceforge.net/

## Dependencias

* Python 3.x (Repositorios o http://www.python.org/download/)
* Sistemas Unix con locales en UTF-8 / Sistema Micorosoft Windows.
* Python Magic Module: https://github.com/ahupp/python-magic (opcional).

El módulo "Magic" no es obligatorio, pero si se quiere usar la opción de extracción de la cache offline sin tenerlo instalado, esta fallará.

# Instalar dumpzilla en Windows.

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

# Instalar dumpzilla en GNU/Linux.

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
# Si se quieren instalar dependencias incumplidas.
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

# Sintaxis

## Linea de comandos de dumpzilla.

Localizar el directorio del perfil del navegador a auditar:

* Windows: `C:\Documents and Settings\xx\Application Data\Mozilla\Firefox\Profiles\xxxx.default`
* Unix: `$HOME/.mozilla/firefox/xxxx.default/`

**Sintaxis**: `python dumpzilla.py browser_profile_directory [Options]`

## Opciones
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
  -create <date>                Filtra por fecha de creación (Soporta Wildcards).
  -secure <0/1>                 Filtra por cookies con la flag secure activada 1:Sí / 0:No.
  -httponly <0/1>               Filtra por tipo HttpOnly 1:Sí / 0:No.
  -last_range <start> <end>     Filtra mediante rango de fecha del último acceso a la cookie (YYYY-MM-DD HH:MM:SS).
  -create_range <start> <end>   Filtra mediante rango de fecha de creación de la cookie (YYYY-MM-DD HH:MM:SS).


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
 
# Ejemplos de uso.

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

## Uso de expresiones regulares

**Usar expresiones regulares para detectar inyecciones sql**:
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

Recordemos que la opción "-text" de "--Watch" puede usar las wildcards del comando grep. Este comadno mostrará toda ventana / pestaña que contenga dichas cadenas de texto.
```bash
$ python3.2 dumpzilla.py .mozilla/firefox/yle8qt6e.default --Watch -text  "yahoo\|live\|gmail"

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

## Combinando múltiples opciones:
```bash
$ python3.2 dumpzilla.py .yle8qt6e.default --Cookies  -access "16:32:18" --Permissions -host addons.cdn.mozilla.net --History -date "14:27:32"

	Execution time: 2013-03-05 18:55:23.691384
	Mozilla Profile: .mozilla/firefox/yle8qt6e.default

	++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
	Cookies              [SHA256 hash: d05199c0ff5db35bedb47e536076d0aeda10899c0ff5db35bedb47e536076940]
	++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

	Domain: filldisk.com
	Host: .filldisk.com
	Name: __utmz
	Value: 30275752.1362488826.1.1.utmcsr=(direct)|utmccn=(direct)|utmcmd=(none)
	Path: /
	Expiry: 2013-09-04 05:32:18
	Last acess: 2013-03-05 16:32:18
	Creation Time: 2013-03-05 14:07:05
	Secure: 0
	HttpOnly: 0

	++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
	DOM Storage          [SHA256 hash: d99c0ff5db35bedb47e53607628004d7a11e361a45c660dd507d2aed2b10061b]
	++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

	Domain: secure.shared.live.com
	Domain: 2.filldisk.com
	Domain: 1.filldisk.com
	Domain: secure.shared.live.com
	
	++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
	Permissions          [SHA256 hash: 1448abfa05363d0b68bcaeb75bb1bbf2bf873199c0ff5db35bedb47e5360769c]
	++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
	
	Host: addons.cdn.mozilla.net
	Type: sts/subd
	Permission: 2
	ExpiteType: 0
	ExpiteTime: 1970-01-01 01:00:00
	
	++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
	Preferences          [SHA256 hash: 99c0ff5db35bedb47e536076e371076d8be30ae13751ddd3e42e793cda78a4fd]
	++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

	Browser cache disk capacity: 228352
	
	Download directory: /home/jasmin/Descargas
	Last Download directory: /home/jasmin/Escritorio
	
	Browser Version: 19.0
	
	URL proxy autoconfig: http://caca.com/
	
	FTP backup proxy: 127.0.0.1
	FTP backup proxy port: 4001
	Socks backup proxy: 127.0.0.1
	Socks backup proxy port: 4001
	SSL backup proxy: 127.0.0.1
	SSL backup proxy port: 4001
	FTP proxy: 127.0.0.1
	FTP proxy port: 4001
	Http proxy: 127.0.0.1
	Http proxy port: 4001
	Share proxy settings: true
	Socks proxy: 127.0.0.1
	Socks proxy port: 4001
	SSL proxy port: 4001
	Type Proxy: 1 (0: No proxy | 4: Auto detect settings | 1: Manual configuration | 2: URL autoconfig)

	++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
	History              [SHA256 hash: f9cabf311389c5b79810a2ac99c0ff5db35bedb47e5360767369bc797307a80e]
	++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

	Last visit: 2013-03-05 14:27:32
	Title: لوحة المفاتيح SwiftKey X للأندرويد وتدعم العربية
	URL: http://www.vip4soft.com/%D9%84%D9%88%D8%AD%D8%A9-%D8%A7%D9%84%D9%85%D9%81%D8%A7%D8%AA%D9%8A%D8%AD-swiftkey-x-%D9%84%D9%84%D8%A3%D9%86%D8%AF%D8%B1%D9%88%D9%8A%D8%AF-%D9%88%D8%AA%D8%AF%D8%B9%D9%85-%D8%A7%D9%84%D8%B9%D8%B1.html
	Frequency: 1

	++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
	Total information
	++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

	Total Cookies: 3
	Total DOM Data: 14
	WARNING: For show the DOM storage data , use the option -showdom
	Total Permissions: 2
	Total urls in History: 1
```


## Obtener los Passwords (NO python3.x):


Mostrar las webs configuradas para no guardar credenciales, las credenciales codificadas y las mismas decodificadas (Ejecutando dumpzilla bajo la rama 2.x).

```bash
$ python2.7 dumpzilla.py .mozilla/firefox/yle8qt6e.default --Passwords

	+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
	Exceptions/Passwords [SHA256 hash: 15ba116a979ba41cce582b2d99c0ff5db35bedb47e53607678c2fa5fb24a570c]
	+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

	Exception Web: https://www.facebook.com
	Exception Web: http://www.gmx.net
	Exception Web: https://login.yahoo.com
	Exception Web: https://accounts.google.com

	Web: http://www.shodanhq.com
	User field: username
	Password field: password
	User login (crypted): MDoEEPgAAAAAAAAAAAAAAAAAAAEwFAYIKoZIhvcNAwcECE5kYU15qEEzBBA0nPH2m3bNM3wVEziqY02u
	Password login (crypted): MEoEEPgAAAAAAAAAAAAAAAAAAAEwFAYIKoZIhvcNAwcECE+XsaqLhIfIBCBoHtRGHjQ/Vq3FbPZgq2sGDL/YT9P5PHiUZ0QW6vktew==
	Encripton type: 1
	Created: 2013-03-05 13:19:22
	Last used: 2013-03-05 13:19:22
	Change: 2013-03-05 13:19:22
	Frequency: 21

	Web: https://www.facebook.com
	User field: email
	Password field: pass
	User login (crypted): MEoEEPgAAAAAAAAAAAAAAAAAAAEwFAYIKoZIhvcNAwcECIkQJPfZJbL/BCB/lc86x0KEyhw8NBwR/dhJGdXuV0QDCcLqaFg/rVayBw==
	Password login (crypted): MDIEEPgAAAAAAAAAAAAAAAAAAAEwFAYIKoZIhvcNAwcECNHMNFUnu2I+BAiA6BBtclMuFQ==
	Encripton type: 1
	Created: 2013-03-05 13:21:07
	Last used: 2013-03-05 13:21:07
	Change: 2013-03-05 13:21:07
	Frequency: 9

	+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
	Decode Passwords
	+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

	Web: http://www.shodanhq.com:
	Username: Bladimir
	Passsword: Вакансиидерьмо


	Web: https://www.facebook.com:
	Username: justinbieber@hotmail.com
	Passsword: 12345

	++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
	Total information
	++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

	Total passwords: 2
	Total passwords decode: 2
```

# Dumpzilla con tubería a grep.

Muestra las extensiones instaladas y las rutas en C:\ (Windows) utilizadas por ellas.
```bash
$ python3.2 dumpzilla.py .yle8qt6e.default --Addons | grep -A 1 -B 1 -i "C:" 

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

# CopyLeft
```
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.  There is NO WARRANTY, to the extent permitted by law.
```