### Paneles
Para configurar los paneles de Gnome según nuestras necesidades, debemos configurarlos para un usuario de prueba y capturar, dicha configuración. Esto cogerá tanto los applets, como su posición, el tamaño, color y demás propiedades del panel. 
Una vez tenemos configurado el panel a nuestro gusto, solo tenemos que volcar la información a un archivo: 
```
  gconftool-2 --dump /apps/panel > /usr/share/gnome/panel.entries
```
Para después incluirlo en el fichero "/usr/share/gconf/defaults/50_guadalinex-artwork". 
