
### Arranque en modo Live 

| Elemento a probar | RC2 |
|-------------------|------|
| ¿ El CD/DVD arranca ? | SI [1] |
| ¿ Aparece algún mensaje de error durante la pantalla de inicio gráfica (//splash//) ? | NO |
| ¿ Llega a verse bien el escritorio? | SI [2] |
| ¿ La resolución de pantalla es correcta ? | SI [2] |
| ¿ Detecta la red correctamente cuando hay un servidor DHCP disponible ?| SI |
| ¿ La lista de paquetes está actualizada ? | NO [3]|
| ¿ Sobra algún servicio en background ? | NO |

### Instalación
| Elemento a probar | RC2 |
|-------------------|------|
| ¿ Ha podido completar el proceso de instalación? (hasta la expulsión del CD y el rearranque del equipo) | SI [4] |
| ¿ Se conservan íntegros los demás sistemas operativos ? | SI [5] |
| ¿ El menú de arranque (grub) permite acceder a los demás sistemas ? | SI [5] |

| ¿ Se pueden reformatear particiones en... | RC2 |
|-------------------|------|
| ¿ VFAT ? | SI |
| ¿ NTFS ? (incluyendo las variaciones de Windows Vista) | SI [24] |
| ¿ EXT2 ? | SI |
| ¿ EXT3 ? | SI |
| ¿ ReiserFS ? | SI |

| ¿ Hay rastros de archivos temporales en la versión instalada ? | RC2 |
|-------------------|------|
| /tmp | NO [6] |
| resolv.conf | NO [7] |

| Pruebas de usuario | RC2 |
|-------------------|------|
| ¿ El usuario de instalación se ha creado correctamente ? | SI |
| ¿ Puede iniciar sesión y acceder a su directorio personal ? | SI |
| ¿ Tiene el usuario creado permisos de administración ? | SI |
| ¿ Sobra algún usuario ?  | NO |
| Caso de haber conservado la partición /home de una versión previa: | - |
| ¿ Se han conservado los directorios de usuario y su contenido? | SI |
| ¿ Conserva su configuración de escritorio ? | SI[25] |
| ¿ Observa un comportamiento anómalo de alguna de las aplicaciones que utilizaba en la versión previa? | SI[25] |
| ¿ Son correctos los requerimientos mínimos de hardware especificados ? | - |

### Escritorio 

| Pruebas | RC2 |
|-------------------|------|
| ¿ Es correcto el fondo de pantalla ? | SI |
| ¿ Se identifica un portátil y muestra los iconos de gestión de energía ? | SI |
| ¿ Hay un botón que sirva claramente para apagar ? | SI |
| ¿ Hay iconos para las tareas más importantes ? | SI [8] |
| ¿ El menú muestra la descripción y el nombre de cada programa ? | SI [9] |
| ¿ Hay alguna aplicación en el menú que no llegue a arrancar correctamente o produzca mensajes de error ? | NO [10] |
| ¿ El diálogo de apagado bloquea el uso de las demás ventanas ? | SI |

### Aplicaciones
| Comprobaciones | RC2 |
|-------------------|------|
| ¿ Están todas las aplicaciones solicitadas ? | NO[23] |
| ¿ Hay utilidades para todas las tareas básicas de administración ? | SI[11] |
| ¿ Están traducidas ? | SI |
| ¿ Permiten usar caracteres españoles y el euro ? | SI |

### Conectividad
|¿ Es posible conectarse a Internet... | RC2 |
|-------------------|------|
| ¿ Con modem ADSL ? | - |
| ¿ Con router ? | SI |
| ¿ Con modem RTB ? | - |
| ¿ Con WIFI ? | SI[12] |
| ¿ Con GPRS/UMTS ? | - |

| Navegadores | RC2 |
|-------------------|------|
| ¿ Están asignados correctamente los tipos MIME en nautilus y en el navegador de Internet ? | SI[26] |
| ¿ Está personalizada la página de inicio del navegador ? | SI |
| ¿ Están personalizados los favoritos del navegador ? | SI |


### Formatos de Audio y vídeo ###

| ¿ Se pueden reproducir todos los formatos de audio ? | RC2 (Nautilus) | Firefox | Comentarios|
|-------------------|------|-------------------|------|
| CD de música | SI | - | -|
| MP3 | SI | SI |  -|
| OGG | SI | SI | - |
| Flac | SI | SI   | En **firefox** está asociado a vlc y se reproduce un poco entrecortado. En **Nautilus** lo hace con rhythmbox, cuando se incia lo hace pausado y si se le da al play reproduce lo último que reprodujo en lugar del fichero por el que se ha abierto, al hacer doble clic de nuevo reproduce el fichero.|
| MPC | SI | NO | En **firefox** no está asociado a nada.|
| AAF | - | - | Archivo no encontrado por internet, Aplet Audio format, **firefox** los trata como fichero de texto|
| WMA | SI | NO |En **firefox** no tiene asociada aplicación|
| APE | NO | NO | En **nautilus** no tiene asociada aplicación, cuando se intenta abrir con VLC o rhythmbox lanza el gestor de aplicaciones.|
| RealAudio | - | - | No encontrado por internet|

| ¿ Se pueden reproducir todos los formatos de vídeo ? | RC2 (Nautilus)| Firefox | Comentarios|
|-------------------|------|-------------------|------|
| DVD CSS (protegido) | - | - | Pendiente, no encontrado ejemplo en internet. |
| VideoCD (VCD, SVCD) | - | - | Pendiente, no encontrado ejemplo en internet. |
| CVCD | - | - | Pendiente, no encontrado ejemplo en internet.  |
| KVCD | - | - | Pendiente, no encontrado ejemplo en internet.  |
| DivX | SI | SI | - |
| Xvid | SI | - | **Firefox** no parece cargarlo (se ha probado con un fichero de 2Gb en un apache de una Red local. |
| Mpg | SI | SI | - |
| OGG | SI | SI | - |
| WMV | SI | SI | - |
| RealVideo | NO | NO | No existe aplicación para abrirlo. |
| Quicktime | SI | SI | - |
| H.264 Mpeg 4 (HD Vídeo) | - | - | - | - |

| ¿ Hay visores/editores para los archivos más usuales ? | RC2 (Nautilus)| Firefox | Comentarios |
|-------------------|------|-------------------|------|
| TXT | SI | SI | - |
| PDF | SI | SI | - |
| DOC | SI | SI | - |
| RTF | SI | SI | - |
| XLS | SI | SI | - |
| PPT | SI | SI | - |
| CHM | SI | NO | **Firefox** no tiene aplicación asociada para el tipo de archivo |
| ODT | SI | SI | - |
| ODS | SI | SI | - |
| ODP | SI | SI | - |
| PS  | NO | SI | **Nautilus** intenta abrirlo con evince, pero se queda cargando sin llegar a mostrarlo. **Firefox** lo tiene asociado a evince, por lo que presenta el mismo problema. |
| JPG | SI | SI | - |
| PNG | SI | SI | - |
| GIF | SI | SI | - |
| BMP | SI | SI | - |






### Funcionalidades 

| Operaciones habituales | RC2 |
|-------------------|------|
| ¿ Se puede apagar el ordenador ? | SI |
| ¿ Se puede suspender y recuperar ? | SI [13] |
| ¿ Se puede hibernar y recuperar ? | SI [14] |
| ¿ Se puede acceder a discos compartidos ? | SI [15]|
| ¿ Se puede acceder a impresoras compartidas ? | SI |
| ¿ Se pueden compartir discos ? | SI[16] |
| ¿ Se pueden compartir impresoras ? | SI[27] |
| ¿ Se puede acceder a una disquetera ? | - |
| ¿ Se puede acceder a un CD/DVD ? | SI |
| ¿ Se puede acceder a una memoria USB ? | SI |
| ¿ Se puede acceder a otras particiones ? | SI [17] |
| ¿ Funciona bien un ratón (incluida rueda) ? | SI |
| ¿ Se puede configurar una impresora e imprimir ? | NO[27] |
| ¿ Se puede ver la TV (digital/analógica) con una sintonizadora ? | - |
| ¿ Funciona la aceleración 3d en hard soportado ? | SI [18] |
| ¿ Se puede acceder a las fotos al conectar una cámara digital ? | - |
| ¿ Se puede acceder a ficheros al conectar un reproductor MP3 ? | - |
| ¿ Se puede gestionar la música/fotos/video al conectar un iPod ? | - |
| ¿ Se puede grabar DVD/*VCD a partir de ficheros de video ? | NO [28] |
| ¿ Se puede copiar un CD de datos ? | SI |
| ¿ Se puede grabar un DVD de datos ? | SI |
| ¿ Se pueden hacer copias de seguridad de vídeos en DVD ? | SI [29] |
| ¿ Se puede grabar sonido con el micrófono ? | SI |
| ¿ Se puede usar una webcam ? | SI [20] |
| ¿ Se detectan dispositivos por Bluetooth ? | SI |
| ¿ Se pueden transferir ficheros por Bluetooth ? | SI |
| ¿ Se puede usar un teléfono móvil como módem vía Bluetooth ? | - |
| ¿ Se pueden sincronizar agendas/contactos/tareas con una PDA/Smartphone ? | - |


### Aspecto 

| Personalización de Guadalinex | RC2 |
|-------------------|------|
| ¿ Está personalizada la pantalla de ISOLINUX ? | SI |
| ¿ Está personalizada la pantalla de USPLASH ? | SI |
| ¿ Está personalizada la pantalla de inicio de Gnome ? | SI |
| ¿ Está personalizada la pantalla de login (GDM) ? | SI |
| ¿ El tema de Gnome es acorde con el escritorio ? | SI |
| ¿ Está personalizada la página de inicio del navegador ? | SI |
| ¿ Está personalizada la página de prueba de impresión ? | SI |
| ¿ Hay ejemplos de varios tipos de fichero en el directorio de usuario ? | SI[21] |
| ¿ Estan disponibles los tipos de letra requeridos ? | SI[31] |
| ¿ Se encuentran configurados los tipos de letra por defecto adecuados ? | - |

### Accesibilidad ###

| Ayudas del sistema | RC2 |
|-------------------|------|
| ¿ Está incluido el sintetizador de voz en español ? | SI |
| ¿ Está incluido el magnificador ? | SI[10] |
| ¿ Está incluido el teclado en pantalla ? | SI |
| ¿ Es fácil habilitar las opciones de accesibilidad ? | SI[22] |
| ¿ Existe el perfil de accesibilidad adecuado ? | SI[22] |




### Varios ###

| Otras pruebas | RC2 |
|-------------------|------|
| ¿ Son correctas las fuentes de paquetes (/etc/apt/sources.list) ? | SI [30] |
| ¿ Hay rastros de ficheros temporales o datos sobrantes ? | NO[6] |










### NOTAS 

**[1]** El equipo portátil ha arrancado correctamente con un CD y el sobremesa desde USB, y viceversa.

**[2]** En ambos casos cargan el escritorio, pero el sobremesa con gráfica ATI Radeon X1300 y un monitor TFT hyundai de 19" la tasa de refresco no es la correcta (60 Hz) y vibra un poco la pantalla.

**[3]** Si cargamos el gestor de actualizaciones, nos da : 
  * **Backports**
    * libpurple0
    * pidgin
    * pidgin-data
  * **Actualizaciones de la distribución:**
    * sibsilc-1.1-2
  * **Otras Actualizaciones:**
    * amigu
    * casper
    * gnome-volume-manager

**[4]** Casos probados:
  * **Portatil** (En este quipo, no se muestra bien la pantalla que solicita la retirada del CD (no se ve nada, sólo franjas amarillas) aunque al retirarlo y darle al Enter se reinicia y arranca.).
    * **Windows** instalado en **todo el disco** opción "//Guiado - utilizar el espacio libre contiguo más grande//", las otras opciones que da son "//Guiado - utilizar todo el disco//" y "//Manual//". 
      * "//Falló el particionado en el disco seleccionado. Esto sucedió posiblemente porque o bien el disco escogido o bien el espacio libre es demasiado pequeño para particionarse de forma automática//".
      * No da la opción de redimensionar la partición windows para instalar Gv5, lo que significa que si queremos instalar, tenemos que eliminar la partición de windows.
      * //Guiado - utilizar todo el disco// --> sin problemas.
    * **Windows** instalado en **Particiones de 10 o 20 Gb** con parte del disco sin particionar.
      * Opción "//Manual//" --> sin incidencias.
      * Opción "//Guiado - utilizar el espacio libre contiguo más grande//" --> sin problemas.
      * FIXME Si se han creado varias particiones durante la instalación de windows, al intentar instalar nos indica el siguiente fallo: "//Error al copiar archivos; ¿CD/DVD o disco duro defectuoso 
El instalador encontró un error al copiar los archivos al disco duro:
[Errno 5] Input/output error
Este error en particular a menudo se debe a un disco, unidad de CD/DVD o disco duro defectuosos. A veces se resuelve limpiando el CD/DVD, grabándolo a menor velocidad o limpiando la lente de la unidad de CD/DVD (puede encontrar kits limpiadores en tiendas de electrónica). También puede ser de ayuda comprobar si el disco duro es antiguo y si necesita una sustitución, o mover el sistema a un ambiente más fresco//".

      * Opción "//Guiado - utilizar el espacio libre contiguo más grande//" --> sin problemas.
  * **Sobremesa** (Si no se instala el apagado lo hace correctame, pero si se hace una instalación, no muestra bien la pantalla de retirada del dispositivo (a franjas azules y blancas).
    * FIXME Al cargar la live **DESDE CD** y lanzar el asistente de instalación, si abrimos un menú (por ejemplo aplicaciones) el entorno gráfico se queda bloqueado, y cuando usamos el modo "//Guiado - utilizar todo el disco//" nos indica que: "//¿Desea volver al programa de particionado? Algunas de las particiones que ha creado son demasiado pequeñas. Por favor, defina las siguientes particiones con al menos, este tamaño (en bytes): /home Si no vuelve al programa de particionado y aumenta el tamaño de estas particiones, la instalación puede fallar//". Si le damos a retroceder descubrimos que no tiene sentido el mensaje, puesto que ha creado una partición de 10 Gb para la raíz, 2 Gb de swaping y 237 Gb de /home, en un disco de 250 Gb. 
    * **Windows** instalado en **Particiones de 10 o 20 Gb** 
      * //Guiado -  utilizar todo el disco// --> sin problemas.
      * Opción "//Guiado - utilizar el espacio libre contiguo más grande//" --> sin problemas.
      * FIXME Opción "//Manual//" --> sin incidencias. salvo si se intenta crear muchas particiones (dos primarias y 3 lógicas más o menos). "//Partman crashed Partman failed with exit code 141. Further information may be found in /var/log/syslog. Do you want to try running this step again before continuing? If you do not, your installation may fail entirely or may be broken//".





### Tabla resumen de redimensionamiento de particiones ===
| **S.O.** | **EXT3** | **FAT32** | **NTFS** | **Comentarios** |
| **Gv4.2** | SI | SI | SI | Manual (Gparted) |
| **Hardy** | SI | SI | SI | Manual (libparted) |
| FIXME **Gv5rc2** | SI | SI | **NO** | Con la opcion //manual// permite el redimensionamiento de vFat, pero de ninguna de las formas permite modificar el tamaño de la partición NTFS. |
 

**[5]** En caso de que durante la instalación, el particionado se haga manualmente no hay problema.

**[6]** Sólo están los que se crean al arrancar el sistema.

**[7]** Cuando network manager hace un dhclient, sobrescribe el fichero con la configuración enviada por el servidor dhcp (es el procedimiento normal).

**[8]** Tiene los iconos: Equipo, Carpeta personal, ayuda, firefox, procesador de textos, evolution, hermes, control de dispositivos extraibles, network manager control de volumen, apagado, calendario con fecha y hora, mostrar escritorio, cambiar escritorio, papelera y gestor de actualizaciones.

**[9]** Todos salvo los iconos que hay en el escritorio (oofice, firefox, ayuda carpeta personal y equipo), hermes de la barra de tareas, ni sistema --> Preferencias ni sistema --> administración ni sistema --> Ayuda, ni sistema --> ayuda --> acerca de guadalinex.

**[10]** Lista de aplicaciones y funcionalidades que no funcionan en los menús:
  * dasher --> no es un fallo, hay que configurar para que funcione con el dispositivo que se quiera (ratón por ejemplo).
  * FIXME gnome-dictionary --> Arranca, pero al hacer búsquedas no muestra resultado, se ha probado con casa, papa, ordenador, terminal, etc --> al hacer un nmap al puerto 2628 dict.org, figura como cerrado. No resuelve la dirección es.dict.org que es la usada para hacer las búsquedas (no es problema de DNS, ni de firewall, sí resuelve dict.org).
  * rhythmbox --> Reproduce si los archivos están en local, o samba, no por ssh.
  * Network manager --> Cuando ponemos manualmente una ip estática, no reinicia la interfaz correctamente y se queda sin red. --> sin mensajes de error. Al hacer un /etc/init.d/networking restart  cambia la IP. Al pasar al modo itinerante de nuevo, cambia la ip perfectamente.

**[13]**
  * **Portátil**
    * Desde el menú de apagado, suspende bien, pero al recuperar se queda la pantalla en negro y el teclado bloqueado, por lo que NO recupera bien.
    * Al bajar la tapa, por defecto oscurece la pantalla.
    * Si configuramos "//suspender//" al bajar la tapa, ocurre lo mismo que desde el menú de apagado, al recuperar se queda la pantalla en negro y el teclado bloqueado.

**[14]** En el caso de hibernar, tanto el portátil como el sobremesa lo hacen bien de todas las formas.

**[15]** Se ha probado con samba y con ssh. Com ambas podemos leer y escribir si tenemos los permisos suficientes en el directorio de destino.

**[16]** Se puede compartir desde derecho propiedades --> compartir (samba):
  * En la pantalla de propiedades de descargas, no deja marcar la opción "//Acceso de invitado (para personas sin cuenta de usuario"//.
  * Si damos permisos de escritura a terceros, cambia los permisos del directorio correctamente (777).
  * Si se ponen los permisos desde consola (777), al compartir y dar derechos de escritura también lo hace bien.
  * En si cuando seleccionamos un directorio nos vamos a --> propiedades --> compartir, al darle a "//Crear compartición//" no indica si lo ha hecho satisfactoriamente o no.
  * Si intentamos acceder desde otro equipo, no deja acceder sin tener cuenta de usuario, puesto que no nos ha dejado habilitarlo.
  * Al intentar acceder desde otro equipo, siempre pide login, y cuando ponemos un usuario con cuenta no autentifica adecuadamente, por lo que **no tenemos acceso ni de lectura ni de escritura** a los directorios compartidos.
  * A la carpeta compartido que crea el sistema sí se tiene acceso de lectura de forma anónima, si intentamos crear un directorio, nos sale un mensaje de aviso indicándonos que el sistema es de sólo lectura.

**[17]** Se ha hecho una prueba creando una partición (raiserfs) durante la instalación, es decir incluyéndola en el fstab, y sólo se tenía permisos de lectura sobre esta, lo más probable es porque la montase como root.

**[18]** En el portátil (intel mobile GM965/GL960) sin problemas. En el sobremesa después de instalar los drivers propietarios (ATI Radeon X1300).

**[20]** Se ha probado con 2 webcam una creative y una NGS tanto en el portátil como en el sobremesa sin problemas. La que viene incorporada en el portátil no la detecta, por tratarse de un chipset demasiado específico.

**[21]** 
  * En /home/$USER/documentos/Ejemplos que contiene:
    * 1 pdf
    * 1 ods
    * 1 odt
  * En /home/$USER/Imágenes:
    * andatuz.jpg
    * Andatuz.svg


**[22]** Están en Aplicaciones accesibilidad. Quizá sería conveniente habilitar una opción en el gdm que sirva para cargar determinados perfiles.

**[23]** La selección es la que hay en [[selección de aplicaciones|Selección-de-aplicaciones]]
  * **Faltan**
    * FIXME gnupaint
    * mandvd
    * avidemux
  * Existen otros muchos que no están en el listado de la forja.

**[24]** Se ha probado a formatear una partición con gparted y comprobar si tiene acceso de lectura/escritura. También se ha probado acceder a las particiones de windows xp que había instaladas. Para escribir en particiones con este tipo de sistema de ficheros hace falta permisos de root.

**[25]** Conserva el fondo de escritorio, ficheros y configuración de las barras de herramientas, pero No se conserva ninguna aplicación de gv4 que no esté en gv5, es decir el menú es idéntico al de Gv5. Esto se debe a que al formatear la raíz y crear de nuevo el usuario que ya existía, le modifica .gnome2 .gconf, etc, para que los menús estén adaptados a las aplicaciones instaladas.

**[26]** Se ha modificado la tabla para mostrar los comentarios al lado.

**[27]** Al poner la impresora (DELL A920 USB) nos pregunta si queremos instalar los drivers necesarios, al hacerlo instala la aplicación de administración de impresoras de edgy (gnome-cups-manager). Cuando imprimimos en una impresora de red (HP laserjet) lo hace de forma correcta. Al probar con una USB (Dell a920) mandaba los trabajos, y el cups te los ponía como //Trabajos completados con éxito// sin embargo no imprimía. Esto se debe a que la impresora está estropeada.

**[28]** Se podría hacer instalando K3b (incluido en el suplemento), pero brasero (viene por defecto) no cuenta con estas funciones.

**[29]** Si se puede si se tratan como datos, si se refiere a crear videocds con cintas caseras ver nota [28].

**[30]** FIXME Los sources que se deben incluir están, pero hay un repositorio de más:
  * ```deb http://archive.ubuntu.com/ubuntu/ hardy multiverse```

**[31]** No conozco exactamente cuántos son, pongo lo que vuelca un fc-list:
```
Al\-Andalus:style=Semi-condensed Regular
Nimbus Sans L:style=Regular Italic
DejaVu Serif,DejaVu Serif Condensed:style=Condensed,Book
Bitstream Vera Sans Mono:style=Bold
API  PHONÉTIQUE,API  PHON…TIQUE:style=Bold
URW Palladio L:style=Roman
DejaVu Serif,DejaVu Serif Condensed:style=Condensed Bold Italic,Bold Italic
Century Schoolbook L:style=Bold Italic
DejaVu Serif,DejaVu Serif Condensed:style=Condensed Bold,Bold
DejaVu Sans,DejaVu Sans Condensed:style=Condensed Oblique,Oblique
DejaVu Sans Mono:style=Bold Oblique
Garabatos:style=Regular
Omeya:style=Italic
IPA  PHONETICS:style=Regular
Bitstream Vera Sans:style=Oblique
DejaVu Serif:style=Bold Italic
Nimbus Sans L:style=Bold
FrancophilSans:style=Bold
OpenSymbol:style=Regular
URW Chancery L:style=Medium Italic
Bitstream Vera Sans:style=Roman
Bitstream Charter:style=Bold Italic
Califa:style=Bold
DejaVu Sans:style=Bold Oblique
Nimbus Roman No9 L:style=Regular
Century Schoolbook L:style=Bold
Century Schoolbook L:style=Italic
Elegante:style=Bold
Nimbus Sans L:style=Regular
FreeSerif:style=Bold,polkrepko
BABEL Unicode:style=Bold Italic
BABEL Unicode:style=Regular
URW Palladio L:style=Italic
Garabatos:style=Bold Italic
Nimbus Sans L:style=Bold Condensed
URW Gothic L:style=Demi
API  PHONÉTIQUE,API  PHON…TIQUE:style=Italic
FreeSerif:style=Italic,ležeče
Omeya:style=Regular
Nimbus Roman No9 L:style=Medium Italic
Bitstream Charter:style=Regular
Nimbus Mono L:style=Bold Oblique
FreeSans:style=Medium,navadno
Dingbats:style=Regular
BABEL Unicode:style=Italic
Bitstream Vera Sans Mono:style=Oblique
Nimbus Roman No9 L:style=Medium
Garabatos:style=Italic
Nimbus Sans L:style=Bold Italic
Courier 10 Pitch:style=Bold Italic
Al\-Andalus:style=Semi-condensed Bold
DejaVu Sans:style=Oblique
BABEL Unicode:style=Bold
Nimbus Mono L:style=Regular
FreeSans:style=Oblique,ležeče
Al\-Andalus:style=Condensed Regular Italic
IPA  PHONETICS:style=Bold
Bitstream Charter:style=Italic
URW Gothic L:style=Book
Ellhnikh:style=Bold
Omeya:style=Bold Italic
Bitstream Vera Sans:style=Bold
DejaVu Sans Mono:style=Oblique
Garabatos:style=Bold
FreeMono:style=Negrita Cursiva,Negreta cursiva,tučné kurzíva,fed kursiv,Fett Kursiv,Έντονα Πλάγια,BoldOblique,Lihavoitu Kursivoi,Gras Italique,Félkövér dőlt,Grassetto Corsivo,Vet Cursief,Halvfet Kursiv,Pogrubiona kursywa,Negrito Itálico,Полужирный Курсив,Tučná kurzíva,Fet Kursiv,Kalın İtalik,polkrepko ležeče,Lodi etzana
DejaVu Sans,DejaVu Sans Condensed:style=Condensed Bold Oblique,Bold Oblique
API  PHONÉTIQUE,API  PHON…TIQUE:style=Regular
Ellhnikh:style=Bold Italic
Courier 10 Pitch:style=Italic
Ellhnikh:style=Italic
Bitstream Vera Serif:style=Roman
DejaVu Sans,DejaVu Sans Light:style=ExtraLight
Califa:style=Italic
Bitstream Vera Sans Mono:style=Bold Oblique
Bitstream Vera Sans:style=Bold Oblique
Nimbus Sans L:style=Regular Condensed Italic
FreeSans:style=Bold,polkrepko
URW Bookman L:style=Demi Bold
URW Bookman L:style=Light
FreeMono:style=Negrita,Negreta,tučné,fed,Fett,Έντονα,Bold,Lihavoitu,Gras,Félkövér,Grassetto,Vet,Halvfet,Pogrubiony,Negrito,Полужирный,Fet,Kalın,polkrepko,đậm,Lodia
URW Gothic L:style=Demi Oblique
Standard Symbols L:style=Regular
Bitstream Vera Sans Mono:style=Roman
FreeMono:style=Normal,obyčejné,Standard,Κανονικά,Medium,Normaali,Normál,Normale,Standaard,Normalny,Обычный,Normálne,navadno,thường,Arrunta
FrancophilSans:style=Regular
FreeSerif:style=Medium,navadno
Courier 10 Pitch:style=Regular
DejaVu Sans,DejaVu Sans Condensed:style=Condensed,Book
DejaVu Sans,DejaVu Sans Condensed:style=Condensed Bold,Bold
IPA  PHONETICS:style=Italic
URW Palladio L:style=Bold
Ellhnikh:style=Regular
Nimbus Sans L:style=Regular Condensed
API  PHONÉTIQUE,API  PHON…TIQUE:style=Bold Italic
Omeya:style=Bold
URW Bookman L:style=Light Italic
IPA  PHONETICS:style=Bold Italic
Century Schoolbook L:style=Roman
Califa:style=Regular
FreeSerif:style=BoldItalic,polkrepko ležeče
Nimbus Roman No9 L:style=Regular Italic
Courier 10 Pitch:style=Bold
DejaVu Sans:style=Bold
Al\-Andalus:style=Condensed Bold Italic
DejaVu Sans:style=Book
URW Gothic L:style=Book Oblique
URW Palladio L:style=Bold Italic
Califa:style=Bold Italic
DejaVu Serif:style=Italic
Elegante:style=Regular
Nimbus Mono L:style=Regular Oblique
Bitstream Vera Serif:style=Bold
DejaVu Sans Mono:style=Book
DejaVu Sans Mono:style=Bold
Nimbus Mono L:style=Bold
FreeSans:style=BoldOblique,polkrepko ležeče
Bitstream Charter:style=Bold
FreeMono:style=Cursiva,kurzíva,kursiv,Πλάγια,Oblique,Kursivoitu,Italique,Dőlt,Corsivo,Cursief,Kursywa,Itálico,Курсив,İtalik,ležeče,nghiêng,Etzana
Nimbus Sans L:style=Bold Condensed Italic
URW Bookman L:style=Demi Bold Italic
DejaVu Serif:style=Book
DejaVu Serif:style=Bold
```
```
soporte@soporte-desktop:~$ fc-list -V
fontconfig version 2.5.0
```



### Lista de paquetes y versión de Gv4.2 (liveCD), Gv5 (liveCD) y Ubuntu Hardy 8.04 (liveCD) ###

**Gv4.2**
```
usuario@guadalinex:~$ sudo dpkg -l|awk '/ii/{print $2 "     "$3}'
accesibility-profiles       0.2
accessrunner-usb-utils       0.3
acpi       0.09-1
acpi-support       0.90
acpid       1.0.4-5ubuntu4
adduser       3.92
agsync       0.2-pre-9
alacarte       0.10.1-0ubuntu1
alsa-base       1.0.11-5ubuntu1
alsa-utils       1.0.11-6ubuntu2
amigu       0.6.3-3
amsn       0.96-1
amule       2.1.3-1
amule-common       2.1.3-1
amule-utils       2.1.3-1
anacron       2.3-11ubuntu4
apmd       3.2.2-7ubuntu3
app-install-data       0.2.21
app-install-data-commercial       6.3
apport       0.28
apport-gtk       0.28
appres       1.0.0-0ubuntu1
apt       0.6.45ubuntu14
apt-utils       0.6.45ubuntu14
aptitude       0.4.1-1.1ubuntu7
aspell       0.60.4-4
aspell-es       1.9-6
at       3.1.10ubuntu3
at-spi       1.7.12-0ubuntu1
atm-tools       2.4.1-17
audacity       1.2.4b-2.1ubuntu1
avahi-daemon       0.6.13-2ubuntu2.4
avidemux       2.3.0-0.0ubuntu3~edgy1
base-files       3.1.13ubuntu2
base-passwd       3.5.11
bash       3.1-5ubuntu3
bb-assist       0.6
bc       1.06-19ubuntu1
beagle       0.2.9-1ubuntu3
beforelight       1.0.1-0ubuntu1
belocs-locales-bin       2.4-1ubuntu6
bind9-host       9.3.2-2ubuntu3.3
binfmt-support       1.2.8
binutils       2.17-1ubuntu1
binutils-static       2.17-1ubuntu1
bitmap       1.0.2-0ubuntu1
bittorrent       3.4.2-6ubuntu3
bluefish       1.0.6-1ubuntu0.1~proposed1
bluetooth       3.19-0ubuntu3~toro
bluez-cups       3.19-0ubuntu3~toro
bluez-passkey-gnome       0.5-2ubuntu2
bluez-pcmcia-support       3.19-0ubuntu3~toro
bluez-pin       0.30-2.1ubuntu2
bluez-utils       3.19-0ubuntu3~toro
br2684ctl       20040226-1
brasero       0.5.2-0ubuntu1~edgy1
brltty       3.7.2-3.1ubuntu3
brltty-x11       3.7.2-3.1ubuntu3
bsdmainutils       6.1.3ubuntu2
bsdutils       2.12r-11ubuntu2.1
bsh       2.0b4-4ubuntu4
bug-buddy       2.16.0-0ubuntu2
busybox-initramfs       1.1.3-2ubuntu3
byzanz       0.1.0-0ubuntu4
bzip2       1.0.3-3ubuntu0.1
ca-certificates       20050804
capplets-data       2.16.1-0ubuntu4.2
casper       1.78
casper-guada       0.9
cdparanoia       3.10+debian~pre0-4build1~edgy1
cdrdao       1.2.1-6ubuntu1
cdrecord       2.01+01a03-5ubuntu2
cli-common       0.4.6~toro
console-setup       1.7ubuntu19
console-terminus       4.20-2
console-tools       0.2.3dbs-62ubuntu10
contact-lookup-applet       0.14-0ubuntu2
coreutils       5.96-5ubuntu4
cpio       2.6-17
cpp       4.1.1-6ubuntu3
cpp-4.1       4.1.1-13ubuntu5
cron       3.0pl1-94ubuntu2
cupsys       1.2.4-2ubuntu3.3
cupsys-bsd       1.2.4-2ubuntu3.3
cupsys-client       1.2.4-2ubuntu3.3
cupsys-common       1.2.4-2ubuntu3.3
cupsys-driver-gutenprint       5.0.0-2ubuntu2
d4x       2.5.7.1-2
d4x-common       2.5.7.1-2
dash       0.5.3-3ubuntu4
dasher       4.2.0-0ubuntu1
dasher-data       4.2.0-0ubuntu1
dbus       0.93-0ubuntu3.1
dbus-1-utils       0.93-0ubuntu3.1
dc       1.06-19ubuntu1
debconf       1.5.2ubuntu2
debconf-i18n       1.5.2ubuntu2
debianutils       2.16.2
defoma       0.11.10
deskbar-applet       2.16.0-0ubuntu4
desktop-file-utils       0.12-0ubuntu2~edgy1
devede       3.1b-1
dhcdbd       1.14-2ubuntu2
dhcp3-client       3.0.4-6ubuntu6
dhcp3-common       3.0.4-6ubuntu6
dictionaries-common       0.70.1ubuntu2
diff       2.8.1-11ubuntu3
dillo       0.8.5-4ubuntu2
discover1       1.7.21ubuntu1~toro
discover1-data       2.2007.05.11ubuntu4~toro
displayconfig-gtk       0.3.7~toro
dmidecode       2.8-2
dmsetup       1.02.07-1ubuntu2
dnsutils       9.3.2-2ubuntu3.3
doc-base       0.7.21ubuntu1
docbook-xml       4.4-5
dosfstools       2.11-2.1ubuntu1
dpkg       1.13.22ubuntu7
dselect       1.13.22ubuntu7
dumphive       0.0.3-1
dvd+rw-tools       6.1-2ubuntu1
dvdauthor       0.6.11-4
e2fslibs       1.39-1ubuntu0.1
e2fsprogs       1.39-1ubuntu0.1
eagle-usb-data       2.1.1-2ubuntu1
eagle-usb-utils       2.1.1-2ubuntu1
eciadsl       0.11-3
ed       0.2-20
edgy-community-wallpapers       0.5-0ubuntu1
edgy-gdm-themes       0.7-0ubuntu2
edgy-session-splashes       0.4-0ubuntu1
edgy-wallpapers       0.8-0ubuntu1
editres       1.0.1-0ubuntu1
eject       2.1.4-2ubuntu1
ekiga       2.0.3-0ubuntu3.2
eog       2.16.1-0ubuntu1
escritorio-movistar       6.0-4
esound       0.2.36-3ubuntu3
esound-common       0.2.36-3ubuntu3
espeak-data       1.26-1ubuntu1~toro
ethtool       3-1
evince       0.6.1-0ubuntu1.2
evolution       2.8.1-0ubuntu4.2
evolution-data-server       1.8.1-0ubuntu5.1
evolution-data-server-common       1.8.1-0ubuntu5.1
evolution-exchange       2.8.1-0ubuntu1
evolution-plugins       2.8.1-0ubuntu4.2
evolution-webcal       2.8.0-0ubuntu1
extrahooks-casper       0.1
extrahooks-ubiquity       0.1
extras-installer       0.1
f-spot       0.2.1-1ubuntu1
fdutils       5.5-20060227-1
festival       1.4.3-21ubuntu2~toro1
festvox-palpc16k       1.0.0
file       4.17-2ubuntu1.2
file-roller       2.16.1-0ubuntu1
findutils       4.2.27-3
finger       0.17-10
firefox       2.0.0.3+0dfsg-0ubuntu0.6.10
firefox-gnome-support       2.0.0.3+0dfsg-0ubuntu0.6.10
firestarter       1.0.3-1.2ubuntu3.2
fontconfig       2.3.2-7ubuntu2
fontconfig-config       2.3.2-7ubuntu2
foo2zjs       20060625dfsg-2ubuntu0.1
foomatic-db       20060918-0ubuntu2
foomatic-db-engine       3.0.2-20060925-0ubuntu1
foomatic-db-hpijs       20060925-0ubuntu1
foomatic-filters       3.0.2-20060918-0ubuntu1
fortune-mod       1.99.1-3
fortunes-min       1.99.1-3
fping       2.4b2-to-ipv6-14
fstobdf       1.0.2-0ubuntu1
ftp       0.17-16
fuse-utils       2.6.3-0givre2
g3g       1.0.2
gaim       2.0.0+beta3.1-1ubuntu9
gaim-data       2.0.0+beta3.1-1ubuntu9
gamin       0.1.7-3ubuntu2
gcalctool       5.8.24-0ubuntu2
gcc       4.1.1-6ubuntu3
gcc-3.3-base       3.3.6-13ubuntu2
gcc-4.1       4.1.1-13ubuntu5
gcc-4.1-base       4.1.1-13ubuntu5
gconf-editor       2.16.0-0ubuntu2
gconf2       2.16.0-0ubuntu1
gconf2-common       2.16.0-0ubuntu1
gdb       6.4.90.dfsg-1ubuntu3
gdebi       0.1.6ubuntu1
gdk-imlib11       1.9.14-30ubuntu1
gdm       2.16.1-0ubuntu4.1
gedit       2.16.1-0ubuntu2
gedit-common       2.16.1-0ubuntu2
getatr       0.1
gettext       0.15-2ubuntu1
gettext-base       0.15-2ubuntu1
gftp       2.0.18-14ubuntu1
gftp-common       2.0.18-14ubuntu1
gftp-gtk       2.0.18-14ubuntu1
gftp-text       2.0.18-14ubuntu1
gimp       2.2.13-1ubuntu3.3
gimp-data       2.2.13-1ubuntu3.3
gimp-print       5.0.0-2ubuntu2
gimp-python       2.2.13-1ubuntu3.3
gksu       1.9.3-1ubuntu2
gnochm       0.9.7-1
gnome-about       2.16.1-0ubuntu1
gnome-accessibility-themes       2.16.1.1-0ubuntu1
gnome-app-install       0.2.21
gnome-applets       2.16.1-0ubuntu4
gnome-applets-data       2.16.1-0ubuntu4
gnome-bin       1.4.2-32
gnome-bluetooth       0.8.0-0ubuntu1
gnome-btdownload       0.0.24-0ubuntu1
gnome-control-center       2.16.1-0ubuntu4.2
gnome-cups-manager       0.31-1.1ubuntu14
gnome-desktop-data       2.16.1-0ubuntu1
gnome-doc-utils       0.8.0-0ubuntu1
gnome-games       2.16.1-0ubuntu3
gnome-games-data       2.16.1-0ubuntu3
gnome-icon-theme       2.16.0.1-0ubuntu2
gnome-keyring       0.6.0-0ubuntu2
gnome-keyring-manager       2.16.0-1ubuntu1
gnome-libs-data       1.4.2-32
gnome-mag       0.13.1-0ubuntu3
gnome-media       2.16.1-0ubuntu2
gnome-media-common       2.16.1-0ubuntu2
gnome-menus       2.16.1-0ubuntu1
gnome-mime-data       2.4.2-2
gnome-netstatus-applet       2.12.0-5ubuntu7
gnome-nettool       2.16.0-0ubuntu1
gnome-orca       2.21.0-0~toro
gnome-panel       2.16.1-0ubuntu4guada1
gnome-panel-data       2.16.1-0ubuntu4guada1
gnome-pilot       2.0.14-0ubuntu2
gnome-pilot-conduits       2.0.14-0ubuntu1
gnome-power-manager       2.16.1-0ubuntu3
gnome-screensaver       2.16.1-0ubuntu1
gnome-session       2.16.1-0ubuntu1
gnome-spell       1.0.7-1ubuntu1
gnome-sudoku       0.5.0-1
gnome-system-monitor       2.16.1-0ubuntu1
gnome-system-tools       2.15.5-0ubuntu6
gnome-terminal       2.16.1-0ubuntu1
gnome-terminal-data       2.16.1-0ubuntu1
gnome-themes       2.16.1.1-0ubuntu1
gnome-utils       2.16.1-0ubuntu1
gnome-volume-manager       2.15.0-0ubuntu7
gnome2-user-guide       2.16.1-0ubuntu1
gnupg       1.4.3-2ubuntu3.3
gpaint       0.2.4+0.3.0pre5-2build1
gparted       0.2.5-1.1ubuntu11
gray-theme       0.1-0ubuntu1
grep       2.5.1.ds2-5
grepmap       1.1.0-1
groff-base       1.18.1.1-12
gru       0.1
grub       0.97-11ubuntu14guada3
grubaker       0.1.2
gs-common       0.3.9ubuntu1
gs-esp       8.15.2.dfsg.0ubuntu1-0ubuntu4.1
gsfonts       8.14+v8.11+urw-0.2
gsm-utils       1.10-10ubuntu2
gstreamer0.10-alsa       0.10.10-1ubuntu1
gstreamer0.10-esd       0.10.4-0ubuntu3
gstreamer0.10-ffmpeg       0.10.1-2ubuntu1
gstreamer0.10-fluendo-mp3       0.10.2.debian-1
gstreamer0.10-gnomevfs       0.10.10-1ubuntu1
gstreamer0.10-pitfdll       0.9.1.1+cvs20060515-1
gstreamer0.10-plugins-bad       0.10.3+cvs20060918-0ubuntu1
gstreamer0.10-plugins-base       0.10.10-1ubuntu1
gstreamer0.10-plugins-base-apps       0.10.10-1ubuntu1
gstreamer0.10-plugins-good       0.10.4-0ubuntu3
gstreamer0.10-plugins-ugly       0.10.4-0ubuntu3
gstreamer0.10-tools       0.10.10-1ubuntu2
gthumb       2.7.9-0ubuntu1
gtk2-engines       2.8.1-0ubuntu1
gtk2-engines-ubuntulooks       0.9.12-2
gtkglarea5       1.2.3-2.1
gtkhtml3.8       3.12.1-0ubuntu1
guadalinex-about       0.3
guadalinex-artwork       r1843
guadalinex-desktop       r1843
guadalinex-desktop-conf       r1843
guadalinex-doc       r1843
guadalinex-eadmin       r1843
guadalinex-example-content       r1843
guadalinex-firmwares       0.1
guadalinex-hipath-sicurity-card-api       3.1-1
guadalinex-keyring       2006.11.15-1
guadalinex-language-pack       0.1-1
guadalinex-minimal       r1843
guadalinex-minimal-conf       r1843
guadalinex-network-assistant       0.1
guadalinex-noodle       0.2-0guada4
guadalinex-standard       r1843
guadalinex-standard-conf       r1843
guadalinex-supplement-installer       0.2.2
guadalinex-user-manual       r1843
gucharmap       1.8.0-0ubuntu1
guidance-backends       0.8.0svn20070928-0ubuntu7~toro
guile-1.6-libs       1.6.8-3
gzip       1.3.5-14ubuntu1
hal       0.5.8.1-4ubuntu12~toro
hal-device-manager       0.5.7.1-0ubuntu17
hdparm       6.6-1ubuntu3
hermeshardware       0.4.2
hermeshardware-actors       0.4.2
hermeshardware-guada       0.4.2
hicolor-icon-theme       0.9-0ubuntu4
hostname       2.92
hotkey-setup       0.1-17ubuntu3
hpijs       2.6.9+1.6.9-0ubuntu2.1
hplip       1.6.9-0ubuntu2.1
hplip-data       1.6.9-0ubuntu2.1
human-cursors-theme       0.4-0ubuntu1
human-gtk-theme       0.2-0ubuntu1
human-icon-theme       0.7-0ubuntu1
human-theme       0.2-0ubuntu1
hwdb-client-common       0.6-0ubuntu16
hwdb-client-gnome       0.6-0ubuntu16
i2e       0.5.1-2
iceauth       1.0.1-0ubuntu2
ico       1.0.1-0ubuntu1
ifupdown       0.6.7ubuntu7
imlib-base       1.9.14-30ubuntu1
industrialtango-theme       0.1-0ubuntu1
info       4.8.dfsg.1-1ubuntu0.1
informe-diagnostico       1.1guada2
initramfs-tools       0.69ubuntu20
initscripts       2.86.ds1-14.1ubuntu16
inkscape       0.45-0ubuntu2~edgy1
inputattach       1.23-0ubuntu1
iproute       20051007-4ubuntu2
iptables       1.3.5.0debian1-1ubuntu2.1
iputils-arping       20020927-3ubuntu2
iputils-ping       20020927-3ubuntu2
iputils-tracepath       20020927-3ubuntu2
iso-codes       0.52-1
java-common       0.25ubuntu1
jfsutils       1.1.8-1
joe       3.3-5
kdelibs-data       3.5.5-0ubuntu3.6
kdelibs4c2a       3.5.5-0ubuntu3.6
klibc-utils       1.4.10-0ubuntu3
klogd       1.4.1-18ubuntu6
landscape-client       0.1
language-pack-es       6.10+20080227
language-pack-es-base       6.10+20061019
language-pack-gnome-es       6.10+20080227
language-pack-gnome-es-base       6.10+20061019
language-selector       0.1.30
language-selector-common       0.1.30
language-support-es       6.06+20060529
laptop-detect       0.12.1-ubuntu2
laptop-mode-tools       1.31-1ubuntu4
launchpad-integration       0.1.4.3
legacyhuman-theme       0.1-0ubuntu1
lemurae       0.2.2
less       394-2
lftp       3.5.0-1
liba52-0.7.4       0.7.4-3
libaa1       1.4p5-30
libacl1       2.2.39-1ubuntu2
libao2       0.8.6-4
libapm1       3.2.2-7ubuntu3
libapt-pkg-perl       0.1.20ubuntu2
libart-2.0-2       2.3.17-1
libart2       1.4.2-32
libarts1c2a       1.5.4-0ubuntu1
libartsc0       1.5.4-0ubuntu1
libasound2       1.0.11-7ubuntu3
libaspell15       0.60.4-4
libatk1.0-0       1.12.3-0ubuntu1
libatm1       2.4.1-17
libatspi1.0-0       1.7.12-0ubuntu1
libattr1       2.4.32-1ubuntu1
libaudio2       1.8-2ubuntu0.1
libaudiofile0       0.2.6-6ubuntu1
libavahi-client3       0.6.13-2ubuntu2.4
libavahi-common-data       0.6.13-2ubuntu2.4
libavahi-common3       0.6.13-2ubuntu2.4
libavahi-core4       0.6.13-2ubuntu2.4
libavahi-glib1       0.6.13-2ubuntu2.4
libavahi-qt3-1       0.6.13-2ubuntu2.4
libavc1394-0       0.5.3-1build1
libbeagle0       0.2.9-1ubuntu3
libbind9-0       9.3.2-2ubuntu3.3
libblkid1       1.39-1ubuntu0.1
libbluetooth2       3.19-0ubuntu1~toro
libbonobo2-0       2.16.0-0ubuntu1
libbonobo2-common       2.16.0-0ubuntu1
libbonoboui2-0       2.16.0-0ubuntu1
libbonoboui2-common       2.16.0-0ubuntu1
libboost-python1.33.1       1.33.1-7ubuntu1.1
libbrlapi1       3.7.2-3.1ubuntu3
libbtctl4       0.8.0ubuntu-0ubuntu1
libburn2       0.2.2-0ubuntu4
libbz2-1.0       1.0.3-3ubuntu0.1
libc6       2.4-1ubuntu12.3
libc6-i686       2.4-1ubuntu12.3
libcairo-perl       0.03-1ubuntu1
libcairo2       1.2.4-1ubuntu2.2
libcairomm-1.0-1       1.2.0-0ubuntu1
libcamel1.2-8       1.8.1-0ubuntu5.1
libcap1       1.10-14
libccid       1.0.1-2
libcdio6       0.76-1ubuntu1.6.10.1
libcdparanoia0       3.10+debian~pre0-4build1~edgy1
libchm1       0.38-1
libcomerr2       1.39-1ubuntu0.1
libconfig-inifiles-perl       2.38-3
libconsole       0.2.3dbs-62ubuntu10
libcroco3       0.6.1-1build1
libcrypto++5.2c2a       5.2.1c2a-3
libcupsimage2       1.2.4-2ubuntu3.3
libcupsys2       1.2.4-2ubuntu3.3
libcurl3       7.15.4-1ubuntu2.2
libcurl3-gnutls       7.16.4-2ubuntu1~toro
libdaemon0       0.10-1
libdb3       3.2.9-25
libdb4.3       4.3.29-5build1
libdb4.4       4.4.20-6ubuntu1
libdb4.5       4.5.20-5ubuntu3~toro
libdbus-1-3       0.93-0ubuntu3.1
libdbus-1-cil       0.63.git.20060719-2ubuntu1
libdbus-glib-1-2       0.71-1ubuntu1
libdebconfclient0       0.104ubuntu2
libdebian-installer4       0.43
libdevmapper1.02       1.02.07-1ubuntu2
libdirectfb-0.9-24       0.9.24-4ubuntu4
libdiscover1       1.7.21ubuntu1~toro
libdjvulibre15       3.5.17-1ubuntu1
libdmx1       1.0.2-1
libdns21       9.3.2-2ubuntu3.3
libdrm2       2.3.0-4ubuntu1~toro
libdv4       0.104-2
libdvdcss2       1.2.9-0.0ubuntu4
libdvdnav4       0.1.9-3
libdvdread3       0.9.6-3ubuntu1
libdynamite0       0.1-4
libebook1.2-9       1.8.1-0ubuntu5.1
libecal1.2-7       1.8.1-0ubuntu5.1
libedata-book1.2-2       1.8.1-0ubuntu5.1
libedata-cal1.2-6       1.8.1-0ubuntu5.1
libedataserver1.2-7       1.8.1-0ubuntu5.1
libedataserverui1.2-8       1.8.1-0ubuntu5.1
libedit2       2.9.cvs.20050518-2.2
libeel2-2       2.16.0-0ubuntu2
libeel2-data       2.16.0-0ubuntu2
libegroupwise1.2-12       1.8.1-0ubuntu5.1
libelfg0       0.8.6-3
libenchant1c2a       1.2.3-0ubuntu2
libesd-alsa0       0.2.36-3ubuntu3
libespeak1       1.26-1ubuntu1~toro
libestools1.2       1.2.3-9.3ubuntu1
libexchange-storage1.2-2       1.8.1-0ubuntu5.1
libexif12       0.6.13-4ubuntu0.2
libexpat1       1.95.8-3.2
libfaac0       1.24clean-0ubuntu4
libfaad2-0       2.0.0+cvs20040908+mp4v2+bmp-0ubuntu3
libflac++5c2       1.1.2-5ubuntu1.1
libflac7       1.1.2-5ubuntu1.1
libfontconfig1       2.3.2-7ubuntu2
libfontenc1       1.0.2-1
libfreetype6       2.3.5-1ubuntu4~toro
libfribidi0       0.10.7-3
libfs6       1.0.0-3build1
libfuse2       2.6.3-0givre2
libgadu3       1.6+20060616-1
libgail-common       1.9.3-0ubuntu1
libgail-gnome-module       1.1.3-2ubuntu2
libgail18       1.9.3-0ubuntu1
libgamin0       0.1.7-3ubuntu2
libgc1c2       6.7-2ubuntu1
libgcc1       4.1.1-13ubuntu5
libgconf2-4       2.16.0-0ubuntu1
libgconf2.0-cil       2.16.0-0ubuntu2
libgcrypt11       1.2.2-2
libgd2-xpm       2.0.33-4ubuntu2.2
libgda2-3       1.2.3-2
libgda2-common       1.2.3-2
libgdbm3       1.8.3-3
libgdk-pixbuf2       0.22.0-11
libgdl-1-0       0.6.1-1
libgdl-1-common       0.6.1-1
libggi2       2.2.1-4ubuntu1
libgii1       1.0.1-2
libgii1-target-x       1.0.1-2
libgimp2.0       2.2.13-1ubuntu3.3
libgksu1.2-1       1.3.8-1ubuntu1
libgksu2-0       1.9.8-1ubuntu4guada1
libgksuui1.0-1       1.0.7-1ubuntu2
libgl1-mesa-dri       7.0.1-1ubuntu3~toro
libgl1-mesa-glx       7.0.1-1ubuntu3~toro
libglade2-0       2.6.0-1ubuntu2
libglade2.0-cil       2.10.0-0ubuntu2
libglib-perl       1.120-1
libglib1.2       1.2.10-10.1build1
libglib2.0-0       2.12.4-0ubuntu1
libglib2.0-cil       2.10.0-0ubuntu2
libglibmm-2.4-1c2a       2.12.2-0ubuntu1
libglu1-mesa       7.0.1-1ubuntu3~toro
libgmime-2.0-2       2.2.3-1ubuntu1
libgmime2.2-cil       2.2.3-1ubuntu1
libgnome-desktop-2       2.16.1-0ubuntu1
libgnome-keyring0       0.6.0-0ubuntu2
libgnome-mag2       0.13.1-0ubuntu3
libgnome-media0       2.16.1-0ubuntu2
libgnome-menu2       2.16.1-0ubuntu1
libgnome-pilot2       2.0.14-0ubuntu2
libgnome-speech7       0.4.14-0ubuntu1~toro
libgnome-window-settings1       2.16.1-0ubuntu4.2
libgnome2-0       2.16.0-0ubuntu1
libgnome2-canvas-perl       1.002-1ubuntu1
libgnome2-common       2.16.0-0ubuntu1
libgnome2-perl       1.040-1
libgnome2-vfs-perl       1.060-1
libgnome2.0-cil       2.16.0-0ubuntu2
libgnome32       1.4.2-32
libgnomebt0       0.8.0-0ubuntu1
libgnomecanvas2-0       2.14.0-3ubuntu1
libgnomecanvas2-common       2.14.0-3ubuntu1
libgnomecups1.0-1       0.2.2-5ubuntu1
libgnomecupsui1.0-1c2a       0.31-1.1ubuntu14
libgnomeprint2.2-0       2.12.1-5ubuntu1
libgnomeprint2.2-data       2.12.1-5ubuntu1
libgnomeprintui2.2-0       2.12.1-4ubuntu2
libgnomeprintui2.2-common       2.12.1-4ubuntu2
libgnomesupport0       1.4.2-32
libgnomeui-0       2.16.1-0ubuntu2
libgnomeui-common       2.16.1-0ubuntu2
libgnomeui32       1.4.2-32
libgnomevfs2-0       2.16.1-0ubuntu7
libgnomevfs2-bin       2.16.1-0ubuntu7
libgnomevfs2-common       2.16.1-0ubuntu7
libgnomevfs2-extra       2.16.1-0ubuntu7
libgnorba27       1.4.2-32
libgnorbagtk0       1.4.2-32
libgnutls13       1.4.0-3ubuntu1
libgpg-error0       1.2-1
libgphoto2-2       2.3.0-0ubuntu4~edgy1
libgphoto2-port0       2.3.0-0ubuntu4~edgy1
libgpmg1       1.19.6-22ubuntu1
libgpod0       0.3.2-1.1ubuntu1
libgsf-1-114       1.14.1-2ubuntu1.1
libgsf-1-common       1.14.1-2ubuntu1.1
libgsf0.0-cil       0.8-1ubuntu1
libgsm1       1.0.10-13
libgsmme1c2a       1.10-10ubuntu2
libgstreamer-plugins-base0.10-0       0.10.10-1ubuntu1
libgstreamer0.10-0       0.10.10-1ubuntu2
libgtk1.2       1.2.10-18
libgtk1.2-common       1.2.10-18
libgtk2-perl       1.121-1ubuntu1
libgtk2.0-0       2.10.6-0ubuntu3.1
libgtk2.0-bin       2.10.6-0ubuntu3.1
libgtk2.0-cil       2.10.0-0ubuntu2
libgtk2.0-common       2.10.6-0ubuntu3.1
libgtkhtml2-0       2.11.0-1build1
libgtkhtml3.8-15       3.12.1-0ubuntu1
libgtkmm-2.4-1c2a       2.10.2-0ubuntu1
libgtksourceview-common       1.8.1-0ubuntu1
libgtksourceview1.0-0       1.8.1-0ubuntu1
libgtkspell0       2.0.10-3
libgtop2-7       2.14.4-0ubuntu1.1
libgtop2-common       2.14.4-0ubuntu1.1
libgucharmap5       1.8.0-0ubuntu1
libguile-ltdl-1       1.6.8-3
libgutenprint2       5.0.0-2ubuntu2
libgutenprintui2-1       5.0.0-2ubuntu2
libhal-storage1       0.5.8.1-4ubuntu12~toro
libhal1       0.5.8.1-4ubuntu12~toro
libhsqldb-java       1.8.0.8-1ubuntu1~toro
libhtml-parser-perl       3.54-1
libhtml-tagset-perl       3.10-2
libhtml-tree-perl       3.19.01-2
libice6       1.0.1-1ubuntu1
libicu36       3.6-3~toro
libid3tag0       0.15.1b-8
libidl0       0.8.6-1ubuntu1
libidn11       0.6.3-1
libiec61883-0       1.0.0-0.2ubuntu1
libieee1284-3       0.2.10-3build1
libisc11       9.3.2-2ubuntu3.3
libisccc0       9.3.2-2ubuntu3.3
libisccfg1       9.3.2-2ubuntu3.3
libiso9660-4       0.76-1ubuntu1.6.10.1
libisofs2       0.2.2-0ubuntu4
libiw28       28-1ubuntu2
libjack0.100.0-0       0.101.1-1
libjasper-1.701-1       1.701.0-2ubuntu0.6.10
libjaxp1.2-java       1.2.01-1ubuntu5
libjline-java       0.9.5-2ubuntu1
libjpeg62       6b-13
libkeyutils1       1.2-3~toro
libklibc       1.4.10-0ubuntu3
libkpathsea4       3.0-17ubuntu2.1
libkrb53       1.6.dfsg.1-7build1~toro
liblame0       3.96.1-2
liblaunchpad-integration0       0.1.4.3
liblcms1       1.15-1
libldap2       2.1.30-13build1
liblircclient0       0.8.1+cvs20070310-0ubuntu1~edgy1
liblocale-gettext-perl       1.05-1
liblpint-bonobo0       0.1.4.3
libltdl3       1.5.22-4
liblua50       5.0.2-6
liblualib50       5.0.2-6
liblwres9       9.3.2-2ubuntu3.3
liblzo1       1.08-3
libmad0       0.15.1b-2.1
libmagic1       4.17-2ubuntu1.2
libmagick9       6.2.4.5.dfsg1-0.10ubuntu0.4
libmdbtools       0.5.99.0.6pre1.0.20051109-3-odb~linex3~toro
libmeanwhile1       1.0.2-2
libmetacity0       2.16.3-0ubuntu2
libmimedir0       0.4-4
libmms0       0.2-7
libmng1       1.0.9-1
libmodplug0c2       0.7-5ubuntu0.6.10.1
libmono-cairo1.0-cil       1.1.17.1-1ubuntu7.2
libmono-corlib1.0-cil       1.1.17.1-1ubuntu7.2
libmono-data-tds1.0-cil       1.1.17.1-1ubuntu7.2
libmono-security1.0-cil       1.1.17.1-1ubuntu7.2
libmono-sharpzip0.6-cil       1.1.17.1-1ubuntu7.2
libmono-sharpzip0.84-cil       1.1.17.1-1ubuntu7.2
libmono-sqlite1.0-cil       1.1.17.1-1ubuntu7.2
libmono-system-data1.0-cil       1.1.17.1-1ubuntu7.2
libmono-system-runtime1.0-cil       1.1.17.1-1ubuntu7.2
libmono-system-web1.0-cil       1.1.17.1-1ubuntu7.2
libmono-system1.0-cil       1.1.17.1-1ubuntu7.2
libmono0       1.1.17.1-1ubuntu7.2
libmono1.0-cil       1.1.17.1-1ubuntu7.2
libmozjs0d       1.8.0.5-4.2
libmp4v2-0       2.0.0+cvs20040908+mp4v2+bmp-0ubuntu3
libmpcdec3       1.2.2-1
libmpeg2-4       0.4.0b-4ubuntu1
libmultisync-plugin-evolution       0.82-6.1
libmusicbrainz4c2a       2.1.2-6ubuntu2
libmyspell3c2       3.1-16
libnautilus-burn4       2.16.1-0ubuntu1
libnautilus-extension1       2.16.1-0ubuntu3.2
libncurses5       5.5-2ubuntu1
libncursesw5       5.5-2ubuntu1
libneon25       0.25.5.dfsg-5
libneon26-gnutls       0.26.3-1guada1
libnet-dbus-perl       0.33.2-0ubuntu3
libnewt0.52       0.52.2-5.1ubuntu1
libnl1-pre6       1.0~pre5+svn21-2ubuntu2
libnm-util0       0.6.3-2ubuntu6
libnotify-bin       0.4.2-0ubuntu3
libnotify1       0.4.2-0ubuntu3
libnspr4       1.firefox2.0.0.3+0dfsg-0ubuntu0.6.10
libnspr4-0d       1.8.0.5-4.2
libnss3       1.firefox2.0.0.3+0dfsg-0ubuntu0.6.10
libnss3-0d       1.8.0.5-4.2
libnss3-tools       1.8.0.5-4.2
libntfs-3g0       1.0-1
libntfs9       1.13.1-6~toro
libogg0       1.1.3-2ubuntu1
liboil0.3       0.3.9-1.2
liboobs-1-2       0.6.0-0ubuntu2
libopal-2.2.0       2.2.3.dfsg-0ubuntu2.1
libopencdk8       0.5.8-1
libopenct1       0.6.8-1ubuntu1
libopenexr2c2a       1.2.2-4.3
libopenobex-1.0-0       1.0.0-rel-3.1
libopensc2       0.11.1-1
liborange0       0.3-2
liborbit0       0.5.17-11.1ubuntu2
liborbit2       2.14.3-0ubuntu2
libpam-foreground       0.3
libpam-modules       0.79-3.1ubuntu1
libpam-runtime       0.79-3.1ubuntu1
libpam0g       0.79-3.1ubuntu1
libpanel-applet2-0       2.16.1-0ubuntu4guada1
libpango1.0-0       1.14.5-0ubuntu1
libpango1.0-common       1.14.5-0ubuntu1
libpaper1       1.1.19
libparted1.7-1       1.7.1-2.1ubuntu3
libpcap0.8       0.9.4-2
libpci2       2.1.11-2
libpcre3       7.4-0ubuntu0.6.10.2
libpcsc-perl       1.4.3-1
libpcsclite1       1.3.1-2
libperl5.8       5.8.8-6ubuntu0.1
libpisock9       0.12.1-5
libpisync0       0.12.1-5
libpng12-0       1.2.15~beta5-2build1~toro
libpoppler1       0.5.4-0ubuntu4.3
libpoppler1-glib       0.5.4-0ubuntu4.3
libpopt0       1.10-2
libportaudio0       18.1-4
libportaudio2       19+svn20070125-1ubuntu1~toro
libpt-1.10.0       1.10.2.dfsg-0ubuntu3.1
libpt-plugins-alsa       1.10.2.dfsg-0ubuntu3.1
libpt-plugins-v4l       1.10.2.dfsg-0ubuntu3.1
libpt-plugins-v4l2       1.10.2.dfsg-0ubuntu3.1
libqt3-mt       3.3.6-3ubuntu3.3
libqthreads-12       1.6.8-3
librapi2       0.9.1-2ubuntu1
librapi2-tools       0.9.1-2ubuntu1
libraw1394-8       1.2.1-0ubuntu1
libreadline5       5.1-7build1
librecode0       3.6-12
librra0       0.9.1-1
librsvg2-2       2.16.0-0ubuntu2
librsvg2-common       2.16.0-0ubuntu2
libsane       1.0.18-3ubuntu1
libsasl2       2.1.19.dfsg1-0.2ubuntu3
libsasl2-modules       2.1.19.dfsg1-0.2ubuntu3
libscrollkeeper0       0.3.14-11ubuntu6
libsdl1.2debian       1.2.10-3ubuntu2
libsdl1.2debian-alsa       1.2.10-3ubuntu2
libselinux1       1.30-1ubuntu1
libsensors3       2.10.0-7ubuntu3
libsepol1       1.12-1
libservlet2.4-java       5.0.30-3ubuntu1
libsexy2       0.1.10-0ubuntu2
libshout3       2.2-2
libsidplay1       1.36.59-4
libsigc++-2.0-0c2a       2.0.16-3
libslang2       2.0.6-2
libslp1       1.2.1-5
libsm6       1.0.1-1ubuntu1
libsmbclient       3.0.22-1ubuntu4.5
libsndfile1       1.0.16-1ubuntu0.6.10.1
libsnmp-base       5.2.2-5ubuntu1.1
libsnmp9       5.2.2-5ubuntu1.1
libsoup2.2-8       2.2.96-0ubuntu2.1
libspeex1       1.1.12-2
libsqlite0       2.8.17-1build2guada1
libsqlite3-0       3.3.13-0ubuntu1guada1
libss2       1.39-1ubuntu0.1
libssl0.9.8       0.9.8b-2ubuntu2.2
libstartup-notification0       0.8-1ubuntu1
libstdc++5       3.3.6-13ubuntu2
libstdc++6       4.1.1-13ubuntu5
libsvg1       0.1.4-1ubuntu1~toro
libswfdec0.3       0.3.6-2ubuntu2
libsynce0       0.9.1-2
libsysfs2       2.0.0-7
libtag1c2a       1.4-4
libtagc0       1.4-4
libtasn1-3       0.3.5-1
libtext-charwidth-perl       0.04-4
libtext-iconv-perl       1.4-3
libtext-wrapi18n-perl       0.06-5
libtheora0       0.0.0.alpha7-1ubuntu1
libtiff4       3.8.2-6
libtotem-plparser1       2.16.2-0ubuntu3
libui-dialog-perl       1.06-5
libungif4g       4.1.4-2
libuniconf4.2       4.2.2-2.1ubuntu1
libunshield0       0.5-3
liburi-perl       1.35-2
libusb-0.1-4       0.1.12-2
libuuid1       1.39-1ubuntu0.1
libvcdinfo0       0.7.23-3
libvisual-0.4-0       0.4.0-1
libvolumeid0       093-0ubuntu18.0edgy2
libvorbis0a       1.2.0.dfsg-1toro1
libvorbisenc2       1.2.0.dfsg-1toro1
libvorbisfile3       1.2.0.dfsg-1toro1
libvte-common       0.14.1-0ubuntu1
libvte9       0.14.1-0ubuntu1
libwavpack0       4.32-2ubuntu2
libwmf0.2-7       0.2.8.3-3.1ubuntu1
libwnck-common       2.16.1-0ubuntu1
libwnck18       2.16.1-0ubuntu1
libwpd8c2a       0.8.6-1ubuntu0.1
libwpg-0.1-1       0.1.0-4~toro
libwps-0.1-1       0.1~svn20070131-2build1~toro
libwrap0       7.6.dbs-9
libwv-1.2-1       1.2.1-2ubuntu0.1
libwvstreams4.2-base       4.2.2-2.1ubuntu1
libwvstreams4.2-extras       4.2.2-2.1ubuntu1
libwww-perl       5.805-1
libwxbase2.6-0       2.6.3.2.1.5ubuntu0.1
libwxgtk2.4-1       2.4.5.1ubuntu1
libwxgtk2.6-0       2.6.3.2.1.5ubuntu0.1
libx11-6       1.0.3-0ubuntu4.1
libx11-data       1.0.3-0ubuntu4.1
libxalan2-java       2.6.0-6ubuntu4
libxau6       1.0.1-1
libxaw7       1.0.2-0ubuntu1
libxcursor1       1.1.7-0ubuntu1
libxdamage1       1.1.1-3~toro
libxdmcp6       1.0.1-1
libxerces2-java       2.6.2-4ubuntu5
libxevie1       1.0.1-0ubuntu1
libxext6       1.0.1-1ubuntu1
libxfixes3       4.0.1-0ubuntu1
libxfont1       1.2.0-0ubuntu3.2
libxft2       2.1.10-1ubuntu1
libxi6       1.0.1-0ubuntu1
libxine-extracodecs       1.1.2-0ubuntu2
libxine1       1.1.2+repacked1-0ubuntu3.4
libxinerama1       1.0.1-4build1
libxkbfile1       1.0.3-0ubuntu1
libxklavier11       3.0-0ubuntu1
libxml-grove-perl       0.46alpha-11
libxml-parser-perl       2.34-4
libxml-perl       0.08-1
libxml2       2.6.26.dfsg-2ubuntu4.1
libxml2-utils       2.6.26.dfsg-2ubuntu4.1
libxmu6       1.0.2-1ubuntu1
libxmuu1       1.0.2-1ubuntu1
libxp6       1.0.0-1
libxplc0.3.13       0.3.13-1
libxpm4       3.5.5-1
libxrandr2       1.1.1-0ubuntu1
libxrender1       0.9.1-0ubuntu1
libxres1       1.0.1-0ubuntu1
libxslt1.1       1.1.17-2build1
libxss1       1.0.1-4ubuntu1
libxt6       1.0.2-1ubuntu1
libxtrap6       1.0.0-3build1
libxtst6       1.0.1-3build1
libxv1       1.0.1-3ubuntu1
libxvidcore4       1.1.0-final-0.1ubuntu1
libxvmc1       1.0.2-0ubuntu2
libxxf86dga1       1.0.1-0ubuntu1
libxxf86misc1       1.0.1-0ubuntu1
libxxf86vm1       1.0.1-0ubuntu1
liferea       1.0.23-0ubuntu2
liferea-mozilla       1.0.23-0ubuntu2
linux-backports-modules-2.6.22-14-generic       2.6.22-14.10
linux-image-2.6.22-14-generic       2.6.22-14.47
linux-restricted-modules-2.6.22-14-generic       2.6.22.4-14.10
linux-restricted-modules-common       2.6.22.4-14.10
linux-sound-base       1.0.11-5ubuntu1
linux-ubuntu-modules-2.6.22-14-generic       2.6.22-14.37
linux-wlan-ng       0.2.5-2ubuntu1
listres       1.0.1-0ubuntu1
localechooser-data       1.20ubuntu8
locales       2.3.22
localization-config       0.116
login       4.0.16-2ubuntu4
logrotate       3.7.1-3
lsb-base       3.1-10ubuntu4
lsb-release       3.1-10ubuntu4
lshw       02.06-3ubuntu1
lsof       4.77.dfsg.1-3
lsr       0.4.0-0ubuntu1~toro
ltrace       0.4-1
make       3.81-2
makedev       2.3.1-82ubuntu3


man-db       2.4.3-3
manpages       2.34-1
mawk       1.3.3-11ubuntu2
mcpp       2.6.1-0ubuntu2
mdbtools       0.5.99.0.6pre1.0.20051109-3-odb~linex3~toro
memtest86+       1.65-1ubuntu2
mencoder       0.99+1.0pre8-0ubuntu8.3
mesa-utils       7.0.1-1ubuntu3~toro
meta-guadalinex-v4       r1843
metacity       2.16.3-0ubuntu2
metacity-common       2.16.3-0ubuntu2
mii-diag       2.11-2
mime-support       3.36-1
min12xxw       0.0.9-0ubuntu2
minicom       2.1-10
mkisofs       2.01+01a03-5ubuntu2
mktemp       1.5-2
module-init-tools       3.2.2-3ubuntu3
mono-common       1.1.17.1-1ubuntu7.2
mono-gac       1.1.17.1-1ubuntu7.2
mono-jit       1.1.17.1-1ubuntu7.2
mono-runtime       1.1.17.1-1ubuntu7.2
mount       2.12r-11ubuntu2.1
mount-systray       0.2
mozilla-firefox-locale-es-ar       2.0~rc3ubuntu1-1
mozilla-firefox-locale-es-es       2.0~rc3ubuntu1-1
mozilla-opensc       0.11.1-1
mplayer       0.99+1.0pre8-0ubuntu8.3
mplayer-skins       2-6
mtr-tiny       0.71-2
multisync       0.82-6.1
myspell-es       1.9-6
nano       1.3.12-2
nautilus       2.16.1-0ubuntu3.2
nautilus-actions       1.2-2build1
nautilus-cd-burner       2.16.1-0ubuntu1
nautilus-data       2.16.1-0ubuntu3.2
nautilus-mdb2odb       0.5.99.0.6pre1.0.20051109-3-odb~linex3~toro
nautilus-sendto       0.7-2ubuntu6
ncftp       3.1.9-1
ncurses-base       5.5-2ubuntu1
ncurses-bin       5.5-2ubuntu1
ndisgtk       0.6-0ubuntu1
ndiswrapper-common       1.18-1ubuntu2
ndiswrapper-utils       1.1-5
ndiswrapper-utils-1.1       1.1-5
ndiswrapper-utils-1.8       1.18-1ubuntu2
net-tools       1.60-17ubuntu1
netbase       4.25ubuntu2
netcat       1.10-32
network-manager       0.6.3-2ubuntu6
network-manager-gnome       0.6.3-2ubuntu6
notification-daemon       0.3.5-0ubuntu7
ntfs-3g       1.0-1
ntfs-config       0.5.5-1
ntfsprogs       1.13.1-6~toro
ntpdate       4.2.0a+stable-9ubuntu2
nvidia-kernel-common       20051028+1ubuntu7
oclock       1.0.1-0ubuntu1
odbcinst1debian1       2.2.11-13
oem-config       1.8
oem-config-gtk       1.8
onboard       0.85
openct       0.6.8-1ubuntu1
openoffice.org       2.3.0-1ubuntu5~toro
openoffice.org-base       2.3.0-1ubuntu5~toro
openoffice.org-calc       2.3.0-1ubuntu5~toro
openoffice.org-common       2.3.0-1ubuntu5~toro
openoffice.org-core       2.3.0-1ubuntu5~toro
openoffice.org-draw       2.3.0-1ubuntu5~toro
openoffice.org-evolution       2.3.0-1ubuntu5~toro
openoffice.org-gnome       2.3.0-1ubuntu5~toro
openoffice.org-gtk       2.3.0-1ubuntu5~toro
openoffice.org-help-es       2.3.0-1ubuntu2
openoffice.org-hyphenation-de       2.0.3-2ubuntu1
openoffice.org-impress       2.3.0-1ubuntu5~toro
openoffice.org-java-common       2.3.0-1ubuntu5~toro
openoffice.org-l10n-common       2.3.0-1ubuntu2
openoffice.org-l10n-es       2.3.0-1ubuntu2
openoffice.org-math       2.3.0-1ubuntu5~toro
openoffice.org-style-human       2.3.0-1ubuntu5~toro
openoffice.org-writer       2.3.0-1ubuntu5~toro
opensc       0.11.1-1
opensc-ceres       2.0.2guada1
opensc-dnie       1.2.1-4-guada4
openssh-client       4.3p2-5ubuntu1.2
openssh-server       4.3p2-5ubuntu1.2
openssl       0.9.8b-2ubuntu2.2
os-prober       1.14
outdoors-theme       0.1-0ubuntu1
parted       1.7.1-2.1ubuntu3
passwd       4.0.16-2ubuntu4
patch       2.5.9-4
pciutils       2.2.1-2ubuntu2
pcmciautils       014-1ubuntu2
pcsc-tools       1.4.5-1
pcscd       1.3.1-2
perl       5.8.8-6ubuntu0.1
perl-base       5.8.8-6ubuntu0.1
perl-modules       5.8.8-6ubuntu0.1
pinentry-gtk2       0.7.2-3
pkg-config       0.20-1
pmount       0.9.13-1givre4
pnm2ppa       1.12-14ubuntu1
poppler-utils       0.5.4-0ubuntu4.3
popularity-contest       1.33ubuntu2.3
powermanagement-interface       0.3.11
powermgmt-base       1.24
powernowd       0.97-1ubuntu6
ppp       2.4.4rel-1ubuntu1
pppconfig       2.3.12ubuntu1
pppoe       3.8-1
pppoeconf       1.10ubuntu3
procps       3.2.7-2ubuntu3
psmisc       22.2-1
python       2.4.3-11ubuntu3
python-4suite-xml       1.0~rc4cvs20061012-0ubuntu2
python-apport-utils       0.28
python-apt       0.6.19ubuntu9.1
python-at-spi       0.5.5-0ubuntu1
python-bluez       0.9.1-1
python-cairo       1.2.0-1build1
python-central       0.5.6ubuntu2
python-chm       0.8.3-1
python-crypto       2.0.1+dfsg1-1.2build1
python-dbus       0.71-2ubuntu1
python-gconf       2.16.0-0ubuntu6
python-gdbm       2.4.3-4ubuntu1
python-glade2       2.10.3-0ubuntu3
python-gmenu       2.16.1-0ubuntu1
python-gnome2       2.16.0-0ubuntu6
python-gnome2-desktop       2.16.0-0ubuntu2
python-gnome2-extras       2.14.2-0ubuntu6
python-gnomecanvas       2.16.0-0ubuntu6
python-gnupginterface       0.3.2-9
python-gobject       2.12.2-0ubuntu1
python-gst0.10       0.10.5-5ubuntu1
python-gtk2       2.10.3-0ubuntu3
python-gtkhtml2       2.14.2-0ubuntu6
python-imaging       1.1.5-10ubuntu1
python-launchpad-integration       0.1.4.3
python-libxml2       2.6.26.dfsg-2ubuntu4.1
python-minimal       2.4.3-11ubuntu3
python-notify       0.1.0-1build1
python-numeric       24.2-5build1
python-orca-brlapi       2.21.0-0~toro
python-pexpect       2.1-1
python-problem-report       0.28
python-pyorbit       2.14.1-2build1
python-pysqlite2       2.3.2-1build1
python-serial       2.2-3
python-support       0.5.3ubuntu1
python-syck       0.55-3.3build1
python-twisted       2.4.0-2
python-twisted-bin       2.4.0-2
python-twisted-conch       0.7.0-1
python-twisted-core       2.4.0-2
python-twisted-lore       0.2.0-1
python-twisted-mail       0.3.0-1
python-twisted-names       0.3.0-1
python-twisted-news       0.2.0-1
python-twisted-runner       0.2.0-1build1
python-twisted-web       0.6.0-1
python-twisted-words       0.4.0-1
python-uno       2.3.0-1ubuntu5~toro
python-virtkey       0.41ubuntu1
python-visual       3.2.1-4
python-vte       0.14.1-0ubuntu1
python-xdg       0.15-1.1ubuntu1
python-xml       0.8.4-5build2
python-zopeinterface       3.2.2-0ubuntu1
python2.4       2.4.4~c1-0ubuntu1.1
python2.4-minimal       2.4.4~c1-0ubuntu1.1
radeontool       1.5-3
rdesktop       1.5.0-1build1~edgy1
readahead       0.20050517.0220-0ubuntu7
readline-common       5.1-7build1
reiserfsprogs       3.6.19-3ubuntu1
resilience-theme       0.1-0ubuntu1
rhythmbox       0.9.6-0ubuntu4
rsync       2.6.8-2ubuntu3.1
samba       3.0.22-1ubuntu4.5
samba-common       3.0.22-1ubuntu4.5
screen       4.0.2-4.1ubuntu5.6.10
screensaver-default-images       0.2-1
scrollkeeper       0.3.14-11ubuntu6
sed       4.1.5-1
serpentine       0.6.91-0ubuntu4
sessreg       1.0.0-0ubuntu2
sgml-base       1.26
sgml-data       2.0.3
shared-mime-info       0.18-0ubuntu1
silicon-theme       0.1-0ubuntu1
slocate       3.1-1ubuntu0.1
smartdimmer       0.1-2
smbclient       3.0.22-1ubuntu4.5
smbfs       3.0.22-1ubuntu4.5
smproxy       1.0.1-0ubuntu1
sound-juicer       2.16.1-0ubuntu1
soundtracker       0.6.8-1
sox       12.17.9-1
speedtouch       1.3.1-3
sqlite       2.8.17-1build2guada1
ssh       4.3p2-5ubuntu1.2
ssh-askpass-gnome       4.3p2-5ubuntu1.2
ssl-cert       1.0.13
startup-tasks       0.2.7-7.2
streamtuner       0.99.99-9ubuntu1
sudo       1.6.8p12-4ubuntu5
sun-java6-bin       6-06-0ubuntu1guada1
sun-java6-jre       6-06-0ubuntu1guada1
sun-java6-plugin       6-06-0ubuntu1guada1
synaptic       0.57.11ubuntu12.1
synce-dccm       0.9.1-3
synce-gnomevfs       0.9.0-1
synce-kde       0.9.1-1ubuntu1
synce-multisync-plugin       0.9.0-4
synce-serial       0.9.1-3
synce-software-manager       0.9.0-1
synce-trayicon       0.9.0-1
sysklogd       1.4.1-18ubuntu6
system-services       0.2.7-7.2
system-tools-backends       1.9.7-0ubuntu5
sysv-rc       2.86.ds1-14.1ubuntu16
sysvutils       2.86.ds1-14.1ubuntu16
tangerine-icon-theme       0.14-0ubuntu1
tango-icon-theme       0.7.2+cvs06.07.31-0ubuntu3
tango-icon-theme-common       0.5-0ubuntu1
tar       1.15.91-2ubuntu0.4
tasksel       2.50ubuntu7guada1
tasksel-data       2.50ubuntu7guada1
tcl8.4       8.4.12-1.1
tcltls       1.5.0-3
tcpd       7.6.dbs-9
telnet       0.17-32
thunderbird-locale-es-ar       1.5.0.2ubuntu1-3
thunderbird-locale-es-es       1.5.0.2ubuntu1-3
time       1.7-21
tk8.4       8.4.12-1ubuntu0.1
tomboy       0.4.1-0ubuntu3.1
toshset       1.71-1.1
totem-mozilla       2.16.2-0ubuntu3
totem-xine       2.16.2-0ubuntu3
tsclient       0.148-1ubuntu4
ttf-bitstream-vera       1.10-6
ttf-dejavu       2.7-2
ttf-freefont       20060501cvs-6
ttf-opensymbol       2.3.0-1ubuntu5~toro
tvtime       1.0.1-2.2ubuntu1
tzdata       2008a-0ubuntu0.6.10
ubiquity       1.2.7guada1
ubiquity-casper       1.78
ubiquity-casper-guada       0.9
ubiquity-frontend-gtk       1.2.7guada1
ubiquity-guadalinex-lang       1.2.7guada1
ubiquity-ubuntu-artwork       1.2.7guada1
ubuntu-artwork       31
ubuntu-sounds       0.5
ucf       2.0012
udev       093-0ubuntu18.0edgy2
unattended-upgrades       0.1ubuntu6
unixodbc       2.2.11-13
unzip       5.52-8ubuntu1.1
update-manager       0.45.2guada1
update-notifier       0.43.4
upstart       0.2.7-7.2
upstart-compat-sysv       0.2.7-7.2
upstart-logd       0.2.7-7.2
usbutils       0.72-4ubuntu2
user-setup       1.2ubuntu4
usplash       0.4-33
usplash-theme-guadalinex       0.2
util-linux       2.12r-11ubuntu2.1
util-linux-locales       2.12r-11ubuntu2.1
vbetool       0.6-1.1
vcdimager       0.7.23-3
viewres       1.0.1-0ubuntu1
vim-common       7.0-164+1ubuntu6~edgy1
vim-tiny       7.0-164+1ubuntu6~edgy1
vino       2.16.0-0ubuntu2.4
vnc-common       3.3.7-12ubuntu1
vodafone-mobile-connect-card-driver-for-linux       1.0.1
volumeid       093-0ubuntu18.0edgy2
w3m       0.5.1-4ubuntu2.6.10
watermain       1.0-3guada4
wget       1.10.2-2ubuntu1
whiptail       0.52.2-5.1ubuntu1
whois       4.7.14
wireless-tools       28-1ubuntu2
wpasupplicant       0.5.4-5
wspanish       1.0.19
wvdial       1.56-1ubuntu1
x-ttcidfont-conf       24ubuntu1
x11-common       7.2-5ubuntu13~toro
x11perf       1.4.1-0ubuntu1
xapi       1.8-1
xauth       1.0.1-0ubuntu1
xbase-clients       7.2-5ubuntu13~toro
xbiff       1.0.1-0ubuntu1
xbitmaps       1.0.1-0ubuntu2
xcalc       1.0.1-0ubuntu1
xchat       2.8.0-0ubuntu4~edgy1
xchat-common       2.8.0-0ubuntu4~edgy1
xclipboard       1.0.1-0ubuntu1
xclock       1.0.1-0ubuntu1
xconsole       1.0.1-0ubuntu1
xcursor-themes       1.0.1-4build1
xcursorgen       1.0.1-0ubuntu1
xditview       1.0.1-0ubuntu1
xdpyinfo       1.0.1-0ubuntu1
xdriinfo       1.0.1-0ubuntu1
xev       1.0.2-0ubuntu1
xeyes       1.0.1-0ubuntu1
xf86dga       1.0.1-0ubuntu1
xfd       1.0.1-0ubuntu1
xfonts-100dpi       1.0.0-2ubuntu1
xfonts-75dpi       1.0.0-2ubuntu1
xfonts-base       1.0.0-3ubuntu1
xfonts-encodings       1.0.0-5.1
xfonts-scalable       1.0.0-4ubuntu1
xfonts-utils       1.0.0-6ubuntu3
xfontsel       1.0.1-0ubuntu1
xfsprogs       2.8.10-1
xgamma       1.0.1-0ubuntu1
xgc       1.0.1-0ubuntu1
xhost       1.0.1-0ubuntu1
xinit       1.0.2-0ubuntu3
xkb-data       0.9-4ubuntu3~toro
xkbutils       1.0.2-0ubuntu1
xkeyboard-config       0.9-4ubuntu3~toro
xkill       1.0.1-0ubuntu1
xload       1.0.1-0ubuntu1
xlogo       1.0.1-0ubuntu1
xlsatoms       1.0.1-0ubuntu1
xlsclients       1.0.1-0ubuntu1
xlsfonts       1.0.1-0ubuntu1
xmag       1.0.1-0ubuntu1
xman       1.0.1-0ubuntu2
xmessage       1.0.1-0ubuntu1
xml-core       0.09-0.1
xmodmap       1.0.1-0ubuntu1
xmore       1.0.1-0ubuntu1
xorg       7.2-5ubuntu13~toro
xpmutils       3.5.5-1
xprop       1.0.2-0ubuntu1
xrandr       1.0.2-0ubuntu1
xrdb       1.0.2-0ubuntu2
xrefresh       1.0.2-0ubuntu1
xresprobe       0.4.24ubuntu8~toro
xrgb       1.0.0-0ubuntu2
xsane       0.99+0.991-1ubuntu2
xsane-common       0.99+0.991-1ubuntu2
xscreensaver-data       4.24-4ubuntu2.1
xserver-xorg       7.2-5ubuntu13~toro
xserver-xorg-core       1.3.0.0.dfsg-12ubuntu8~toro
xserver-xorg-input-all       7.2-5ubuntu13~toro
xserver-xorg-input-elographics       1.1.0-1~toro
xserver-xorg-input-evdev       1.1.5-3~toro
xserver-xorg-input-kbd       1.2.0-1+1.2.1ubuntu1~toro
xserver-xorg-input-mouse       1.2.1-1~toro
xserver-xorg-input-synaptics       0.14.6-0ubuntu10~toro
xserver-xorg-input-wacom       0.7.7.7-0ubuntu2~toro
xserver-xorg-video-all       7.2-5ubuntu13~toro
xserver-xorg-video-amd       2.7.7.0-1~toro
xserver-xorg-video-apm       1.1.1-7~toro
xserver-xorg-video-ark       0.6.0-6~toro
xserver-xorg-video-ati       6.7.195-1ubuntu2~toro
xserver-xorg-video-chips       1.1.1-4ubuntu1~toro
xserver-xorg-video-cirrus       1.1.0-3ubuntu1~toro
xserver-xorg-video-cyrix       1.1.0-4ubuntu1~toro
xserver-xorg-video-dummy       0.2.0-3ubuntu1~toro
xserver-xorg-video-fbdev       0.3.1-1ubuntu1~toro
xserver-xorg-video-glint       1.1.1-6~toro
xserver-xorg-video-i128       1.2.1-2~toro
xserver-xorg-video-i740       1.1.0-3ubuntu1~toro
xserver-xorg-video-i810       1.7.4-0ubuntu5~toro
xserver-xorg-video-imstt       1.1.0-3ubuntu1~toro
xserver-xorg-video-intel       2.1.1-0ubuntu9~toro
xserver-xorg-video-mga       1.4.6.1.dfsg.1-3~toro
xserver-xorg-video-neomagic       1.1.1-5ubuntu1~toro
xserver-xorg-video-newport       0.2.1-2ubuntu1~toro
xserver-xorg-video-nsc       2.8.2-2~toro
xserver-xorg-video-nv       2.1.5-1ubuntu1~toro
xserver-xorg-video-psb       0.2.1-1ubuntu3~toro
xserver-xorg-video-rendition       4.1.3.dfsg.1-2~toro
xserver-xorg-video-s3       0.5.0-2~toro
xserver-xorg-video-s3virge       1.9.1-3ubuntu1~toro
xserver-xorg-video-savage       2.1.2-6ubuntu1~toro
xserver-xorg-video-siliconmotion       1.5.1-1~toro
xserver-xorg-video-sis       0.9.3-2ubuntu1~toro
xserver-xorg-video-sisusb       0.8.1-3ubuntu1~toro
xserver-xorg-video-tdfx       1.3.0-1ubuntu1~toro
xserver-xorg-video-tga       1.1.0-3ubuntu2~toro
xserver-xorg-video-trident       1.2.3-1ubuntu1~toro
xserver-xorg-video-tseng       1.1.1-1~toro
xserver-xorg-video-v4l       0.1.1-0ubuntu2~toro
xserver-xorg-video-vesa       1.3.0-1ubuntu5~toro
xserver-xorg-video-vga       4.1.0-3ubuntu1~toro
xserver-xorg-video-via       0.2.2-2~toro
xserver-xorg-video-vmware       10.15.0-0ubuntu1~toro
xserver-xorg-video-voodoo       1.1.1-2~toro
xset       1.0.2-0ubuntu1
xsetmode       1.0.0-0ubuntu1
xsetpointer       1.0.0-0ubuntu1
xsetroot       1.0.1-0ubuntu1
xsltproc       1.1.17-2build1
xsm       1.0.1-0ubuntu1
xstdcmap       1.0.1-0ubuntu1
xterm       216-0ubuntu1
xtrap       1.0.2-0ubuntu1
xutils       7.2-5ubuntu13~toro
xutils-dev       1.0.2-3ubuntu3
xvidtune       1.0.1-0ubuntu1
xvinfo       1.0.1-0ubuntu1
xvncviewer       3.3.7-12ubuntu1
xwd       1.0.1-0ubuntu1
xwininfo       1.0.1-0ubuntu1
xwud       1.0.1-0ubuntu1
yelp       2.16.1-0ubuntu3
zenity       2.16.1-0ubuntu1
zip       2.32-1
zlib1g       1.2.3-13ubuntu2
```

**Gv5(live)**
```
usuario@guadalinex:~$ sudo dpkg -l|awk '/ii/{print $2 "     "$3}'
accessibility-profiles     0.2-3
acl     2.2.45-1
acpi     0.09-3ubuntu1
acpi-support     0.109
acpid     1.0.4-5ubuntu9
adduser     3.105ubuntu1
alacarte     0.11.5-0ubuntu1
alsa-base     1.0.16-0ubuntu4
alsa-utils     1.0.15-3ubuntu2
amigu     0.6.3-4
amsn     0.97+final-0ubuntu5.1
amule     2.2.0~svn20080218-0ubuntu4
amule-common     2.2.0~svn20080218-0ubuntu4
amule-utils     2.2.0~svn20080218-0ubuntu4
anacron     2.3-13ubuntu2.1
apmd     3.2.2-8.1ubuntu1
app-install-data     0.5.10.3
apt     0.7.9ubuntu17
apt-utils     0.7.9ubuntu17
aptitude     0.4.9-2ubuntu5
apturl     0.2.2ubuntu1
aspell     0.60.5-1ubuntu2
aspell-es     1.9-13
at     3.1.10ubuntu4
at-spi     1.22.1-0ubuntu1
audacity     1.3.4-1.1ubuntu1
avahi-daemon     0.6.22-2ubuntu4
base-files     4.0.1ubuntu5.8.04.2
base-passwd     3.5.16
bash     3.2-0ubuntu18
bash-completion     20060301-3ubuntu3
bc     1.06.94-3ubuntu1
belocs-locales-bin     2.4-2.2ubuntu7
bind9-host     1:9.4.2-10ubuntu0.1
binutils     2.18.1~cvs20080103-0ubuntu1
binutils-static     2.18.1~cvs20080103-0ubuntu1
bluetooth     3.36-1ubuntu1guada1
bluez-gnome     0.25-0ubuntu1
bluez-pcmcia-support     3.36-1ubuntu1guada1
bluez-utils     3.36-1ubuntu1guada1
brasero     0.7.1-3ubuntu1
brltty     3.9-6ubuntu1
brltty-x11     3.9-6ubuntu1
bsdmainutils     6.1.10ubuntu2
bsdutils     1:2.13.1-5ubuntu2
bsh     2.0b4-7ubuntu1
bug-buddy     2.22.0+dfsg-2
busybox-initramfs     1:1.1.3-5ubuntu12
byzanz     0.1.1-3
bzip2     1.0.4-2ubuntu4
capplets-data     1:2.22.1-0ubuntu4.1
casper     1.132ubuntu0.2
casper-guada     1.3.2
cdparanoia     3.10+debian~pre0-6
cdrdao     1:1.2.2-8ubuntu3
cheese     2.22.3-0ubuntu1
compiz     1:0.7.4-0ubuntu7
compiz-core     1:0.7.4-0ubuntu7
compiz-fusion-plugins-extra     0.7.4-0ubuntu1
compiz-fusion-plugins-main     0.7.4-0ubuntu5
compiz-gnome     1:0.7.4-0ubuntu7
compiz-plugins     1:0.7.4-0ubuntu7
compizconfig-backend-gconf     0.7.4-0ubuntu1
console-setup     1.21ubuntu8
console-terminus     4.20-6
console-tools     1:0.2.3dbs-65ubuntu7
consolekit     0.2.3-3ubuntu5
contact-lookup-applet     0.16-1
coreutils     6.10-3ubuntu2
cpio     2.9-6ubuntu1
cpp     4:4.2.3-1ubuntu6
cpp-4.2     4.2.3-2ubuntu7
cron     3.0pl1-100ubuntu2
cupsddk     1.2.0-0ubuntu1
cupsddk-drivers     1.2.0-0ubuntu1
cupsys     1.3.7-1ubuntu3
cupsys-bsd     1.3.7-1ubuntu3
cupsys-client     1.3.7-1ubuntu3
cupsys-common     1.3.7-1ubuntu3
cupsys-driver-gutenprint     5.0.2-2ubuntu1
dash     0.5.4-8ubuntu1
dasher     4.7.0-0ubuntu2
dasher-data     4.7.0-0ubuntu2
dbus     1.1.20-1ubuntu2
dbus-x11     1.1.20-1ubuntu2
dcraw     8.80-1
debconf     1.5.20
debconf-i18n     1.5.20
debianutils     2.28.2-0ubuntu1
defoma     0.11.10-0.2
desktop-file-utils     0.15-1ubuntu4
dhcdbd     3.0-1ubuntu1
dhcp3-client     3.0.6.dfsg-1ubuntu9
dhcp3-common     3.0.6.dfsg-1ubuntu9
dictionaries-common     0.90.0ubuntu2
diff     2.8.1-12ubuntu1
discover1     1.7.22ubuntu1
discover1-data     2.2008.01.12ubuntu1
displayconfig-gtk     0.3.10
dmidecode     2.9-1ubuntu1
dmsetup     2:1.02.20-2ubuntu2
dmz-cursor-theme     0.4.1
dnsutils     1:9.4.2-10ubuntu0.1
doc-base     0.8.7
docbook-xml     4.5-5
dosfstools     2.11-2.3ubuntu1
dpkg     1.14.16.6ubuntu4
dumphive     0.0.3-1
dvd+rw-tools     7.0-9ubuntu1
e2fslibs     1.40.8-2ubuntu2
e2fsprogs     1.40.8-2ubuntu2
eciadsl     0.11-3.1
ed     0.7-1ubuntu1
eject     2.1.5-6
ekiga     2.0.12-0ubuntu2
eog     2.22.3-0ubuntu2
esound-common     0.2.38-0ubuntu9
espeak-data     1.36-0ubuntu1
ethtool     6-0
evince     2.22.2-0ubuntu1
evolution     2.22.3.1-0ubuntu1
evolution-common     2.22.3.1-0ubuntu1
evolution-data-server     2.22.3-0ubuntu2
evolution-data-server-common     2.22.3-0ubuntu2
evolution-exchange     2.22.3-0ubuntu2
evolution-plugins     2.22.3.1-0ubuntu1
extras-installer     0.0.2
fast-user-switch-applet     2.22.0-0ubuntu2
festival     1.96~beta-7ubuntu1
festvox-palpc16k     1.0.0
festvox-sflpc16k     1.0.0
file     4.21-3ubuntu1
file-roller     2.22.3-0ubuntu1
findutils     4.2.32-1ubuntu2
finger     0.17-11
firefox     3.0.1+build1+nobinonly-0ubuntu0.8.04.3
firefox-3.0     3.0.1+build1+nobinonly-0ubuntu0.8.04.3
firefox-3.0-gnome-support     3.0.1+build1+nobinonly-0ubuntu0.8.04.3
firefox-gnome-support     3.0.1+build1+nobinonly-0ubuntu0.8.04.3
firestarter     1.0.3-6ubuntu3
fontconfig     2.5.0-2ubuntu3
fontconfig-config     2.5.0-2ubuntu3
foomatic-db     20080211-0ubuntu1
foomatic-db-engine     3.0.2-20070719-0ubuntu4
foomatic-db-hpijs     20070813-0ubuntu2
foomatic-filters     3.0.2-20071204-0ubuntu2.1
fortune-mod     1:1.99.1-3ubuntu3
fortunes-min     1:1.99.1-3ubuntu3
freeglut3     2.4.0-6
ftp     0.17-16build1
fuse-utils     2.7.2-1ubuntu2
gamin     0.1.9-2ubuntu2
gcalctool     5.22.3-0ubuntu0.1
gcc     4:4.2.3-1ubuntu6
gcc-4.2     4.2.3-2ubuntu7
gcc-4.2-base     4.2.3-2ubuntu7
gconf-editor     2.22.0-0ubuntu2
gconf2     2.22.0-0ubuntu3
gconf2-common     2.22.0-0ubuntu3
gdb     6.8-1ubuntu2
gdebi     0.3.8
gdebi-core     0.3.8
gdm     2.20.7-0ubuntu1.1
gedit     2.22.3-0ubuntu1
gedit-common     2.22.3-0ubuntu1
gedit-plugin-tloleo     2.16.1-guada1
genisoimage     9:1.1.6-1ubuntu6
getatr     0.2
gettext-base     0.17-2ubuntu1
ghostscript     8.61.dfsg.1-1ubuntu3
gksu     2.0.0-5ubuntu3
gnochm     0.9.9-0ubuntu3
gnome-about     1:2.22.3-0ubuntu1
gnome-accessibility-themes     2.22.0-0ubuntu1
gnome-accessibility-themes-extras     2.22.0-0ubuntu1
gnome-app-install     0.5.2.8-0ubuntu1
gnome-applets     2.22.2-0ubuntu2
gnome-applets-data     2.22.2-0ubuntu2
gnome-cards-data     1:2.22.3-0ubuntu2
gnome-control-center     1:2.22.1-0ubuntu4.1
gnome-desktop-data     1:2.22.3-0ubuntu1
gnome-doc-utils     0.12.2-1ubuntu1
gnome-games     1:2.22.3-0ubuntu2
gnome-games-data     1:2.22.3-0ubuntu2
gnome-icon-theme     2.22.0-1ubuntu2
gnome-keyring     2.22.2-0ubuntu1
gnome-media     2.22.0-0ubuntu3
gnome-media-common     2.22.0-0ubuntu3
gnome-menus     2.22.2-0ubuntu1
gnome-mime-data     2.18.0-1
gnome-mount     0.8~svn20080225-0ubuntu4
gnome-netstatus-applet     2.12.1-1ubuntu1
gnome-nettool     2.22.0-0ubuntu2
gnome-orca     2.22.1-0ubuntu1
gnome-panel     1:2.22.2-0ubuntu1.1
gnome-panel-data     1:2.22.2-0ubuntu1.1
gnome-pilot     2.0.15-2ubuntu3
gnome-pilot-conduits     2.0.15-1ubuntu2
gnome-power-manager     2.22.1-1ubuntu4
gnome-screensaver     2.22.2-0ubuntu1
gnome-session     2.22.1.1-0ubuntu2
gnome-settings-daemon     2.22.1-0ubuntu2
gnome-spell     1.0.7-1ubuntu2
gnome-system-monitor     2.22.3-0ubuntu2guada1
gnome-system-tools     2.22.0-0ubuntu10
gnome-terminal     2.22.1-0ubuntu2
gnome-terminal-data     2.22.1-0ubuntu2
gnome-themes     2.22.0-0ubuntu1
gnome-user-guide     2.22.0+svn20080407ubuntu1
gnome-utils     2.20.0.1-1ubuntu5
gnome-volume-manager     2.22.1-1ubuntu7
gnupg     1.4.6-2ubuntu5
gok     1.3.7-0ubuntu1
gpaint     0.3.3-1
gparted     0.3.5-1ubuntu3
gpgv     1.4.6-2ubuntu5
grep     2.5.3~dfsg-3
grepmap     1.1.0-1
groff-base     1.18.1.1-16
gru     0.1
grub     0.97-29ubuntu21guada1
grubaker     0.1.2
gsfonts     1:8.11+urwcyr1.0.7~pre43-1
gstreamer0.10-alsa     0.10.18-3
gstreamer0.10-ffmpeg     0.10.3-6
gstreamer0.10-gnomevfs     0.10.18-3
gstreamer0.10-plugins-bad     0.10.6-5
gstreamer0.10-plugins-bad-multiverse     0.10.6-1
gstreamer0.10-plugins-base     0.10.18-3
gstreamer0.10-plugins-base-apps     0.10.18-3
gstreamer0.10-plugins-good     0.10.7-3ubuntu0.1
gstreamer0.10-plugins-ugly     0.10.7-3ubuntu1
gstreamer0.10-plugins-ugly-multiverse     0.10.7-1
gstreamer0.10-pulseaudio     0.9.7-2
gstreamer0.10-tools     0.10.18-4ubuntu1
gstreamer0.10-x     0.10.18-3
gthumb     3:2.10.8-0ubuntu1
gtk2-engines     1:2.14.3-0ubuntu2
gtk2-engines-murrine     0.53.1-1ubuntu2
gtk2-engines-pixbuf     2.12.9-3ubuntu4
gtk2-engines-ubuntulooks     0.9.12-12
gtkhtml3.14     3.18.3-0ubuntu2
guada-ubiquity     0.9-1guada3
guadafox     0.2-3
guadalinex-about     v5r727
guadalinex-artwork     v5r727
guadalinex-asistente-usb     0.2guada1
guadalinex-desktop     v5r727
guadalinex-desktop-conf     v5r727
guadalinex-eadmin     v5-0.6
guadalinex-example-content     v5r727
guadalinex-keyring     2008.03.25guada1
guadalinex-minimal     v5r727
guadalinex-minimal-conf     v5r727
guadalinex-standard     v5r727
guadalinex-supplement-installer     0.3.2
guadalinex-user-manual     v5r727
gucharmap     1:2.22.1-0ubuntu2
guidance-backends     0.8.0svn20080103-0ubuntu16.1
guile-1.6-libs     1.6.8-6ubuntu1
gvfs     0.2.5-0ubuntu2
gvfs-backends     0.2.5-0ubuntu2
gwget     0.99-2ubuntu1
gzip     1.3.12-3.2
hal     0.5.11~rc2-1ubuntu8.2
hal-info     20080508+git20080601-0ubuntu0.8.04
hdparm     8.6-1ubuntu1
hermeshardware     0.4.11
hermeshardware-actors     0.4.11
hermeshardware-guada     0.4.11
hicolor-icon-theme     0.10-1ubuntu1
hostname     2.94
hotkey-setup     0.1-21ubuntu0~ppa1guada1
hpijs     2.8.2+2.8.2-0ubuntu8
hplip     2.8.2-0ubuntu8
hplip-data     2.8.2-0ubuntu8
human-icon-theme     0.28
human-theme     0.18
ifupdown     0.6.8ubuntu8
imagemagick     7:6.3.7.9.dfsg1-2ubuntu1
info     4.11.dfsg.1-4
informe-diagnostico     1.4
initramfs-tools     0.85eubuntu39.2
initscripts     2.86.ds1-14.1ubuntu45
inputattach     1.23-0ubuntu2
iproute     20071016-2ubuntu2
iptables     1.3.8.0debian1-1ubuntu2
iputils-arping     3:20071127-1
iputils-ping     3:20071127-1
iputils-tracepath     3:20071127-1
iso-codes     1.7-1ubuntu1
java-common     0.28ubuntu3
jfsutils     1.1.11-1build1
jockey-common     0.3.3-0ubuntu8
jockey-gtk     0.3.3-0ubuntu8
klibc-utils     1.5.7-4ubuntu4
klogd     1.5-1ubuntu1
language-pack-es     1:8.04+20080708
language-pack-es-base     1:8.04+20080527.2
language-pack-gnome-es     1:8.04+20080708
language-pack-gnome-es-base     1:8.04+20080527
laptop-detect     0.13.2ubuntu1
laptop-mode-tools     1.35-1ubuntu1
less     418-1
lftp     3.6.1-1
liba52-0.7.4     0.7.4-11ubuntu1
libaa1     1.4p5-33ubuntu1
libacl1     2.2.45-1
libalut0     1.1.0-1
libao2     0.8.8-3
libapm1     3.2.2-8.1ubuntu1
libarchive1     2.2.4-1ubuntu1
libart-2.0-2     2.3.20-1
libasound2     1.0.15-3ubuntu4
libaspell15     0.60.5-1ubuntu2
libatk1.0-0     1.22.0-0ubuntu1
libatm1     2.4.1-17.1build1
libatspi1.0-0     1.22.1-0ubuntu1
libattr1     1:2.4.39-1
libaudiofile0     0.2.6-7ubuntu1
libavahi-client3     0.6.22-2ubuntu4
libavahi-common-data     0.6.22-2ubuntu4
libavahi-common3     0.6.22-2ubuntu4
libavahi-compat-libdnssd1     0.6.22-2ubuntu4
libavahi-core5     0.6.22-2ubuntu4
libavahi-glib1     0.6.22-2ubuntu4
libavc1394-0     0.5.3-1build1
libavcodec1d     3:0.cvs20070307-5ubuntu7.1
libavformat1d     3:0.cvs20070307-5ubuntu7.1
libavutil1d     3:0.cvs20070307-5ubuntu7.1
libbeagle1     0.3.0-2ubuntu1
libbind9-30     1:9.4.2-10ubuntu0.1
libblkid1     1.40.8-2ubuntu2
libbluetooth2     3.36-1guada1
libbonobo2-0     2.22.0-0ubuntu1
libbonobo2-common     2.22.0-0ubuntu1
libbonoboui2-0     2.21.90-1
libbonoboui2-common     2.21.90-1
libbrlapi0.5     3.9-6ubuntu1
libbz2-1.0     1.0.4-2ubuntu4
libc6     2.7-10ubuntu3
libc6-dev     2.7-10ubuntu3
libc6-i686     2.7-10ubuntu3
libcaca0     0.99.beta13b-4
libcairo-perl     1.043-1
libcairo2     1.6.0-0ubuntu2
libcairomm-1.0-1     1.4.2-1
libcamel1.2-11     2.22.3-0ubuntu2
libcap1     1:1.10-14build1
libccid     1.3.1-1
libcdaudio1     0.99.12p2-3
libcdio-cdda0     0.78.2+dfsg1-2ubuntu1
libcdio-paranoia0     0.78.2+dfsg1-2ubuntu1
libcdio7     0.78.2+dfsg1-2ubuntu1
libcdparanoia0     3.10+debian~pre0-6
libchm1     2:0.39-6
libchromexvmc1     1:0.2.901-0ubuntu4
libchromexvmcpro1     1:0.2.901-0ubuntu4
libck-connector0     0.2.3-3ubuntu5
libcomerr2     1.40.8-2ubuntu2
libcompizconfig0     0.7.4-0ubuntu1
libconsole     1:0.2.3dbs-65ubuntu7
libcroco3     0.6.1-1build2
libcrypto++7     5.5.2-1
libcucul0     0.99.beta13b-4
libcupsimage2     1.3.7-1ubuntu3
libcupsys2     1.3.7-1ubuntu3
libcurl3     7.18.0-1ubuntu2
libcurl3-gnutls     7.18.0-1ubuntu2
libcwidget3     0.5.8-1ubuntu1
libdaemon0     0.12-0.1
libdatrie0     0.1.2-2
libdb4.6     4.6.21-6ubuntu1
libdbus-1-3     1.1.20-1ubuntu2
libdbus-glib-1-2     0.74-2
libdc1394-13     1.1.0-5ubuntu1
libdebconfclient0     0.125
libdebian-installer4     0.54
libdecoration0     1:0.7.4-0ubuntu7
libdevmapper1.02.1     2:1.02.20-2ubuntu2
libdirectfb-1.0-0     1.0.1-7ubuntu3
libdiscover1     1.7.22ubuntu1
libdjvulibre15     3.5.20-2
libdmx1     1:1.0.2-2build1
libdns35     1:9.4.2-10ubuntu0.1
libdrm2     2.3.0-4ubuntu1
libdv4     1.0.0-1ubuntu1
libdvbpsi4     0.1.5-3
libdvdcss2     1.2.10-0.2medibuntu1
libdvdnav4     0.1.10-0.2
libdvdread3     0.9.7-8ubuntu1
libebml0     0.7.7-3.1
libebook1.2-9     2.22.3-0ubuntu2
libecal1.2-7     2.22.3-0ubuntu2
libedata-book1.2-2     2.22.3-0ubuntu2
libedata-cal1.2-6     2.22.3-0ubuntu2
libedataserver1.2-9     2.22.3-0ubuntu2
libedataserverui1.2-8     2.22.3-0ubuntu2
libedit2     2.9.cvs.20050518-4
libeel2-2     2.22.2-0ubuntu1
libeel2-data     2.22.2-0ubuntu1
libegroupwise1.2-13     2.22.3-0ubuntu2
libelfg0     0.8.6-4
libenchant1c2a     1.3.0-5
libesd-alsa0     0.2.38-0ubuntu9
libespeak1     1.36-0ubuntu1
libestools1.2     1:1.2.96~beta-2
libexchange-storage1.2-3     2.22.3-0ubuntu2
libexempi3     1.99.9-1
libexif12     0.6.16-2.1
libexpat1     2.0.1-0ubuntu1
libfaac0     1.26-0.1ubuntu1
libfaad0     2.6.1-2
libffi4     4.2.3-2ubuntu7
libflac++6     1.2.1-1ubuntu2
libflac8     1.2.1-1ubuntu2
libfontconfig1     2.5.0-2ubuntu3
libfontenc1     1:1.0.4-2
libfreebob0     1.0.7-1
libfreetype6     2.3.5-1ubuntu4
libfribidi0     0.10.9-1
libfs6     2:1.0.0-4ubuntu2
libfuse2     2.7.2-1ubuntu2
libgadu3     1:1.7~rc2-2
libgail-common     1.22.1-0ubuntu1
libgail-gnome-module     1.20.0-1
libgail18     1.22.1-0ubuntu1
libgamin0     0.1.9-2ubuntu2
libgc1c2     1:6.8-1.1
libgcc1     1:4.2.3-2ubuntu7
libgconf2-4     2.22.0-0ubuntu3
libgcrypt11     1.2.4-2ubuntu7
libgd2-xpm     2.0.35.dfsg-3ubuntu2
libgda3-3     3.0.2-2ubuntu1
libgda3-common     3.0.2-2ubuntu1
libgdata-google1.2-1     2.22.3-0ubuntu2
libgdata1.2-1     2.22.3-0ubuntu2
libgdbm3     1.8.3-3
libgdl-1-0     0.7.11-1
libgdl-1-common     0.7.11-1
libgdl-gnome-1-0     0.7.11-1
libgeoip1     1.4.4.dfsg-1
libggz2     0.0.14-1
libggzcore9     0.0.14-2
libggzmod4     0.0.14-2
libgksu2-0     2.0.5-1ubuntu5.1
libgl1-mesa-dri     7.0.3~rc2-1ubuntu3
libgl1-mesa-glx     7.0.3~rc2-1ubuntu3
libglade2-0     1:2.6.2-1
libglew1.5     1.5.0dfsg1-3ubuntu1
libglib-perl     1:1.161-1
libglib2.0-0     2.16.4-0ubuntu2
libglibmm-2.4-1c2a     2.16.4-0ubuntu1
libglu1-mesa     7.0.3~rc2-1ubuntu3
libglut3     3.7-25
libgmyth0     0.7.debian1-1~hardy1
libgnome-desktop-2     1:2.22.3-0ubuntu1
libgnome-keyring0     2.22.2-0ubuntu1
libgnome-media0     2.22.0-0ubuntu3
libgnome-menu2     2.22.2-0ubuntu1
libgnome-pilot2     2.0.15-2ubuntu3
libgnome-speech7     1:0.4.18-0ubuntu2
libgnome-window-settings1     1:2.22.1-0ubuntu4.1
libgnome2-0     2.22.0-0ubuntu1
libgnome2-canvas-perl     1.002-1+b1ubuntu1
libgnome2-common     2.22.0-0ubuntu1
libgnome2-perl     1.040-1
libgnome2-vfs-perl     1.080-1
libgnomecanvas2-0     2.20.1.1-1
libgnomecanvas2-common     2.20.1.1-1
libgnomecups1.0-1     0.2.3-1ubuntu1
libgnomekbd-common     2.22.0-1
libgnomekbd2     2.22.0-1
libgnomekbdui2     2.22.0-1
libgnomeprint2.2-0     2.18.4-1
libgnomeprint2.2-data     2.18.4-1
libgnomeprintui2.2-0     2.18.2-1
libgnomeprintui2.2-common     2.18.2-1
libgnomeui-0     2.22.1.0-0ubuntu2
libgnomeui-common     2.22.1.0-0ubuntu2
libgnomevfs2-0     1:2.22.0-2ubuntu1
libgnomevfs2-bin     1:2.22.0-2ubuntu1
libgnomevfs2-common     1:2.22.0-2ubuntu1
libgnomevfs2-extra     1:2.22.0-2ubuntu1
libgnutls13     2.0.4-1ubuntu2.1
libgomp1     4.2.3-2ubuntu7
libgpg-error0     1.4-2ubuntu7
libgpgme11     1.1.5-2ubuntu1
libgphoto2-2     2.4.0-8ubuntu7
libgphoto2-port0     2.4.0-8ubuntu7
libgpmg1     1.19.6-25ubuntu1
libgpod-common     0.6.0-3ubuntu3
libgpod3     0.6.0-3ubuntu3
libgraphviz4     2.16-3ubuntu2
libgs8     8.61.dfsg.1-1ubuntu3
libgsf-1-114     1.14.7-2ubuntu1
libgsf-1-common     1.14.7-2ubuntu1
libgsm1     1.0.12-1
libgstreamer-plugins-base0.10-0     0.10.18-3
libgstreamer0.10-0     0.10.18-4ubuntu1
libgtk2-perl     1:1.161-1
libgtk2.0-0     2.12.9-3ubuntu4
libgtk2.0-bin     2.12.9-3ubuntu4
libgtk2.0-common     2.12.9-3ubuntu4
libgtkhtml2-0     2.11.1-1
libgtkhtml3.14-19     3.18.3-0ubuntu2
libgtkmm-2.4-1c2a     1:2.12.5-2
libgtksourceview-common     1.8.5-1
libgtksourceview1.0-0     1.8.5-1
libgtksourceview2.0-0     2.2.2-0ubuntu1
libgtksourceview2.0-common     2.2.2-0ubuntu1
libgtkspell0     2.0.10-4
libgtop2-7     2.22.0-0ubuntu1
libgtop2-common     2.22.0-0ubuntu1
libgucharmap6     1:2.22.1-0ubuntu2
libguile-ltdl-1     1.6.8-6ubuntu1
libgutenprint2     5.0.2-2ubuntu1
libgvfscommon0     0.2.5-0ubuntu2
libgweather-common     2.22.3-0ubuntu2
libgweather1     2.22.3-0ubuntu2
libhal-storage1     0.5.11~rc2-1ubuntu8.2
libhal1     0.5.11~rc2-1ubuntu8.2
libhesiod0     3.0.2-18.1
libhtml-parser-perl     3.56-1
libhtml-tagset-perl     3.10-2
libhtml-tree-perl     3.23-1
libhunspell-1.1-0     1.1.9-1
libice6     2:1.0.4-1
libicu38     3.8-6
libid3tag0     0.15.1b-10
libidl0     0.8.10-0.1
libidn11     1.1-1
libiec61883-0     1.1.0-2ubuntu2
libieee1284-3     0.2.11-3
libiptcdata0     1.0.2-2
libisc32     1:9.4.2-10ubuntu0.1
libisccc30     1:9.4.2-10ubuntu0.1
libisccfg30     1:9.4.2-10ubuntu0.1
libiso9660-5     0.78.2+dfsg1-2ubuntu1
libiw29     29-1ubuntu2
libjack0     0.109.2-1ubuntu1
libjasper1     1.900.1-3
libjaxp1.3-java     1.3.04-2
libjline-java     0.9.93-1ubuntu1
libjpeg62     6b-14
libkeyutils1     1.2-4
libklibc     1.5.7-4ubuntu4
libkpathsea4     2007.dfsg.1-2
libkrb53     1.6.dfsg.3~beta1-2ubuntu1
liblame0     3.97-0.0
liblaunchpad-integration1     0.1.19
liblcms1     1.16-7ubuntu1
libldap-2.4-2     2.4.9-0ubuntu0.8.04.1
liblircclient0     0.8.3~pre1-0ubuntu7.1
liblocale-gettext-perl     1.05-2ubuntu1
liblpint-bonobo0     0.1.19
libltdl3     1.5.26-1ubuntu1
liblwres30     1:9.4.2-10ubuntu0.1
liblzo2-2     2.02-3
libmad0     0.15.1b-2.1ubuntu1
libmagic1     4.21-3ubuntu1
libmagick10     7:6.3.7.9.dfsg1-2ubuntu1
libmatroska0     0.8.1-1
libmeanwhile1     1.0.2-3
libmetacity0     1:2.22.0-0ubuntu4
libmjpegtools0c2a     1:1.8.0-0.2ubuntu5
libmms0     0.3-6
libmodplug0c2     1:0.7-7
libmpcdec3     1.2.2-1build1
libmpeg2-4     0.4.1-1
libmtp7     0.2.6.1-2ubuntu1
libmusicbrainz4c2a     2.1.5-1ubuntu2
libmysqlclient15off     5.0.51a-3ubuntu5.1
libnautilus-burn4     2.22.1-0ubuntu1
libnautilus-extension1     1:2.22.3-0ubuntu2
libncurses5     5.6+20071124-1ubuntu2
libncursesw5     5.6+20071124-1ubuntu2
libneon27     0.27.2-1
libnet-dbus-perl     0.33.5-1
libnewt0.52     0.52.2-11.2ubuntu1
libnl1     1.1-1
libnm-glib0     0.6.6-0ubuntu5
libnm-util0     0.6.6-0ubuntu5
libnotify1     0.4.4-3build1
libnspr4-0d     4.7.1+1.9-0ubuntu0.8.04.5
libnss3-1d     3.12.0.3-0ubuntu0.8.04.4
libnss3-tools     3.12.0.3-0ubuntu0.8.04.4
libntfs-3g23     1:1.2216-1ubuntu2
libogg0     1.1.3-3ubuntu1
liboil0.3     0.3.14-3
liboobs-1-4     2.22.0-0ubuntu1
libopal-2.2     2.2.11~dfsg1-3ubuntu2
libopenal0a     1:0.0.8-7
libopencdk10     0.6.6-1ubuntu1
libopenct1     0.6.14-2
libopenexr2ldbl     1.2.2-4.4ubuntu1
libopenobex1     1.3-3ubuntu1
libopensc2     0.11.4-2ubuntu2
libopenspc0     0.3.99a-2
liborbit2     1:2.14.12-0.1
libpam-modules     0.99.7.1-5ubuntu6.1
libpam-runtime     0.99.7.1-5ubuntu6.1
libpam0g     0.99.7.1-5ubuntu6.1
libpanel-applet2-0     1:2.22.2-0ubuntu1.1
libpango1.0-0     1.20.5-0ubuntu1
libpango1.0-common     1.20.5-0ubuntu1
libpaper1     1.1.23
libparted1.7-1     1.7.1-5.1ubuntu9.1
libpcap0.8     0.9.8-2
libpcre3     7.4-1ubuntu2.1
libpcsc-perl     1.4.6-1
libpcsclite1     1.4.99-1ubuntu1
libperl5.8     5.8.8-12
libpisock9     0.12.3-4ubuntu1
libpisync1     0.12.3-4ubuntu1
libpixman-1-0     0.10.0-0ubuntu1
libpng12-0     1.2.15~beta5-3
libpolkit-dbus2     0.7-2ubuntu7
libpolkit-gnome0     0.7-2ubuntu1.1
libpolkit-grant2     0.7-2ubuntu7
libpolkit2     0.7-2ubuntu7
libpoppler-glib2     0.6.4-1ubuntu3.1
libpoppler2     0.6.4-1ubuntu3.1
libpopt0     1.10-3build1
libportaudio0     18.1-6
libpostproc1d     3:0.cvs20070307-5ubuntu7.1
libpt-1.10.10     1.10.10-1ubuntu6
libpt-1.10.10-plugins-alsa     1.10.10-1ubuntu6
libpt-1.10.10-plugins-v4l     1.10.10-1ubuntu6
libpth20     2.0.7-8
libpulse-browse0     0.9.10-1ubuntu1
libpulse0     0.9.10-1ubuntu1
libpulsecore5     0.9.10-1ubuntu1
libpurple0     1:2.4.1-1ubuntu2.1
libqthreads-12     1.6.8-6ubuntu1
libquicktime1     2:1.0.0+debian-5
librarian0     0.8.0-0ubuntu1
libraw1394-8     1.3.0-2
libreadline5     5.2-3build1
librecode0     3.6-14ubuntu1
librsvg2-2     2.22.2-2
librsvg2-common     2.22.2-2
libsamplerate0     0.1.2-5ubuntu1
libsane     1.0.19-1ubuntu3
libsasl2-2     2.1.22.dfsg1-18ubuntu2
libsasl2-modules     2.1.22.dfsg1-18ubuntu2
libscrollkeeper0     0.3.14-15ubuntu1
libsdl-image1.2     1.2.6-3
libsdl-mixer1.2     1.2.8-1ubuntu0.1
libsdl-ttf2.0-0     2.0.9-1
libsdl1.2debian     1.2.13-1ubuntu1
libsdl1.2debian-alsa     1.2.13-1ubuntu1
libselinux1     2.0.55-0ubuntu4
libsensors3     1:2.10.5-3ubuntu1
libsepol1     2.0.20-0ubuntu3
libsexy2     0.1.11-2
libsgutils1     1.24-1
libshout3     2.2.2-2
libsidplay1     1.36.59-4
libsigc++-2.0-0c2a     2.0.17-2ubuntu3
libslang2     2.1.3-2
libslp1     1.2.1-7.1
libsm6     2:1.0.3-1
libsmbclient     3.0.28a-1ubuntu4.4
libsmbios1     0.13.10-1ubuntu1.1
libsmpeg0     0.4.5+cvs20030824-2
libsnack2     2.2.10-dfsg1-5
libsndfile1     1.0.17-4
libsnmp-base     5.4.1~dfsg-4ubuntu4
libsnmp15     5.4.1~dfsg-4ubuntu4
libsoundtouch1c2     1.3.0-2.2ubuntu0.1
libsoup2.4-1     2.4.1-1
libspeex1     1.1.12-3ubuntu0.8.04.1
libsqlite0     2.8.17-4build1
libsqlite3-0     3.4.2-2
libss2     1.40.8-2ubuntu2
libssl-dev     0.9.8g-4ubuntu3.3
libssl0.9.8     0.9.8g-4ubuntu3.3
libstartup-notification0     0.9-1
libstdc++6     4.2.3-2ubuntu7
libsysfs2     2.1.0-4
libtag1c2a     1.4-8ubuntu1
libtar     1.2.11-4
libtasn1-3     1.1-1
libtext-charwidth-perl     0.04-4build1
libtext-iconv-perl     1.4-3
libtext-wrapi18n-perl     0.06-5
libthai-data     0.1.9-1
libthai0     0.1.9-1
libtheora0     1.0~beta2-2
libtiff4     3.8.2-7ubuntu3
libtotem-plparser10     2.22.3-0ubuntu2
libupnp2     1.4.3-2
liburi-perl     1.35.dfsg.1-1
libusb-0.1-4     2:0.1.12-8
libusplash0     0.5.19
libuuid1     1.40.8-2ubuntu2
libvcdinfo0     0.7.23-4ubuntu1
libvisual-0.4-0     0.4.0-2
libvlc0     0.8.6.release.e+x264svn20071224+faad2.6.1-0ubuntu3.1
libvolume-id0     117-8
libvorbis0a     1.2.0.dfsg-2
libvorbisenc2     1.2.0.dfsg-2
libvorbisfile3     1.2.0.dfsg-2
libvte-common     1:0.16.13-1ubuntu1
libvte9     1:0.16.13-1ubuntu1
libwavpack1     4.41.0-1
libwildmidi0     0.2.2-2
libwmf0.2-7     0.2.8.4-6
libwnck-common     2.22.3-0ubuntu1
libwnck22     2.22.3-0ubuntu1
libwpd8c2a     0.8.12-1ubuntu1
libwpg-0.1-1     0.1.1-1
libwps-0.1-1     0.1.1-1
libwrap0     7.6.dbs-14
libwww-perl     5.808-1
libwxbase2.6-0     2.6.3.2.2-2ubuntu4
libwxbase2.8-0     2.8.7.1-0ubuntu3
libwxgtk2.6-0     2.6.3.2.2-2ubuntu4
libwxgtk2.8-0     2.8.7.1-0ubuntu3
libx11-6     2:1.1.3-1ubuntu2
libx11-data     2:1.1.3-1ubuntu2
libx11-xcb1     2:1.1.3-1ubuntu2
libx264-57     1:0.svn20071224-0.0ubuntu1
libx86-1     0.99-1.2ubuntu4
libxalan2-java     2.7.0-5
libxau6     1:1.0.3-2
libxaw7     2:1.0.4-1
libxcb-xlib0     1.1-1ubuntu1
libxcb1     1.1-1ubuntu1
libxcomposite1     1:0.4.0-1
libxcursor1     1:1.1.9-1
libxdamage1     1:1.1.1-3
libxdmcp6     1:1.0.2-2
libxerces2-java     2.9.0-1
libxevie1     1:1.0.2-2
libxext6     2:1.0.3-2build1
libxfixes3     1:4.0.3-2
libxfont1     1:1.3.1-2
libxft2     2.1.12-2ubuntu5
libxi6     2:1.1.3-1
libxinerama1     2:1.0.2-1build1
libxkbfile1     1:1.0.4-1
libxklavier12     3.5-1
libxml-parser-perl     2.34-4.3
libxml-twig-perl     1:3.32-1
libxml2     2.6.31.dfsg-2ubuntu1
libxml2-utils     2.6.31.dfsg-2ubuntu1
libxmu6     2:1.0.4-1
libxmuu1     2:1.0.4-1
libxosd2     2.2.14-1.4
libxp6     1:1.0.0.xsf1-1build1
libxpm4     1:3.5.7-1
libxrandr2     2:1.2.2-1
libxrender1     1:0.9.4-1
libxres1     2:1.0.3-1
libxslt1.1     1.1.22-1ubuntu1.2
libxss1     1:1.1.2-1
libxt6     1:1.0.5-3
libxtrap6     2:1.0.0-4build1
libxtst6     2:1.0.3-1
libxv1     2:1.0.3-1ubuntu1
libxvidcore4     2:1.1.2-0.1ubuntu3
libxxf86dga1     2:1.0.2-1
libxxf86misc1     1:1.0.1-2
libxxf86vm1     1:1.0.1-2
libzephyr3     2.1.20070719.SNAPSHOT-1
linux-image-2.6.24-19-generic     2.6.24-19.41
linux-image-generic     2.6.24.19.21
linux-libc-dev     2.6.24-19.41
linux-restricted-modules-2.6.24-19-generic     2.6.24.13-19.45
linux-restricted-modules-common     2.6.24.13-19.45
linux-restricted-modules-generic     2.6.24.19.21
linux-sound-base     1.0.16-0ubuntu4
linux-ubuntu-modules-2.6.24-19-generic     2.6.24-19.28
localechooser-data     1.42ubuntu5
localepurge     0.5.9-0.1
locales     2.7.9-4
login     1:4.0.18.2-1ubuntu2
logrotate     3.7.1-3
lsb-base     3.2-4ubuntu1
lsb-release     3.2-4ubuntu1
lshw     02.12.01-2ubuntu1.1
lsof     4.78.dfsg.1-3
lzma     4.43-12ubuntu1
makedev     2.3.1-84ubuntu1
man-db     2.5.1-3
mawk     1.3.3-11ubuntu2
mbr     1.1.9-3ubuntu1
mdetect     0.5.2.1ubuntu4
memtest86+     1.70-3ubuntu1
mesa-utils     7.0.3~rc2-1ubuntu3
meta-guadalinex-v5     v5r727
metacity     1:2.22.0-0ubuntu4
metacity-common     1:2.22.0-0ubuntu4
mii-diag     2.11-2
mime-support     3.39-1ubuntu1
mktemp     1.5-5ubuntu2
module-init-tools     3.3-pre11-4ubuntu5
mount     2.13.1-5ubuntu2
mount-systray     0.4-1guada2
mozilla-opensc     0.11.4-2ubuntu2
mozilla-plugin-vlc     0.8.6.release.e+x264svn20071224+faad2.6.1-0ubuntu3.1
mtools     3.9.11-0ubuntu1
mysql-common     5.0.51a-3ubuntu5.1
nano     2.0.7-1ubuntu1
nautilus     1:2.22.3-0ubuntu2
nautilus-cd-burner     2.22.1-0ubuntu1
nautilus-data     1:2.22.3-0ubuntu2
nautilus-image-converter     0.3.0-0ubuntu1
nautilus-sendto     0.13.2-0ubuntu2
nautilus-share     0.7.2-0ubuntu5
ncurses-base     5.6+20071124-1ubuntu2
ncurses-bin     5.6+20071124-1ubuntu2
ndisgtk     0.8.3-1
ndiswrapper-common     1.50-1ubuntu1
ndiswrapper-utils-1.9     1.50-1ubuntu1
net-tools     1.60-19ubuntu1
netbase     4.30ubuntu1
netcat     1.10-36
netcat-traditional     1.10-36
network-manager     0.6.6-0ubuntu5
network-manager-gnome     0.6.6-0ubuntu3
notification-daemon     0.3.7-1ubuntu11.2
ntfs-3g     1:1.2216-1ubuntu2
ntpdate     1:4.2.4p4+dfsg-3ubuntu2
nvidia-kernel-common     20051028+1ubuntu8
obex-data-server     0.3.1-0ubuntu1
odbcinst1debian1     2.2.11-16build1
onboard     0.91ubuntu2
openct     0.6.14-2
openoffice.org-base-core     1:2.4.1-1ubuntu2
openoffice.org-calc     1:2.4.1-1ubuntu2
openoffice.org-common     1:2.4.1-1ubuntu2
openoffice.org-core     1:2.4.1-1ubuntu2
openoffice.org-draw     1:2.4.1-1ubuntu2
openoffice.org-filter-binfilter     1:2.4.1-1ubuntu2
openoffice.org-filter-mobiledev     1:2.4.1-1ubuntu2
openoffice.org-gnome     1:2.4.1-1ubuntu2
openoffice.org-gtk     1:2.4.1-1ubuntu2
openoffice.org-help-es     1:2.4.1-1ubuntu2
openoffice.org-hyphenation     0.3
openoffice.org-impress     1:2.4.1-1ubuntu2
openoffice.org-java-common     1:2.4.1-1ubuntu2
openoffice.org-l10n-common     1:2.4.1-1ubuntu2
openoffice.org-l10n-es     1:2.4.1-1ubuntu2
openoffice.org-math     1:2.4.1-1ubuntu2
openoffice.org-officebean     1:2.4.1-1ubuntu2
openoffice.org-style-human     1:2.4.1-1ubuntu2
openoffice.org-writer     1:2.4.1-1ubuntu2
openoffice.org-writer2latex     0.5-6ubuntu0.1
openprinting-ppds     20080211-0ubuntu1
opensc     0.11.4-2ubuntu2
opensc-ceres     2.0.2
opensc-dnie     1.4.0-5
openssh-blacklist     0.1-1ubuntu0.8.04.1
openssh-client     1:4.7p1-8ubuntu1.2
openssh-server     1:4.7p1-8ubuntu1.2
openssl     0.9.8g-4ubuntu3.3
openssl-blacklist     0.3.3+0.4-0ubuntu0.8.04.3
os-prober     1.23ubuntu1
ov51x-jpeg-modules-2.6.24-19-generic     1.5.4-1ubuntu0.1+2.6.24-19.36
parted     1.7.1-5.1ubuntu9.1
passwd     1:4.0.18.2-1ubuntu2
pciutils     1:2.2.4-1.1ubuntu5
pcmciautils     014-4ubuntu1
pcsc-tools     1.4.11-1
pcscd     1.4.99-1ubuntu1
perl     5.8.8-12
perl-base     5.8.8-12
perl-modules     5.8.8-12
pidgin     1:2.4.1-1ubuntu2.1
pidgin-data     1:2.4.1-1ubuntu2.1
pinentry-gtk2     0.7.4-2ubuntu2
pkg-config     0.22-1
pm-utils     0.99.2-3ubuntu10
pmount     0.9.16-4
pnm2ppa     1.12-16
policykit     0.7-2ubuntu7
policykit-gnome     0.7-2ubuntu1.1
poppler-utils     0.6.4-1ubuntu3.1
popularity-contest     1.43ubuntu1
powermanagement-interface     0.3.18
powermgmt-base     1.29build1
powernowd     0.97-2ubuntu4
ppp     2.4.4rel-9ubuntu2
pppconfig     2.3.17ubuntu1
pppoeconf     1.17ubuntu1
procps     1:3.2.7-5ubuntu3
psmisc     22.6-1
pulseaudio     0.9.10-1ubuntu1
pulseaudio-esound-compat     0.9.10-1ubuntu1
pulseaudio-utils     0.9.10-1ubuntu1
python     2.5.2-0ubuntu1
python-4suite-xml     1.0.2-1ubuntu1
python-apt     0.7.4ubuntu7
python-brlapi     3.9-6ubuntu1
python-cairo     1.4.0-2ubuntu2
python-central     0.6.7ubuntu0.1
python-chm     0.8.4-0.1
python-cups     1.9.34-0ubuntu1
python-dbus     0.82.4-1ubuntu1
python-gconf     2.22.0-0ubuntu1
python-gdbm     2.5.2-0ubuntu2
python-glade2     2.12.1-0ubuntu1
python-gmenu     2.22.2-0ubuntu1
python-gnome2     2.22.0-0ubuntu1
python-gnome2-desktop     2.22.0-0ubuntu1
python-gnome2-extras     2.19.1-0ubuntu7
python-gnomecanvas     2.22.0-0ubuntu1
python-gnupginterface     0.3.2-9ubuntu1
python-gobject     2.14.2-0ubuntu1
python-gst0.10     0.10.11-1
python-gtk2     2.12.1-0ubuntu1
python-gtkhtml2     2.19.1-0ubuntu7
python-gtksourceview2     2.2.0-0ubuntu2
python-imaging     1.1.6-1ubuntu5
python-launchpad-integration     0.1.19
python-libxml2     2.6.31.dfsg-2ubuntu1
python-minimal     2.5.2-0ubuntu1
python-notify     0.1.1-2
python-numeric     24.2-8ubuntu2
python-pyatspi     1.22.1-0ubuntu1
python-pygame     1.7.1release-4.1ubuntu1
python-pyorbit     2.14.3-2ubuntu1
python-sexy     0.1.9-1ubuntu1
python-support     0.7.5ubuntu1
python-syck     0.61.2-1
python-uno     1:2.4.1-1ubuntu2
python-virtkey     0.50ubuntu0.1
python-vte     1:0.16.13-1ubuntu1
python-xdg     0.15-1.1ubuntu3
python2.4     2.4.5-1ubuntu4.1
python2.4-minimal     2.4.5-1ubuntu4.1
python2.5     2.5.2-2ubuntu4.1
python2.5-minimal     2.5.2-2ubuntu4.1
radeontool     1.5-5build1
rdesktop     1.5.0-3+cvs20071006
readahead     1:0.20050517.0220-0ubuntu14
readline-common     5.2-3build1
reiserfsprogs     1:3.6.19-6
rhythmbox     0.11.5-0ubuntu8
rss-glx     0.8.1-8ubuntu4
rsync     2.6.9-6ubuntu2
samba     3.0.28a-1ubuntu4.4
samba-common     3.0.28a-1ubuntu4.4
screen     4.0.3-7ubuntu1
screensaver-default-images     0.2-1
scrollkeeper     0.3.14-15ubuntu1
seahorse     2.22.2-0ubuntu1
sed     4.1.5-5
serpentine     0.9-5ubuntu2
sgml-base     1.26
sgml-data     2.0.3
shared-mime-info     0.23-5
slocate     3.1-1.1ubuntu3
smartdimmer     0.1-2build1
smbclient     3.0.28a-1ubuntu4.4
smbfs     3.0.28a-1ubuntu4.4
sound-juicer     2.22.0-1ubuntu2
sqlite     2.8.17-4build1
ssh-askpass-gnome     1:4.7p1-8ubuntu1.2
ssl-cert     1.0.14-0ubuntu2.1
startup-tasks     0.3.9-2
sudo     1.6.9p10-1ubuntu3.2
sun-java6-bin     6-06-0ubuntu1guada1
sun-java6-jre     6-06-0ubuntu1guada1
sun-java6-plugin     6-06-0ubuntu1guada1
synaptic     0.61ubuntu9
sysklogd     1.5-1ubuntu1
syslinux     2:3.53-1ubuntu2
system-config-printer-common     0.7.81+svn1976-0ubuntu9
system-config-printer-gnome     0.7.81+svn1976-0ubuntu9
system-services     0.3.9-2
system-tools-backends     2.6.0-0ubuntu7
sysv-rc     2.86.ds1-14.1ubuntu45
sysvutils     2.86.ds1-14.1ubuntu45
tangerine-icon-theme     0.26
tango-icon-theme     0.8.1-3
tango-icon-theme-common     0.7-0ubuntu1
tar     1.19-3
tasksel     2.70ubuntu5
tasksel-data     2.70ubuntu5
tcl     8.4.16-1
tcl8.4     8.4.16-4ubuntu1
tcl8.5     8.5.0-2ubuntu1
tcltls     1.5.0.dfsg-6
tcpd     7.6.dbs-14
time     1.7-21build1
tk8.5     8.5.0-3
toshset     1.72-6ubuntu1
transmission-common     1.06-0ubuntu6
transmission-gtk     1.06-0ubuntu6
tsclient     0.150-1ubuntu1
ttf-bitstream-vera     1.10-7
ttf-dejavu     2.23-1
ttf-dejavu-core     2.23-1
ttf-dejavu-extra     2.23-1
ttf-freefont     20060501cvs-12
ttf-opensymbol     1:2.4.1-1ubuntu2
tzdata     2008e-1ubuntu0.8.04
ubiquity     1.8.12guada8
ubiquity-casper     1.132ubuntu0.2
ubiquity-frontend-gtk     1.8.12guada8
ubiquity-ubuntu-artwork     1.8.12guada8
ubuntu-artwork     41
ubuntu-gdm-themes     0.29
ubuntu-keyring     2008.03.04
ubuntu-minimal     1.102
ubuntu-sounds     0.6
ubuntu-wallpapers     0.25
ucf     3.005
udev     117-8
ufw     0.16.2.3
unixodbc     2.2.11-16build1
unzip     5.52-10ubuntu2
update-inetd     4.27-0.6
update-manager     1:0.87.30
update-manager-core     1:0.87.30
update-notifier     0.70.9
update-notifier-common     0.70.9
upstart     0.3.9-2
upstart-compat-sysv     0.3.9-2
upstart-logd     0.3.9-2
usbutils     0.73-5ubuntu2
user-setup     1.16ubuntu5
usplash     0.5.19
usplash-theme-guadalinex     0.5guada1
util-linux     2.13.1-5ubuntu2
util-linux-locales     2.13.1-5ubuntu2
uuid-runtime     1.40.8-2ubuntu2
vbetool     1.0-1.1
vim-common     1:7.1-138+1ubuntu3
vim-tiny     1:7.1-138+1ubuntu3
vlc     0.8.6.release.e+x264svn20071224+faad2.6.1-0ubuntu3.1
vlc-nox     0.8.6.release.e+x264svn20071224+faad2.6.1-0ubuntu3.1
vlc-plugin-pulse     0.8.6.release.e+x264svn20071224+faad2.6.1-0ubuntu3.1
vlc-plugin-sdl     0.8.6.release.e+x264svn20071224+faad2.6.1-0ubuntu3.1
w3m     0.5.1-5.1ubuntu1
watermain     1.0-3guada5
wget     1.10.2-3ubuntu1
whiptail     0.52.2-11.2ubuntu1
whois     4.7.24
wireless-tools     29-1ubuntu2
wodim     9:1.1.6-1ubuntu6
wpasupplicant     0.6.0+0.5.8-0ubuntu2
x-ttcidfont-conf     27
x11-apps     7.3+1
x11-common     1:7.3+10ubuntu10.2
x11-session-utils     7.3+1
x11-utils     7.3+1
x11-xfs-utils     7.3+1
x11-xkb-utils     7.3+1
x11-xserver-utils     7.3+2
xauth     1:1.0.2-2
xbase-clients     1:7.3+10ubuntu10.2
xdg-user-dirs     0.10-1ubuntu1
xdg-user-dirs-gtk     0.7-1
xdg-utils     1.0.2-2
xfonts-100dpi     1:1.0.0-4
xfonts-75dpi     1:1.0.0-4
xfonts-base     1:1.0.0-5
xfonts-encodings     1:1.0.2-3
xfonts-scalable     1:1.0.0-6
xfonts-utils     1:1.0.1-2ubuntu1
xinit     1.0.7-2
xkb-data     1.1~cvs.20080104.1-1ubuntu6
xml-core     0.11
xorg     1:7.3+10ubuntu10.2
xresprobe     0.4.24ubuntu8
xscreensaver-data     5.04-4ubuntu1
xscreensaver-gl     5.04-4ubuntu1
xserver-xorg     1:7.3+10ubuntu10.2
xserver-xorg-core     2:1.4.1~git20080131-1ubuntu9.2
xserver-xorg-input-all     1:7.3+10ubuntu10.2
xserver-xorg-input-evdev     1:1.2.0-1ubuntu2
xserver-xorg-input-kbd     1:1.2.2-3ubuntu1
xserver-xorg-input-mouse     1:1.2.3-2
xserver-xorg-input-synaptics     0.14.7~git20070706-1ubuntu4
xserver-xorg-input-vmmouse     1:12.4.3-1ubuntu1
xserver-xorg-input-wacom     1:0.7.9.8-0ubuntu3
xserver-xorg-video-all     1:7.3+10ubuntu10.2
xserver-xorg-video-apm     1:1.1.1-10
xserver-xorg-video-ark     1:0.6.0-9
xserver-xorg-video-ati     1:6.8.0-1
xserver-xorg-video-chips     1:1.1.1-9
xserver-xorg-video-cirrus     1:1.1.0-8ubuntu1
xserver-xorg-video-cyrix     1:1.1.0-8
xserver-xorg-video-dummy     1:0.2.0-7
xserver-xorg-video-fbdev     1:0.3.1-4
xserver-xorg-video-geode     2.9.0-1ubuntu2.4
xserver-xorg-video-glint     1:1.1.1-8
xserver-xorg-video-i128     1:1.2.1-4
xserver-xorg-video-i740     1:1.1.0-7
xserver-xorg-video-i810     2:1.7.4-0ubuntu7
xserver-xorg-video-imstt     1:1.1.0-7
xserver-xorg-video-intel     2:2.2.1-1ubuntu13.6
xserver-xorg-video-mga     1:1.4.8.dfsg.1-1
xserver-xorg-video-neomagic     1:1.1.1-8
xserver-xorg-video-newport     1:0.2.1-4ubuntu1
xserver-xorg-video-nsc     1:2.8.3-2ubuntu0.1
xserver-xorg-video-nv     1:2.1.8-1ubuntu1
xserver-xorg-video-openchrome     1:0.2.901-0ubuntu4
xserver-xorg-video-psb     0.2.1-1ubuntu3
xserver-xorg-video-rendition     1:4.1.3.dfsg.1-4
xserver-xorg-video-s3     1:0.5.0-4
xserver-xorg-video-s3virge     1:1.9.1-7
xserver-xorg-video-savage     1:2.1.3-5
xserver-xorg-video-siliconmotion     1:1.5.1-3
xserver-xorg-video-sis     1:0.9.3-6
xserver-xorg-video-sisusb     1:0.8.1-9
xserver-xorg-video-tdfx     1:1.3.0-6
xserver-xorg-video-tga     1:1.1.0-9ubuntu1
xserver-xorg-video-trident     1:1.2.4-1
xserver-xorg-video-tseng     1:1.1.1-4
xserver-xorg-video-v4l     1:0.1.1-6ubuntu1
xserver-xorg-video-vesa     1:1.3.0-4ubuntu4
xserver-xorg-video-vga     1:4.1.0-8
xserver-xorg-video-via     1:0.2.2-5
xserver-xorg-video-vmware     1:10.15.2-1ubuntu2
xserver-xorg-video-voodoo     1:1.1.1-5
xsltproc     1.1.22-1ubuntu1.2
xulrunner-1.9     1.9.0.1+build1+nobinonly-0ubuntu0.8.04.3
xulrunner-1.9-gnome-support     1.9.0.1+build1+nobinonly-0ubuntu0.8.04.3
xutils     1:7.3+10ubuntu10.2
xutils-dev     1:7.2.ds2-1ubuntu1
yelp     2.22.1-0ubuntu2.8.04.2
zenity     2.22.1-1
zip     2.32-1
zlib1g     1:1.2.3.3.dfsg-7ubuntu1
zlib1g-dev     1:1.2.3.3.dfsg-7ubuntu1
```

**Hardy (live)**
```
usuario@guadalinex:~$ sudo dpkg -l|awk '/ii/{print $2 "     "$3}'
acl    2.2.45-1
acpi    0.09-3ubuntu1
acpi-support    0.109
acpid    1.0.4-5ubuntu9
adduser    3.105ubuntu1
alacarte    0.11.5-0ubuntu1
alsa-base    1.0.16-0ubuntu4
alsa-utils    1.0.15-3ubuntu2
anacron    2.3-13ubuntu2
apmd    3.2.2-8.1ubuntu1
app-install-data    0.5.10.2
app-install-data-commercial    9
apparmor    2.1+1075-0ubuntu9
apparmor-utils    2.1+1075-0ubuntu9
apport    0.108
apport-gtk    0.108
apt    0.7.9ubuntu17
apt-utils    0.7.9ubuntu17
aptitude    0.4.9-2ubuntu5
apturl    0.2.2ubuntu1
aspell    0.60.5-1ubuntu2
aspell-en    6.0-0-5.1
at    3.1.10ubuntu4
at-spi    1.22.1-0ubuntu1
avahi-autoipd    0.6.22-2ubuntu4
avahi-daemon    0.6.22-2ubuntu4
base-files    4.0.1ubuntu5
base-passwd    3.5.16
bash    3.2-0ubuntu16
bash-completion    20060301-3ubuntu3
bc    1.06.94-3ubuntu1
belocs-locales-bin    2.4-2.2ubuntu7
bind9-host    1:9.4.2-10
binutils    2.18.1~cvs20080103-0ubuntu1
binutils-static    2.18.1~cvs20080103-0ubuntu1
bluez-audio    3.26-0ubuntu6
bluez-cups    3.26-0ubuntu6
bluez-gnome    0.25-0ubuntu1
bluez-utils    3.26-0ubuntu6
bogofilter    1.1.5-2ubuntu5
bogofilter-bdb    1.1.5-2ubuntu5
bogofilter-common    1.1.5-2ubuntu5
brasero    0.7.1-3ubuntu1
brltty    3.9-6ubuntu1
brltty-x11    3.9-6ubuntu1
bsdmainutils    6.1.10ubuntu2
bsdutils    1:2.13.1-5ubuntu1
bug-buddy    2.22.0+dfsg-2
busybox-initramfs    1:1.1.3-5ubuntu12
bzip2    1.0.4-2ubuntu4
ca-certificates    20070303-0ubuntu3
capplets-data    1:2.22.1-0ubuntu4
casper    1.131
cdparanoia    3.10+debian~pre0-6
cdrdao    1:1.2.2-8ubuntu3
cli-common    0.5.6
command-not-found    0.2.17ubuntu1
command-not-found-data    0.2.17ubuntu1
compiz    1:0.7.4-0ubuntu6
compiz-core    1:0.7.4-0ubuntu6
compiz-fusion-plugins-extra    0.7.4-0ubuntu1
compiz-fusion-plugins-main    0.7.4-0ubuntu4
compiz-gnome    1:0.7.4-0ubuntu6
compiz-plugins    1:0.7.4-0ubuntu6
compizconfig-backend-gconf    0.7.4-0ubuntu1
console-setup    1.21ubuntu8
console-terminus    4.20-6
console-tools    1:0.2.3dbs-65ubuntu7
consolekit    0.2.3-3ubuntu5
contact-lookup-applet    0.16-1
coreutils    6.10-3ubuntu2
cpio    2.9-6ubuntu1
cpp    4:4.2.3-1ubuntu3
cpp-4.2    4.2.3-2ubuntu7
cron    3.0pl1-100ubuntu2
cups-pdf    2.4.6-4ubuntu2
cupsddk    1.2.0-0ubuntu1
cupsddk-drivers    1.2.0-0ubuntu1
cupsys    1.3.7-1ubuntu3
cupsys-bsd    1.3.7-1ubuntu3
cupsys-client    1.3.7-1ubuntu3
cupsys-common    1.3.7-1ubuntu3
cupsys-driver-gutenprint    5.0.2-2ubuntu1
dash    0.5.4-8ubuntu1

dbus    1.1.20-1ubuntu1
dbus-x11    1.1.20-1ubuntu1
dc    1.06.94-3ubuntu1
dcraw    8.80-1
debconf    1.5.20
debconf-i18n    1.5.20
debianutils    2.28.2-0ubuntu1
defoma    0.11.10-0.2
deskbar-applet    2.22.1-0ubuntu1
desktop-file-utils    0.15-1ubuntu3
dhcdbd    3.0-1ubuntu1
dhcp3-client    3.0.6.dfsg-1ubuntu9
dhcp3-common    3.0.6.dfsg-1ubuntu9
dictionaries-common    0.90.0ubuntu2
diff    2.8.1-12ubuntu1
displayconfig-gtk    0.3.10
diveintopython    5.4-2ubuntu2
dmidecode    2.9-1ubuntu1
dmsetup    2:1.02.20-2ubuntu2
dmz-cursor-theme    0.4.1
dnsutils    1:9.4.2-10
doc-base    0.8.7
docbook-xml    4.5-5
dosfstools    2.11-2.3ubuntu1
dpkg    1.14.16.6ubuntu3
dvd+rw-tools    7.0-9ubuntu1
e2fslibs    1.40.8-2ubuntu2
e2fsprogs    1.40.8-2ubuntu2
ed    0.7-1ubuntu1
eject    2.1.5-6
ekiga    2.0.12-0ubuntu2
eog    2.22.1-0ubuntu2
esound-common    0.2.38-0ubuntu9
espeak    1.36-0ubuntu1
espeak-data    1.36-0ubuntu1
ethtool    6-0
evince    2.22.1.1-0ubuntu1
evolution    2.22.1-0ubuntu3
evolution-common    2.22.1-0ubuntu3
evolution-data-server    2.22.1-0ubuntu2
evolution-data-server-common    2.22.1-0ubuntu2
evolution-exchange    2.22.1-0ubuntu1
evolution-plugins    2.22.1-0ubuntu3
evolution-webcal    2.21.92-0ubuntu1
example-content    31
f-spot    0.4.2-1ubuntu3
fast-user-switch-applet    2.22.0-0ubuntu2
fdutils    5.5-20060227-1.1
file    4.21-3
file-roller    2.22.2-0ubuntu1
findutils    4.2.32-1ubuntu2
finger    0.17-11
firefox    3.0~b5+nobinonly-0ubuntu3
firefox-3.0    3.0~b5+nobinonly-0ubuntu3
firefox-3.0-gnome-support    3.0~b5+nobinonly-0ubuntu3
firefox-gnome-support    3.0~b5+nobinonly-0ubuntu3
fontconfig    2.5.0-2ubuntu3
fontconfig-config    2.5.0-2ubuntu3
foo2zjs    20071205-0ubuntu3
foomatic-db    20080211-0ubuntu1
foomatic-db-engine    3.0.2-20070719-0ubuntu4
foomatic-db-hpijs    20070813-0ubuntu2
foomatic-filters    3.0.2-20071204-0ubuntu2
fortune-mod    1:1.99.1-3ubuntu3
fortunes-min    1:1.99.1-3ubuntu3
freeglut3    2.4.0-6
friendly-recovery    0.1
ftp    0.17-16build1
fuse-utils    2.7.2-1ubuntu2
gamin    0.1.9-2ubuntu2
gcalctool    5.22.1-0ubuntu1
gcc    4:4.2.3-1ubuntu3
gcc-4.2    4.2.3-2ubuntu7
gcc-4.2-base    4.2.3-2ubuntu7
gconf-editor    2.22.0-0ubuntu2
gconf2    2.22.0-0ubuntu3
gconf2-common    2.22.0-0ubuntu3
gdb    6.8-1ubuntu1
gdebi    0.3.8
gdebi-core    0.3.8
gdm    2.20.5-0ubuntu3
gedit    2.22.1-0ubuntu1
gedit-common    2.22.1-0ubuntu1
genisoimage    9:1.1.6-1ubuntu6
gettext-base    0.17-2ubuntu1
ghostscript    8.61.dfsg.1-1ubuntu3
ghostscript-x    8.61.dfsg.1-1ubuntu3
gimp    2.4.5-1ubuntu2
gimp-data    2.4.5-1ubuntu2
gimp-gnomevfs    2.4.5-1ubuntu2
gimp-help-common    2.4.0-2
gimp-help-en    2.4.0-2
gimp-python    2.4.5-1ubuntu2
gksu    2.0.0-5ubuntu2
gnome-about    1:2.22.1-0ubuntu6
gnome-accessibility-themes    2.22.0-0ubuntu1
gnome-app-install    0.5.2.7-0ubuntu1
gnome-applets    2.22.1-0ubuntu2
gnome-applets-data    2.22.1-0ubuntu2
gnome-cards-data    1:2.22.1.1-0ubuntu3
gnome-control-center    1:2.22.1-0ubuntu4
gnome-desktop-data    1:2.22.1-0ubuntu6
gnome-doc-utils    0.12.2-1ubuntu1
gnome-games    1:2.22.1.1-0ubuntu3
gnome-games-data    1:2.22.1.1-0ubuntu3
gnome-icon-theme    2.22.0-1ubuntu2
gnome-keyring    2.22.1-1
gnome-mag    1:0.15.0-0ubuntu1
gnome-media    2.22.0-0ubuntu3
gnome-media-common    2.22.0-0ubuntu3
gnome-menus    2.22.1-0ubuntu1
gnome-mime-data    2.18.0-1
gnome-mount    0.8~svn20080225-0ubuntu4
gnome-netstatus-applet    2.12.1-1ubuntu1
gnome-nettool    2.22.0-0ubuntu2
gnome-orca    2.22.1-0ubuntu1
gnome-panel    1:2.22.1.2-0ubuntu3
gnome-panel-data    1:2.22.1.2-0ubuntu3
gnome-pilot    2.0.15-2ubuntu3
gnome-pilot-conduits    2.0.15-1ubuntu2
gnome-power-manager    2.22.1-1ubuntu4
gnome-screensaver    2.22.2-0ubuntu1
gnome-session    2.22.1.1-0ubuntu2
gnome-settings-daemon    2.22.1-0ubuntu1
gnome-spell    1.0.7-1ubuntu2
gnome-system-monitor    2.22.0-1ubuntu3
gnome-system-tools    2.22.0-0ubuntu9
gnome-terminal    2.22.1-0ubuntu2
gnome-terminal-data    2.22.1-0ubuntu2
gnome-themes    2.22.0-0ubuntu1
gnome-user-guide    2.22.0+svn20080407ubuntu1
gnome-utils    2.20.0.1-1ubuntu5
gnome-volume-manager    2.22.1-1ubuntu6
gnupg    1.4.6-2ubuntu5
gparted    0.3.5-1ubuntu3
gpgv    1.4.6-2ubuntu5
grep    2.5.3~dfsg-3
groff-base    1.18.1.1-16
grub    0.97-29ubuntu21
gsfonts    1:8.11+urwcyr1.0.7~pre43-1
gstreamer0.10-alsa    0.10.18-3
gstreamer0.10-gnomevfs    0.10.18-3
gstreamer0.10-plugins-base    0.10.18-3
gstreamer0.10-plugins-base-apps    0.10.18-3
gstreamer0.10-plugins-good    0.10.7-3
gstreamer0.10-pulseaudio    0.9.7-2
gstreamer0.10-tools    0.10.18-4ubuntu1
gstreamer0.10-x    0.10.18-3
gtk2-engines    1:2.14.1-0ubuntu1
gtk2-engines-murrine    0.53.1-1ubuntu1
gtk2-engines-pixbuf    2.12.9-3ubuntu2
gtk2-engines-ubuntulooks    0.9.12-11
gtkhtml3.14    3.18.1-0ubuntu1
gucharmap    1:2.22.1-0ubuntu2
guidance-backends    0.8.0svn20080103-0ubuntu16
guile-1.6-libs    1.6.8-6ubuntu1
gvfs    0.2.3-0ubuntu4
gvfs-backends    0.2.3-0ubuntu4
gvfs-fuse    0.2.3-0ubuntu4
gzip    1.3.12-3.2
hal    0.5.11~rc2-1ubuntu7
hal-cups-utils    0.6.13+svn86-0ubuntu4
hal-info    20080317+git20080318-1ubuntu4
hdparm    8.6-1ubuntu1
hicolor-icon-theme    0.10-1ubuntu1
hostname    2.94
hotkey-setup    0.1-17ubuntu21
hpijs    2.8.2+2.8.2-0ubuntu8
hplip    2.8.2-0ubuntu8
hplip-data    2.8.2-0ubuntu8
human-icon-theme    0.28
human-theme    0.18
hwtest    0.1-0ubuntu10
hwtest-gtk    0.1-0ubuntu10
iamerican    3.1.20.0-4.4
ibritish    3.1.20.0-4.4
ifupdown    0.6.8ubuntu8
im-switch    1.16ubuntu1
info    4.11.dfsg.1-4
initramfs-tools    0.85eubuntu36
initscripts    2.86.ds1-14.1ubuntu45
inputattach    1.23-0ubuntu2
iproute    20071016-2ubuntu1
iptables    1.3.8.0debian1-1ubuntu2
iputils-arping    3:20071127-1
iputils-ping    3:20071127-1
iputils-tracepath    3:20071127-1
iso-codes    1.7-1ubuntu1
ispell    3.1.20.0-4.4
jfsutils    1.1.11-1build1
jockey-common    0.3.3-0ubuntu7
jockey-gtk    0.3.3-0ubuntu7
klibc-utils    1.5.7-4ubuntu3
klogd    1.5-1ubuntu1
landscape-client    0.1
language-pack-de    1:8.04+20080415
language-pack-de-base    1:8.04+20080415
language-pack-en    1:8.04+20080415
language-pack-en-base    1:8.04+20080415
language-pack-es    1:8.04+20080415
language-pack-es-base    1:8.04+20080415
language-pack-fr    1:8.04+20080415
language-pack-fr-base    1:8.04+20080415
language-pack-gnome-de    1:8.04+20080415ubuntu1
language-pack-gnome-de-base    1:8.04+20080415ubuntu1
language-pack-gnome-en    1:8.04+20080415
language-pack-gnome-en-base    1:8.04+20080415
language-pack-gnome-es    1:8.04+20080415
language-pack-gnome-es-base    1:8.04+20080415
language-pack-gnome-fr    1:8.04+20080415
language-pack-gnome-fr-base    1:8.04+20080415
language-pack-gnome-pt    1:8.04+20080415
language-pack-gnome-pt-base    1:8.04+20080415
language-pack-pt    1:8.04+20080415
language-pack-pt-base    1:8.04+20080415
language-selector    0.3.4
language-selector-common    0.3.4
language-support-en    1:8.04+20080218
language-support-translations-en    1:8.04+20080407
language-support-writing-en    1:8.04+20080410
laptop-detect    0.13.2ubuntu1
laptop-mode-tools    1.35-1ubuntu1
launchpad-integration    0.1.19
less    418-1
lftp    3.6.1-1
libaa1    1.4p5-33ubuntu1
libacl1    2.2.45-1
libalut0    1.1.0-1
libao2    0.8.8-3
libapm1    3.2.2-8.1ubuntu1
libarchive1    2.2.4-1ubuntu1
libart-2.0-2    2.3.20-1
libart2.0-cil    2.20.0-2ubuntu3
libasound2    1.0.15-3ubuntu4
libaspell15    0.60.5-1ubuntu2
libatk1.0-0    1.22.0-0ubuntu1
libatm1    2.4.1-17.1build1
libatspi1.0-0    1.22.1-0ubuntu1
libattr1    1:2.4.39-1
libaudiofile0    0.2.6-7ubuntu1
libavahi-client3    0.6.22-2ubuntu4
libavahi-common-data    0.6.22-2ubuntu4
libavahi-common3    0.6.22-2ubuntu4
libavahi-compat-libdnssd1    0.6.22-2ubuntu4
libavahi-core5    0.6.22-2ubuntu4
libavahi-glib1    0.6.22-2ubuntu4
libavahi-ui0    0.6.22-2ubuntu4
libavc1394-0    0.5.3-1build1
libbeagle1    0.3.0-2ubuntu1
libbind9-30    1:9.4.2-10
libblkid1    1.40.8-2ubuntu2
libbluetooth2    3.29-0ubuntu1
libbonobo2-0    2.22.0-0ubuntu1
libbonobo2-common    2.22.0-0ubuntu1
libbonoboui2-0    2.21.90-1
libbonoboui2-common    2.21.90-1
libbrlapi0.5    3.9-6ubuntu1
libbz2-1.0    1.0.4-2ubuntu4
libc6    2.7-10ubuntu3
libc6-i686    2.7-10ubuntu3
libcaca0    0.99.beta13b-4
libcairo-perl    1.043-1
libcairo2    1.6.0-0ubuntu1
libcairomm-1.0-1    1.4.2-1
libcamel1.2-11    2.22.1-0ubuntu2


libcap1    1:1.10-14build1
libcdio-cdda0    0.78.2+dfsg1-2ubuntu1
libcdio-paranoia0    0.78.2+dfsg1-2ubuntu1
libcdio7    0.78.2+dfsg1-2ubuntu1
libcdparanoia0    3.10+debian~pre0-6
libchromexvmc1    1:0.2.901-0ubuntu4
libchromexvmcpro1    1:0.2.901-0ubuntu4
libck-connector0    0.2.3-3ubuntu5
libcomerr2    1.40.8-2ubuntu2
libcompizconfig0    0.7.4-0ubuntu1
libconsole    1:0.2.3dbs-65ubuntu7
libcroco3    0.6.1-1build2
libcucul0    0.99.beta13b-4
libcupsimage2    1.3.7-1ubuntu3
libcupsys2    1.3.7-1ubuntu3
libcurl3    7.18.0-1ubuntu2
libcurl3-gnutls    7.18.0-1ubuntu2
libcwidget3    0.5.8-1ubuntu1
libdaemon0    0.12-0.1
libdatrie0    0.1.2-2
libdb4.6    4.6.21-6ubuntu1
libdbus-1-3    1.1.20-1ubuntu1
libdbus-glib-1-2    0.74-2
libdebconfclient0    0.125
libdebian-installer4    0.54
libdecoration0    1:0.7.4-0ubuntu6
libdeskbar-tracker    0.6.6-0ubuntu3
libdevmapper1.02.1    2:1.02.20-2ubuntu2
libdirectfb-1.0-0    1.0.1-7ubuntu3
libdjvulibre15    3.5.20-2
libdmx1    1:1.0.2-2build1
libdns32    1:9.4.2-10
libdrm2    2.3.0-4ubuntu1
libdv4    1.0.0-1ubuntu1
libebook1.2-9    2.22.1-0ubuntu2
libecal1.2-7    2.22.1-0ubuntu2
libedata-book1.2-2    2.22.1-0ubuntu2
libedata-cal1.2-6    2.22.1-0ubuntu2
libedataserver1.2-9    2.22.1-0ubuntu2
libedataserverui1.2-8    2.22.1-0ubuntu2
libedit2    2.9.cvs.20050518-4
libeel2-2    2.22.1-0ubuntu1
libeel2-data    2.22.1-0ubuntu1
libegroupwise1.2-13    2.22.1-0ubuntu2
libelfg0    0.8.6-4
libenchant1c2a    1.3.0-5
libesd-alsa0    0.2.38-0ubuntu9
libespeak1    1.36-0ubuntu1
libexchange-storage1.2-3    2.22.1-0ubuntu2
libexempi3    1.99.9-1
libexif12    0.6.16-2.1
libexpat1    2.0.1-0ubuntu1
libffi4    4.2.3-2ubuntu7
libflac8    1.2.1-1ubuntu2
libflickrnet2.1.5-cil    25277-6build1
libfontconfig1    2.5.0-2ubuntu3
libfontenc1    1:1.0.4-2
libfreetype6    2.3.5-1ubuntu4
libfribidi0    0.10.9-1
libfs6    2:1.0.0-4ubuntu2
libfuse2    2.7.2-1ubuntu2
libgadu3    1:1.7~rc2-2
libgail-common    1.22.1-0ubuntu1
libgail-gnome-module    1.20.0-1
libgail18    1.22.1-0ubuntu1
libgamin0    0.1.9-2ubuntu2
libgc1c2    1:6.8-1.1
libgcc1    1:4.2.3-2ubuntu7
libgconf2-4    2.22.0-0ubuntu3
libgconf2.0-cil    2.20.0-2ubuntu3
libgcrypt11    1.2.4-2ubuntu7
libgd2-noxpm    2.0.35.dfsg-3ubuntu2
libgdata-google1.2-1    2.22.1-0ubuntu2
libgdata1.2-1    2.22.1-0ubuntu2
libgdbm3    1.8.3-3
libggz2    0.0.14-1
libggzcore9    0.0.14-2
libggzmod4    0.0.14-2
libgimp2.0    2.4.5-1ubuntu2
libgksu2-0    2.0.5-1ubuntu5
libgl1-mesa-dri    7.0.3~rc2-1ubuntu3
libgl1-mesa-glx    7.0.3~rc2-1ubuntu3
libglade2-0    1:2.6.2-1
libglade2.0-cil    2.12.0-2ubuntu3
libglew1.5    1.5.0dfsg1-3ubuntu1
libglib-perl    1:1.161-1
libglib2.0-0    2.16.3-1
libglib2.0-cil    2.12.0-2ubuntu3
libglibmm-2.4-1c2a    2.16.0-1
libglu1-mesa    7.0.3~rc2-1ubuntu3
libglut3    3.7-25
libgmime-2.0-2    2.2.11-2ubuntu1
libgmime2.2-cil    2.2.11-2ubuntu1
libgnome-desktop-2    1:2.22.1-0ubuntu6
libgnome-keyring0    2.22.1-1
libgnome-mag2    1:0.15.0-0ubuntu1
libgnome-media0    2.22.0-0ubuntu3
libgnome-menu2    2.22.1-0ubuntu1
libgnome-pilot2    2.0.15-2ubuntu3
libgnome-speech7    1:0.4.18-0ubuntu2
libgnome-vfs2.0-cil    2.20.0-2ubuntu3
libgnome-window-settings1    1:2.22.1-0ubuntu4
libgnome2-0    2.22.0-0ubuntu1
libgnome2-canvas-perl    1.002-1+b1ubuntu1
libgnome2-common    2.22.0-0ubuntu1
libgnome2-perl    1.040-1
libgnome2-vfs-perl    1.080-1
libgnome2.0-cil    2.20.0-2ubuntu3
libgnomecanvas2-0    2.20.1.1-1
libgnomecanvas2-common    2.20.1.1-1
libgnomecups1.0-1    0.2.3-1ubuntu1
libgnomekbd-common    2.22.0-1
libgnomekbd2    2.22.0-1
libgnomekbdui2    2.22.0-1
libgnomeprint2.2-0    2.18.4-1
libgnomeprint2.2-data    2.18.4-1
libgnomeprintui2.2-0    2.18.2-1
libgnomeprintui2.2-common    2.18.2-1
libgnomeui-0    2.22.1.0-0ubuntu1
libgnomeui-common    2.22.1.0-0ubuntu1
libgnomevfs2-0    1:2.22.0-2ubuntu1
libgnomevfs2-bin    1:2.22.0-2ubuntu1
libgnomevfs2-common    1:2.22.0-2ubuntu1
libgnomevfs2-extra    1:2.22.0-2ubuntu1
libgnutls13    2.0.4-1ubuntu2
libgomp1    4.2.3-2ubuntu7
libgpg-error0    1.4-2ubuntu7
libgpgme11    1.1.5-2ubuntu1
libgphoto2-2    2.4.0-8ubuntu6
libgphoto2-port0    2.4.0-8ubuntu6
libgpmg1    1.19.6-25ubuntu1
libgpod-common    0.6.0-3ubuntu3
libgpod3    0.6.0-3ubuntu3
libgraphviz4    2.16-3ubuntu2
libgs8    8.61.dfsg.1-1ubuntu3
libgsf-1-114    1.14.7-2ubuntu1
libgsf-1-common    1.14.7-2ubuntu1
libgsl0ldbl    1.10-4
libgstreamer-plugins-base0.10-0    0.10.18-3
libgstreamer0.10-0    0.10.18-4ubuntu1
libgtk-vnc-1.0-0    0.3.4-0ubuntu1
libgtk2-perl    1:1.161-1
libgtk2.0-0    2.12.9-3ubuntu2
libgtk2.0-bin    2.12.9-3ubuntu2
libgtk2.0-cil    2.12.0-2ubuntu3
libgtk2.0-common    2.12.9-3ubuntu2
libgtkhtml2-0    2.11.1-1
libgtkhtml3.14-19    3.18.1-0ubuntu1
libgtkhtml3.16-cil    2.20.1-2ubuntu2
libgtkmm-2.4-1c2a    1:2.12.5-2
libgtksourceview-common    1.8.5-1
libgtksourceview1.0-0    1.8.5-1
libgtksourceview2.0-0    2.2.1-1
libgtksourceview2.0-common    2.2.1-1
libgtkspell0    2.0.10-4
libgtop2-7    2.22.0-0ubuntu1
libgtop2-common    2.22.0-0ubuntu1
libgucharmap6    1:2.22.1-0ubuntu2
libguile-ltdl-1    1.6.8-6ubuntu1
libgutenprint2    5.0.2-2ubuntu1
libgvfscommon0    0.2.3-0ubuntu4
libgweather-common    2.22.1.1-0ubuntu2
libgweather1    2.22.1.1-0ubuntu2
libhal-storage1    0.5.11~rc2-1ubuntu7
libhal1    0.5.11~rc2-1ubuntu7
libhesiod0    3.0.2-18.1
libhtml-parser-perl    3.56-1
libhtml-tagset-perl    3.10-2
libhtml-tree-perl    3.23-1
libhunspell-1.1-0    1.1.9-1
libice6    2:1.0.4-1
libicu38    3.8-6
libidl0    0.8.10-0.1
libidn11    1.1-1
libiec61883-0    1.1.0-2ubuntu2
libieee1284-3    0.2.11-3
libisc32    1:9.4.2-10
libisccc30    1:9.4.2-10
libisccfg30    1:9.4.2-10
libiw29    29-1ubuntu2
libjasper1    1.900.1-3
libjpeg62    6b-14
libkeyutils1    1.2-4
libklibc    1.5.7-4ubuntu3
libkpathsea4    2007.dfsg.1-2
libkrb53    1.6.dfsg.3~beta1-2ubuntu1
liblaunchpad-integration1    0.1.19
liblcms1    1.16-7ubuntu1
libldap-2.4-2    2.4.7-6ubuntu3
liblircclient0    0.8.3~pre1-0ubuntu7
liblocale-gettext-perl    1.05-2ubuntu1
liblpint-bonobo0    0.1.19
libltdl3    1.5.26-1ubuntu1
liblwres30    1:9.4.2-10
liblzo2-2    2.02-3
libmagic1    4.21-3
libmagick10    7:6.3.7.9.dfsg1-2ubuntu1
libmeanwhile1    1.0.2-3
libmetacity0    1:2.22.0-0ubuntu4
libmng1    1.0.9-1
libmono-addins-gui0.2-cil    0.3.1-4
libmono-addins0.2-cil    0.3.1-4
libmono-cairo1.0-cil    1.2.6+dfsg-6ubuntu3
libmono-corlib1.0-cil    1.2.6+dfsg-6ubuntu3
libmono-corlib2.0-cil    1.2.6+dfsg-6ubuntu3
libmono-data-tds1.0-cil    1.2.6+dfsg-6ubuntu3
libmono-data-tds2.0-cil    1.2.6+dfsg-6ubuntu3
libmono-security1.0-cil    1.2.6+dfsg-6ubuntu3
libmono-security2.0-cil    1.2.6+dfsg-6ubuntu3
libmono-sharpzip0.84-cil    1.2.6+dfsg-6ubuntu3
libmono-sharpzip2.84-cil    1.2.6+dfsg-6ubuntu3
libmono-sqlite2.0-cil    1.2.6+dfsg-6ubuntu3
libmono-system-data1.0-cil    1.2.6+dfsg-6ubuntu3
libmono-system-data2.0-cil    1.2.6+dfsg-6ubuntu3
libmono-system-web1.0-cil    1.2.6+dfsg-6ubuntu3
libmono-system-web2.0-cil    1.2.6+dfsg-6ubuntu3
libmono-system1.0-cil    1.2.6+dfsg-6ubuntu3
libmono-system2.0-cil    1.2.6+dfsg-6ubuntu3
libmono0    1.2.6+dfsg-6ubuntu3
libmono1.0-cil    1.2.6+dfsg-6ubuntu3
libmono2.0-cil    1.2.6+dfsg-6ubuntu3
libmtp7    0.2.6.1-2ubuntu1
libmusicbrainz4c2a    2.1.5-1ubuntu2
libnautilus-burn4    2.22.1-0ubuntu1
libnautilus-extension1    1:2.22.2-0ubuntu4
libncurses5    5.6+20071124-1ubuntu2
libncursesw5    5.6+20071124-1ubuntu2
libndesk-dbus-glib1.0-cil    0.4.1-1
libndesk-dbus1.0-cil    0.6.0-1
libneon27    0.27.2-1
libnet-dbus-perl    0.33.5-1
libnewt0.52    0.52.2-11.2ubuntu1
libnl1    1.1-1
libnm-glib0    0.6.6-0ubuntu5
libnm-util0    0.6.6-0ubuntu5
libnotify1    0.4.4-3build1
libnspr4-0d    4.7.1~beta2-0ubuntu1
libnss-mdns    0.10-3ubuntu2
libnss3-1d    3.12.0~beta3-0ubuntu1
libntfs-3g23    1:1.2216-1ubuntu1
libntfs10    2.0.0-1ubuntu2
libogg0    1.1.3-3ubuntu1
liboil0.3    0.3.14-3
liboobs-1-4    2.22.0-0ubuntu1
libopal-2.2    2.2.11~dfsg1-3ubuntu2
libopenal0a    1:0.0.8-7
libopencdk10    0.6.6-1ubuntu1
libopenexr2ldbl    1.2.2-4.4ubuntu1
libopenobex1    1.3-3ubuntu1
liborbit2    1:2.14.12-0.1
libotr2    3.1.0-2
libpam-gnome-keyring    2.22.1-1
libpam-modules    0.99.7.1-5ubuntu6
libpam-runtime    0.99.7.1-5ubuntu6
libpam0g    0.99.7.1-5ubuntu6
libpanel-applet2-0    1:2.22.1.2-0ubuntu3
libpango1.0-0    1.20.1-1
libpango1.0-common    1.20.1-1
libpaper-utils    1.1.23
libpaper1    1.1.23
libparted1.7-1    1.7.1-5.1ubuntu9
libpcap0.8    0.9.8-2
libpcre3    7.4-1ubuntu2
libperl5.8    5.8.8-12
libpisock9    0.12.3-4ubuntu1
libpisync1    0.12.3-4ubuntu1
libpixman-1-0    0.10.0-0ubuntu1
libpng12-0    1.2.15~beta5-3
libpolkit-dbus2    0.7-2ubuntu7
libpolkit-gnome0    0.7-2ubuntu1
libpolkit-grant2    0.7-2ubuntu7
libpolkit2    0.7-2ubuntu7
libpoppler-glib2    0.6.4-1ubuntu1
libpoppler2    0.6.4-1ubuntu1
libpopt0    1.10-3build1
libportaudio0    18.1-6
libpt-1.10.10    1.10.10-1ubuntu6
libpt-1.10.10-plugins-alsa    1.10.10-1ubuntu6
libpt-1.10.10-plugins-v4l    1.10.10-1ubuntu6
libpt-1.10.10-plugins-v4l2    1.10.10-1ubuntu6
libpth20    2.0.7-8
libpulse-browse0    0.9.10-1ubuntu1
libpulse0    0.9.10-1ubuntu1
libpulsecore5    0.9.10-1ubuntu1
libpurple0    1:2.4.1-1ubuntu2
libqthreads-12    1.6.8-6ubuntu1
librarian0    0.8.0-0ubuntu1
libraw1394-8    1.3.0-2
libreadline5    5.2-3build1
librecode0    3.6-14ubuntu1
librpc-xml-perl    0.59-2
librsvg2-2    2.22.2-2
librsvg2-common    2.22.2-2
libsamplerate0    0.1.2-5ubuntu1
libsane    1.0.19-1ubuntu3
libsasl2-2    2.1.22.dfsg1-18ubuntu2
libsasl2-modules    2.1.22.dfsg1-18ubuntu2
libscim8c2a    1.4.7-3ubuntu8
libscrollkeeper0    0.3.14-15ubuntu1
libsdl1.2debian    1.2.13-1ubuntu1
libsdl1.2debian-alsa    1.2.13-1ubuntu1
libselinux1    2.0.55-0ubuntu4
libsensors3    1:2.10.5-3ubuntu1
libsepol1    2.0.20-0ubuntu3
libsexy2    0.1.11-2
libsgutils1    1.24-1
libshout3    2.2.2-2
libsigc++-2.0-0c2a    2.0.17-2ubuntu3
libslang2    2.1.3-2
libslp1    1.2.1-7.1
libsm6    2:1.0.3-1
libsmbclient    3.0.28a-1ubuntu4
libsmbios1    0.13.10-1ubuntu1
libsndfile1    1.0.17-4
libsnmp-base    5.4.1~dfsg-4ubuntu4
libsnmp15    5.4.1~dfsg-4ubuntu4
libsoup2.4-1    2.4.1-1
libspeex1    1.1.12-3
libsqlite0    2.8.17-4build1
libsqlite3-0    3.4.2-2
libss2    1.40.8-2ubuntu2
libssl0.9.8    0.9.8g-4ubuntu3
libstartup-notification0    0.9-1
libstdc++6    4.2.3-2ubuntu7
libsysfs2    2.1.0-4
libtag1c2a    1.4-8ubuntu1
libtasn1-3    1.1-1
libterm-readkey-perl    2.30-3ubuntu1
libtext-charwidth-perl    0.04-4build1
libtext-iconv-perl    1.4-3
libtext-wrapi18n-perl    0.06-5
libthai-data    0.1.9-1
libthai0    0.1.9-1
libtheora0    1.0~beta2-2
libtiff4    3.8.2-7ubuntu3
libtotem-plparser10    2.22.2-0ubuntu1
libtracker-gtk0    0.6.6-0ubuntu3
libtrackerclient0    0.6.6-0ubuntu3
libuniconf4.4    4.4.1-0ubuntu2
liburi-perl    1.35.dfsg.1-1
libusb-0.1-4    2:0.1.12-8
libusplash0    0.5.19
libuuid1    1.40.8-2ubuntu2
libvisual-0.4-0    0.4.0-2
libvolume-id0    117-8
libvorbis0a    1.2.0.dfsg-2
libvorbisenc2    1.2.0.dfsg-2
libvorbisfile3    1.2.0.dfsg-2
libvte-common    1:0.16.13-1ubuntu1
libvte9    1:0.16.13-1ubuntu1
libwavpack1    4.41.0-1
libwmf0.2-7    0.2.8.4-6
libwnck-common    2.22.1-0ubuntu1
libwnck22    2.22.1-0ubuntu1
libwpd8c2a    0.8.12-1ubuntu1
libwpg-0.1-1    0.1.1-1
libwps-0.1-1    0.1.1-1
libwrap0    7.6.dbs-14
libwvstreams4.4-base    4.4.1-0ubuntu2
libwvstreams4.4-extras    4.4.1-0ubuntu2
libwww-perl    5.808-1
libx11-6    2:1.1.3-1ubuntu2
libx11-data    2:1.1.3-1ubuntu2
libx11-xcb1    2:1.1.3-1ubuntu2
libx86-1    0.99-1.2ubuntu4
libxau6    1:1.0.3-2
libxaw7    2:1.0.4-1
libxcb-xlib0    1.1-1ubuntu1
libxcb1    1.1-1ubuntu1
libxcomposite1    1:0.4.0-1
libxcursor1    1:1.1.9-1
libxdamage1    1:1.1.1-3
libxdmcp6    1:1.0.2-2
libxevie1    1:1.0.2-2
libxext6    2:1.0.3-2build1
libxfixes3    1:4.0.3-2
libxfont1    1:1.3.1-2
libxft2    2.1.12-2ubuntu5
libxi6    2:1.1.3-1
libxinerama1    2:1.0.2-1build1
libxkbfile1    1:1.0.4-1
libxklavier12    3.5-1
libxml-parser-perl    2.34-4.3
libxml-twig-perl    1:3.32-1
libxml2    2.6.31.dfsg-2ubuntu1
libxml2-utils    2.6.31.dfsg-2ubuntu1
libxmu6    2:1.0.4-1
libxmuu1    2:1.0.4-1
libxp6    1:1.0.0.xsf1-1build1
libxplc0.3.13    0.3.13-1build1
libxpm4    1:3.5.7-1
libxrandr2    2:1.2.2-1
libxrender1    1:0.9.4-1
libxres1    2:1.0.3-1
libxslt1.1    1.1.22-1ubuntu1
libxss1    1:1.1.2-1
libxt6    1:1.0.5-3
libxtrap6    2:1.0.0-4build1
libxtst6    2:1.0.3-1
libxv1    2:1.0.3-1ubuntu1
libxxf86dga1    2:1.0.2-1
libxxf86misc1    1:1.0.1-2
libxxf86vm1    1:1.0.1-2
libzephyr3    2.1.20070719.SNAPSHOT-1
linux-generic    2.6.24.16.18
linux-headers-2.6.24-16    2.6.24-16.30
linux-headers-2.6.24-16-generic    2.6.24-16.30
linux-headers-generic    2.6.24.16.18
linux-image-2.6.24-16-generic    2.6.24-16.30
linux-image-generic    2.6.24.16.18
linux-restricted-modules-2.6.24-16-generic    2.6.24.12-16.34
linux-restricted-modules-common    2.6.24.12-16.34
linux-restricted-modules-generic    2.6.24.16.18
linux-sound-base    1.0.16-0ubuntu4
linux-ubuntu-modules-2.6.24-16-generic    2.6.24-16.23
localechooser-data    1.42ubuntu5
locales    2.7.9-4
login    1:4.0.18.2-1ubuntu2
logrotate    3.7.1-3
lsb-base    3.2-4ubuntu1
lsb-release    3.2-4ubuntu1
lshw    02.12.01-2ubuntu1
lsof    4.78.dfsg.1-3
ltrace    0.5-3ubuntu1
lupin-casper    0.16
lzma    4.43-12ubuntu1
make    3.81-3build1
makedev    2.3.1-84ubuntu1
man-db    2.5.1-3
manpages    2.77-1
mawk    1.3.3-11ubuntu2
mdetect    0.5.2.1ubuntu4
memtest86+    1.70-3ubuntu1
mesa-utils    7.0.3~rc2-1ubuntu3
metacity    1:2.22.0-0ubuntu4
metacity-common    1:2.22.0-0ubuntu4
mii-diag    2.11-2
mime-support    3.39-1ubuntu1
min12xxw    0.0.9-1build1
mktemp    1.5-5ubuntu2
mlocate    0.18-2ubuntu1
module-init-tools    3.3-pre11-4ubuntu5
mono-common    1.2.6+dfsg-6ubuntu3
mono-gac    1.2.6+dfsg-6ubuntu3
mono-jit    1.2.6+dfsg-6ubuntu3
mono-runtime    1.2.6+dfsg-6ubuntu3
mount    2.13.1-5ubuntu1
mousetweaks    2.22.1-0ubuntu2
mscompress    0.3-2ubuntu1
mtr-tiny    0.72-2ubuntu1
myspell-en-gb    1:2.4.0~m240-1ubuntu1
myspell-en-us    1:2.4.0~m240-1ubuntu1
myspell-en-za    1:2.4.0~m240-1ubuntu1
nano    2.0.7-1ubuntu1
nautilus    1:2.22.2-0ubuntu4
nautilus-cd-burner    2.22.1-0ubuntu1
nautilus-data    1:2.22.2-0ubuntu4
nautilus-sendto    0.13.2-0ubuntu1
nautilus-share    0.7.2-0ubuntu5
ncurses-base    5.6+20071124-1ubuntu2
ncurses-bin    5.6+20071124-1ubuntu2
net-tools    1.60-19ubuntu1
netbase    4.30ubuntu1
netcat    1.10-36
netcat-traditional    1.10-36
network-manager    0.6.6-0ubuntu5
network-manager-gnome    0.6.6-0ubuntu3
notification-daemon    0.3.7-1ubuntu11
ntfs-3g    1:1.2216-1ubuntu1
ntfsprogs    2.0.0-1ubuntu2
ntpdate    1:4.2.4p4+dfsg-3ubuntu2
nvidia-kernel-common    20051028+1ubuntu8
o3read    0.0.4-1
obex-data-server    0.3.1-0ubuntu1
onboard    0.91ubuntu2
openoffice.org-base-core    1:2.4.0-3ubuntu6
openoffice.org-calc    1:2.4.0-3ubuntu6
openoffice.org-common    1:2.4.0-3ubuntu6
openoffice.org-core    1:2.4.0-3ubuntu6
openoffice.org-draw    1:2.4.0-3ubuntu6
openoffice.org-gnome    1:2.4.0-3ubuntu6
openoffice.org-gtk    1:2.4.0-3ubuntu6
openoffice.org-help-en-gb    1:2.4.0-3ubuntu1
openoffice.org-help-en-us    1:2.4.0-3ubuntu1
openoffice.org-hyphenation    0.3
openoffice.org-impress    1:2.4.0-3ubuntu6
openoffice.org-l10n-common    1:2.4.0-3ubuntu1
openoffice.org-l10n-en-gb    1:2.4.0-3ubuntu1
openoffice.org-l10n-en-za    1:2.4.0-3ubuntu1
openoffice.org-style-human    1:2.4.0-3ubuntu6
openoffice.org-thesaurus-en-au    2.1-3ubuntu1
openoffice.org-thesaurus-en-us    1:2.4.0~m240-1ubuntu1
openoffice.org-writer    1:2.4.0-3ubuntu6
openprinting-ppds    20080211-0ubuntu1
openssh-client    1:4.7p1-8ubuntu1
openssl    0.9.8g-4ubuntu3
os-prober    1.23ubuntu1
parted    1.7.1-5.1ubuntu9
passwd    1:4.0.18.2-1ubuntu2
pciutils    1:2.2.4-1.1ubuntu3
pcmciautils    014-4ubuntu1
perl    5.8.8-12
perl-base    5.8.8-12
perl-modules    5.8.8-12
pidgin    1:2.4.1-1ubuntu2
pidgin-data    1:2.4.1-1ubuntu2
pidgin-otr    3.1.0-1
pkg-config    0.22-1
pm-utils    0.99.2-3ubuntu9
pnm2ppa    1.12-16
policykit    0.7-2ubuntu7
policykit-gnome    0.7-2ubuntu1
poppler-utils    0.6.4-1ubuntu1
popularity-contest    1.43ubuntu1
powermanagement-interface    0.3.18
powermgmt-base    1.29build1
powernowd    0.97-2ubuntu4
ppp    2.4.4rel-9ubuntu2
pppconfig    2.3.17ubuntu1
pppoeconf    1.17ubuntu1
procps    1:3.2.7-5ubuntu2
psmisc    22.6-1
pulseaudio    0.9.10-1ubuntu1
pulseaudio-esound-compat    0.9.10-1ubuntu1
pulseaudio-module-gconf    0.9.10-1ubuntu1
pulseaudio-module-hal    0.9.10-1ubuntu1
pulseaudio-module-x11    0.9.10-1ubuntu1
pulseaudio-utils    0.9.10-1ubuntu1
pxljr    1.1-0ubuntu1
python    2.5.2-0ubuntu1
python-apport    0.108
python-apt    0.7.4ubuntu7
python-brlapi    3.9-6ubuntu1
python-cairo    1.4.0-2ubuntu2
python-central    0.6.5ubuntu1
python-cups    1.9.34-0ubuntu1
python-dbus    0.82.4-1ubuntu1
python-gconf    2.22.0-0ubuntu1
python-gdata    1.0.9-1ubuntu1
python-gdbm    2.5.2-0ubuntu2
python-glade2    2.12.1-0ubuntu1
python-gmenu    2.22.1-0ubuntu1
python-gnome2    2.22.0-0ubuntu1
python-gnome2-desktop    2.22.0-0ubuntu1
python-gnomecanvas    2.22.0-0ubuntu1
python-gnupginterface    0.3.2-9ubuntu1
python-gobject    2.14.1-2ubuntu2
python-gst0.10    0.10.11-1
python-gtk2    2.12.1-0ubuntu1
python-gtkhtml2    2.19.1-0ubuntu7
python-gtksourceview2    2.2.0-0ubuntu2
python-imaging    1.1.6-1ubuntu5
python-launchpad-bugs    0.2.30
python-launchpad-integration    0.1.19
python-libxml2    2.6.31.dfsg-2ubuntu1
python-minimal    2.5.2-0ubuntu1
python-notify    0.1.1-2
python-numeric    24.2-8ubuntu2
python-problem-report    0.108
python-pyatspi    1.22.1-0ubuntu1
python-pyorbit    2.14.3-2ubuntu1
python-sexy    0.1.9-1ubuntu1
python-software-properties    0.63ubuntu1
python-support    0.7.5ubuntu1
python-uno    1:2.4.0-3ubuntu6
python-virtkey    0.50build1
python-vte    1:0.16.13-1ubuntu1
python-xdg    0.15-1.1ubuntu3
python2.5    2.5.2-2ubuntu4
python2.5-minimal    2.5.2-2ubuntu4
radeontool    1.5-5build1
rdesktop    1.5.0-3+cvs20071006
readahead    1:0.20050517.0220-0ubuntu14
readline-common    5.2-3build1
reiserfsprogs    1:3.6.19-6
rhythmbox    0.11.5-0ubuntu6
rss-glx    0.8.1-8ubuntu4
rsync    2.6.9-6ubuntu2
samba-common    3.0.28a-1ubuntu4
scim    1.4.7-3ubuntu8
scim-bridge-agent    0.4.14-1ubuntu2
scim-bridge-client-gtk    0.4.14-1ubuntu2
scim-gtk2-immodule    1.4.7-3ubuntu8
scim-modules-socket    1.4.7-3ubuntu8
screen    4.0.3-7ubuntu1
screensaver-default-images    0.2-1
scrollkeeper    0.3.14-15ubuntu1
seahorse    2.22.1-0ubuntu2
sed    4.1.5-5
sgml-base    1.26
sgml-data    2.0.3
shared-mime-info    0.23-5
smartdimmer    0.1-2build1
smbclient    3.0.28a-1ubuntu4
software-properties-gtk    0.63ubuntu1
sound-juicer    2.22.0-1ubuntu2
splix    1.1.1-0ubuntu1
sqlite    2.8.17-4build1
sqlite3    3.4.2-2
ssh-askpass-gnome    1:4.7p1-8ubuntu1
ssl-cert    1.0.14-0ubuntu2
startup-tasks    0.3.9-2
strace    4.5.15-1.1ubuntu1
sudo    1.6.9p10-1ubuntu3
synaptic    0.61ubuntu9
sysklogd    1.5-1ubuntu1
system-config-printer-common    0.7.81+svn1976-0ubuntu9
system-config-printer-gnome    0.7.81+svn1976-0ubuntu9
system-services    0.3.9-2
system-tools-backends    2.6.0-0ubuntu7
sysv-rc    2.86.ds1-14.1ubuntu45
sysvutils    2.86.ds1-14.1ubuntu45
tangerine-icon-theme    0.26
tar    1.19-3
tasksel    2.70ubuntu5
tasksel-data    2.70ubuntu5
tcpd    7.6.dbs-14
tcpdump    3.9.8-2
telnet    0.17-35ubuntu1
thunderbird-locale-en-gb    1:2.0.0.0+1-0ubuntu1
time    1.7-21build1
tomboy    0.10.1-1
toshset    1.72-6ubuntu1
totem    2.22.1-0ubuntu2
totem-common    2.22.1-0ubuntu2
totem-gstreamer    2.22.1-0ubuntu2
totem-mozilla    2.22.1-0ubuntu2
totem-plugins    2.22.1-0ubuntu2
tracker    0.6.6-0ubuntu3
tracker-search-tool    0.6.6-0ubuntu3
transmission-common    1.06-0ubuntu4
transmission-gtk    1.06-0ubuntu4
tsclient    0.150-1ubuntu1
ttf-arabeyes    2.0-1ubuntu1
ttf-arphic-uming    0.2.20080216.1-0ubuntu1
ttf-bitstream-vera    1.10-7
ttf-dejavu-core    2.23-1
ttf-freefont    20060501cvs-12
ttf-indic-fonts-core    1:0.5.0-0ubuntu1
ttf-kochi-gothic    1.0.20030809-4ubuntu2
ttf-kochi-mincho    1.0.20030809-4ubuntu2
ttf-lao    0.0.20060226-2
ttf-malayalam-fonts    1:0.5.0-0ubuntu1
ttf-opensymbol    1:2.4.0-3ubuntu6
ttf-thai-tlwg    1:0.4.8-1
ttf-unfonts-core    1.0.1-6ubuntu1
tzdata    2008b-1ubuntu1
ubiquity    1.8.7
ubiquity-casper    1.131
ubiquity-frontend-gtk    1.8.7
ubiquity-ubuntu-artwork    1.8.7
ubufox    0.5-0ubuntu1
ubuntu-artwork    41
ubuntu-desktop    1.102
ubuntu-docs    8.04.2~hardy
ubuntu-gdm-themes    0.29
ubuntu-keyring    2008.03.04
ubuntu-minimal    1.102
ubuntu-sounds    0.6
ubuntu-standard    1.102
ubuntu-wallpapers    0.25
ucf    3.005
udev    117-8
ufw    0.16.2
unattended-upgrades    0.30ubuntu1
unzip    5.52-10ubuntu2
update-inetd    4.27-0.6
update-manager    1:0.87.24
update-manager-core    1:0.87.24
update-notifier    0.70.7
update-notifier-common    0.70.7
upstart    0.3.9-2
upstart-compat-sysv    0.3.9-2
upstart-logd    0.3.9-2
usbutils    0.73-5ubuntu2
user-setup    1.16ubuntu5
usplash    0.5.19
usplash-theme-ubuntu    0.18
util-linux    2.13.1-5ubuntu1
util-linux-locales    2.13.1-5ubuntu1
uuid-runtime    1.40.8-2ubuntu2
vbetool    1.0-1.1
vim-common    1:7.1-138+1ubuntu3
vim-tiny    1:7.1-138+1ubuntu3
vinagre    0.5.1-0ubuntu1
vino    2.22.1-1
w3m    0.5.1-5.1ubuntu1
wamerican    6-2.1
wbritish    6-2.1
wget    1.10.2-3ubuntu1
whiptail    0.52.2-11.2ubuntu1
whois    4.7.24
wireless-tools    29-1ubuntu2
wodim    9:1.1.6-1ubuntu6
wpasupplicant    0.6.0+0.5.8-0ubuntu2
wvdial    1.60.1
x-ttcidfont-conf    27
x11-apps    7.3+1
x11-common    1:7.3+10ubuntu10
x11-session-utils    7.3+1
x11-utils    7.3+1
x11-xfs-utils    7.3+1
x11-xkb-utils    7.3+1
x11-xserver-utils    7.3+2
xauth    1:1.0.2-2
xbase-clients    1:7.3+10ubuntu10
xbitmaps    1.0.1-2ubuntu1
xcursor-themes    1.0.1-5ubuntu1
xdg-user-dirs    0.10-1ubuntu1
xdg-user-dirs-gtk    0.7-1
xdg-utils    1.0.2-2
xfonts-100dpi    1:1.0.0-4
xfonts-75dpi    1:1.0.0-4
xfonts-base    1:1.0.0-5
xfonts-encodings    1:1.0.2-3
xfonts-scalable    1:1.0.0-6
xfonts-utils    1:1.0.1-2ubuntu1
xfsprogs    2.9.4-2
xinit    1.0.7-2
xkb-data    1.1~cvs.20080104.1-1ubuntu6
xml-core    0.11
xorg    1:7.3+10ubuntu10
xresprobe    0.4.24ubuntu8
xsane    0.995-1ubuntu1
xsane-common    0.995-1ubuntu1
xscreensaver-data    5.04-4ubuntu1
xscreensaver-gl    5.04-4ubuntu1
xserver-xorg    1:7.3+10ubuntu10
xserver-xorg-core    2:1.4.1~git20080131-1ubuntu9
xserver-xorg-input-all    1:7.3+10ubuntu10
xserver-xorg-input-evdev    1:1.2.0-1ubuntu2
xserver-xorg-input-kbd    1:1.2.2-3ubuntu1
xserver-xorg-input-mouse    1:1.2.3-2
xserver-xorg-input-synaptics    0.14.7~git20070706-1ubuntu4
xserver-xorg-input-vmmouse    1:12.4.3-1ubuntu1
xserver-xorg-input-wacom    1:0.7.9.8-0ubuntu3
xserver-xorg-video-all    1:7.3+10ubuntu10
xserver-xorg-video-amd    2.8.0-7
xserver-xorg-video-apm    1:1.1.1-10
xserver-xorg-video-ark    1:0.6.0-9
xserver-xorg-video-ati    1:6.8.0-1
xserver-xorg-video-chips    1:1.1.1-9
xserver-xorg-video-cirrus    1:1.1.0-8
xserver-xorg-video-cyrix    1:1.1.0-8
xserver-xorg-video-dummy    1:0.2.0-7
xserver-xorg-video-fbdev    1:0.3.1-4
xserver-xorg-video-geode    2.8.0-7
xserver-xorg-video-glint    1:1.1.1-8
xserver-xorg-video-i128    1:1.2.1-4
xserver-xorg-video-i740    1:1.1.0-7
xserver-xorg-video-i810    2:1.7.4-0ubuntu7
xserver-xorg-video-imstt    1:1.1.0-7
xserver-xorg-video-intel    2:2.2.1-1ubuntu12
xserver-xorg-video-mga    1:1.4.8.dfsg.1-1
xserver-xorg-video-neomagic    1:1.1.1-8
xserver-xorg-video-newport    1:0.2.1-4ubuntu1
xserver-xorg-video-nsc    1:2.8.3-2
xserver-xorg-video-nv    1:2.1.8-1ubuntu1
xserver-xorg-video-openchrome    1:0.2.901-0ubuntu4
xserver-xorg-video-psb    0.2.1-1ubuntu3
xserver-xorg-video-rendition    1:4.1.3.dfsg.1-4
xserver-xorg-video-s3    1:0.5.0-4
xserver-xorg-video-s3virge    1:1.9.1-7
xserver-xorg-video-savage    1:2.1.3-5
xserver-xorg-video-siliconmotion    1:1.5.1-3
xserver-xorg-video-sis    1:0.9.3-6
xserver-xorg-video-sisusb    1:0.8.1-9
xserver-xorg-video-tdfx    1:1.3.0-6
xserver-xorg-video-tga    1:1.1.0-9ubuntu1
xserver-xorg-video-trident    1:1.2.4-1
xserver-xorg-video-tseng    1:1.1.1-4
xserver-xorg-video-v4l    1:0.1.1-6ubuntu1
xserver-xorg-video-vesa    1:1.3.0-4ubuntu4
xserver-xorg-video-vga    1:4.1.0-8
xserver-xorg-video-via    1:0.2.2-5
xserver-xorg-video-vmware    1:10.15.2-1ubuntu2
xserver-xorg-video-voodoo    1:1.1.1-5
xsltproc    1.1.22-1ubuntu1
xterm    229-1ubuntu1
xulrunner-1.9    1.9~b5+nobinonly-0ubuntu3
xulrunner-1.9-gnome-support    1.9~b5+nobinonly-0ubuntu3
xutils    1:7.3+10ubuntu10
xutils-dev    1:7.2.ds2-1ubuntu1
yelp    2.22.1-0ubuntu2
zenity    2.22.1-1
zip    2.32-1
zlib1g    1:1.2.3.3.dfsg-7ubuntu1
```