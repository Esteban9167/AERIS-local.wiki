# 17. Declaración de herramientas

El enunciado pide declarar la asistencia usada para el desarrollo o para la redacción. Esta página es esa declaración para la wiki del nodo local. El equipo debe completar las casillas que aquí quedan abiertas antes de entregar en Teams.

## 17.1 Herramienta

Se usó el asistente de Cursor (modelo Grok) para ordenar esta wiki a partir del firmware y de la página que ya están en `local/`: el sketch `MonitorHidrico_LOCAL.ino`, `dashboard.html` y el comportamiento del servidor en el puerto 80.

## 17.2 Instrucción

La instrucción pedía una subcarpeta dentro de `local` con una wiki detallada, limitada a este nodo, y el UML completo de esa solución.

## 17.3 Enlace de la conversación

Pegar aquí el enlace de la conversación con el asistente, o transcribir el mensaje completo si el enlace no se puede compartir:

```
[enlace o transcripción]
```

## 17.4 Cómo se comprobó

La wiki se contrastó con el código del nodo, no con una descripción genérica:

- Las interrupciones nombradas (`isrReloj`, `isrEcho`, `isrLuz`, `isrBtn1`, `isrBtn2`) están en el sketch.
- Las rutas `/data`, `/history`, `/measure`, `/savebase`, `/alarmoff` y `/alarmon` están en `despacharHttp`.
- Los pesos 0,4 / 0,2 / 0,2 / 0,2, el atajo de 0,8 cm y los VPD de 1,2 kPa y 2,5 kPa están en las constantes del `.ino`.
- Los pines D2–D9, D11–D13 y el I2C coinciden con los `#define` del sketch.
- El botón «Apagar alarma» está en `dashboard.html` y en la cadena de `dashboard_page.h`.

No se rellenaron errores de medición de una corrida que el equipo no haya hecho. Esa tabla queda en [12. Configuración experimental](12-Experimental.md).

## 17.5 Roles del equipo

| Integrante | Rol | Qué hizo en el nodo local |
| --- | --- | --- |
| | | |
| | | |
| | | |

Completar nombre, rol y contribución. Sin esta tabla el indicador de equipo de la rúbrica no tiene entregable.
