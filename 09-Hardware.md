# 9. Hardware

Esquema de interconexión del prototipo. No es un circuito impreso: es el alambrado del nodo de laboratorio.

```mermaid
flowchart TB
  subgraph uno [UNO R4 WiFi]
    D2["D2 TRIG"]
    D3["D3 ECHO IRQ"]
    D4["D4 TCS S2"]
    D5["D5 TCS S3"]
    D6["D6 TCS OUT IRQ"]
    D7["D7 LED verde"]
    D8["D8 LED amarillo"]
    D9["D9 LED rojo alarma"]
    D11["D11 BTN1 IRQ"]
    D12["D12 BTN2 IRQ"]
    D13["D13 TCS S1"]
    SDA["SDA I2C"]
    SCL["SCL I2C"]
    V5["5 V"]
    V33["3.3 V"]
    GND["GND"]
  end
  AJ["AJ-SR04M\nVCC 5 V, R19 abierto"]
  TCS["TCS230"]
  BME["BME280 0x76 o 0x77"]
  LCD["LCD 16x2 0x27"]
  LV["LED verde"]
  LA["LED amarillo"]
  LR["LED rojo"]
  B1["Pulsador 1 a GND"]
  B2["Pulsador 2 a GND"]
  D2 --> AJ
  D3 --> AJ
  V5 --> AJ
  GND --> AJ
  D13 --> TCS
  D4 --> TCS
  D5 --> TCS
  D6 --> TCS
  V5 --> TCS
  SDA --> BME
  SCL --> BME
  SDA --> LCD
  SCL --> LCD
  D7 --> LV
  D8 --> LA
  D9 --> LR
  D11 --> B1
  D12 --> B2
```

## 9.1 Pines

| Señal | Pin | Modo | Notas |
| --- | --- | --- | --- |
| TRIG / RX del AJ-SR04M | D2 | Salida | Pulso alto de 20 µs |
| ECHO / TX | D3 | Entrada, interrupción CHANGE | Solo anota `micros()` |
| TCS S2 | D4 | Salida | Filtro de fotodiodo junto con S3 |
| TCS S3 | D5 | Salida | En el arranque S2 alto y S3 bajo |
| TCS OUT | D6 | Entrada, interrupción solo mientras mide | Frecuencia continua: no dejar la ISR enganchada |
| LED verde | D7 | Salida | Riesgo bajo, si el VPD no manda |
| LED amarillo | D8 | Salida | Riesgo medio o VPD ≥ 1,2 kPa |
| LED rojo | D9 | Salida | Riesgo alto o VPD ≥ 2,5 kPa. El tablero puede forzarlo a bajo |
| BTN1 | D11 | Entrada pull-up | Corto avanza, largo entra. Activo en bajo |
| BTN2 | D12 | Entrada pull-up | Vuelve. Junto con BTN1, 4 s borra el Wi-Fi |
| TCS S1 | D13 | Salida | Escala de frecuencia. Arranque en bajo |
| LCD y BME280 | SDA, SCL | I2C | LCD en 0x27. BME prueba 0x76 y luego 0x77 |

Los dos pulsadores usan la resistencia interna de pull-up. No llevan resistencia externa a 5 V.

## 9.2 Alimentación y modo del ultrasonido

El AJ-SR04M va a 5 V, en modo pulso compatible con HC-SR04, resistencia R19 abierta. Por debajo de 20 cm la muestra se descarta. Por encima de 400 cm también. El BME280 y el LCD comparten el bus I2C; no se leen desde una interrupción.

## 9.3 Qué no está en el alambrado

No hay zumbador. La alarma física es el LED rojo. No hay caudalímetro ni piranómetro. No hay batería de reloj.
