#### Instalador

  * **Descripción**: Discusión sobre la estrategia a abordar a la hora de diseñar el nuevo instalador.
  * **Temas que se tratarán durante la sesión**:
    * Descripción del estado actual del instalador.
    * Desarrollos realizados sobre el instalador base (edgy)
       * Compatibilidad con preseed de Debian para la personalización y localización del instalador
       * DiskPreview. Componente para el interfaz que permite la visualización de los datos contenidos en todas la particiones del disco duro __antes__ de realizar la instalación
    * ¿Son todos los desarrollos realizados sobre el instalador base (edgy) deseables en la nueva versión?
    * Debate sobre la mejor estrategia a seguir para el nuevo instalador:
       * Migrar el actual instalador (edgy) al completo a la versión de la distribución base de Guadalinex v5.
       * Migrar tan sólo los desarrollos realizados (preseed y/o DiskPreview) a la versión del instalador de la nueva distribución base.
     * Nuevos requisitos a incluir en el nuevo instalador.
    * Integración con asistente de migración de datos desde Windows (Amigu).

  * **Conclusiones**
    * Se propone trabajar creando una rama en el bazaar de Ubuntu y desarrollar "desde dentro".
    * Intentar contribuir en la rama principal de Ubiquity, aprovechando que los ciclos de desarrollo Guadalinex-Ubuntu están actualmente en paralelo.
      * Analizar los cambios a introducir.
        * Migrar la interfaz de usuario a Glade.
          * Mirar modo no interactivo de Ubiquity.
        * Migrar el widget DiskPreview.
      * Doble estrategia a seguir con estos trabajos: técnica, en tanto que trabajamos con el repositorio oficial de ubuntu; y política, ya que el trabajo realizado directamente con la versión madre incluye un posicionamiento interesante de Guadalinex en su relación con Ubuntu.     
    * Actualización de gv4 a gv5.
    * Actualizador de gv3 a gv5. La gran mayoría de equipos de Educación están con v3.
    * Herramienta de recuperación tras apagado accidental.
      * Se contempla la posibilidad de reinstalar el listado completo de paquetes tras detectar que el sistema está corrupto.
