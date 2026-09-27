# 8. UML — actividades

## 8.1 Tarea de sensores

```mermaid
flowchart TD
  A["Inicio de tareaSensores"] --> B["Vaciar cola de botones"]
  B --> C{"Distancia en reposo y pasaron 350 ms"}
  C -->|si| D["Iniciar rafaga"]
  C -->|no| E["Si hay rafaga, avanzar un paso"]
  D --> E
  E --> F{"Clima libre y pasaron 2 s"}
  F -->|si| G["Leer BME280 y pedir un pulso de luz"]
  F -->|no| H["Si la luz esta midiendo, avanzar un paso"]
  G --> H
  H --> I{"Cierra la semana de 7 dias"}
  I --> J["evaluarRiesgo"]
  J --> K["actualizarLeds"]
  K --> L["Guardar anillo si vencio el intervalo"]
  L --> M{"Pantalla segun el menu"}
  M --> N["Rotacion, variable, evaporacion, sim o confirmacion"]
  N --> Z["Regresa al loop"]
```

## 8.2 Fusión del score instantáneo

```mermaid
flowchart TD
  A["evaluarRiesgo"] --> B{"Hay linea base"}
  B -->|no| C["estado SIN BASE, score 0"]
  B -->|si| D["delta nivel, temperatura, humedad, luz"]
  D --> E["Normalizar cada delta a 0..1 con su umbral"]
  E --> F["score = 0.4 nivel + 0.2 temp + 0.2 humedad + 0.2 luz"]
  F --> G{"Nivel bajo mas de 0.8 cm"}
  G -->|si| H["ALTO"]
  G -->|no| I{"score >= 0.6"}
  I -->|si| H
  I -->|no| J{"score >= 0.3"}
  J -->|si| K["MEDIO"]
  J -->|no| L["BAJO"]
```

El nivel sube el riesgo cuando la distancia al sensor aumenta: el agua bajó. La humedad sube el riesgo cuando baja respecto a la base.

## 8.3 LEDs después del score

```mermaid
flowchart TD
  A["actualizarLeds"] --> B{"Simulacion manual"}
  B -->|si| Z["No toca los LEDs"]
  B -->|no| C{"Simulacion automatica"}
  C -->|si| D["LED segun estadoAuto"]
  C -->|no| E{"VPD >= 2.5 kPa"}
  E -->|si| F["Rojo parpadea si la alarma esta habilitada"]
  E -->|no| G{"VPD >= 1.2 kPa"}
  G -->|si| H["Amarillo parpadea, rojo apagado"]
  G -->|no| I["Verde, amarillo o rojo fijos segun riesgo 0, 1 o 2"]
  F --> J["escribirLedRojo respeta alarmaRojaActiva"]
  D --> J
  I --> J
```

## 8.4 Cierre de una muestra de distancia

```mermaid
flowchart TD
  A["cm calculado"] --> B{"20 cm a 400 cm"}
  B -->|si| C["Entra al arreglo de validas"]
  B -->|no| D["No entra"]
  C --> E{"Ya hay 3 intentos"}
  D --> E
  E -->|no| F["Pausa 70 ms"]
  E -->|si| G["Mediana"]
  G --> H{"Salto mayor a 80 cm"}
  H -->|si, primera vez| I["Se rechaza y se conserva el suavizado"]
  H -->|si, segunda vez| J["Se acepta el salto"]
  H -->|no| K["Suavizado: 0.30 mediana + 0.70 anterior"]
```

## 8.5 Evaporación

```mermaid
flowchart TD
  A["T y HR del BME280"] --> B["es = 0.6108 exp 17.27 T / T+237.3"]
  B --> C["ea = es * HR/100"]
  C --> D["VPD = max 0, es - ea"]
  D --> E["prob = VPD/2.5 en por ciento, tope 100"]
  E --> F["mas hasta 10 puntos por el indice de luz / 40000"]
  F --> G["Probabilidad 0 a 100"]
```

La fórmula de saturación es la aproximación de Magnus usada en el cuaderno FAO-56 [4]. No es un tanque evaporímetro.
