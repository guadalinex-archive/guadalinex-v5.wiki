

#### Arranque en modo Live 
| Elemento a probar | RC3 | Comentarios |
|-------------------|-----|-------------|
| ¿ El CD/DVD arranca ? | SI | Desde CD y USB  |
| ¿ Aparece algún mensaje de error durante la pantalla de inicio gráfica (<em>splash</em>) ? | NO|  |
| ¿ Llega a verse bien el escritorio? | SI |  |
| ¿ La resolución de pantalla es correcta ? | SI |  |
| ¿ Detecta la red correctamente cuando hay un servidor DHCP disponible ?| SI |  |
| ¿ La lista de paquetes está actualizada ? | SI |  |
| ¿ Sobra algún servicio en background ? | NO |  |

#### Instalación 
| Elemento a probar | RC3 | Comentarios |
|-------------------|------|-------------|
| ¿ Ha podido completar el proceso de instalación? (hasta la expulsión del CD y el rearranque del equipo) | SI | Ver Notas (Tabla de pruebas de instalación). |
| ¿ Se conservan íntegros los demás sistemas operativos ? | SI |  |
| ¿ El menú de arranque (grub) permite acceder a los demás sistemas ? | SI  |  |

| ¿ Se pueden reformatear particiones en... | RC3 | Comentarios |
|-------------------|------|-------------|
| ¿ VFAT ? | SI  |   |
| ¿ NTFS ? (incluyendo las variaciones de Windows Vista) | SI | En el sistema instalado hay que instalar Gpartded para poder redimensionar NTFS |
| ¿ EXT2 ? | SI |  |
| ¿ EXT3 ? | SI |  |
| ¿ ReiserFS ? | SI |  |


| ¿ Hay rastros de archivos temporales en la versión instalada ? | RC3 | Comentarios |
|-------------------|------|-------------|
| /tmp | NO |  |
| resolv.conf | NO |  |


| Pruebas de usuario | RC3 | Comentarios |
|-------------------|------|-------------|
| ¿ El usuario de instalación se ha creado correctamente ? | SI |  |
| ¿ Puede iniciar sesión y acceder a su directorio personal ? | SI |  |
| ¿ Tiene el usuario creado permisos de administración ? | SI |  |
| ¿ Sobra algún usuario ?  | NO |  |
| Caso de haber conservado la partición /home de una versión previa: | |  |
| ¿ Se han conservado los directorios de usuario y su contenido? |SI |  |
| ¿ Conserva su configuración de escritorio ? | SI |  |
| ¿ Observa un comportamiento anómalo de alguna de las aplicaciones que utilizaba en la versión previa? | SI  | Si conservamos /home y formateamos la /, las aplicaciones no incluidas en Gv5, dejan de funcionar, las que están en ambos sistemas funcionan sin problemas. El usuario sigue conservando carpetas, documentos, fondos de escritorio y configuración de barras de tareas. |
| ¿ Son correctos los requerimientos mínimos de hardware especificados ? | SI  |  |



#### Escritorio 

| Pruebas | RC3 | Comentarios |
|-------------------|------|-------------|
| ¿ Es correcto el fondo de pantalla ? | SI |  |
| ¿ Se identifica un portátil y muestra los iconos de gestión de energía ? | SI  |  |
| ¿ Hay un botón que sirva claramente para apagar ? | SI  |  |
| ¿ Hay iconos para las tareas más importantes ? | SI  | Podría ser interesante poner el icono de Evolution también en el escritorio, actualmente solo aparece en la barra de menú |
| ¿ El menú muestra la descripción y el nombre de cada programa ? | SI  | Excepto el icono Sistema->Ayuda->"Acerca de Guadalinex" , que debería poner algo parecido a "Aprenda más acerca de Guadalinex". |
| ¿ Hay alguna aplicación en el menú que no llegue a arrancar correctamente o produzca mensajes de error ? | NO |**Gnome-dictionary** --> No da error en la ejecución de la aplicación pero no tiene conexión con el servidor (no es problema de la aplicación, sino del servidor). |
| ¿ El diálogo de apagado bloquea el uso de las demás ventanas ? | SI |  |



#### Aplicaciones

| Comprobaciones | RC3 | Comentarios |
|-------------------|------|-------------|
| ¿ Están todas las aplicaciones solicitadas ? | SI | Salvo mandvd y avidemux |
| ¿ Hay utilidades para todas las tareas básicas de administración ? | SI | Las incluidas en Gnome + las propias de Gv5 (hermes, firestarter, ndiskgtk, grubaker, etc). |
| ¿ Están traducidas ? | SI |  |
| ¿ Permiten usar caracteres españoles y el euro ? | SI |  |





#### Conectividad ####
|¿ Es posible conectarse a Internet... | RC3 | Comentarios |
|-------------------|------|-------------|
| ¿ Con modem ADSL ? |  |  |
| ¿ Con router ? | SI |  |
| ¿ Con modem RTB ? |  |  |
| ¿ Con WIFI ? | SI |  |
| ¿ Con GPRS/UMTS ? |   |  |

| Navegadores | RC3 | Comentarios |
|-------------------|------|-------------|
| ¿ Están asignados correctamente los tipos MIME en nautilus y en el navegador de Internet ? | SI | Ver las tablas del siguiente apartado para mayor detalle. |
| ¿ Está personalizada la página de inicio del navegador ? | SI |  |
| ¿ Están personalizados los favoritos del navegador ? | SI  |  |







#### Formatos de Audio y vídeo
| ¿ Se pueden reproducir todos los formatos de audio ? | RC2 (Nautilus) | Firefox | Comentarios|
|-------------------|------|----|---------|
| CD de música |   |   |   |
| MP3 | SI | SI |   |
| OGG | SI | SI |   |
| Flac | SI | SI | En ambos casos se abren con VLC.  |
| MPC | SI | NO | **Firefox** no tiene aplicación asociada al tipo de fichero. **Nautilus** Lo abre con rhythmbox en pausa, al presionar el //play// reproduce el último tema que se introdujo en el reproductor. Al cerrar la aplicación y abrirla de nuevo (haciendo doble clic en el fichero) y presionar el //play// lo reproduce con normalidad. |
| AAF |   |   |  |
| WMA | SI | NO |**Firefox** no tiene aplicación asociada al tipo de fichero. **Nautilus** Lo abre con VLC.  |
| APE | NO | NO  | **Nautilus** "//No existe una aplicación instalada para este tipo de archivo.//" **Firefox** no tiene aplicación asociada al tipo de fichero. |
| RealAudio | NO | NO  | **Nautilus** "//No existe una aplicación instalada para este tipo de archivo.//" **Firefox** no tiene aplicación asociada al tipo de fichero. Pero Se puede escuchar con Rhythmbox |

| ¿ Se pueden reproducir todos los formatos de vídeo ? | RC3 (Nautilus)| Firefox | Comentarios|
|-------------------|------|-----|--------|
| DVD CSS (protegido) |   |   |   |
| VideoCD (VCD, SVCD) | SI | SI | Archivos .mpg y .mpeg  |
| CVCD | SI  | SI  |    |
| KVCD | SI  | NO  | Archivos con formato mpeg-2  .m2v ,  **Nautilus** lanza VLC |
| DivX | SI | SI |   |
| Xvid | SI | NO | **Firefox** Abre el reproductor integrado en el navegador pero no llega a reproducir (Se trata de un fichero de 2 GB).  |
| Mpg | SI | SI |   |
| OGG | SI | SI | **Nautilus** lanza rhythmbox, en pausa, al presionar el botón //Play// comienza la reproducción.  |
| WMV | SI | SI |   |
| RealVideo | NO | NO | En ninguno hay aplicación asociada. Si forzamos la apertura con VLC tampoco lo abre.  |
| Quicktime | SI | SI |   |
| H.264 Mpeg 4 (HD Vídeo) | SI  | SI  | Archivos .mp4 **Nautilus** Lo abre con VLC. |  

| ¿ Hay visores/editores para los archivos más usuales ? | RC3 (Nautilus)| Firefox | Comentarios |
|-------------------|------|--------|-----|
| TXT | SI | SI |   |
| PDF | SI | SI |   |
| DOC | SI | SI |   |
| RTF | SI | SI |   |
| XLS | SI | SI |   |
| PPT | SI | SI |   |
| CHM | SI | NO | **Firefox** no tiene aplicación asociada para este tipo de fichero.  |
| ODT | SI | SI |   |
| ODS | SI | SI |   |
| ODP | SI | SI |   |
| PS  | SI  | SI | Tanto  **Nautilus** como **Firefox** lo abren con evince, pero la aplicación se queda "//Cargando...//" y no llegan a verse.  |
| JPG | SI | SI |   |
| PNG | SI | SI |   |
| GIF | SI | SI |   |
| BMP | SI | SI |   |













#### Funcionalidades ####

| Operaciones habituales | RC3 | Comentarios |
|-------------------|------|-------------|
| ¿ Se puede apagar el ordenador ? | SI |  |
| ¿ Se puede suspender y recuperar ? | SI  |  |
| ¿ Se puede hibernar y recuperar ? | SI  |  |
| ¿ Se puede acceder a discos compartidos ? | SI |  |
| ¿ Se puede acceder a impresoras compartidas ? | SI |  |
| ¿ Se pueden compartir discos ? | SI |  |
| ¿ Se pueden compartir impresoras ? | SI |  |
| ¿ Se puede acceder a una disquetera ? |   |  |
| ¿ Se puede acceder a un CD/DVD ? | SI  |  |
| ¿ Se puede acceder a una memoria USB ? | SI  |  |
| ¿ Se puede acceder a otras particiones ? | SI  |  |
| ¿ Funciona bien un ratón (incluida rueda) ? | SI  |  |
| ¿ Se puede configurar una impresora e imprimir ? | SI  | Automáticamente. |
| ¿ Se puede ver la TV (digital/analógica) con una sintonizadora ? |   |  |
| ¿ Funciona la aceleración 3d en hard soportado ? | SI  |  |
| ¿ Se puede acceder a las fotos al conectar una cámara digital ? |   |  |
| ¿ Se puede acceder a ficheros al conectar un reproductor MP3 ? | SI |  |
| ¿ Se puede gestionar la música/fotos/video al conectar un iPod ? |   |  |
| ¿ Se puede grabar DVD/*VCD a partir de ficheros de video ? | NO  | La versión de brasero instalada no incluye la funcionalidad |
| ¿ Se puede copiar un CD de datos ? | SI |  |
| ¿ Se puede grabar un DVD de datos ? | SI |  |
| ¿ Se pueden hacer copias de seguridad de vídeos en DVD ? | SI  | Creamos un DVD de datos e incluimos los vídeos a guardar. |
| ¿ Se puede grabar sonido con el micrófono ? | SI  | Configurándolo previamente en el control de volumen. |
| ¿ Se puede usar una webcam ? | SI | Con webcam soportadas. |
| ¿ Se detectan dispositivos por Bluetooth ? | SI  |  |
| ¿ Se pueden transferir ficheros por Bluetooth ? | SI | Desde el PC hacia el dispositivo y viceversa. |
| ¿ Se puede usar un teléfono móvil como módem vía Bluetooth ? |   |  |
| ¿ Se pueden sincronizar agendas/contactos/tareas con una PDA/Smartphone ? |   |  |





#### Aspecto

| Personalización de Guadalinex | RC3 | Comentarios |
|-------------------|------|-------------|
| ¿ Está personalizada la pantalla de ISOLINUX ? | SI  |  |
| ¿ Está personalizada la pantalla de USPLASH ? | SI |  |
| ¿ Está personalizada la pantalla de inicio de Gnome ? | SI |  |
| ¿ Está personalizada la pantalla de login (GDM) ? | SI  |  |
| ¿ El tema de Gnome es acorde con el escritorio ? | SI |  |
| ¿ Está personalizada la página de inicio del navegador ? | SI  |  |
| ¿ Está personalizada la página de prueba de impresión ? | SI |  |
| ¿ Hay ejemplos de varios tipos de fichero en el directorio de usuario ? | SI | En ~/Documentos/Ejemplos/ hay una muestra de .pdf, .odt y .ods. En ~/Imágenes .jpg .svg. |
| ¿ Estan disponibles los tipos de letra requeridos ? | SI  |  |
| ¿ Se encuentran configurados los tipos de letra por defecto adecuados ? | SI |  |


#### Accesibilidad

| Ayudas del sistema | RC3 | Comentarios |
|-------------------|------|-------------|
| ¿ Está incluido el sintetizador de voz en español ? | SI |  |
| ¿ Está incluido el magnificador ? | SI |  |
| ¿ Está incluido el teclado en pantalla ? | SI  |  |
| ¿ Es fácil habilitar las opciones de accesibilidad ? | SI |  |
| ¿ Existe el perfil de accesibilidad adecuado ? | SI  |  |






#### Varios

| Otras pruebas | RC3 | Comentarios |
|-------------------|-----|--------------|
| ¿ Son correctas las fuentes de paquetes (/etc/apt/sources.list) ? | SI  |  |
| ¿ Hay rastros de ficheros temporales o datos sobrantes ? | NO |  |












#### NOTAS 


##### Tabla Pruebas de instalación 

|Situación previa del sistema | ¿Instala? | Comentarios |
|-----------------------------|-----------|-------------|
|Windows XP en todo el disco| SI | Redimensiona gráficamente la partición.|
|Windows Vista en todo el disco | SI | Redimensiona gráficamente la partición.|
|Windows XP + Espacio vacío | SI | Da la opción de redimensionar la partición de windows gráficamente.|
|Windows XP + Gv5| SI| Redimensiona la partición /home correpondiente a la Gv5 instalada para meter la instalación nueva.|
|Windows XP + Gv5 (aprovechar particiones existentes)| SI | Muestra la tabla de particiones (como si fuese manual) para que se elijan las opciones deseadas.|
|Windows XP * Gv4.2 (conservando /home)| SI | Redimensiona el home de Gv4.2 para instalar el nuevo sistema y se reutiliza el home de la versión anterior formateando la raíz. Funcionan todas las aplicaciones comunes entre Gv4.2 y Gv5, además de mantenerse la configuración del escritorio, accesos directos y documentos.|
|"Instalación guiada usando todo el disco."| SI | Ningún problema.|