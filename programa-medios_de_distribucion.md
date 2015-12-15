#### Medios de distribución 
   * **Descripción**: Estudio de la conveniencia o no de usar ciertos medios de distribución (CD, DVD, USB, red, etc)
   * **Temas que se tratarán durante la sesión**:
    * Estudiar la conveniencia de usar un DVD frente al CD para Guadalinex v5 como soporte oficial.
    * En el caso de CD, ¿se limita la cantidad de programas o se intenta alguna solución alternativa con varios CDs?
    * Versión del Guadalinex v5 Live para memorias USB.
      * Casos de éxito en otras distros. 
      * Herramientas disponibles. 
      * Mejoras respecto de otras versiones de Guadalinex Live. 
      * Mejoras respecto de otras distros en USB-Live.
    * ¿Tiene sentido una versión preparada para arrancar por red del tipo terminales ligeros (LTSP, TCOS, etc)? 
   * **Conclusiones**:
    * **CD o DVD**
      * ¿Se podría tener ambos?
        * Es complejo por la generación, el testeo y más caro.
        * Se podría instalar guadalinex base para el CD y lo mismo más suplementos para el DVD.
      * Hardy necesita más recursos y es poco probable que los equipos que soporten Guadalinex v5 no tengan DVD.
      * En caso del DVD se instalaría lo del CD más extras, más los repos.
    * **En caso de CD, ¿qué cosas son prescindibles?**:
      * Las herramientas de red son buenas candidatas:
        * Si tienes red, las puedes instalar.
        * Si no tienes red, ¿para qué las quieres?
      * Lista posible:
        * Un sólo cliente de mensajería. Dejar sólo el Pidgin.
        * Gestor de descarga
        * Editor de páginas web
        * XChat
        * Gftp
        * Soundtracker
      * Poner un icono en el menú por cada aplicación que se quite que instale la aplicación.
    * **USB Live**  
      * El tamaño medio actual de los pendrives suele ser de 1 Gb.
      * Cabría el DVD entero.
      * La persistencia de datos es importante.
        * Problema por la vida limitada y poca fiabilidad.
        * Usarlo como un live (sin escritura al disco) hasta que se vaya a cerrar que se guarden los datos del usuario a la partición de datos del USB.
          * Montar la partición de datos del USB en sólo escritura y montado con unionfs para poder trabajar durante la sesión.
    * **Terminales**
      * Parece que falla el tema multimedia y se vé como una tecnología verde. No se vé útil.
    * **Appliance vmware, virtualbox, qemu, etc.**
      * Imágenes preinstaladas y distribuíbles. Muy práctico para los betatesters.
    * **Fuentes de los paquetes en el repositorio.**
    * **Distribuir videotutoriales y ayudas audiovisuales en CD o DVD.**
    * **Distribuir un CD/DVD de software libre para Windows.**
