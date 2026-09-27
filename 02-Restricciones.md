# 2. Restricciones de diseño

## 2.1 Técnicas

| Restricción | Decisión en el nodo local |
| --- | --- |
| Microcontrolador, no un computador de placa | Arduino UNO R4 WiFi (Renesas RA4M1 + radio Wi-Fi). |
| La medición de tiempo crítico no puede quedarse bloqueada en el ciclo principal | El eco (D3) y el pulso de luz (D6) se marcan en interrupción. Un `FspTimer` a 1 kHz solo deja avisos. No hay segundo hilo: Wi-Fi, I2C, LCD y EEPROM no se llaman desde la ISR. |
| Alarma física y variables en el dispositivo | LEDs en D7, D8 y D9. LCD 16×2 por I2C. |
| Tablero en servidor embebido, en la WLAN, sin MQTT | `WiFiServer` en el puerto 80. La página va en la flash (`dashboard_page.h`). |
| Acceso desde la red de la zona | En modo estación, solo quien alcanza la IP del UNO. Si no hay red guardada, el AP `AERIS-XXXX` con portal DNS. |
| Apagar la alarma física desde el tablero | `GET /alarmoff` fuerza el LED rojo a bajo. `GET /alarmon` lo vuelve a habilitar. |
| Histórico en el nodo | Anillo de 160 registros en EEPROM, más 4 semanas de sequía. |
| Hasta dos navegadores a la vez | Dos ranuras HTTP atendidas por turnos. |

El BME280 se lee por I2C dentro de la tarea de sensores. Ese bus no puede usarse dentro de la interrupción; el temporizador solo pide que la tarea corra.

## 2.2 Económicas

El nodo reutiliza módulos de prototipado ya previstos para el curso: UNO R4 WiFi, BME280, AJ-SR04M, TCS230, LCD I2C, tres LEDs y dos pulsadores. No hay cuota de plataforma ni SIM. El costo recurrente es la energía del punto de medición.

## 2.3 Espacio y energía

Cabe en una mesa de laboratorio o en un poste corto junto al reservorio. El ultrasonido necesita línea de vista al pelo de agua y una zona ciega de 20 cm. La radio es la del módulo Wi-Fi del UNO, no una antena externa. No hay RTC con pila: la hora UTC se pierde al reiniciar y se vuelve a pedir por NTP si hay salida a internet.

## 2.4 Tiempo

| Hecho | Plazo en el firmware |
| --- | --- |
| Aviso de red | Cada 2 ms |
| Aviso de sensores | Cada 5 ms |
| Distancia | Cada 350 ms, ráfaga de 3 muestras a 70 ms |
| Clima y luz | Cada 2 s |
| Pantalla LCD en rotación | Cada 3 s |
| Tablero embebido | `fetch` cada 10 s |
| Histórico automático | 0, 15, 60 o 360 min (nace en 360) |
| Semana de sequía | 7 días de acumulación |
| Pérdida de Wi-Fi antes de abrir el AP | 8 fallos × 15 s |

## 2.5 Regulatorias y de seguridad

El aviso no sustituye la red del IDEAM ni de la CAR. Es un complemento local. El tablero no autentica usuario: la puerta es la clave de la WLAN o del AP. Quien ya está en esa red puede apagar el LED rojo. Eso cumple el acceso “solo en la zona” y deja abierto el requisito más estricto de “dispositivo autorizado” con cuenta propia.

La luz se reporta en lux aproximados (`índice × 1.5`), no en W/m². No hay caudalímetro: el enunciado admite nivel o caudal, y este nodo mide nivel por distancia.

## 2.6 Escalabilidad

Un UNO atiende un punto. Varios puntos son varios nodos, cada uno con su IP en la misma WLAN. No comparten base de datos. El anillo de 160 filas borra la más vieja. Dos clientes HTTP simultáneos es el tope del servidor actual.
