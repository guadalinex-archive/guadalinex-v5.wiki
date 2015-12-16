### /etc/motd

- motd son siglas de Message Of The Day, el contenido de este fichero es mostrado tras hacer login de forma correcta en el sistema operativo Guadalinex. En Guadalinex, este fichero se modifica en el paquete “guadalinex-artwork”, en concreto, el fichero en el repositorio se encuentra en “metapkgs/guadalinex-artwork/gcs/conffiles_skel/etc/motd”

Junto a éste fichero también se puede encontrar motd.tail. motd.tail hace lo mismo que motd, la diferencia es que éste se mostrará después que el motd sea mostrado.

Como norma general, movemos el fichero original (motd) a .distrib u orig (motd.distrib), a continuación creamos el fichero de nuestra distribución (motd.personal) y por último creamos un enlace llamado motd que apunta a nuestro fichero personalizado.

      lrwxrwxrwx  1 root root       18 2008-12-23 11:32 motd -> /etc/motd.personal
      lrwxrwxrwx  1 root root       13 2008-12-23 12:47 motd.distrib 
      -rw-r--r--  1 root root       35 2008-12-23 11:31 motd.personal
      lrwxrwxrwx  1 root root       23 2008-12-23 11:48 motd.tail -> /etc/motd.tail.personal
      -rw-r--r--  1 root root      346 2008-10-01 16:37 motd.tail.distrib
      -rw-r--r--  1 root root      222 2008-12-23 11:47 motd.tail.personal
