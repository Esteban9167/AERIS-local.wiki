# 16. Anexos

## 16.1 Código

| Archivo | Papel |
| --- | --- |
| `local/arduino/MonitorHidrico_LOCAL/MonitorHidrico_LOCAL.ino` | Firmware del nodo |
| `local/arduino/MonitorHidrico_LOCAL/dashboard.html` | Fuente legible de la página |
| `local/arduino/MonitorHidrico_LOCAL/dashboard_page.h` | La misma página dentro de la flash |
| `local/src/` | Visor del PC. Lee las rutas del UNO |

Al compilar hay que abrir la carpeta del `.ino` para que el IDE vea `dashboard_page.h` al lado. Si se edita `dashboard.html`, hay que volver a copiarlo dentro de la cadena `AERIS_PAGE` antes de subir el sketch.

## 16.2 Rutas HTTP

| Ruta | Dónde | Efecto |
| --- | --- | --- |
| `GET /` y cualquier ruta no listada | Siempre | Página del tablero |
| `GET /data` | Siempre | JSON en vivo. No mide de nuevo |
| `GET /history` | Siempre | Anillo de hasta 160 registros |
| `GET /measure` | Siempre | Mide, recalcula riesgo y guarda fila manual |
| `GET /savebase` | Siempre | Igual que medir y fija la línea base |
| `GET /setinterval?m=` | Siempre | `m` en {0, 15, 60, 360} |
| `GET /heart` | Siempre | Matriz en corazón |
| `GET /matrixoff` | Siempre | Matriz apagada |
| `GET /alarmoff` | Siempre | LED rojo en bajo. Respuesta `ALARMA APAGADA` |
| `GET /alarmon` | Siempre | Vuelve a permitir el LED rojo. Respuesta `ALARMA ACTIVADA` |
| `GET /wifi` | Siempre | Formulario de SSID y clave |
| `GET /wifi/portal` | Solo en estación | Abre el AP |
| `GET /scan` | Solo en portal | Lista redes vistas |
| `GET /save?s=&p=` | Solo en portal | Guarda la clave e intenta unirse |
| `OPTIONS` | Siempre | 204 con CORS |

## 16.3 Campos de `GET /data` que usa el tablero

`temperatura`, `humedad`, `presion`, `distancia`, `luz`, `lux`, `vpd`, `evaporacion`, `scoreRiesgo`, `riesgo`, `alarmaRoja`, `ip`, `ssid`, `rssi`, `internet`, `bmeOK`, `ajOK`, `tcsOK`, `historyCount`, `historyAutoMin`, `matriz`, `epoch`, `uptime`.

`alarmaRoja` es `true` si el LED rojo puede encenderse y `false` si el tablero lo apagó.

## 16.4 Umbrales del firmware

| Nombre | Valor |
| --- | --- |
| Distancia útil | 20–400 cm |
| Muestras de mediana | 3, separadas 70 ms |
| Alfa de suavizado | 0,30 |
| Salto rechazado | 80 cm, se acepta al segundo |
| Periodo de distancia | 350 ms |
| Periodo de clima y luz | 2 s |
| Peso del score | nivel 0,4; temperatura 0,2; humedad 0,2; luz 0,2 |
| Umbral que normaliza a 1 | nivel 1,0 cm; temperatura 6 °C; humedad 20 puntos; luz 300 |
| Alerta / crítico | score 0,3 / 0,6 |
| Atajo de emergencia | descenso de nivel > 0,8 cm → alto |
| VPD amarillo / rojo | 1,2 kPa / 2,5 kPa |
| Anillo EEPROM | 160 filas |
| Intervalo automático al nacer | 360 min |

Los umbrales visuales del HTML (temperatura 8–38 °C, humedad 20–95 %, presión 650–850 hPa, VPD 0,1–2,2 kPa, evaporación 75 %, riesgo 75 %) solo pintan la lista de alertas del navegador. No mueven los LEDs.

## 16.5 Video y roles

El video de validación, de máximo 5 minutos y con todo el equipo en cámara, no está en esta carpeta. Los roles se completan en la tabla de la declaración de herramientas.
