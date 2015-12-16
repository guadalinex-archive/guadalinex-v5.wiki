### Fondo de escritorio

Tanto el fondo de escritorio, como los colores primario y secundario del fondo se indican en Gconf.

Gconf es el "registro" de configuraciones de Gnome.

En este registro  se guarda que archivo se cogerá como imagen de fondo del escritorio (entre otras muchas cosas). Y lo hace concretamente en la clave "''/desktop/gnome/background/picture_filename''", que para Guadalinex V5 tiene el valor "''/usr/share/backgrounds/guadalinex_v5_bg.jpg''". Podemos ver los valores relacionados con el fondo dentro del fichero "''/usr/share/gconf/defaults/50_guadalinex-artwork''":

```
  /desktop/gnome/background/picture_filename	/usr/share/backgrounds/guadalinex_v5_bg.png
  /desktop/gnome/background/secondary_color	#3690DC
  /desktop/gnome/background/primary_color		#3690DC
  /desktop/gnome/background/picture_options	stretched
  /desktop/gnome/interface/gtk_theme		Guadalinex
  /desktop/gnome/interface/icon_theme		Guadalinex
  /apps/gnome-session/options/splash_image	splash/guadalinex-splash.png
  /apps/gnome-session/options/show_splash_screen	true
  /apps/panel/toplevels/top_panel_screen0/background/type		color
  /apps/panel/toplevels/top_panel_screen0/background/color	#d4e5ff'
  /apps/panel/toplevels/top_panel_screen0/background/opacity      39321
  /apps/panel/toplevels/bottom_panel_screen0/background/type	color
  /apps/panel/toplevels/bottom_panel_screen0/background/color	#d4e5ff
  /apps/panel/toplevels/bottom_panel_screen0/background/opacity   39321
```
Dichos valores podemos cambiarlos para todo el sistema modificando el citado fichero. En guadalinex se toca el fichero desde el paquete guadalinex-artwork.