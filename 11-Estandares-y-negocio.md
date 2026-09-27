# 11. Estándares y modelo de uso

## 11.1 Estándares aplicados

| Tema | Referencia | Cómo entra en el nodo |
| --- | --- | --- |
| WLAN | IEEE 802.11, a través de la radio del UNO R4 y la librería WiFiS3 [5] | Estación o punto de acceso. El tablero solo se abre en esa red. |
| HTTP | HTTP/1.1, semántica de GET [6] | Puerto 80, `Cache-Control: no-store`, cierre de conexión al terminar la respuesta. |
| Hora | NTP, RFC 5905 [7] | `WiFi.getTime` o un paquete UDP al puerto 123. Si no hay hora, el histórico usa segundos de encendido. |
| Bus de sensores y LCD | I2C [8] | BME280 y LCD. Direcciones 0x76/0x77 y 0x27. |
| Ultrasonido de pulso | Convención de tiempo de vuelo del tipo HC-SR04 | TRIG 20 µs, eco en alto, distancia = tiempo × 0,0343 / 2. Rango útil 20–400 cm. |
| Déficit de presión de vapor | Ecuación de Magnus en FAO-56 [4] | `es` en kPa a partir de la temperatura; VPD = es − ea. |
| Arquitectura IoT | Cuatro módulos: sensar, embeber, comunicar, analizar [3] | Los cuatro en un solo nodo. El análisis no sale del microcontrolador. |
| Citas de esta wiki | IEEE [9] | Referencias numeradas al final. |

No se certifica el instrumento frente a una estación meteorológica oficial. Los lux son una escala del TCS230, no irradiancia en W/m².

## 11.2 Modelo de uso

El usuario es la autoridad o la comunidad que ya tiene una WLAN en el punto de almacenamiento. El nodo se instala una vez. No hay suscripción ni cuenta en un tablero externo.

| Pieza | Quién la pone | Qué obtiene |
| --- | --- | --- |
| Nodo armado | El equipo del punto de agua | Medición continua y alarma en el sitio |
| WLAN o el AP del propio UNO | La autoridad de la zona | El tablero solo para quien está en esa red |
| Teléfono o PC | La autoridad | Valor actual, histórico corto, medición manual y apagado del LED rojo |

Varios reservorios son varios nodos iguales, cada uno con su IP. No hay centro de datos en este diseño: el histórico que cabe en la EEPROM es el que la autoridad consulta en campo. El mantenimiento es cambiar la clave Wi-Fi desde el portal y volver a guardar la línea base cuando el nivel de referencia del tanque cambie a propósito.
