# 7. UML — secuencias

## 7.1 Arranque

```mermaid
sequenceDiagram
  participant S as setup
  participant R as Reloj
  participant D as Distancia
  participant L as Luz
  participant W as Enlace
  S->>R: iniciarRelojTareas
  S->>D: primera rafaga, tope 800 ms
  S->>L: un pulso, tope 80 ms
  S->>S: prueba de LEDs
  S->>W: si BTN1 y BTN2 estan bajos, borra credencial
  S->>W: iniciarWiFi
  alt hay SSID en EEPROM
    W->>W: conectar estacion
  else no hay SSID
    W->>W: portal AERIS-XXXX
  end
```

## 7.2 Una vuelta del ciclo

```mermaid
sequenceDiagram
  participant I as isrReloj
  participant L as loop
  participant N as Tarea de red
  participant S as Tarea de sensores
  I->>I: tickMs++
  I->>L: pedirRed cada 2 ms
  I->>L: pedirSensor cada 5 ms
  L->>N: gestionarWiFi y atenderServidorWeb
  L->>S: tareaSensores
  Note over I,S: La ISR no llama a Wi-Fi ni a I2C
```

## 7.3 Eco del ultrasonido

```mermaid
sequenceDiagram
  participant T as tareaSensores
  participant P as pin TRIG D2
  participant I as isrEcho D3
  participant F as filtro
  T->>P: pulso de 20 us
  P-->>I: flanco de subida
  I->>I: ecoRiseUs = micros
  P-->>I: flanco de bajada
  I->>I: ecoDuracionIsr y ecoCapturado
  T->>I: copia la duracion con interrupciones cerradas
  T->>F: cm = duracion * 0.0343 / 2
  F->>F: mediana de 3 y suavizado alfa 0.30
```

## 7.4 El tablero pide el valor actual

```mermaid
sequenceDiagram
  participant B as Navegador
  participant H as Servidor HTTP
  participant M as Memoria de trabajo
  B->>H: GET /data
  H->>M: imprimirJsonTelemetria
  M-->>H: JSON con sensores, VPD, score, alarmaRoja
  H-->>B: 200 application/json
  Note over B,H: No se dispara una medicion nueva
```

## 7.5 Medición pedida desde el tablero

```mermaid
sequenceDiagram
  participant B as Navegador
  participant H as pasoMide
  participant D as Distancia
  participant A as Ambiente
  participant F as Fusion
  participant E as EEPROM
  B->>H: GET /measure
  H->>A: leer BME280
  H->>D: iniciar rafaga
  H->>A: pedirLuz
  loop cada vuelta de la tarea de red
    H->>D: avanzarDistancia
    H->>A: avanzarLuz
  end
  H->>F: evaluarRiesgo y actualizarLeds
  H->>E: guardarRegistroWeb manual
  H-->>B: ok, timeOK, count
```

`/savebase` sigue la misma secuencia y además copia las lecturas como línea base.

## 7.6 Apagar el LED rojo

```mermaid
sequenceDiagram
  participant B as Navegador
  participant H as despacharHttp
  participant F as Fusion
  participant D9 as LED rojo D9
  B->>H: GET /alarmoff
  H->>F: fijarAlarmaRoja false
  F->>D9: LOW inmediato
  H-->>B: ALARMA APAGADA
  Note over F,D9: Las vueltas siguientes no vuelven a encender D9
  B->>H: GET /alarmon
  H->>F: fijarAlarmaRoja true
  F->>D9: actualizarLeds si el riesgo o el VPD lo piden
  H-->>B: ALARMA ACTIVADA
```

## 7.7 Portal y credencial

```mermaid
sequenceDiagram
  participant Tel as Telefono en AERIS-XXXX
  participant DNS as DNS cautivo
  participant H as HTTP
  participant E as EEPROM
  Tel->>DNS: cualquier nombre
  DNS-->>Tel: IP del UNO
  Tel->>H: GET /save?s=SSID&p=clave
  H-->>Tel: Guardado. Conectando
  H->>E: guardar credencial con CRC
  H->>H: intentar estacion 20 s
  alt hay IP
    H->>H: servidor en la WLAN
  else falla
    H->>H: vuelve a abrir el AP
  end
```
