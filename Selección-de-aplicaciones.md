## Selección de aplicaciones

¡Bienvenido!

A continuación verás las posibles opciones que se están barajando incluir en la distribución Guadalinex V5. Cada título corresponde a una funcionalidad (Gestor de descargas, correo electrónico, ...) y en las tablas cada fila representa a un candidato.

¡Siéntete libre de añadir cualquier funcionalidad o aplicación!

Los criterios que deben guiar la selección definitiva son:
  * Ser estables. Evitar la tentación de incluir programas beta sólo porque hacen más cosas.
  * Tener una interfaz pulida, amigable e integrada en Gnome
  * Estar traducidos a español (o ser fácilmente traducibles)
  * Herencia: ante dos aplicaciones similares, mejor conservar la que ya se ha usado en versiones anteriores

  Los candidatos preferidos están marcados en negrita.

### Básico 
#### Navegador web 
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| firefox3 (beta5, rc...) | Más rápido, más "seguro", consume menos recursos, tiene nuevas funcionalidades y diversas mejoras. En definitiva, todo lo que una nueva versión suele conllevar. | Incompatibilidades con ciertos add-ons. Estado BETA |
| firefox2 | Versión más que probada y que cumple bien lo esperado del navegador. | Versión antigua. |

  Esperaremos a la versión estable de Firefox 3.


#### Correo electrónico 
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **evolution** | Cliente por defecto en Gnome, tradición de uso | Tamaño (105mb) |
| thunderbird| Más completo en características, más estable, también es lector de RSS, podría ser una buena baza para nuevos usuarios que migrasen de otros sistemas operativos donde ya lo usen. | Obligaría a los usuarios a migrar sus anteriores correos desde Evolution |


  Tras barajar la opción de Thunderbird frente a evolution se descarta el cambio. Thunderbird aún no tiene unos mínimos de accesibilidad.

#### Reproducción de audio 
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **rhythmbox** | Cumple todos los requerimientos que se esperan de un reproductor de audio. Tradición de uso. | |
| songbird | Reproductor de nueva generación lleno de __features__, muy __eyecandy__ (interfaz gráfica muy atractiva) | No está en los repositorios (está empaquetado en 'getdeb.net'), hay que seleccionar el Español manualmente desde un menú y entonces lo descarga de internet |
| exaile | Reproductor muy parecido a 'rhythmbox' pero más potente y más __eyecandy__. | |
| amarok | | Requiere QT/KDE |
| banshee | | No aporta nada que no aporte rhythmbox |

  Pendiente de debate entre rhythmbox y exaile.

#### Reproducción de video 

| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| totem | Simple y funcional, tiene una interfaz por defecto bastante familiar. Tradición de uso. | |
| mplayer | Liviano y muy robusto. | Interfaz por defecto quizás poco amigable. |
| **vlc** | Liviano, robusto y muy compatible. | Interfaz por defecto quizás poco amigable. |

  VLC es el reproductor seleccionado por su funcionalidad y compatibilidad.

#### Clientes P2P
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **transmission** (torrents) | Gestor por defecto en Ubuntu, tradición de uso | Tiene bastantes cadenas sin traducir aun |
| deluge (torrents) | Más completo y mas traducido que 'transmission', considerado el mejor. | |
| **amule** (emule) | Cliente de emule por excelencia | |

  Optamos por Transmision para Torrents, que es el cliente por defecto de Ubuntu, y amule para los e2k por falta de mejor opción.

#### Clientes de mensajería instantanea 
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **amsn** | Tiene más funcionalidades que pidgin sobre el protocolo MSN | |
| **pidgin** (antes Gaim) | Soporta la mayoría de protocolos | |
| xchat | Cliente exclusivo de IRC | Está funcionalidad ya la provee 'pidgin' |

  Pidgin y Amsn irán de serie.

#### Software de grabación CD/DVD 
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **brasero** | Interfaz familiar, simple, claro y funcional | |
| k3b | Igual que 'brasero' añadiendo algunas funcionalidades como extraer cds de audio | Requeriría librerías de KDE|
| **nautilus-cd-burner** | Funciona perfectamente para todos los usos. Su uso es lo más intuitivo. | Concepto de uso no tan familiar para los usuarios como las otras 2 alternativas |

  Brasero es la mejor opción. K3B irá aparte como suplemento.

#### Visor de imágenes
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| f-spot | | Usa librerias de 'mono' y estas van a ser quitadas por problemas de espacio |
| **gthumb** | Sencillo y funcional, cubre todas las necesidades de un visor de imágenes. | |  

En Guadalinex v4 estaban incluidas las 2 aplicaciones, pero quizá con 'gthumb' basta, ya que cubre todas las funcionalidades de 'f-spot'.

  Gthumb vendrá de serie y f-spot como Suplemento.  

#### Edición de imágenes
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **gimp** | Es un editor profesional lleno de funcionalidades | Ocupa bastante y quizás sea demasiado potente/complejo para usuarios domésticos. |
| **gnupaint** | Sencillo y funcional. Asequible para un usuario doméstico. | Quizá demasiado 'light' |
| inkscape | Es un buen editor de gráficos vectoriales | No es un tipo de editor habitual en gente no profesional. |

  La edición de imágenes es básico, y por ello se incluirá GnuPaint. GIMP e Inkscape serán opcionales, pero si queda espacio en el CD, vendrán de serie.

#### Extracción de audio
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **sound-juicer** | Tradición de uso, es simple, fácil de usar y cumple bien sus funciones. | |
| goobox | Mismas cualidades que 'sound-juicer', podría ser una buena alternativa si sound-juicer no fuera bien | |
| grip | Muy configurable | Quizá demasiado complejo o no lo suficientemente sencillo para los usuarios |

  Soundjuicer, configurado por defecto para extraer a MP3. Está integrado con nautilus.


### Importante

#### Creación de DVDs 
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **devede** | Ligero, configurable y sencillo | En caso de no optar por él, depende de 'mplayer'. Quizá es demasiado simple |
| qdvdauthor | Intuitivo y facil de usar. Permite generar menús para el DVD | Está hecho en 'qt' aunque no usa librerías de KDE |
| mandvd | Muy intuitivo y fácil de usar. Tiene una interfaz muy eyecandy. | Está hecho en 'qt' aunque no usa librerías de KDE. No está en los repositorios oficiales (está en debian-multimedia por ejem.) |

#### Edición de audio
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **audacity** | Tradición de uso. Está traducido. | |
| rezound | Simple, muy completo, traducido. | La interfaz gráfica recuerda a Win32. |
| traverso | Interfaz atractiva, completo. | No está en los repos de Ubuntu, está en los de Debian sid |

  Audacity es el elegido.

#### Sintonización de TV (dvb)
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **Me TV** | Para Gnome, está en Launchpad ([Me TV](https://launchpad.net/me-tv)|  |
| kaffeine | | Es más que un sintonizador de 'tv', es una especie de mediacenter. Requiere librerías de KDE. |
| klear | Sencillo y funcional. | Requiere librerías de KDE. |

  Seleccionado a priori Me TV, pendiente de algunas pruebas.

#### Webcam
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **cheese** | Integración con gnome | |
| camorama | | |

  Cheese tiene las funcionalidades básicas y efectos interesantes, además de estar integrado en Gnome.

#### Edición de video
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **avidemux** (lineal) | Tradición de uso. | Sin traducir. |
| **cinelerra** (no lineal) | Muy potente | Quizás demasiado complejo. No está en los repositorios, está empaquetado [[por ahí](http://www.cesarius.net/instalar-cinelerra-en-ubuntu-804-hardy-heron/) pero da problemas para instalar en hardy. |
| kino (lineal) | Intuitivo, sencillo de usar y medianamente potente. Cubriría las necesidades de un usuario domestico. Está bien traducido | Tiende a fallar por problemas de memoria |
| kdenlive (no lineal) | Muy potente pero a la vez no muy complejo. Es una buena opción para alguien que quiera hacer algo más serio. | Requeriría librerías de KDE. Quedan cadenas por traducir. |
| lives (no lineal) | Es potente y tiene muchos efectos. | No está en los repositorios y la versión empaquetada de 'getdeb.net' parece que no está muy conseguida. No está traducido. |
| pitivi (lineal) | Sencillo de usar. Está traducido. | Simple, demasiado básico quizás. |
| **Open Movie Editor** (no lineal) | Potente y fácil [(Open Movie Editor)](http://www.openmovieeditor.org/)|  |

  Avidemux irá de serie, por cumplir con las funciones básicas. Open Movie Editor/Cinelerra irá en suplementos.


### Suplementario

#### Edición de música
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| soundtracker | Tradición de uso. Está bien traducido. | Interfaz compleja. |
| jokosher | Interfaz amigable, de uso mas sencillo para usuarios no iniciados. | No está traducido totalmente. Menos potente que soundtracker. |
| aldrin | Es potente y la interfaz es más agradable que la de 'soundtracker'. | No está empaquetado. |
| chibitracker |  | |

  Al suplemento irá un surtido de aplicaciones como Soundtracker, Hydrogen, Terminatorx, Mixx, RoseGarden 

#### Editor HTML
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **kompozer** | Es visual (wysiwyg), más enfocado para usuarios no experimentados en desarrollo web. | Para ponerlo en español hay que instalar una extensión, pero esto ya se trató para 'Guadalinfo' y tenemos la misma versión que en hardy ya empaquetada en español. |
| bluefish | Es bastante potente. | Está más orientada a desarrolladores. |

  Kompozer irá a Suplementos.

#### Gestor de descargas web

| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **d4x** | Interfaz gráfica intuitiva, tradición de uso | Tiene bastantes cadenas sin traducir aun |
| aria | Interfaz gráfica simple e intuitiva, está traducido | Interfaz gráfica hecha en Tk rompe con la estética del escritorio |
| wxdfast | Interfaz gráfica simple e intuitiva, quizás es el balance entre 'd4x' y 'aria' | Está casi totalmente traducido aunque tiene cadenas mal traducidas. No está en los repositorios pero está en 'getdeb.net' |
| gwget | http://forja.guadalinex.org/webs/guadaqual/view.php?id=1703 |  |

A cualquiera de los gestores de descarga web les sería un buen complemento el plugin de firefox 'flashgot'.

  Seleccionamos Gwget, está en castellano, con desarrolladores españoles, es simple y funciona. Integrado con el plugin fireget

#### Lector de RSS
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **liferea** | Tradición de uso | |
| thunderbird | Si se tomase como gestor de correo, tendríamos 2 funcionalidades en una sola aplicación de 5mb. | |

Quizá deberíamos pensar en si merece la pena tener un lector de RSS local, ya que la tendencia es ir usando los online como 'Google Reader'.

  Liferea irá como suplemento

#### Scanner
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **xsane** | Tradición de uso y poca competencia | - |

#### Aplicaciones exclusivas del Sistema Live
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| GRU | | |

#### Miscelánea 
| **Candidato** | Comentarios |
|---------------|---------------|
| nautilus-image-converter | Ayuda a redimensionar y retocar imágenes. A Suplementos junto con otros plugins para nautilus |
| ekiga | Es importante que esté. Se considera lo bastante importante como para incluirlo |
| informe-hardware | Imprescindible para dar soporte. Se incluye. |
| grubaker | Editar el menú de inicio es fundamental. A falta de opción mejor, se queda. |
| watermain | Es mas simple y configurable que "Origenes de software" (con las urls __hardcoded__). Se queda. |
| ndisgtk | Es importante. Se queda. |
| firestarter | Se incluye, por lo importante que es la seguridad. |
| apt urls (xapi) |Fundamental que exista una compatibilidad con urls de tipo apt:// |
| Mobile Media Converter | Todo el mundo tiene movil, no ?. Parece que necesita un ffmpeg con problemas de licencia |
| [COMPI](http://forja.guadalinex.org/webs/compi/) (Comunicador Pictográfico) | Un comunicador para facilitar el habla a discapacitados |
| Lemurae | Diccionario online (Pasa al CD de suplementos) |


 [Aquí](http://nautilus-scripts.javielinux.com/) podemos encontrar más nautilus-scripts que pudieran ser útiles.

### Descartado

#### Sintonización de TV (analógica)
| **Candidato** | **Ventajas** | **Inconvenientes** |
|---------------|---------------|---------------|
| **tvtime** | Es la única alternativa gtk sensata | |
| kdetv | | Requeriría librerías de KDE |
| t-loleo | Demostración de que las voces de festival existen !. Ocupa poco. Se incluye de serie para que se conozcan la voces sintéticas incluidas | Problemas de inestabilidad, se descarta de momento |

  Dado que desaparecerá en breve, se considera prescindible.
