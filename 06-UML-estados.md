# 6. UML — estados

## 6.1 Enlace Wi-Fi

```mermaid
stateDiagram-v2
  [*] --> LeyendoEeprom
  LeyendoEeprom --> Portal: sin credencial valida
  LeyendoEeprom --> IntentandoSta: hay SSID
  IntentandoSta --> EnRed: hay IP
  IntentandoSta --> Portal: no entra
  EnRed --> EnRed: reintento si se cae
  EnRed --> Portal: 8 fallos seguidos
  Portal --> IntentandoSta: /save con SSID
  EnRed --> Portal: menu Config WiFi o BTN1+BTN2 4 s o /wifi/portal
```

En portal y en estación el puerto 80 está abierto. En portal, además, el DNS cautivo responde con la IP del UNO.

## 6.2 Menú del LCD

```mermaid
stateDiagram-v2
  [*] --> Rotacion
  Rotacion --> Menu: pulsador 1 largo
  Menu --> Rotacion: opcion 8 o pulsador 2
  Menu --> Variables: opcion 1
  Menu --> Confirmacion: opcion 2 Guardar base
  Menu --> Historial: opcion 3
  Menu --> SimManual: opcion 4
  Menu --> SimAuto: opcion 5
  Menu --> Evaporacion: opcion 6
  Menu --> Portal: opcion 7 borra Wi-Fi
  Variables --> VariableUnica: pulsador 1 largo
  VariableUnica --> Variables: pulsador 2
  Confirmacion --> Menu: 1200 ms
  Historial --> Menu: pulsador 2
  Evaporacion --> Menu: pulsador 2
  SimAuto --> Menu: pulsador 2
  SimManual --> Menu: fin o pulsador 2
```

Pulsador 1 corto avanza la opción. Pulsador 1 largo (600 ms) entra. Pulsador 2 vuelve. En rotación el LCD cambia de página cada 3 s: temperatura y humedad, presión, distancia, luz. En portal esa rotación muestra el nombre del AP y la IP.

## 6.3 Distancia

```mermaid
stateDiagram-v2
  [*] --> Reposo
  Reposo --> Eco: cada 350 ms, sensor libre
  Eco --> Pausa: muestra valida o timeout
  Eco --> Lista: ya van 3 muestras
  Pausa --> Eco: pasaron 70 ms
  Lista --> Reposo: publicarDistanciaLista
```

Dentro de `Eco`, la ISR ve el flanco de subida y el de bajada. Si no hay bajada antes del tiempo de ida y vuelta a 4 m más 5 ms, la muestra vale −1.

## 6.4 Luz

```mermaid
stateDiagram-v2
  [*] --> Quieta
  Quieta --> Midiendo: pedirLuz cada 2 s
  Midiendo --> Lista: ISR vio el pulso en bajo
  Midiendo --> Lista: pasaron 50 ms sin pulso
  Lista --> Quieta: tarea copia lux y suelta D6
```

`attachInterrupt` solo vive durante `Midiendo`. Al terminar se hace `detachInterrupt` en D6.

## 6.5 Cliente HTTP

Hay dos clientes, cada uno con esta máquina.

```mermaid
stateDiagram-v2
  [*] --> Libre
  Libre --> Lee: server.available
  Lee --> Libre: cabecera de mas de 1500 ms
  Lee --> Libre: /data /alarmoff /alarmon /heart /matrixoff /setinterval
  Lee --> Historico: /history
  Lee --> Mide: /measure o /savebase
  Lee --> Pagina: cualquier otro GET
  Historico --> Libre: JSON completo
  Mide --> Libre: sensores listos o 800 ms
  Pagina --> Libre: flash enviada en trozos de 480 bytes
```

`/history` y la página no se mandan de un golpe: cada vuelta del servidor escribe un tramo y regresa.

## 6.6 Alarma del LED rojo

```mermaid
stateDiagram-v2
  [*] --> Habilitada
  Habilitada --> Apagada: GET /alarmoff
  Apagada --> Habilitada: GET /alarmon
  Habilitada --> Habilitada: riesgo alto o VPD muy alto enciende D9
  Apagada --> Apagada: D9 permanece en bajo
```

Verde y amarillo no pasan por este cerrojo. Al reiniciar, el cerrojo nace habilitado (`alarmaRojaActiva = true`).

## 6.7 Simulación manual

```mermaid
stateDiagram-v2
  [*] --> Espera
  Espera --> Midiendo: pulsador 1 y sensores libres
  Midiendo --> Pausa: distancia y luz listas
  Pausa --> Espera: 600 ms y faltan muestras
  Pausa --> Resultado: ya hay 4 muestras
  Resultado --> [*]: 4 s y vuelve el menu
```

La simulación no escribe el anillo de `/history`.
