# SETR P4 – SmartRobot FollowLine & IoT

**Asignatura:** Sistemas Empotrados y de Tiempo Real  
**Titulación:** Grado en Ingeniería de Robótica Software  
**Curso:** 2026/2027  
**Equipo:** FurgonetaConChuches (id 16)  
**Autores:** Ivan Navarro Minaya y Marcos Marqués Chamorro  

La memoria de la práctica se divide en tres documentos:

| Documento | Contenido |
|---|---|
| **Memoria global** (este documento) | Arquitectura del sistema, recorrido de una vuelta, decisiones de diseño generales, modos SAFE y PERFORMANCE, puesta en marcha, pruebas y resultados. |
| [Arduino UNO](docs/arduino.md) | Control en tiempo real: FreeRTOS, sensores, seguidor de línea, máquina de estados, detección del obstáculo y parada. |
| [ESP32-CAM](docs/esp32.md) | Pasarela de comunicaciones: WiFi, MQTT, protocolo serie y traducción de eventos a JSON. |

---

## 0. Demostración

Demostración de funcionamiento del coche en circuito de casa y trazas.

### Modo safe

[▶️ Ver demostración del modo safe](https://ivannavarrominaya.github.io/BLOG_P4_SETR/player_safe.html)


### Modo performance

[▶️ Ver demostración del modo performance](https://ivannavarrominaya.github.io/BLOG_P4_SETR/player_performance.html)

---

## 1. Introducción

El objetivo de la práctica es que el coche (Elegoo Smart Robot Car V4) dé una vuelta a un circuito siguiendo una línea negra, se detenga ante una caja colocada al final y comunique en tiempo real lo que ocurre durante la vuelta a un servidor MQTT de la asignatura.

El sistema usa dos microcontroladores. Un **Arduino UNO con FreeRTOS** conduce el coche y una **ESP32-CAM** comunica con el servidor. Este documento explica cómo encajan las dos partes, las decisiones que afectan al sistema completo y cómo ponerlo en marcha. El detalle de cada placa está en su propia memoria; cuando algo ya está explicado allí, enlazo a ese apartado en vez de repetirlo.

## 2. Requisitos del enunciado

- Seguir la línea con los tres sensores infrarrojos del coche.
- Gestionar la pérdida de la línea: avisar, buscarla y avisar al recuperarla. Si se recupera en menos de 5 s, la vuelta continúa.
- Detectar la caja del final con el sensor ultrasónico y **quedar parado entre 5 y 8 cm** de ella (penalización del 1 % por cada centímetro fuera de ese rango).
- Usar FreeRTOS en el Arduino, **priorizando el seguimiento de línea frente al envío de mensajes**.
- Publicar en MQTT los eventos de la vuelta: `START_LAP`, `PING` (cada 4 s, con el tiempo de vuelta), `LINE_LOST`, `INIT_LINE_SEARCH`, `STOP_LINE_SEARCH`, `LINE_FOUND`, `OBSTACLE_DETECTED` (con la distancia), `END_LAP` (con el tiempo) y `VISIBLE_LINE` (porcentaje de línea vista).
- Dos rondas de evaluación: una con un plan conservador y otra con uno rápido. Gana el coche más rápido; salirse del circuito anula la ronda y no comunicar por MQTT supone suspenso.

## 3. Arquitectura del sistema

### 3.1. Reparto entre las dos placas

```
 Sensores IR ─┐                                                  
 Ultrasonidos ─┼─►  ARDUINO UNO (FreeRTOS)  ── UART 9600 ──►  ESP32-CAM  ── WiFi / MQTT ──►  Broker
 Motores ◄────┘     conduce, mide el tiempo    líneas de texto   traduce a JSON                /SETR/2026/16/
                    y decide los eventos   ◄── READY ─────────   y reintenta
```

| | Arduino UNO | ESP32-CAM |
|---|---|---|
| Papel | Control en tiempo real | Pasarela de comunicaciones |
| Estructura | 3 tareas de FreeRTOS ([tareas](docs/arduino.md#41-tareas-finales)) | `setup()` / `loop()` ([rol del ESP32](docs/esp32.md#1-rol-del-esp32-cam-en-la-arquitectura)) |
| Responsabilidades | Sensores, seguidor de línea, máquina de estados, parada, tiempo de vuelta | WiFi (eduroam), MQTT, handshake, JSON, cola de reintentos |
| Sabe de MQTT | No | Sí |
| Sabe de la vuelta | Sí: decide cuándo empieza, cuándo se pierde la línea y cuándo termina | No: solo traduce lo que recibe |

La idea central es que **cada placa hace solo lo suyo**. El Arduino no sabe nada de WiFi ni de MQTT; solo escribe líneas de texto por el puerto serie. La ESP32 no sabe nada de la vuelta; solo traduce cada línea a un mensaje JSON y se encarga de que llegue al broker. Gracias a eso, cada parte se pudo desarrollar y probar por separado, cada uno de nosotros con la suya, con el protocolo serie como único punto de unión ([tabla de correspondencia UART → MQTT](docs/esp32.md#4-protocolo-serie-y-flujo-de-handshake)).

### 3.2. Estructura del repositorio

```
P4_SETR/
├── README.md              memoria global (este documento)
├── docs/                  imágenes de la memoria
└── code/
    ├── arduino/
    │   ├── arduino.md     memoria del Arduino UNO
    │   ├── arduino.ino
    │   └── src/           Config.h, System/, Hardware/, Control/, Communication/
    └── esp32/
        ├── esp32.md       memoria de la ESP32-CAM
        ├── esp32.ino
        └── src/           Config.h, WiFi/, MQTT/, Communication/, secrets.h.example
```

El detalle de los ficheros de cada placa está en su memoria: [Arduino](docs/arduino.md#22-estructura-del-código) y [ESP32](docs/esp32.md#2-estructura-de-archivos).

## 4. Recorrido de una vuelta

| Fase | Arduino UNO | Línea serie | ESP32-CAM → MQTT |
|---|---|---|---|
| 1. Arranque | Inicializa, deja los motores parados y espera. | | Conecta a WiFi y MQTT ([handshake](docs/esp32.md#41-inicio-sincronizado-handshake)). |
| 2. Salida | Al recibir `READY`, empieza la vuelta y arranca el coche. | ESP → UNO: `READY` (cada 500 ms) · UNO → ESP: `START`, `PING:0` | `START_LAP`, `PING` |
| 3. Seguimiento | Sigue la línea; cada 4 s envía el tiempo. | `PING:<ms>` | `PING` |
| 4. Pérdida | Busca la línea; si no la encuentra en 5 s, se detiene (estado `ERROR`). | `LOST`, `SEARCH_START` | `LINE_LOST`, `INIT_LINE_SEARCH` |
| 5. Recuperación | Vuelve a seguir la línea. | `SEARCH_STOP`, `FOUND` | `STOP_LINE_SEARCH`, `LINE_FOUND` |
| 6. Caja | Pasado el tiempo de ignorar, confirma el obstáculo, fija el tiempo, frena, mide la distancia de parada y envía el final. | `END:<cm>:<vis·100>:<ms>` | `OBSTACLE_DETECTED`, `END_LAP`, `VISIBLE_LINE` |

El detalle de cada fase en el Arduino está en su memoria: [máquina de estados](docs/arduino.md#7-máquina-de-estados), [seguidor y recuperación](docs/arduino.md#65-recuperación-de-la-línea), [parada](docs/arduino.md#83-secuencia-de-parada) y [lado Arduino del protocolo](docs/arduino.md#9-comunicación-lado-arduino).

**Importante para usarlo:** el coche arranca en cuanto la ESP32 envía `READY`, es decir, en cuanto tiene WiFi y MQTT. Hay que colocarlo sobre la línea, en la salida, antes de que la ESP32 se conecte ([antes de una ronda](#64-antes-de-una-ronda)).

## 5. Decisiones de diseño globales

### 5.1. El Arduino es el dueño de la vuelta

Todo el tiempo de la vuelta lo mide el Arduino: el valor de cada `PING` y el tiempo de `END` los calcula él desde el inicio de la vuelta, y la ESP32 solo los copia al JSON. En una primera versión, la ESP32 guardaba el instante de inicio y calculaba el tiempo de los PING. Lo cambiamos porque el Arduino es quien sabe exactamente cuándo empieza la vuelta y cuándo se detecta la caja, y así no hay dos relojes que puedan dar tiempos distintos.

Por la misma razón, el final de la vuelta va en una sola línea (`END`) con la distancia, la visibilidad y el tiempo. La ESP32 genera a partir de ella los tres mensajes finales en el orden que pide el enunciado.

### 5.2. La comunicación no detiene el coche

En la primera versión, si la ESP32 perdía la conexión, el coche se paraba. Lo eliminamos: la vuelta se evalúa por cómo conduce el coche, y pararlo por un corte de WiFi solo empeoraría el resultado. En su lugar, cada placa tolera los fallos a su manera:

- **Arduino:** nunca se bloquea esperando a la comunicación. El control publica los eventos en una cola sin esperar, y la tarea que escribe en el puerto serie tiene la prioridad más baja ([comunicación entre tareas](docs/arduino.md#43-comunicación-entre-tareas)).
- **ESP32:** reconecta la WiFi sin bloquear ([reconexión](docs/esp32.md#52-reconexión-wi-fi-no-bloqueante)) y guarda en una cola los mensajes que no ha podido publicar, para enviarlos en orden al reconectar ([cola FIFO](docs/esp32.md#53-cola-circular-fifo-en-mqtt)).

### 5.3. Dos modos de conducción: SAFE y PERFORMANCE

Como hay dos rondas, preparamos dos modos con filosofías distintas. Los dos usan **el mismo algoritmo**; solo cambian los parámetros, que están en dos ficheros con los mismos nombres. Se elige uno u otro con `LINE_FOLLOWER_MODE` en `Config.h`.

| | SAFE | PERFORMANCE |
|---|---|---|
| Objetivo | Terminar siempre la vuelta | Ir lo más rápido posible sin salirse |
| Velocidad | Moderada; frena en las curvas según el error | Base constante (220) y dirección fuerte; no frena en las curvas |
| Búsqueda de la línea | Lenta y prudente | Rápida, sin dejar de avanzar |
| Arranque potente | No | Sí, 1,4 s a PWM 255 en la recta de salida |
| Disparo y freno en la caja | 9,5 cm · 200 × 4 | 11 cm · 200 × 8 |
| Tiempo de vuelta | ~11,6 s | ~9,5–9,8 s |

La idea más importante de PERFORMANCE es que, en las curvas de clase, **frenar no compensa**: es mejor mantener la velocidad y girar con fuerza. Cómo se llegó a esa conclusión y a los parámetros concretos (incluido el problema del tambaleo y por qué se bajó KP) está en la [memoria del Arduino](docs/arduino.md#67-ajuste-de-los-dos-modos).

### 5.4. Calibración según el lugar

Los sensores infrarrojos leen valores muy distintos según el suelo: el parquet de casa da 35–45 y la moqueta de clase llega a 445. Con la calibración de casa, en clase el coche se salía incluso en recta. Por eso `Config.h` tiene un selector `PLACE_MODE` (`HOME_MODE` / `CLASS_MODE`) con la calibración de cada sitio ([calibración por lugar](docs/arduino.md#52-calibración-por-lugar)).

### 5.5. Fiabilidad: la alimentación

La lección más cara de la práctica fue que muchos fallos no venían del código, sino de la batería. Los motores provocan picos de corriente fuertes, sobre todo al frenar hacia atrás a alta velocidad, y con la batería gastada la tensión cae lo suficiente para reiniciar las placas. Las medidas que tomamos:

- Batería recién cargada para las pruebas importantes y para las rondas.
- Freno de PERFORMANCE con PWM 200 durante más ciclos en lugar de 255 de golpe ([secuencia de parada](docs/arduino.md#83-secuencia-de-parada)).
- Detector de caídas de tensión de la ESP32 desactivado ([brownout](docs/esp32.md#51-desactivación-del-detector-de-brownout)).

## 6. Puesta en marcha

### 6.1. Software necesario

- **Arduino IDE.**
- **Arduino UNO:** librería **FreeRTOS** de feilipu (versión 11.3.3-0, sin modificar) y librería **FastLED** para el LED.
- **ESP32:** soporte de placas ESP32 y librería **Adafruit MQTT Library** ([compilación de la ESP32](docs/esp32.md#6-compilación-y-puesta-en-marcha)).

### 6.2. Configuración

| Dónde | Parámetro | Valores |
|---|---|---|
| `code/arduino/src/Config.h` | `LINE_FOLLOWER_MODE` | `SAFE_MODE` / `PERFORMANCE_MODE` |
| `code/arduino/src/Config.h` | `PLACE_MODE` | `CLASS_MODE` en clase, `HOME_MODE` en casa |
| `code/esp32/src/Config.h` | `WIFI_USE_EDUROAM` | `1` en clase, `0` para la WiFi de casa |
| `code/esp32/src/secrets.h` | Credenciales WiFi | Copiar de `secrets.h.example`; no se sube al repositorio ([parámetros WiFi y MQTT](docs/esp32.md#32-parámetros-wi-fi-y-mqtt)) |

Los parámetros de la caja (`OBSTACLE_IGNORE_MS`, `OBSTACLE_TRIGGER_CM`, `BRAKE_PWM`, `BRAKE_TICKS`) también están en `Config.h` del Arduino y cambian solos con el modo.

### 6.3. Programar las placas

1. **Arduino UNO:** con el conmutador **S1 en `UPLOAD`**, seleccionar la placa Arduino UNO y subir `code/arduino/arduino.ino`. Después, **volver a poner S1 en `CAM`**: el puerto serie del Arduino es el mismo que el del USB, y en `UPLOAD` no habla con la ESP32.
2. **ESP32:** seguir los pasos de su [compilación y puesta en marcha](docs/esp32.md#6-compilación-y-puesta-en-marcha).

### 6.4. Antes de una ronda

1. Batería **recién cargada**.
2. Modo correcto (`SAFE_MODE` en la primera ronda, `PERFORMANCE_MODE` en la segunda), `PLACE_MODE` en `CLASS_MODE` y `WIFI_USE_EDUROAM` en `1`.
3. S1 en `CAM`.
4. Coche sobre la línea en la salida, **antes** de encenderlo o de que la ESP32 se conecte, porque arranca en cuanto recibe `READY`.
5. Opcional: ESP32 conectada por USB con el monitor serie a 115200 para ver las trazas `[ESP] -> READY` y `[UNO] ...`.

## 7. Metodología de pruebas

- **Cambios incrementales.** Un cambio cada vez y prueba en pista antes del siguiente. Cuando algo iba peor, sabíamos exactamente qué lo había causado.
- **Programas auxiliares.** Pequeños programas independientes para probar cada componente sin FreeRTOS ni el resto del sistema: lectura de los IR (valor en bruto, mínimo y máximo), lectura del ultrasonidos y movimiento de los motores con PWM fijos. Sirvieron para distinguir si un problema venía del sensor o de la integración, y para medir los datos físicos del coche.
- **Datos MQTT en vez de impresiones.** Para comparar configuraciones usamos los mensajes de cada vuelta (tiempo, número de `LINE_LOST`, visibilidad y distancia de parada), con varias vueltas por configuración, porque una sola engaña.
- **Simulador calibrado.** Para explorar parámetros de PERFORMANCE sin gastar batería ni horas de pista, usamos el simulador MuJoCo del coche que se nos proporcionó en la asignatura. Dentro se compiló el mismo `LineFollower.cpp` del Arduino, ejecutándose cada 16 ms como en el coche, sobre una reconstrucción de los circuitos de clase y de casa. Los motores del simulador eran ideales (alcanzaban la velocidad pedida al instante), así que se sustituyeron por un modelo de motor de corriente continua con inercia, calibrado con medidas del coche real:

  | Medida en el coche real | Valor |
  |---|---|
  | Velocidad a PWM 120 | 0,44 m/s |
  | Velocidad a PWM 200 | ~0,6–0,67 m/s |
  | Distancia hasta pararse al poner PWM 0 desde PWM 200 | < 5 cm |
  | Pivote en el sitio con ±140 | 3 vueltas en ~3,3 s |

  Cada configuración se probaba con varias variantes del modelo (más o menos agarre, inercia o velocidad, ruido en los sensores) para quedarnos con lo que funcionara en todas. Con el modelo calibrado, la configuración de PERFORMANCE de ese momento daba en simulación 10,2 s en el circuito de casa, prácticamente lo mismo que en la realidad (~10 s). El simulador también nos enseñó sus límites: mientras su modelo de motor no coincidió con la realidad, propuso una mejora que en el coche real no servía ([idea descartada](docs/arduino.md#67-ajuste-de-los-dos-modos)). Toda conclusión del simulador se validó después en pista.

## 8. Problemas a nivel de sistema

Los problemas internos de cada placa están en su memoria ([problemas del Arduino](docs/arduino.md#10-problemas-específicos-del-arduino)). Aquí recogemos los que afectaron al sistema completo:

| Problema | Diagnóstico | Solución |
|---|---|---|
| El Arduino se reiniciaba al frenar y no llegaban los mensajes finales | Batería débil: el pico de corriente de los motores hacía caer la tensión. | Batería nueva y siempre cargada. |
| Algunas vueltas en clase terminaban sin `END` y con `PING` indefinidos | Es el comportamiento del estado `ERROR`: si no se recupera la línea en 5 s, el coche para y no hay fin de vuelta ([máquina de estados](docs/arduino.md#7-máquina-de-estados)). La explicación más probable es que, con la batería baja, el barrido no tuviera fuerza para pivotar sobre la moqueta. | Con la batería cargada, todas las vueltas enviaron los mensajes finales. |
| Vueltas en las que se reiniciaban las dos placas al frenar en la caja: no llegaba `END` y empezaba otra vuelta (`START_LAP` nuevo) | Pico de corriente al frenar con 255 hacia atrás a alta velocidad, con la batería ya gastada. Al reiniciarse, la ESP32 volvía a enviar `READY` y el Arduino empezaba una vuelta nueva. | Freno de PERFORMANCE más suave (200 × 8) y batería cargada para las rondas. |
| Con la potencia WiFi de la ESP32 reducida (`WiFi.setTxPower`) no se publicaba nada | Se probó a bajar la potencia de transmisión para reducir el consumo, pero cortaba la conexión. | Se descartó y se mantuvo la potencia por defecto. |
| La ESP32 no compilaba (`Serial2` no declarado) | Estaba seleccionada la placa Arduino UNO en el IDE. | Seleccionar la placa ESP32 ([compilación](docs/esp32.md#6-compilación-y-puesta-en-marcha)). Además, la subida a 460800 baudios fallaba y hubo que bajarla a 115200. |
| Las placas no se comunicaban | Conmutador S1 en `UPLOAD` después de programar el Arduino. | S1 en `CAM` durante el funcionamiento ([pines y UART](docs/esp32.md#31-pines-y-uart)). |

## 9. Resultados

Todas las configuraciones se probaron en el coche real: primero en un circuito montado en casa (238 × 100 cm, con una forma parecida a la de clase) y después en el de clase. Los valores son de los mensajes MQTT recibidos.

| Modo | Circuito | Tiempo de vuelta | Línea visible | Parada |
|---|---|---|---|---|
| SAFE | Clase | 11,6 s | 90–95 % | — |
| SAFE | Casa | 11,5–12 s | — | 6–8 cm |
| PERFORMANCE (velocidad constante, KP 130 / KD 6) | Clase | 9,6–9,8 s | 92 % | 6 cm |
| PERFORMANCE (antes de corregir el tambaleo) | Casa | 10,3 s de media, con 8–11 pérdidas | 80–92 % | 9–15 cm |
| PERFORMANCE final (KP 90 / KD 11) | Casa | ~9,5 s (de 9,45 a 9,63) | 84–89 % | 5–8 cm |

En todas las pruebas con la batería cargada llegaron todos los mensajes MQTT, en el orden correcto. El tiempo de PERFORMANCE con la configuración final en el circuito de clase se medirá en el examen, porque el suelo y la forma del circuito de clase son distintos de los de casa.

## 10. Conclusiones

- **Separar responsabilidades simplifica todo.** Con el Arduino conduciendo y la ESP32 comunicando, unidos solo por un protocolo de texto muy simple, cada uno pudo desarrollar y probar su parte por separado, y los fallos de comunicación no afectan a la conducción.
- **Un único dueño del tiempo y de la vuelta** evita incoherencias: el Arduino decide y mide, la ESP32 traduce.
- **El mismo algoritmo con dos juegos de parámetros** permitió preparar dos estrategias muy distintas (terminar siempre frente a ir lo más rápido posible) sin duplicar código.
- **El entorno real manda.** La moqueta de clase, el retraso de los motores, el frenado del driver y el ruido eléctrico no se ven en el código; solo aparecieron al probar en el coche y al medir.
- **La fiabilidad es parte del diseño.** Varias vueltas se perdieron por la batería, no por el software. Cuidar la alimentación y suavizar los picos de corriente ha sido tan importante como ajustar el seguidor.
