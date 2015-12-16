### Squashfs + Unionfs
- Hace ya algún tiempo que se viene usando el "squashfs" para los sistemas live, por razones obvias. Pero usar sistemas de ficheros y dispositivos de "sólo lectura" tiene bastantes limitaciones. 

Por ejemplo, no podemos modificar configuraciones de programas o instalar nuevas aplicaciones. Eso sin contar con que preparar el sistema para funcionar en modo live se vuelve algo bastante complejo y lioso.

Con la suma de “Squashfs” y “Unionfs”, conseguimos meter una distribución entera en un CD y conseguir arrancarlos en modo live, de forma sencilla y pudiendo escribir sobre la distro (cambiar configuraciones a programas, instalar aplicaciones, etc). Esto aporta un enorme valor añadido a nuestra distribución y facilita mucho la tarea de mantenimiento y mejoras del propio sistema live.

