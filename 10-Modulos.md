# 10. Módulos de software

Cada módulo corresponde a funciones del sketch `MonitorHidrico_LOCAL.ino`, salvo el tablero, que está en `dashboard.html`.

## 10.1 Reloj e interrupciones

`iniciarRelojTareas` abre un `FspTimer` periódico a 1 kHz. `isrReloj` incrementa `tickMs`, pone `pedirRed` en los ticks pares y `pedirSensor` cuando el tick es múltiplo de 5. `loop` consume esos avisos y los pone a cero.

`isrEcho` y `isrLuz` solo distinguen flanco y guardan `micros()`. `isrBtn1` e `isrBtn2` encolan nivel y tick. La cola se vacía en `leerPulsadores` con las interrupciones cerradas un instante, para no perder un flanco durante un `delay` de arranque.

## 10.2 Distancia

`dispararTrig`, `avanzarDistancia`, `cerrarMuestraDistancia`, `publicarDistanciaLista`. Tres intentos, pausa de 70 ms sin `delay` del ciclo, mediana y suavizado exponencial con alfa 0,30. Un salto mayor de 80 cm se rechaza una vez y se acepta a la segunda. Si las tres fallan, `distancia = -1` y `ajOK = false`.

## 10.3 Ambiente

`pedirLuz` engancha D6. `avanzarLuz` convierte el ancho en índice `1000000 / ancho` si el ancho es de al menos 12 µs. Lux aproximado = índice × 1,5. En el mismo periodo de 2 s, si `bmeOK`, se leen temperatura, humedad y presión en hPa.

## 10.4 Fusión y alarma

`calcularVPD`, `calcularProbabilidadEvaporacion`, `evaluarRiesgo`, `actualizarLeds`, `escribirLedRojo`, `fijarAlarmaRoja`. El score instantáneo usa la línea base. La sequía de varias semanas usa otro score, en `calcularScoreSemana`, con pesos 0,4 nivel, 0,2 humedad, 0,2 temperatura, 0,1 presión estable alta y 0,1 luz. Dos semanas seguidas en alto levantan `alertaSequiaLargoPlazo`.

## 10.5 Interfaz física

Pantallas de rotación, menú de 8 opciones, variable única, historial de 4 semanas, evaporación, simulación manual de 4 muestras y simulación automática cada 4 s. La matriz 12×8 muestra palomita si Wi-Fi, los tres sensores y el servidor están bien; si no, queda apagada o en el texto de revisión del LCD. `GET /heart` y `GET /matrixoff` la mandan desde el tablero.

## 10.6 Memoria

Cuatro `Semana` al inicio de la EEPROM, luego el índice, un hueco de 16 bytes, la meta del anillo y hasta 160 `RegistroWeb`. La meta nace con intervalo de 360 minutos. Intervalos válidos: 0, 15, 60 y 360. El registro guarda VPD, evaporación y score ya en 0–100.

## 10.7 Enlace

`cargarCredencialesWifi` comprueba magic, versión y CRC. `conectarSTA` espera enlace e IP. `iniciarPortalAP` arma el nombre `AERIS-` más dos bytes de la MAC y el DNS cautivo. `arrancarNtp` prueba `WiFi.getTime` y, si no alcanza, un paquete NTP por UDP. `comprobarInternet` abre un cliente hacia el puerto 80 de un host público; eso solo decide el texto «Conectado» o «Sin acceso». No envía mediciones.

## 10.8 Servidor HTTP

`aceptarHttp` reparte como máximo dos `WiFiClient`. `despacharHttp` enruta. Las rutas largas (`/history`, la página, `/measure`) cambian la fase y siguen en vueltas posteriores. CORS permite GET y OPTIONS desde el visor del PC.

## 10.9 Tablero en la flash

`dashboard.html` se copia en `dashboard_page.h` como cadena `AERIS_PAGE`. El navegador pide `/history` y `/data` cada 10 s, acumula 120 puntos vivos y ofrece Panel, Tiempo real, Histórico y Dispositivo. En Alertas y en Dispositivo está **Apagar alarma** / **Activar alarma**.

## 10.10 Visor del PC

La carpeta `local/` monta las pantallas con Vite en el puerto 5174. La base de las peticiones es la IP guardada o el proxy `/arduino` hacia esa IP. Sigue siendo el mismo servidor del UNO. Si el visor está apagado, el tablero embebido no cambia.
