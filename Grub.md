### GRUB
- El "Grub" es el gestor de arranque usado por "Guadalinex" y lo primero que aparece (tras la BIOS) al arrancar un equipo instalado con ésta o una derivada. Por esta razón es otro elemento visible que querremos personalizar. 

La personalización hecha para "Guadalinex" consiste en cambiar el título de la entrada para el nuevo sistema instalado y aquellos que se encontraran, aparte de ponerle una imagen de fondo. 

Ambos cambios se pueden ver en el archivo de configuración del "grub" del sistema instalado en: 

    /boot/grub/menu.lst

El nombre de la distribución, en nuestro caso Guadalinex v5, lo coje ubiquity y lo coloca automáticamente en las correspondientes entradas del menu.lst.
El proceso que realiza ubiquity para actualizarlo es realizar un update-grub y automáticamente coge del /etc/lsb-release el nombre de la distribución.

Para tocar las demás cosas, como por ejemplo, traducir algun texto, podemos hacerlo desde el fichero de ubiquity encargado de realizar la instalación de gestor de arranque Grub. Éste fichero es el siguiente:

    apps/ubiquity/trunk/d-i/source/grub-installer/grub-installer

Acerca de la configuración del instalador de Guadalinex se hablará posteriormente en el apartado dedicado al instalador Live.
