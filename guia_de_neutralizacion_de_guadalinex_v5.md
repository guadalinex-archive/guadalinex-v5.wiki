## Guía de neutralización de guadalinex 

### Introducción 
Esta guía pretende orientar al usuario a la hora de personalizar una Guadalinex V5 ya sea para usarla de forma personal o para construir una distribución nueva partiendo de esta. Se detallarán aquí qué ficheros y desarrollos intervienen en este proceso así como los paquetes que los proveen. 


### Nombre de la distribución 

A lo largo de una distribución podemos encontrar en varios lugares el nombre de esta. A continuación se describe los lugares con mayor relevancia que pueden y deben ser cambiados:

  * **/etc/motd** **M**essage **O**f **T**he **D**ay, el contenido de este fichero es mostrado tras hacer login de forma correcta en el sistema operativo. En Guadalinex, este fichero lo provee el paquete **guadalinex-artwork**, en concreto, el fichero en el repositorio se encuentra en “metapkgs/guadalinex-artwork/gcs/conffiles_skel/etc/motd”

Junto a este fichero también se puede encontrar motd.tail. motd.tail hace lo mismo que motd, la diferencia es que éste se mostrará después que el motd sea mostrado. 

Como norma general, movemos el fichero original (motd) a .distrib u orig (motd.distrib), a continuación creamos el fichero de nuestra distribución (motd.personal) y por último creamos un enlace llamado motd que apunta a nuestro fichero personalizado.

```bash
lrwxrwxrwx  1 root root       18 2008-12-23 11:32 motd -> /etc/motd.personal
lrwxrwxrwx  1 root root       13 2008-12-23 12:47 motd.distrib 
-rw-r--r--  1 root root       35 2008-12-23 11:31 motd.personal
lrwxrwxrwx  1 root root       23 2008-12-23 11:48 motd.tail -> /etc/motd.tail.personal
-rw-r--r--  1 root root      346 2008-10-01 16:37 motd.tail.distrib
-rw-r--r--  1 root root      222 2008-12-23 11:47 motd.tail.personal
```

  * **/etc/issue** Este fichero contiene el texto, normalmente usado como identificador del sistema operativo, que será mostrado junto al login. Lo provee el paquete **guadalinex-minimal-conf**, el fichero puede encontrarse en “metapkgs/guadalinex-minimal-conf/gcs/conffiles_skel/etc/issue”. aqui también tenemos un fichero llamado **issue.net** que es un fichero de texto que contiene un mensaje o una identificación del sistema que será impreso justo antes de que aparezca el indicador de comandos (prompt) de una sesión de telnet. Por lo que también hay que personalizarlo.

Al igual que con el fichero motd, movemos los originales (a .distrib) creamos los nuestros y creamos los enlaces:

```bash
lrwxrwxrwx  1 root root       19 2008-12-23 11:36 issue -> /etc/issue.personal
-rw-r--r--  1 root root       21 2008-06-13 16:14 issue.distrib
lrwxrwxrwx  1 root root       18 2008-12-23 12:47 issue.net -> /etc/issue.net.gv5
-rw-r--r--  1 root root       14 2008-06-13 16:14 issue.net.distrib
-rw-r--r--  1 root root       29 2008-12-23 11:35 issue.personal
```

  * **/etc/lsb-release** - En guadalinex se configura este fichero en el paquete **guadalinex-minimal-conf**. En el repositorio de Guadalinex V5 puede encontrarse bajo la ruta “guadalinex-minimal-conf/trunk/gcs/conffiles_skel/etc/lsb-release”. Dicho fichero posee información sobre la distribución, en concreto su contenido es el siguiente:
<code bash>
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=8.04
DISTRIB_CODENAME=hardy
DISTRIB_DESCRIPTION="Guadalinex V5"
</code>

Sólo hace falta modificar la línea "DISTRIB_DESCRIPTION" por lo que queramos poner y procedemos igual que con las otras.

```bash
lrwxrwxrwx  1 root root       25 2008-12-23 11:43 lsb-release -> /etc/lsb-release.personal
-rw-r--r--  1 root root       98 2008-06-12 22:29 lsb-release.distrib
-rw-r--r--  1 root root       94 2008-12-23 11:43 lsb-release.personal
```

### Imagen

