# 13. Autoevaluación del protocolo

| Prueba | ¿El firmware permite ver el resultado? | Hueco |
| --- | --- | --- |
| P1–P3, P5, P8, P11–P13 | Sí: LCD, Serial, JSON y la página | Falta la tabla firmada de la corrida del equipo |
| P4 | Sí, si hay un termohigrómetro aparte | El nodo no calcula el error | 
| P6 y P7 | Sí, con línea base y VPD | Los umbrales de 0,8 cm y 1,2 kPa son de diseño, no de un tanque medido en campo |
| P9 | Sí, botón del tablero y D9 | El apagado no se guarda en EEPROM: al reiniciar la alarma vuelve |
| P10 | Sí, por ausencia de ruta pública | No hay usuario y clave en la página. La WLAN es la única puerta |
| Repetibilidad del eco | El Serial da una línea por segundo | No hay ensayo de N repeticiones escrito todavía |
| Radiación | Hay lux | No hay comparación con un piranómetro |
| Caudal | No aplica | No hay sensor de caudal |

El protocolo cubre el camino que el reto pide demostrar: medición, alerta en el dispositivo, tablero en el propio Arduino y apagado del LED rojo. No cubre una calibración metrológica ni un ensayo de varias semanas de sequía en tiempo real: la semana del firmware dura 7 días de reloj, así que en la sustentación esa parte se muestra con el historial del menú o con la simulación, y hay que decirlo así.

La simulación manual y la automática no escriben `/history`. Sirven para el LCD y los LEDs. No deben presentarse como registros de campo.
