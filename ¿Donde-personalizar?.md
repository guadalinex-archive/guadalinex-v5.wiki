###  Dónde Personalizar

Ya hemos estado viendo algunos sitios donde se puede modificar el sistema live, pero vamos a mencionar alguno más en esta sección. Éstos serían cosas bastante específicas del sistema live como las siguientes:

  * **Usplash**: En el capítulo dedicado a los aspectos modificables de la distro, se ha comentado ya como se cambia o personaliza el "usplash", pero lo que queremos recalcar aquí es que es en el sistema en donde se genera la distribución, donde tiene que estar instalada esa imagen a usar para el "usplash".

Es decir, si nosotros tenemos un ordenador con un sistema linux instalado, en el que hemos instalado el "genlive" y demás paquetes para generar una distribución, es en ese sistema en donde tendremos que instalar ese paquete recompilado del "usplash". 

Por supuesto, la distribución debe llevar el paquete ya modificado, también. 

  * **[initramfs]/scripts/live-bottom/hacks**: Este script se encuentra dentro del "initramfs" y su función es facilitarnos el añadir cambios de prueba o no estándares, para el arranque del sistema live.
 
Algunos ejemplos de esto pueden ser, añadir un icono al escritorio del usuario que se arranca, lanzar un servicio ("SAMBA", "apache", etc) antes de abrir la sesión del usuario. Cambiar el escritorio con que se inicia la sesión del usuario, etc.

  * **/etc/mkinitramfs/initramfs.conf**: En este archivo existe una variable que se puede configurar, que es el nombre que tendrá el usuario al arrancar el sistema live. La variable es "USERNAME=". 

