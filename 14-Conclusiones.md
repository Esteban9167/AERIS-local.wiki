# 14. Conclusiones

El nodo local mide nivel y clima en un UNO R4, funde esas señales en un score y avisa con LEDs, LCD y un tablero servido por el mismo chip. La medición de tiempo del eco y de la luz ocurre en interrupción. El resto del trabajo se turna en un solo ciclo, porque la radio y el I2C no admiten dos hilos ni una llamada desde la ISR.

El tablero queda en la WLAN de la zona. Apagar la alarma apaga el LED rojo y deja el score visible.

## 14.1 Retos durante el desarrollo

- El TCS230 no puede dejar la interrupción enganchada: la frecuencia es continua y saturaría el ciclo. Por eso D6 solo se usa durante los 50 ms de una medida.
- Un `delay` largo en el servidor se comía los botones. La cola de flancos y el temporizador separan la pulsación del trabajo HTTP.
- Sin línea base, cualquier distancia parecería sequía. El score nace en cero hasta que alguien guarda la referencia.
- La EEPROM del UNO no alcanza para un histórico largo. El tope es 160 filas y cuatro semanas resumidas.
- El umbral de 0,8 cm es sensible. En laboratorio demuestra el atajo de emergencia; en un reservorio hay que reajustarlo.

## 14.2 Trabajo futuro

- Guardar el cerrojo de la alarma en EEPROM para que sobreviva al reinicio.
- Añadir una clave del tablero, además de la clave de la WLAN.
- Sustituir el proxy de lux por una calibración a irradiancia, si se consigue un piranómetro de referencia.
- Revisar el umbral de nivel con la geometría del tanque real.
- Registrar caudal solo si se agrega otro sensor; hoy el diseño es de nivel.

## 14.3 Cierre

El prototipo responde al monitoreo local de un punto de almacenamiento: dato actual, histórico corto, alerta in situ y tablero embebido. No reemplaza la red institucional. La completa la en el sitio, con un nodo que sigue midiendo aunque el visor del PC esté apagado.
