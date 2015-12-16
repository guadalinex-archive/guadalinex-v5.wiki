#### Descripción

Para esta edición de Guadalinex V5 hemos dado un giro a dos de los subproyectos menos conocidos: Guadalinex Mini y el Instalador en red.

Guadalinex Mini había aumentado sus requisitos mínimos hasta unos valores bastante altos y no cumplía su función como sistema operativo orientado a equipos desfasados. 

El instalador en red tampoco ha alcanzado la difusión y uso que esperábamos, quizás debido a la complejidad necesaria para desplegarlo.

Así que ambas iniciativas convergerán ahora en un instalador mínimo -en modo texto- que permita tener un sistema básico en el disco duro rápidamente. A continuación este sistema básico conectará a una dirección de Internet donde estarán disponibles varios perfiles de software: Guadalinex Completa, Mini, Servidor... (la cantidad y tipo está por definir).

Al seleccionar uno de estos perfiles, se descargarán e instalarán los paquetes necesarios para convertir ese sistema básico en el perfil elegido (un servidor, una guadalinex normal, una mini...).

Para descargar el CD haga click [[aquí.|http://www.guadalinex.org/descargador/index.php?nombre=guadalinex-minima-v5.iso]]


#### Paso a paso

Los pasos de arranque e instalación en detalle serán:

  * Arranque con CD
  * Instalación de esta Guadalinex Base en el disco duro
  * Primer arranque
  * Confirmación y/o configuración de la conexión a Internet
  * Confirmación de la URL de descarga de la lista de perfiles (ver más abajo)
  * Conexión a internet y descarga de la lista de perfiles
  * Selección de un perfil desde el __Menú de selección de perfiles__, si solo hay una opción, instalar sin más.
  * Instalación del perfil elegido
  * Rearranque






#### Formatos y URLs

El __Selector de Perfiles__ descargará la lista de posibles perfiles desde una URL (que el usuario puede alterar manualmente):

  http://www.guadalinex.org/distro/V5/perfiles/index

Es un fichero de texto plano -dependiente de la versión- donde encontraremos:

  * Comentarios que comienzan por # 
  * Líneas en blanco (a ignorar)
  * Perfiles de instalación remota. Estos contienen estos datos separados por punto y coma (";"):
    * Descripción del perfil (__guadalinex completa, servidor__...)
    * URL del fichero __sources.list__ que se utilizará. Si está en blanco se usa el actual.
    * URL de la lista de paquetes a instalar

Ejemplo:

      #Lista de perfiles para tele instalacion de Guadalinex
      Guadalinex V5 básica;http://www.guadalinex.org/distro/V5/perfiles/sources.list;http://www.guadalinex.org/distro/V5/perfiles/g-basica.profile
      Guadalinex V5 completa;http://www.guadalinex.org/distro/V5/perfiles/sources.list;http://www.guadalinex.org/distro/V5/perfiles/g-completa.profile
      Guadalinex V5 servidor;http://www.guadalinex.org/distro/V5/perfiles/sources.list;http://www.guadalinex.org/distro/V5/perfiles/g-server.profile
