# 4. UML — casos de uso

Actores: la autoridad (navegador en la WLAN o en el AP), el operador junto al nodo (LCD y pulsadores) y el propio temporizador, que dispara el ciclo sin que nadie pulse.

```mermaid
flowchart LR
  Aut(("Autoridad"))
  Op(("Operador"))
  Tm(("Temporizador"))
  subgraph nodo [Nodo AERIS local]
    UC1["Ver valor actual e historico"]
    UC2["Tomar medicion y guardarla"]
    UC3["Guardar linea base"]
    UC4["Cambiar intervalo de guardado"]
    UC5["Apagar o activar alarma roja"]
    UC6["Encender o apagar la matriz"]
    UC7["Unir el nodo a una WLAN"]
    UC8["Abrir el portal si no hay red"]
    UC9["Leer variables en el LCD"]
    UC10["Simular sequia en el menu"]
    UC11["Medir en segundo plano"]
    UC12["Evaluar riesgo y LEDs"]
  end
  Aut --> UC1
  Aut --> UC2
  Aut --> UC3
  Aut --> UC4
  Aut --> UC5
  Aut --> UC6
  Aut --> UC7
  Aut --> UC8
  Op --> UC7
  Op --> UC8
  Op --> UC9
  Op --> UC10
  Op --> UC3
  Tm --> UC11
  Tm --> UC12
  UC11 --> UC12
  UC2 --> UC12
```

## 4.1 Relación entre casos

| Caso | Incluye | Notas |
| --- | --- | --- |
| Ver valor actual | — | `GET /data`. No dispara una medición nueva. |
| Ver histórico | — | `GET /history`. Hasta 160 filas. El tablero además pinta las últimas lecturas vivas en el navegador. |
| Tomar medición | Evaluar riesgo | `GET /measure`. Mide, guarda con flag manual y refresca LEDs. |
| Guardar línea base | Tomar medición | `GET /savebase` o menú «Guardar base». |
| Apagar alarma | — | `GET /alarmoff`. El score no cambia. Al reiniciar el UNO la alarma vuelve a quedar habilitada. |
| Unir a la WLAN | — | Formulario `/wifi` o `/save` en el portal. La clave queda en EEPROM. |
| Medir en segundo plano | Evaluar riesgo | Cada 350 ms la distancia y cada 2 s el clima, si el menú no tiene tomado el sensor. |

## 4.2 Lo que el actor no puede hacer

- No hay inicio de sesión en el tablero.
- No se publica la lectura fuera de la WLAN del nodo.
- No se borra una fila suelta del anillo: se sobrescribe la más antigua al pasar de 160.
- El caudal no es un caso de uso: el nivel es la distancia al pelo de agua.
