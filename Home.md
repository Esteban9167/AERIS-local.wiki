# AERIS local — wiki del nodo

Esta wiki describe únicamente el sistema que vive en la carpeta `local/`: el sketch `MonitorHidrico_LOCAL`, la página que el Arduino guarda en su flash y el visor del PC que está en la misma carpeta. El nodo mide nivel de agua y clima en un punto de la Sabana Centro, fusiona esas señales y avisa en el propio dispositivo y en un tablero servido por el UNO R4 WiFi.

El servidor es el Arduino. Quien esté en la WLAN de la zona, o en el punto de acceso `AERIS-XXXX`, abre la IP del UNO y recibe la página. No hay broker MQTT.

## Cómo está organizada

| Página | Contenido |
| --- | --- |
| [01. Resumen](01-Resumen.md) | Motivación, justificación y mapa de esta wiki |
| [02. Restricciones](02-Restricciones.md) | Técnicas, económicas, de espacio, tiempo, regulación y escalabilidad |
| [03. Arquitectura](03-Arquitectura.md) | Bloques de hardware y de software, criterios de diseño |
| [04. UML — casos de uso](04-UML-casos-de-uso.md) | Actores y casos del nodo |
| [05. UML — estructura](05-UML-estructura.md) | Paquetes, componentes, despliegue y clases lógicas |
| [06. UML — estados](06-UML-estados.md) | Máquinas de Wi-Fi, menú, distancia, luz, HTTP, alarma y simulación |
| [07. UML — secuencias](07-UML-secuencias.md) | Arranque, ciclo, eco, tablero, medición y alarma |
| [08. UML — actividades](08-UML-actividades.md) | Tarea de sensores, fusión y guardado |
| [09. Hardware](09-Hardware.md) | Interconexión de pines y alimentación |
| [10. Módulos de software](10-Modulos.md) | Qué hace cada módulo y con qué funciones |
| [11. Estándares y modelo de negocio](11-Estandares-y-negocio.md) | Normas aplicadas y uso del nodo |
| [12. Configuración experimental](12-Experimental.md) | Montaje, protocolo y qué se observa |
| [13. Autoevaluación](13-Autoevaluacion.md) | Qué cubre el protocolo y qué queda corto |
| [14. Conclusiones](14-Conclusiones.md) | Cierre, retos y trabajo futuro |
| [15. Referencias](15-Referencias.md) | IEEE y fuentes del diseño |
| [16. Anexos](16-Anexos.md) | Rutas HTTP, EEPROM, umbrales y código |
| [17. Declaración de herramientas](17-Declaracion-de-herramientas.md) | Uso de asistencia para redactar esta wiki |

## Dónde está el programa

- Sketch: `local/arduino/MonitorHidrico_LOCAL/MonitorHidrico_LOCAL.ino`
- Página servida: `local/arduino/MonitorHidrico_LOCAL/dashboard.html`, copiada en `dashboard_page.h`
- Visor del PC: `local/` (`npm run dev`, puerto 5174). Lee el mismo Arduino. No es el servidor.

## Qué falta completar en el equipo

Los roles de cada integrante, el enlace de la conversación con la herramienta de asistencia y el video de validación (máximo 5 minutos, todo el equipo en cámara) no salen del firmware. Van en [17. Declaración de herramientas](17-Declaracion-de-herramientas.md) y en la entrega de Teams.
