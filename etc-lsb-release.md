### /etc/lsb-release

- En guadalinex se configura este fichero en el paquete guadalinex-minimal-conf. En el repositorio de Guadalinex v5 puede encontrarse bajo la ruta “guadalinex-minimal-conf/trunk/gcs/conffiles_skel/etc/lsb-release”. Dicho fichero posee información sobre la distribución, en concreto su contenido es el siguiente: 

```
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=8.04
DISTRIB_CODENAME=hardy
DISTRIB_DESCRIPTION="Guadalinex V5"
```

Sólo hace falta modificar la línea "DISTRIB_DESCRIPTION" por lo que queramos poner. A continuación procedemos igual que con los dos archivos anteriores (mtod e issue) movemos el fichero lsb-release original a lsb-release.distrib, creamos el nuestro (lsb-release.personal) para acto seguido crear un enlace directo con el nombre lsb-release que apunta a lsb-release.personal.

```bash
lrwxrwxrwx  1 root root       25 2008-12-23 11:43 lsb-release -> /etc/lsb-release.personal
-rw-r--r--  1 root root       98 2008-06-12 22:29 lsb-release.distrib
-rw-r--r--  1 root root       94 2008-12-23 11:43 lsb-release.personal
```