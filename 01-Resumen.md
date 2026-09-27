# 1. Resumen

## 1.1 Motivación

En 2026 el inicio del fenómeno de El Niño dejó a municipios de Cundinamarca en riesgo de desabastecimiento. En la Sabana Centro la presión sobre ríos y reservorios locales cambia más rápido de lo que una visita periódica puede registrar. Hace falta un nodo de bajo costo que mida, en el mismo sitio, el nivel del almacenamiento y el clima que acelera la pérdida de agua, y que avise ahí mismo a quien está en la red de la zona [1], [2].

## 1.2 Justificación

Un tablero alojado fuera del predio no sirve si la WLAN de la alcaldía es la única red disponible. Por eso el UNO R4 WiFi es a la vez el instrumento y el servidor: mide, calcula el riesgo y entrega la página en el puerto 80. La autoridad abre un navegador en un teléfono o un PC unidos a esa WLAN. Si no hay router, el nodo abre el punto de acceso `AERIS-XXXX` y el tablero sigue en `http://192.168.4.1/`.

La pregunta de diseño es cómo medir nivel, evaporación y clima, fundir esas señales y emitir la alerta en el dispositivo y en el tablero local. La respuesta de este nodo es:

- nivel por tiempo de vuelo del AJ-SR04M, tomado en interrupción;
- temperatura, humedad y presión con el BME280;
- luz del TCS230 como proxy de radiación, también por interrupción;
- déficit de presión de vapor y una probabilidad de evaporación calculadas en el nodo;
- un score ponderado que enciende LEDs y se publica en el tablero;
- un botón del tablero que apaga el LED rojo sin borrar el score.

## 1.3 Estructura de la documentación

1. Este resumen.
2. Restricciones de diseño.
3. Arquitectura de bloques y criterios.
4. UML de casos de uso, estructura, estados, secuencias y actividades.
5. Interconexión de hardware.
6. Módulos de software.
7. Estándares y modelo de uso.
8. Configuración experimental y protocolo.
9. Autoevaluación de ese protocolo.
10. Conclusiones, retos y trabajo futuro.
11. Referencias.
12. Anexos (rutas, memoria, umbrales, código).
13. Declaración de herramientas de asistencia.

El detalle numérico de umbrales, pines y rutas está en los anexos para no repetirlo en cada diagrama.
