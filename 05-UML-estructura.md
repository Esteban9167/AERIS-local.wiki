# 5. UML — estructura

El sketch es un programa procedural. Las clases de este capítulo son los módulos lógicos: agrupan el estado y las funciones reales del `.ino`. No hay clases C++ de aplicación, salvo los tipos de la librería (`WiFiServer`, `FspTimer`, `Adafruit_BME280`, `LiquidCrystal_I2C`).

## 5.1 Paquetes

```mermaid
flowchart TB
  subgraph fw [Firmware MonitorHidrico_LOCAL]
    P1["Reloj e ISR"]
    P2["Distancia"]
    P3["Ambiente"]
    P4["Fusion"]
    P5["Interfaz fisica"]
    P6["Memoria"]
    P7["Enlace"]
    P8["Servidor HTTP"]
  end
  subgraph ui [Presentacion]
    P9["Tablero en flash"]
    P10["Visor PC local"]
  end
  P1 --> P2
  P1 --> P3
  P1 --> P5
  P1 --> P8
  P2 --> P4
  P3 --> P4
  P4 --> P5
  P4 --> P6
  P7 --> P8
  P8 --> P9
  P6 --> P8
  P9 --> P10
```

## 5.2 Componentes

```mermaid
flowchart LR
  subgraph mcu [RA4M1]
    REL["RelojTareas"]
    DIS["Distancia"]
    AMB["Ambiente"]
    FUS["Fusion"]
    MENU["MenuLcd"]
    MEM["EepromAnillo"]
    WIFI["EnlaceWifi"]
    HTTP["HttpCooperativo"]
  end
  FLASH["dashboard_page.h"]
  BROWSER["Navegador"]
  REL --> DIS
  REL --> AMB
  REL --> WIFI
  REL --> HTTP
  DIS --> FUS
  AMB --> FUS
  FUS --> MENU
  FUS --> MEM
  WIFI --> HTTP
  HTTP --> FLASH
  FLASH --> BROWSER
  BROWSER --> HTTP
```

## 5.3 Despliegue

```mermaid
flowchart TB
  subgraph sitio [Punto de medicion]
    UNO["Arduino UNO R4 WiFi\npuerto 80\nEEPROM\nflash con la pagina"]
  end
  subgraph wlan [WLAN de la zona o AP AERIS-XXXX]
    TEL["Telefono o PC\nnavegador"]
    PC["PC con el visor de local/\npuerto 5174 opcional"]
  end
  NTP["Servidor NTP\nsolo si hay salida"]
  UNO --- wlan
  TEL -->|"GET / y /data"| UNO
  PC -->|"GET /data y /history"| UNO
  UNO -.->|"UDP 123 si hay internet"| NTP
```

El visor del PC no guarda lecturas. Si no está encendido, el tablero de la IP del Arduino sigue completo.

## 5.4 Clases lógicas

```mermaid
classDiagram
  class RelojTareas {
    +uint32 tickMs
    +uint8 pedirRed
    +uint8 pedirSensor
    +bool timerOk
    +isrReloj()
    +iniciarRelojTareas() bool
    +relojMs() uint32
  }
  class Distancia {
    +DistFase distFase
    +float distancia
    +bool ajOK
    +isrEcho()
    +dispararTrig()
    +avanzarDistancia()
    +publicarDistanciaLista()
  }
  class Ambiente {
    +float temperatura
    +float humedad
    +float presion
    +long luz
    +bool bmeOK
    +bool tcsOK
    +isrLuz()
    +pedirLuz()
    +avanzarLuz()
    +aproximarLux() float
  }
  class Fusion {
    +float scoreRiesgo
    +int8 estadoRiesgo
    +bool alarmaRojaActiva
    +bool hayBaseGuardada
    +calcularVPD() float
    +calcularProbabilidadEvaporacion() float
    +evaluarRiesgo()
    +actualizarLeds()
    +fijarAlarmaRoja(bool)
  }
  class MenuLcd {
    +Nivel nivel
    +accionPulsador1Corto()
    +accionPulsador1Largo()
    +mostrarRotacion()
    +gestionarSimManual()
  }
  class Memoria {
    +Semana historial[4]
    +MetaHistoricoWeb metaWeb
    +RegistroWeb anillo[160]
    +guardarRegistroWeb(bool) bool
    +cerrarSemana()
    +inicializarHistoricoWeb()
  }
  class EnlaceWifi {
    +bool modoPortal
    +bool horaSincronizada
    +iniciarWiFi()
    +gestionarWiFi()
    +iniciarPortalAP()
    +arrancarNtp()
  }
  class ServidorHttp {
    +uint8 fase[2]
    +atenderServidorWeb()
    +despacharHttp()
    +pasoHistorico()
    +pasoPagina()
    +pasoMide()
    +imprimirJsonTelemetria()
  }
  class Tablero {
    +load()
    +alarma(bool)
    +tool(ruta)
  }
  RelojTareas --> Distancia : pedirSensor
  RelojTareas --> Ambiente : pedirSensor
  RelojTareas --> ServidorHttp : pedirRed
  RelojTareas --> EnlaceWifi : pedirRed
  Distancia --> Fusion
  Ambiente --> Fusion
  Fusion --> MenuLcd
  Fusion --> Memoria
  EnlaceWifi --> ServidorHttp
  ServidorHttp --> Memoria
  ServidorHttp --> Fusion : alarmoff / measure
  Tablero --> ServidorHttp
```

## 5.5 Datos persistentes

```mermaid
classDiagram
  class WifiCreds {
    +uint32 magic
    +uint8 version
    +char ssid[33]
    +char pass[65]
    +uint8 crc
  }
  class Semana {
    +float nivel
    +float temperatura
    +float humedad
    +float presionMin
    +float presionMax
    +long luz
    +uint8 valida
  }
  class RegistroWeb {
    +uint32 epochUTC
    +float temperatura
    +float humedad
    +float presion
    +float distancia
    +int32 luz
    +float vpd
    +float evaporacion
    +float score
    +uint8 flags
  }
  class MetaHistoricoWeb {
    +uint32 magic
    +uint16 version
    +uint16 siguiente
    +uint16 cantidad
    +uint16 intervaloAutoMin
  }
  MetaHistoricoWeb "1" --> "*" RegistroWeb : anillo de 160
  class IndiceSemanas {
    +uint8 indiceSemanaActual
  }
  IndiceSemanas --> "4" Semana
```

`flags` del registro: bit 0 BME válido, bit 1 ultrasonido válido, bit 2 luz válida, bit 3 medición manual, bit 4 marca de tiempo relativa al encendido.

## 5.6 Dependencias que no se cruzan

La ISR de reloj no llama a Wi-Fi ni a I2C. La ISR de eco solo guarda `micros()`. La ISR de luz hace lo mismo y se desconecta al terminar el pulso, porque el TCS230 oscila de continuo. Los botones encolan el flanco; el menú se resuelve en la tarea de sensores.
