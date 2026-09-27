# 12. Configuración experimental

Esta sección fija el montaje y el protocolo. Las cifras de umbral son las del firmware. Una corrida con cinta métrica y termómetro de referencia, hecha por el equipo el día de la validación, es la que llena la tabla de error. Esta wiki no inventa ese error.

## 12.1 Montaje

1. UNO R4 WiFi con el sketch `local/arduino/MonitorHidrico_LOCAL/`.
2. AJ-SR04M a 5 V, TRIG en D2, ECHO en D3, R19 abierto, apuntando a una superficie plana entre 30 y 200 cm.
3. BME280 en I2C y TCS230 con la luz del laboratorio, no con el sol directo sobre la lente a menos que se anote.
4. LEDs en D7–D9 y pulsadores en D11 y D12.
5. Teléfono unido a la misma WLAN, o al AP `AERIS-XXXX` si no hay clave guardada.
6. Navegador en `http://IP-del-LCD/` o en `http://192.168.4.1/` si está en portal.

## 12.2 Protocolo

| Prueba | Acción | Se acepta si |
| --- | --- | --- |
| P1 Arranque | Energizar y leer el LCD y el Serial a 9600 | Aparece el estado de BME, AJ y TCS, y luego una IP o el nombre del AP |
| P2 Eco | Objeto plano a una distancia conocida dentro de 20–400 cm | `/data` trae `ajOK: true` y `distancia` del mismo orden. Serial imprime cruda, filtrada y microsegundos |
| P3 Zona ciega | Objeto a menos de 20 cm | La muestra no entra como válida. Si las tres fallan, `distancia` queda en −1 |
| P4 Clima | Comparar T y HR con un instrumento de mano | `bmeOK: true`. La diferencia se anota; el firmware no la corrige solo |
| P5 Luz | Tapar y destapar el TCS230 | El índice y `lux` cambian. Un pulso menor de 12 µs se rechaza |
| P6 Fusión | Guardar base con el agua en un nivel, luego alejar el blanco más de 0,8 cm | `riesgo` pasa a `ALTO` y el LED rojo enciende si la alarma está habilitada |
| P7 VPD | Acercar calor seco hasta pasar 1,2 kPa y 2,5 kPa | Amarillo parpadea y luego rojo, con la alarma habilitada |
| P8 Tablero | Abrir la IP desde un aparato de la WLAN | La página carga, `/data` y `/history` responden, las gráficas se mueven a los 10 s |
| P9 Alarma | Con el rojo encendido, pulsar Apagar alarma y luego Activar alarma | El pin D9 queda en bajo y el score no se borra. Al activar, el rojo vuelve si la condición sigue |
| P10 Aislamiento | Abrir la IP desde una red distinta, sin estar en el AP | No hay respuesta. El tablero no está publicado fuera de esa WLAN |
| P11 Histórico | `GET /measure` y luego `/history` | La fila nueva trae `manual: true`. El anillo no pasa de 160 |
| P12 Portal | Borrar Wi-Fi con el menú 7 o con BTN1+BTN2 durante 4 s | Aparece `AERIS-XXXX`. Guardar un SSID devuelve el nodo a la WLAN o reabre el AP si la clave falla |
| P13 Concurrencia | Dejar el tablero abierto y usar el menú del LCD | Los botones siguen respondiendo mientras el servidor atiende |

## 12.3 Qué anotar en la corrida

Para P2, P4 y P5: valor de referencia, valor del JSON, diferencia y hora. Para P6: distancia base, distancia nueva, `scoreRiesgo` y color del LED. Para P9: foto o nota de D9 en bajo con el anillo de riesgo todavía alto. Esas filas son el resultado experimental. Si una prueba no se corrió, se deja en blanco; no se rellena con un número supuesto.

## 12.4 Análisis previsto

El filtro de mediana y el rechazo de un salto de 80 cm buscan que un eco falso no mueva el score. El atajo de 0,8 cm está pensado para un descenso pequeño respecto a la base de laboratorio; en un tanque real ese umbral hay que revisarlo con la geometría del vaso, porque 0,8 cm puede ser ruido o puede ser una pérdida real. La luz en lux no cierra el término de radiación de una ecuación de evaporación completa: solo pondera la probabilidad que ya calcula el VPD.
