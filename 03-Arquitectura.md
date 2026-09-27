# 3. Arquitectura

El nodo sigue las cuatro partes de un sistema IoT descritas por Terán, Aranda y Carrillo: sensar, embeber el procesamiento, comunicar y analizar [3]. En este diseño las cuatro partes están en el mismo UNO. El cálculo del riesgo ocurre en el microcontrolador. El tablero solo lo muestra.

## 3.1 Bloques de hardware

```mermaid
flowchart LR
  subgraph sensores [Sensado]
    AJ["AJ-SR04M\nTRIG D2 / ECHO D3"]
    BME["BME280\nI2C"]
    TCS["TCS230\nS1 D13 S2 D4 S3 D5 OUT D6"]
  end
  subgraph nodo [UNO R4 WiFi]
    MCU["RA4M1\nISR + tareas"]
    RADIO["Radio Wi-Fi\nSTA o AP"]
    MEM["EEPROM"]
    MAT["Matriz 12x8"]
  end
  subgraph aviso [Aviso in situ]
    LCD["LCD 16x2 I2C 0x27"]
    LED["LEDs D7 D8 D9"]
    BTN["BTN1 D11 / BTN2 D12"]
  end
  NAV["Navegador en la WLAN"]
  AJ --> MCU
  BME --> MCU
  TCS --> MCU
  MCU --> LCD
  MCU --> LED
  BTN --> MCU
  MCU --> MEM
  MCU --> MAT
  MCU --> RADIO
  RADIO --> NAV
  NAV --> RADIO
```

## 3.2 Bloques de software

```mermaid
flowchart TB
  ISR["Interrupciones\nisrReloj, isrEcho, isrLuz, isrBtn1, isrBtn2"]
  LOOP["loop\nlee avisos del temporizador"]
  RED["Tarea de red\ngestionarWiFi + atenderServidorWeb"]
  SEN["Tarea de sensores\ntareaSensores"]
  FUS["Fusión\nVPD, evaporación, evaluarRiesgo, LEDs"]
  HTTP["Servidor HTTP\n/data /history /measure /alarmoff"]
  PAG["Página en flash\ndashboard.html"]
  VIS["Visor del PC en local/\nsolo lectura de las mismas rutas"]
  ISR --> LOOP
  LOOP --> RED
  LOOP --> SEN
  SEN --> FUS
  RED --> HTTP
  HTTP --> PAG
  PAG --> VIS
```

`loop()` no mide ni dibuja. Si el temporizador arrancó, cada 2 ms llama a la tarea de red y cada 5 ms a la de sensores. Si el temporizador no arrancó, las llama en cada vuelta.

## 3.3 Criterios de diseño

1. **El flanco se anota en la ISR y el cálculo vuelve a la tarea.** Así el ancho del eco no depende de un `delay` del servidor HTTP.
2. **Una tarea hace un tramo y regresa.** Distancia, luz, histórico y página se avanzan por estados. Un cliente no congela al otro.
3. **La fusión exige línea base.** Sin «Guardar base» o `GET /savebase` el riesgo es `SIN BASE` y el score es 0. Así una lectura suelta no dispara sequía.
4. **La alarma física se puede callar sin ocultar el dato.** `/alarmoff` apaga el LED rojo. El anillo de riesgo del tablero sigue igual.
5. **La hora es opcional para guardar.** Si NTP no responde, el registro usa segundos de encendido y marca `rel`.
6. **La credencial Wi-Fi no va en el código.** Vive en EEPROM. Si falla, el nodo abre su propio AP.

## 3.4 Mapa de módulos

| Módulo | Responsabilidad | Entrada | Salida |
| --- | --- | --- | --- |
| Reloj | Avisos de 2 ms y 5 ms | `FspTimer` 1 kHz | `pedirRed`, `pedirSensor` |
| Distancia | Ráfaga, mediana, suavizado | ISR de D3 | `distancia`, `ajOK` |
| Ambiente | BME280 + un pulso de luz | I2C y ISR de D6 | `temperatura`, `humedad`, `presion`, `luz` |
| Fusión | VPD, evaporación, score, LEDs | Lecturas y línea base | `estadoRiesgo`, LED rojo inhibible |
| Interfaz física | Menú, LCD, matriz | Cola de botones | Pantallas y simulación |
| Memoria | Semanas y anillo web | Lecturas | EEPROM |
| Enlace | STA, AP, NTP, DNS cautivo | EEPROM de credenciales | IP y hora |
| Servidor | HTTP por turnos | Petición GET | JSON, texto o HTML |
| Tablero | Página en el navegador | `/data` y `/history` | Gráficas, alertas, mando |
