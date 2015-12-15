#### Compatibilidad con hardware nuevo

  * **Descripción**: Mesa abierta a la definición del nuevo hardware a soportar por el sistema de detección de hardware de Guadalinex (Hermes).
  * **Temas que se tratarán durante la sesión**:
    * Nuevos dispositivos a soportar.
    * Compatibilidad con otras distribuciones (Debian, Ubuntu, etc).
    * Simulador de dispositivos para ayudar al desarrollo.
    * Web de recepción de datos sobre hardware. 
    * Sincronización con nuevos núcleos para el soporte de nuevo hardware.

  * **Conclusiones**
     * Nuevos dispositivos a soportar.
      * usb_suspend activada en el kernel de feisty. Funciona correctamente en Gutsy y Hardy (suponemos).
      * ¿intel chipset 4965 incluido en la 2.6.24? funcionan parcialmente.
      * Problemas con las 802.11n, funcionan parcialmente.
      * Impresoras láser HP con problemas de firmware. Se supone resuelto en Hardy.
      * Problemas con las webcam integradas okam chip.
      * Mirar la infraestructura de backports de módulos de Gutsy.
      * Problemas con la VPN de la Junta y el "huevo" de Vodafone. 
          - No se puede modificar el AP para utilizar el de la junta. Este cambio afecta en principio sólo a la cadena ATX de conexión.
          - Wvdial no funciona con este tipo de conexiones.
      * Las tarjetas Atheros no funcionan con WPA a través de NetworkManager.
        - Una posible solución es recompilar NetworkManager y el wpa_supplicant para soportar el nuevo driver.
      * ¿Soporte para autenticación a través de dni electrónico? Mirar roadmap de gnome 2.24.
      * Probar compatibilidad con equipos "Santa Rosa". El CGA de educación dispone de algunos equipos para pruebas.
     * Compatibilidad con otras distribuciones.
      * Mirar Solid de kde4 para notificaciones, parecido a Hermes, al menos la funcionalidad de "Browse hardware" puede ser interesante. http://solid.kde.org/
      * Importancia de la web de Hermes (en inglés) para que sea incluido en cualquier otra distro.
     * Web de recepción de datos y simulador.
      * Educación propone incluir OCS-ng como aplicación de inventariado (http://www.ocsinventory-ng.org/).   
     * Sincronización con nuevos núcleos para el soporte a nuevo hardware.
      * No se contempla la posibilidad de compilar nuevas versiones desde kernel.org.
      * Seguimos dependiendo de ubuntu para los backports cada seis meses.

