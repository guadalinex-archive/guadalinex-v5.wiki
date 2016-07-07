### Unionfs 

- Ya explicamos antes lo que es un sistema de ficheros, así que iremos directamente a explicar las peculiaridades de éste en concreto. 

Si un sistema de ficheros estándar (ext3, xfs, vfat, ntfs, etc) interpreta y traduce los clusters, sectores y bytes en ficheros y directorios, el unionfs lo que hace es interpretar dos o más directorios, con su contenido, y mostrarlos superpuestos como otro directorio, con su contenido. 
Pero el contenido de este último directorio resultante es la diferencia entre los directorios que se está interpretando. 

Para verlo más claro, tenemos el siguiente gráfico:
<img src="/guadalinex-archive/guadalinex-v5/wiki/media/curso-distribuciones/03_unionfs_01.png" height="213 " width="350" alt="Abstracción del funcionamiento del Unionfs y su vista resultante para el usuario y las aplicaciones" title="Abstracción del funcionamiento del Unionfs y su vista resultante para el usuario y las aplicaciones" />



