### Temas
Se puede seleccionar un tema incluyendo la clave de gconf correspondiente en el mismo fichero mencionado en apartados anteriores: "/usr/share/gconf/defaults/50_guadalinex-artwork".
```
  /desktop/gnome/interface/gtk_theme              Guadalinex
  /desktop/gnome/interface/icon_theme             Guadalinex
```
Aunque esta es la forma usada en Guadalinex, también pueden cambiarse los temas haciendo uso de gconftool-2: 
```
  $ gconftool-2 --direct --config-source xml:readwrite:/etc/gconf/gconf.xml.defaults --type string --set /apps/metacity/general/theme "Guadalinex"
  $ gconftool-2 --direct --config-source xml:readwrite:/etc/gconf/gconf.xml.defaults --type string --set /desktop/gnome/interface/gtk_theme "Guadalinex"
  $ gconftool-2 --direct --config-source xml:readwrite:/etc/gconf/gconf.xml.defaults --type string --set /desktop/gnome/interface/icon_theme "Guadalinex"
```

Eso sí, debemos asegurarnos de que exista el tema seleccionado en:
```
  /usr/share/icons/[TEMA]
  /usr/share/themes/[TEMA]
```

Tema de iconos y tema de Gtk respectivamente. El del gestor de ventanas ("Metacity") se debería encontrar en: 

  * /usr/share/themes/[TEMA]/metacity-1/metacity-theme-1.xml

Así como sucedía con el tema para el GDM, no vamos a explicar cómo se crearía o modificarían estos temas pero puede consultarse aquí:
* http://live.gnome.org/GnomeArt/Tutorials/GtkThemes
* http://live.gnome.org/GnomeArt/Tutorials/IconThemes
* http://developer.gnome.org/doc/tutorials/metacity/metacity-themes.html

[[Mozilla Firefox]]
