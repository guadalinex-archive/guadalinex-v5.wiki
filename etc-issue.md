### /etc/issue

- Este fichero contiene el texto, normalmente usado como identificador del sistema operativo, que será mostrado junto al login. Se encuentra en el paquete guadalinex-minimal-conf, el fichero puede encontrarse en "metapkgs/guadalinex-minimal-conf/gcs/conffiles_skel/etc/issue".También tenemos un fichero llamado **issue.net** que es un fichero de texto que contiene un mensaje o una identificación del sistema que será impreso justo antes de que aparezca el indicador de comandos (prompt) de una sesión de telnet. Por lo que también hay que personalizarlo.

Al igual que con el fichero motd, movemos los originales (a .distrib) creamos los nuestros y creamos los enlaces:

```bash
lrwxrwxrwx  1 root root       19 2008-12-23 11:36 issue -> /etc/issue.personal
-rw-r--r--  1 root root       21 2008-06-13 16:14 issue.distrib
lrwxrwxrwx  1 root root       18 2008-12-23 12:47 issue.net -> /etc/issue.net.gv5
-rw-r--r--  1 root root       14 2008-06-13 16:14 issue.net.distrib
-rw-r--r--  1 root root       29 2008-12-23 11:35 issue.personal
```
