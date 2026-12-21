# Arduino UNO

## 1. Introducción

El Arduino UNO es la parte del sistema que conduce: lee los sensores, ejecuta el seguidor de línea, gestiona la máquina de estados de la vuelta, detecta el obstáculo final y controla la frenada. También mide el tiempo de la vuelta y decide qué eventos se comunican. La ESP32 solo los traduce a MQTT ([reparto entre las dos placas](../../README.md#31-reparto-entre-las-dos-placas)).

Este documento no describe solo el resultado final. También explica el recorrido: la primera versión que tenía, los problemas que aparecieron al probar en el coche real, las decisiones que tomé para resolverlos y cómo ajusté los dos modos de conducción. Muchos de los aprendizajes más importantes han salido precisamente de esos errores.

## 2. Hardware y estructura del código

### 2.1. Hardware que gestiona el Arduino

| Elemento | Conexión | Observaciones |
|---|---|---|
| 3 sensores IR ITR20001 | A2 (izq.), A1 (centro), A0 (der.) | Separados 13 mm; la cinta mide 15 mm. Entre los tres ven la línea en unos ±2 cm. |
| Ultrasonidos HC-SR04 | TRIG 13, ECHO 12 | Tarda ~2,2 ms en empezar el eco (medido). |
| Motores (driver TB6612) | STBY 3; derecho AIN1 7 / PWMA 5; izquierdo BIN1 8 / PWMB 6 | Un pin de sentido y un PWM por lado. |
| LED WS2812 | Pin 4 | Verde: línea vista; rojo: línea perdida. |
| UART con la ESP32 | Pines 0/1, 9600 baudios | Compartido con el USB: el conmutador S1 debe estar en "CAM" para hablar con la ESP32 ([pines y UART](../esp32/esp32.md#31-pines-y-uart)) y en "UPLOAD" para programar. |

### 2.2. Estructura del código

```
code/arduino/
├── arduino.ino                 setup() inicializa; loop() vacío
└── src/
    ├── Config.h                pines, calibración, temporización y parámetros por modo
    ├── System/
    │   ├── Robot.cpp           inicialización ordenada de hardware y tareas
    │   └── UltrasonicTask.cpp  tarea de ultrasonidos + buzón de distancia
    ├── Hardware/               Infrared, Ultrasonic, Motors, LEDs
    ├── Control/
    │   ├── ControlTask.cpp     tarea principal: IR, follower, obstáculo, motores, eventos
    │   ├── StateMachine.cpp    estados de la vuelta
    │   └── Follower/
    │       ├── LineFollower.cpp       algoritmo común
    │       ├── SafeFollower.h         parámetros del modo SAFE
    │       └── PerformanceFollower.h  parámetros del modo PERFORMANCE
    └── Communication/
        ├── CommunicationTask.cpp  única tarea que usa Serial
        └── SerialProtocol.cpp     formato de las líneas del protocolo
```

Toda la configuración está en `Config.h`. Los parámetros del seguidor de cada modo están en su propio fichero, con los mismos nombres en los dos, y `LineFollower.cpp` incluye uno u otro según `LINE_FOLLOWER_MODE`. Así el algoritmo es exactamente el mismo y solo cambian los números. Cómo elegir el modo y el lugar se explica en la [puesta en marcha](../../README.md#62-configuración).

## 3. Punto de partida y evolución del diseño

### 3.1. La primera versión

La primera versión que tenía compilaba, pero no se había probado en el coche. Tenía estas características:

- **Cuatro tareas:** `InfraredTask` (prioridad 3, leía los IR cada 15 ms y los enviaba por una cola), `ControlTask` (prioridad 2, bloqueada en esa cola con `portMAX_DELAY`), `UltrasonicTask` (1) y `CommunicationTask` (0).
- **Un handshake de cuatro mensajes** (`READY`, `NOT_READY`, `START_REQ`, `START_OK`), en el que la ESP32 calculaba el tiempo de vuelta y el Arduino solo pedía los PING.
- **Un seguidor de línea "binario":** cada sensor era simplemente línea / no línea, y la corrección dependía de qué combinación se veía.
- **Los periodos expresados en milisegundos** con `pdMS_TO_TICKS()`.

Al revisarla a fondo y empezar las pruebas reales aparecieron varios problemas que obligaron a cambiar bastante el diseño:

| Aspecto | Primera versión | Versión final | Motivo |
|---|---|---|---|
| Tareas | 4 (IR separada del control) | 3 (el control lee los IR) | Faltaba RAM para cuatro pilas ([4.4](#44-memoria-de-cuatro-tareas-a-tres)). |
| Periodos | `pdMS_TO_TICKS(15)` | Directamente en ticks (1 tick ≈ 16 ms) | `pdMS_TO_TICKS(15)` vale 0 en el UNO ([4.2](#42-dos-errores-de-temporización-con-la-librería)). |
| `loop()` | Con código | Vacío | En esta librería `loop()` se ejecuta dentro de la tarea idle ([4.2](#42-dos-errores-de-temporización-con-la-librería)). |
| Sensores IR | Binarios | Analógicos normalizados 0–1000 | Un error continuo permite un control proporcional real ([5](#5-sensores-infrarrojos)). |
| Control | Correcciones por casos | PD con velocidad base adaptativa | Respuesta suave y ajustable con pocos parámetros ([6](#6-seguidor-de-línea)). |
| Protocolo | 4 mensajes de handshake; la ESP mide el tiempo | `READY` / `START`; el Arduino mide el tiempo | Un único reloj y menos estados intermedios ([9](#9-comunicación-lado-arduino)). |
| Comunicación caída | Paraba el coche | El coche sigue | El coche no debe depender de la WiFi para conducir ([decisiones globales](../../README.md#52-la-comunicación-no-detiene-el-coche)). |
| Fin de vuelta | Frenar al ver el obstáculo | Confirmar, frenar, esperar, medir y enviar | Para cumplir el rango de 5–8 cm ([8](#8-detección-del-obstáculo-y-parada)). |

La forma de trabajar con la que fui validando cada cambio (programas auxiliares, logs MQTT, simulador) se describe en la [metodología de pruebas](../../README.md#7-metodología-de-pruebas).

## 4. FreeRTOS: tareas, prioridades y temporización

### 4.1. Tareas finales

| Tarea | Prioridad | Pila | Activación | Responsabilidad |
|---|---:|---:|---|---|
| `CTL` (`ControlTask`) | 3 | 256 B | Periódica, cada tick (~16 ms), con `vTaskDelayUntil` | Lee los IR, actualiza el LED, ejecuta el seguidor y la detección del obstáculo, avanza la máquina de estados, manda las velocidades a los motores y publica los eventos. |
| `US` (`UltrasonicTask`) | 1 | 128 B | Periódica, cada tick | Mide la distancia con `pulseIn` y la deja en un buzón. |
| `COM` (`CommunicationTask`) | 0 | 192 B | Bloqueada en la cola de eventos, con timeout hasta el siguiente PING | Única tarea que usa `Serial`: handshake, PING y líneas de eventos. |

**Justificación de las prioridades.** El control tiene la prioridad máxima porque es lo único que no puede retrasarse: un ciclo tarde significa que el coche avanza más de un centímetro sin corregir. Los ultrasonidos van por debajo porque `pulseIn` es una espera activa que puede durar hasta 6 ms; si tuvieran más prioridad que el control, cada medida retrasaría el seguimiento. La comunicación tiene prioridad 0, la mínima, para cumplir el requisito de priorizar el seguidor frente al envío de PING: solo usa la CPU cuando las otras dos están bloqueadas, y los mensajes salen por el buffer de transmisión de `Serial`, sin parar el control.

**Por qué el control usa `vTaskDelayUntil` y no una cola.** En la primera versión el control esperaba bloqueado en la cola de los IR. Al unir las dos tareas, el control pasó a ser periódico por sí mismo. `vTaskDelayUntil` mantiene el periodo fijo aunque el trabajo de cada ciclo dure más o menos. Además coloqué la llamada al **principio** del bucle: el bucle tiene varios `continue` (esperando conexión, parado en el obstáculo…), y si la espera estuviera al final, esos `continue` se la saltarían y la tarea se quedaría ejecutando sin parar.

### 4.2. Dos errores de temporización con la librería

Al leer la documentación de la librería de FreeRTOS (feilipu, versión 11.3.3) encontré dos detalles que hacían que la primera versión no funcionara como yo creía:

1. **El tick es de ~16 ms.** En el UNO, el tick de FreeRTOS lo genera el watchdog, no un temporizador: `portTICK_PERIOD_MS` vale 16. Por eso `pdMS_TO_TICKS(15)` da **0**, y `vTaskDelayUntil(…, 0)` no bloquea: la tarea "periódica" se ejecutaba en bucle continuo y dejaba sin CPU a las de menor prioridad. Desde entonces todos los periodos se expresan directamente en ticks (`CONTROL_TASK_PERIOD_TICKS 1`), y añadí `static_assert` que impiden compilar con un periodo de 0 ticks. Un `static_assert` comprueba la condición en tiempo de compilación: si alguien pone un 0, el programa no llega a compilarse en vez de fallar en el coche.
2. **`loop()` se ejecuta dentro de la tarea idle.** Cualquier espera o trabajo en `loop()` bloquea la tarea idle, que es la que libera la memoria de las tareas borradas y la que entra cuando no hay nada que hacer. Por eso `loop()` está vacío y todo el trabajo se hace en tareas.

### 4.3. Comunicación entre tareas

- **Distancia ultrasónica: buzón con sobrescritura.** Es una cola de longitud 1 que se escribe con `xQueueOverwrite` y se lee con `xQueuePeek`. Al control solo le interesa la última medida, no el historial. Cada medida lleva un **número de secuencia** y una **marca de tiempo** (en ticks). Con la secuencia, el control sabe si la medida es nueva o ya la había usado; esto es importante porque la confirmación del obstáculo debe contar medidas distintas, no la misma leída dos veces. Con la marca de tiempo descarta medidas de más de 3 ticks, para no frenar por una lectura antigua.
- **Eventos hacia la comunicación: cola de 4 elementos.** El control nunca escribe en `Serial`: publica un evento pequeño (`CommEvent`: tipo, tiempo, distancia y visibilidad) con `xQueueSend` y timeout 0, así que nunca se bloquea esperando a la comunicación. La tarea de comunicaciones los recoge y los convierte en líneas de texto. Así solo una tarea usa `Serial` y no hacen falta mutex.

### 4.4. Memoria: de cuatro tareas a tres

El ATmega328P solo tiene 2 KB de RAM, y en FreeRTOS cada tarea necesita su propia pila y su bloque de control. Al medir la memoria de la primera versión (cuatro tareas, más la tarea idle y la de temporizadores que crea la propia librería), **faltaban unos 400 bytes**.

Valoré varias opciones:

- **Modificar la configuración de FreeRTOS** (copiar la librería y desactivar, por ejemplo, la tarea de temporizadores). La descarté: la librería nos la proporciona el profesor y no me parece correcto entregar una versión modificada.
- **Meter también el ultrasonidos dentro del control.** La descarté porque quería mantener separada la tarea de ultrasonidos: `pulseIn` es una espera activa y, en su propia tarea de menor prioridad, no puede retrasar el seguimiento.
- **Unir la lectura de los IR con el control.** Es la que elegí. La tarea de IR solo leía tres entradas analógicas (unos 300 µs) y se las pasaba al control, que siempre las consumía inmediatamente después. Separarlas no aportaba nada en tiempo real y costaba una pila entera y una cola.

Además reduje el consumo de RAM en detalles que en un ordenador no importarían, pero en un AVR sí:

- **Cadenas en flash:** en AVR, cualquier cadena literal se copia a RAM al arrancar. Por eso todas las líneas del protocolo usan `F("...")` y la comparación con `READY` usa `strcmp_P`, que lee directamente desde flash.
- **Nombres cortos** para las tareas (`"CTL"`, `"US"`, `"COM"`).
- **Tipos pequeños** (`uint8_t`, `int8_t`) en el estado del seguidor.
- **Una cola de eventos de 4 huecos:** como mucho se acumulan 2 o 3 eventos, y cada hueco ocupa 9 bytes.

La versión final ocupa unos 20 KB de flash y 578 B de RAM global, y el heap de FreeRTOS tiene margen suficiente para crear las tres tareas. No hay ninguna reserva dinámica de memoria durante la ejecución: todo se crea al arrancar.

### 4.5. Inicialización

`setup()` llama a `initializeRobot()`, que inicializa el hardware en un orden concreto: primero los motores, dejándolos parados, para que el coche no se mueva mientras arranca el resto. Después los sensores, el LED y la máquina de estados, y por último las tareas: ultrasonidos, comunicaciones y control. Las comunicaciones se crean antes que el control para que la cola de eventos ya exista cuando el control publique el primero. Si alguna creación falla, se desactivan los motores (`STBY` a nivel bajo) y el coche no arranca.

## 5. Sensores infrarrojos

### 5.1. De binario a analógico normalizado

El primer cambio importante del seguidor fue dejar de tratar los IR como binarios. Con solo "línea / no línea" por sensor, el error de posición solo puede tomar unos pocos valores, y el coche corrige a golpes. Con los valores analógicos se puede calcular un error continuo.

Como cada sensor lee valores distintos sobre la misma superficie, primero normalizo cada uno con su propia calibración:

```cpp
valor = (bruto − suelo) · 1000 / (cinta − suelo)    // limitado a [0, 1000]
```

0 significa "suelo" y 1000 "cinta". Uso aritmética `long` porque `(bruto − suelo) · 1000` desborda un `int` de 16 bits, y un `static_assert` comprueba que en cada sensor `cinta > suelo`, para que la división nunca sea por cero o negativa.

Cada sensor se considera "sobre la línea" si su valor normalizado supera 500. Ese indicador binario solo se usa para decidir si la línea se ve; el control usa siempre los valores continuos.

### 5.2. Calibración por lugar

La calibración fue uno de los problemas más instructivos. Con el programa auxiliar medí:

| Superficie | Lecturas en bruto |
|---|---|
| Parquet de casa | 35–45 |
| Moqueta de clase | 43–445 (L), 43–305 (M), 43–342 (R), según el punto |
| Cinta negra (ambos sitios) | 955–975 |

La primera vez que probé en clase, el modo SAFE (validado en casa) **se salía en todas las vueltas, incluso en recta**, mientras que PERFORMANCE aguantaba. La causa era la calibración de casa (suelo = 70):

- Una mancha oscura de la moqueta se normalizaba a casi 450, muy cerca del umbral de 500.
- Los sensores laterales nunca bajaban a 0, así que el error se quedaba "aplastado". Por ejemplo, con la línea bajo el sensor derecho el error valía 0,57 en lugar de 1. SAFE, con poca ganancia, no llegaba a corregir lo suficiente; PERFORMANCE, con el doble de ganancia, lo compensaba.

La solución fue calibrar cada sensor con el valor máximo medido en la moqueta más un pequeño margen (460 / 320 / 360). Para no tener que cambiar números cada vez, añadí en `Config.h` el selector `PLACE_MODE`, con un bloque de calibración para casa (`HOME_MODE`) y otro para clase (`CLASS_MODE`).

Al revisar el código para la entrega detecté que ese bloque tenía **los valores de casa y de clase intercambiados**: `CLASS_MODE` cargaba la calibración de casa. Lo corregí. Es un buen ejemplo de por qué conviene revisar también lo que "parece funcionar".

## 6. Seguidor de línea

### 6.1. Error de posición

Con los valores normalizados calculo el error como:

```
e = (R − L) / (L + M + R)
```

Vale 0 con la línea centrada, es positivo con la línea a la derecha y negativo a la izquierda, y está acotado entre −1 y +1. Dividir por la suma hace que el error no dependa de lo "negra" que se vea la cinta en cada momento. Si ningún sensor supera el umbral, no se calcula el error y se pasa a la recuperación.

### 6.2. Controlador PD

La corrección se calcula como:

```
corrección = KP · e + KD · dFilt        // limitada a ±MAX_CORRECTION
```

- **Sin término integral.** Lo implementé al principio, con anti-windup, pero en las pruebas Ki = 0 siempre era lo mejor: la línea cambia de curvatura continuamente y no hay un error constante que corregir, así que la integral solo añade inercia en las curvas. Al confirmarlo lo eliminé del código y el controlador quedó como un PD puro.
- **Derivada filtrada.** El error continuo arrastra el ruido de los IR, y derivarlo lo amplifica. Por eso la derivada pasa por un filtro paso bajo, `dFilt = α · dRaw + (1 − α) · dFilt` con α = 0,5, que quita el ruido sin retrasar demasiado la respuesta. Después de pivotar en la búsqueda de la línea, el historial del PD se reinicia, porque el error anterior ya no tiene relación con el actual.

### 6.3. Velocidad base adaptativa

La velocidad base se reduce según el error, para frenar solo cuando la curva lo pide:

```
base = max(V_MIN, V_MAX − K_SLOW · |e|filtrado)      (o |e|² en modo cuadrático)
```

El |error| pasa por un **filtro asimétrico**: cuando el error sube (llega una curva) el filtro sigue rápido, con el coeficiente `FILTER_UP`, y el coche frena enseguida; cuando baja (sale de la curva) sigue despacio, con `FILTER_DOWN`, y el coche recupera la velocidad poco a poco. Así un pico de ruido no da tirones de velocidad y el coche no acelera hasta estar bien encarado. Con `K_SLOW = 0` la base es constante, que es lo que acabó usando PERFORMANCE ([6.7](#67-ajuste-de-los-dos-modos)).

### 6.4. Reparto a los motores

Cada lado recibe `base ± corrección`. Si un lado supera 255, **resto el exceso a los dos lados** en vez de recortar solo el saturado. Lo que hace girar al coche es la diferencia entre ruedas; si se recortara solo el lado saturado, la diferencia disminuiría y el coche giraría menos justo cuando más lo necesita. Después cada lado se limita a `[−V_REV_MAX, 255]`, para que la rueda interior pueda ir hacia atrás de forma controlada en las curvas cerradas.

Una curiosidad del driver de este coche: con PWM 0 el motor no queda libre, sino frenado. Lo medí: yendo a PWM 200 y poniendo los motores a 0, el coche se para en menos de 5 cm. Esto fue importante más adelante ([6.7](#67-ajuste-de-los-dos-modos)).

### 6.5. Recuperación de la línea

Cuando ningún sensor ve la línea, el seguidor actúa **desde la primera muestra**, sin esperar. El evento de pérdida, en cambio, se confirma con 2 muestras seguidas, para no enviar `LOST` por un parpadeo de un solo ciclo. La recuperación tiene dos fases:

1. **Fase 1, "volver por donde se fue":** el seguidor recuerda en qué lado estaba la línea la última vez que se vio con claridad (|e| > 0,3; por debajo de eso el ruido podría cambiar el lado). Si la línea se ha perdido en una curva, es porque la curva era más cerrada de lo que el coche giraba, así que hay que girar más fuerte hacia ese mismo lado. Dura como mucho `TURN_MS`.
2. **Fase 2, barrido creciente:** si la fase 1 no la encuentra, el coche pivota en el sitio a un lado y a otro del punto de pérdida, con tramos cada vez más largos. El primer tramo dura el doble para deshacer el giro de la fase 1.

Al recuperar la línea, la velocidad base se limita durante `REACQUIRE_MS` para no salir disparado y volver a perderla. El límite de 5 s lo controla la máquina de estados, no el seguidor ([7](#7-máquina-de-estados)).

### 6.6. Arranque potente

Al principio de la vuelta, el modo PERFORMANCE usa PWM 255 durante `BOOST_MS` para aprovechar la recta de salida. El arranque se cancela para siempre si el error supera 0,3 (llega una curva o el coche se desvía) o si se pierde la línea, de modo que nunca entra a fondo en una curva. En SAFE está desactivado.

### 6.7. Ajuste de los dos modos

Qué busca cada modo y por qué hay dos se explica en la [memoria global](../../README.md#53-dos-modos-de-conducción-safe-y-performance). Aquí describo cómo llegué a sus parámetros.

**SAFE** busca terminar siempre la vuelta. Lo ajusté en casa con pocos parámetros: velocidad moderada, reducción lineal en curva y una búsqueda lenta. Lo di por bueno y no lo he vuelto a tocar.

**PERFORMANCE** ha sido lo que más iteraciones ha necesitado:

1. **Primera versión:** frenaba en las curvas (reducción cuadrática) y aceleraba en recta. En casa era **más lento que SAFE** (14,9 s y 19 pérdidas). La recuperación giraba de más, de modo que encadenaba una pérdida tras otra, y el arranque potente era demasiado largo.
2. **Simulador:** para no ajustar a ciegas usé el simulador MuJoCo del coche ejecutando el mismo `LineFollower.cpp` (cómo lo preparé y lo calibré se explica en la [metodología de pruebas](../../README.md#7-metodología-de-pruebas)).
3. **Velocidad constante con dirección fuerte:** la conclusión más útil fue que en las curvas de clase frenar no compensaba: era mejor mantener la base constante (`K_SLOW = 0`) y girar con fuerza. Con esa idea PERFORMANCE bajó a **9,8 s en clase**.
4. **Una idea descartada:** probé una "frenada activa" a la entrada de las curvas (un pulso de PWM hacia atrás). En simulación parecía muy útil, pero solo porque el modelo inicial suponía que con PWM 0 el coche seguía por inercia. Cuando medí que el driver ya frena con PWM 0 ([6.4](#64-reparto-a-los-motores)), la ventaja desapareció y no la incorporé. Fue una buena lección: un modelo solo vale si se contrasta con medidas reales.
5. **El tambaleo a la salida de las curvas:** con KP 130–160 el coche tambaleaba ~0,5 s al salir de cada curva y perdía la línea 8–11 veces por vuelta. El simulador sin retrasos no lo reproducía, pero al añadir **un pequeño retraso en la respuesta de los motores** (6–12 ms, por el driver, la holgura de la reductora y la inercia) aparecía exactamente ese comportamiento: con tanta ganancia, la corrección llega tarde, el coche cruza la línea y corrige hacia el otro lado. La solución fue **bajar KP a 90 manteniendo KD en 11**. Con menos ganancia proporcional y la misma derivativa, el coche se asienta en un solo movimiento. El tiempo en el circuito de casa bajó de 10,3 s a unos **9,5 s**.

También calculé un mínimo teórico de tiempo para ese circuito. En una curva, la rueda exterior tiene que ir más rápida que el centro del coche, y como ya va a PWM 255, la única forma de girar es bajar la velocidad. Con la velocidad máxima medida, el mínimo sale entre 9,3 y 9,6 s, así que los 9,5 s finales están muy cerca del límite físico del coche en ese circuito.

**Parámetros finales:**

| Parámetro | SAFE | PERFORMANCE | Significado |
|---|---:|---:|---|
| `KP` | 60 | 90 | PWM de corrección por unidad de error |
| `KD` | 0,5 | 11 | Amortiguación (PWM·s) |
| `MAX_CORRECTION` | 120 | 200 | Límite de la corrección |
| `V_MAX` | 150 | 220 | Base con error 0 |
| `V_MIN` / `K_SLOW` | 80 / 70 (lineal) | — / 0 (base constante) | Reducción en curva |
| `FILTER_UP` / `FILTER_DOWN` | 0,3 / 0,3 | 1,0 / 0,2 | Filtro del \|error\| para la velocidad |
| `V_REV_MAX` | 60 | 170 | Marcha atrás máxima de la rueda interior |
| `TURN_FORWARD` / `TURN_DIFF` / `TURN_MS` | 40 / 120 / 500 | 100 / 150 / 250 | Fase 1 de la recuperación |
| `SWEEP_PWM` | 110 | 140 | Pivote de la fase 2 |
| `V_REACQUIRE` / `REACQUIRE_MS` | 80 / 250 | 180 / 100 | Límite de velocidad tras recuperar la línea |
| `BOOST_MS` | 0 | 1400 | Arranque potente |

## 7. Máquina de estados

La máquina de estados la ejecuta solo la tarea de control, así que no necesita protección contra accesos concurrentes. Las únicas variables que escribe otra tarea (la de comunicaciones: conexión lista y orden de salida) son `volatile`.

| Estado | Qué hace el coche | Transiciones |
|---|---|---|
| `WAITING_FOR_CONNECTION` | Motores parados | → `READY` al recibir `READY` de la ESP32 |
| `READY` | Motores parados | → `FOLLOWING_LINE` con la orden de salida |
| `FOLLOWING_LINE` | Sigue la línea | → `LINE_LOST` si se pierde · → `OBSTACLE_STOP` si se confirma el obstáculo |
| `LINE_LOST` | Busca la línea (fase 1) | → `FOLLOWING_LINE` si se recupera · → `LINE_RECOVERY` |
| `LINE_RECOVERY` | Busca la línea | → `FOLLOWING_LINE` si se recupera · → `ERROR` a los 5 s · → `OBSTACLE_STOP` |
| `OBSTACLE_STOP` | Secuencia de parada | → `LAP_FINISHED` al enviar `END` |
| `LAP_FINISHED` / `ERROR` | Motores parados | Terminales |

Decisiones relevantes:

- **El cronómetro de los 5 s empieza en `LINE_LOST`**, es decir, en el momento en que se confirma la pérdida, no al pasar a `LINE_RECOVERY`.
- **La recuperación solo se notifica tras una pérdida.** El evento de línea encontrada se genera únicamente al volver a `FOLLOWING_LINE` desde un estado de pérdida.
- **El obstáculo se ignora durante los primeros `OBSTACLE_IGNORE_MS` de la vuelta** (6 s en SAFE y 7,5 s en PERFORMANCE, unos 2–3 s por debajo del tiempo de vuelta de cada modo). La caja solo está al final, y así una lectura falsa al principio no puede terminar la vuelta. Se comprueba también durante la búsqueda: si el coche llega a la caja mientras busca la línea, también se detiene.
- **Al entrar en `OBSTACLE_STOP` se fijan el tiempo de vuelta y la visibilidad**, porque según el enunciado la vuelta termina al detectar el obstáculo. La frenada posterior no cuenta en el tiempo.
- **La visibilidad** es el porcentaje de ciclos de control de la vuelta en los que algún sensor veía la línea.
- **La pérdida de comunicación no lleva a `ERROR`** ([decisiones globales](../../README.md#52-la-comunicación-no-detiene-el-coche)).
- **En `ERROR` el coche se para y no hay fin de vuelta**, así que no se envía `END`. La tarea de comunicaciones no se entera de ese estado y sigue enviando `PING`. Lo comprobé en una prueba con los motores apagados: el coche no podía recuperar la línea y, a los 5 s, entraba en `ERROR` con ese comportamiento.

## 8. Detección del obstáculo y parada

### 8.1. Medida de la distancia

La distancia se obtiene del tiempo de vuelo del sonido, `d = t · 0,0343 / 2` (t en µs, d en cm), dividiendo entre dos porque el sonido va y vuelve.

**El timeout de `pulseIn`** fue uno de los problemas más difíciles de entender:

1. **Con 2000 µs nunca medía.** El sensor tarda ~2,2 ms en empezar el eco (lo medí con el programa auxiliar), así que el timeout acababa antes de que empezara.
2. **Con 3500 µs solo veía hasta unos 4 cm,** así que siempre detectaba tarde y chocaba. La razón es que `pulseIn` usa **un único presupuesto de tiempo** para esperar el inicio del pulso y para medir su duración, y esa espera inicial se lo comía casi entero.
3. **Con 6000 µs** cubre el arranque del eco y el rango que me interesa (hasta unos 15–20 cm). Es el valor definitivo.

Esto tiene una consecuencia de diseño: cada medida puede tener ocupada la CPU hasta 6 ms. Por eso el ultrasonidos está en su propia tarea, con menos prioridad que el control ([4.1](#41-tareas-finales)).

### 8.2. Confirmación y filtrado

Para dar el obstáculo por detectado hacen falta **2 medidas nuevas seguidas** (`OBSTACLE_CONFIRM_SAMPLES`) por debajo del disparo. Una lectura no válida reinicia la cuenta.

**Falsas detecciones por ruido eléctrico.** Con la configuración final de PERFORMANCE, el coche empezó a detenerse en mitad del circuito y a enviar `END` con distancia 1 cm. Siempre ocurría justo después de que acabara `OBSTACLE_IGNORE_MS`, cuando el coche estaba en las curvas del fondo. Con el programa auxiliar el sensor medía bien, pero ahí los motores estaban parados. La causa era el **ruido de los motores**: con la rueda interior invirtiendo con fuerza en las curvas, el ruido metía pulsos muy cortos en la línea `ECHO`, que `pulseIn` interpretaba como ecos de ~1 cm. Como el HC-SR04 no mide por debajo de unos 2 cm, y el coche se para a 5–8 cm, cualquier lectura menor de **2,5 cm** (`ULTRASONIC_MIN_CM`) se trata como no válida.

### 8.3. Secuencia de parada

Al confirmarse el obstáculo:

1. Se fijan el tiempo de vuelta y la visibilidad ([7](#7-máquina-de-estados)).
2. **Freno:** PWM hacia atrás (`BRAKE_PWM`) durante `BRAKE_TICKS` ciclos.
3. **Espera** de 6 ciclos con los motores a 0, para que el coche quede quieto.
4. **Medida final:** se espera una medida nueva y válida (como mucho 4 ciclos); si no llega, se usa la distancia de la detección.
5. Se envía `END` con esa distancia y se pasa a `LAP_FINISHED`.

El profesor confirmó que `OBSTACLE_DETECTED` debe llevar la **distancia a la que queda parado** el coche, que es la que se evalúa en el rango de 5–8 cm. Por eso se mide después de parar y no en el momento de la detección.

El disparo y el freno dependen de la velocidad de cada modo, así que se ajustaron en pista:

| | Disparo | Freno | Resultado |
|---|---|---|---|
| SAFE | 9,5 cm | 200 × 4 ciclos | Para entre 6 y 8 cm |
| PERFORMANCE | 11 cm | 200 × 8 ciclos | Para en torno a 5–8 cm |

En PERFORMANCE el freno empezó siendo 255 × 6. Lo cambié a 200 durante más ciclos porque frenar de golpe con 255 hacia atrás a ~0,7 m/s provocaba un pico de corriente que, con la batería algo gastada, reiniciaba las placas justo antes de enviar `END` ([problemas a nivel de sistema](../../README.md#8-problemas-a-nivel-de-sistema)). Frenando con 200 se detiene casi en la misma distancia y con un pico menor.

## 9. Comunicación: lado Arduino

El formato de las líneas, su traducción a JSON y el handshake visto desde la ESP32 están en la [memoria de la ESP32](../esp32/esp32.md#4-protocolo-serie-y-flujo-de-handshake). Aquí explico solo lo que hace el Arduino.

### 9.1. Handshake y salida

La tarea de comunicaciones lee el puerto serie sin bloquear (`pollReadyLine`): acumula caracteres en un buffer de 16 bytes y, al llegar `\n`, compara la línea con `READY`. Una línea demasiado larga se descarta entera. Al recibir el primer `READY`, marca la comunicación como lista y pide la salida a la máquina de estados. A partir de ahí, los `READY` repetidos que sigue enviando la ESP32 se ignoran.

Cuando la máquina de estados pasa a `FOLLOWING_LINE`, el control publica el evento de inicio y la tarea de comunicaciones envía `START` seguido del primer `PING:0`.

**Por qué este handshake.** El de la primera versión (`READY`, `NOT_READY`, `START_REQ`, `START_OK`) tenía más estados intermedios de los necesarios y más situaciones en las que podía quedarse colgado. Con `READY` repetido hasta recibir `START`, da igual qué placa arranque antes: el Arduino acaba recibiendo un `READY` en algún momento.

### 9.2. Eventos y PING

| Evento interno | Líneas que envía el Arduino |
|---|---|
| Inicio de vuelta | `START` y `PING:<ms>` (t ≈ 0) |
| Cada 4 s durante la vuelta | `PING:<ms>` |
| Pérdida confirmada | `LOST` y `SEARCH_START` |
| Línea recuperada | `SEARCH_STOP` y `FOUND` |
| Fin de la secuencia de parada | `END:<cm>:<visibilidad·100>:<ms>` |

- **El Arduino es el dueño del tiempo:** el `<ms>` de cada `PING` y del `END` lo calcula el Arduino desde el inicio de la vuelta ([decisiones globales](../../README.md#51-el-arduino-es-el-dueño-de-la-vuelta)).
- **El PING no tiene un temporizador propio.** La tarea de comunicaciones espera en la cola de eventos con un timeout que termina justo cuando toca el siguiente PING. Así atiende los eventos en cuanto llegan y, si no llega ninguno, despierta a tiempo para el PING, sin consultar continuamente.
- **El `END` lleva todos los datos del final en una sola línea,** y es la ESP32 la que publica los tres mensajes finales en el orden que pide el enunciado. Tras enviarlo, la tarea deja de mandar `PING`.

## 10. Problemas específicos del Arduino

Además de los que ya he explicado en cada sección (el tick de 16 ms y `loop()` en la tarea idle en [4.2](#42-dos-errores-de-temporización-con-la-librería), la RAM en [4.4](#44-memoria-de-cuatro-tareas-a-tres), la calibración de clase en [5.2](#52-calibración-por-lugar), el tambaleo de PERFORMANCE en [6.7](#67-ajuste-de-los-dos-modos), el timeout del ultrasonidos en [8.1](#81-medida-de-la-distancia) y el ruido de los motores en [8.2](#82-confirmación-y-filtrado)), estos son otros problemas del lado del Arduino:

| Problema | Diagnóstico | Solución |
|---|---|---|
| Error de enlazado: varias definiciones de `getLatestDistance(DistanceData&)`, en `UltrasonicTask.cpp.o` y `SensorTask.cpp.o` | Al reorganizar las tareas quedó la implementación antigua en `SensorTask.cpp` junto a la nueva. No era un error del código, sino de dos ficheros que definían la misma función global. | Una única implementación. El fichero se llama `UltrasonicTask` porque ya solo contiene esa tarea. |
| En PERFORMANCE se detectaba la caja en otro tramo del circuito de casa | La caja estaba cerca de otro tramo del circuito. | `OBSTACLE_IGNORE_MS` por modo (7,5 s en PERFORMANCE). |
| El disparo de 15 cm en PERFORMANCE dejaba el coche a 9–15 cm | Disparaba demasiado pronto, y la distancia variaba mucho cuando el coche llegaba a la caja buscando la línea. | Disparo a 11 cm. Al reducir las pérdidas ([6.7](#67-ajuste-de-los-dos-modos)), el coche llega casi siempre centrado y la parada es más constante. |

Los problemas de alimentación (reinicios al frenar, mensajes finales perdidos), que afectan a las dos placas, están en la [memoria global](../../README.md#8-problemas-a-nivel-de-sistema).

## 11. Conclusiones

Lo que más me ha enseñado la parte del Arduino:

- **Leer la documentación de las herramientas.** Dos de los errores más graves (el tick de 16 ms, que hacía que `pdMS_TO_TICKS(15)` valiera 0, y `loop()` dentro de la tarea idle) no eran errores de lógica, sino de no conocer bien la librería. El código compilaba y parecía correcto.
- **En un microcontrolador la memoria es un requisito de diseño.** Con 2 KB de RAM, cada tarea tiene un coste real. Unir los IR con el control no fue una pérdida de modularidad, sino reconocer que separarlos no aportaba nada en tiempo real.
- **Las prioridades se justifican por lo que no puede esperar.** El control va arriba porque un retraso se traduce directamente en centímetros fuera de la línea. El ultrasonidos va por debajo porque su espera activa no debe retrasar el control. La comunicación va al fondo porque ningún mensaje es urgente.
- **Medir antes de suponer.** El arranque del eco del ultrasonidos, las lecturas de la moqueta, el frenado del driver con PWM 0 y el ruido de los motores: en todos los casos, la solución apareció al medir con un programa auxiliar, no al cambiar el código a ciegas.
- **Un control más agresivo no siempre es más rápido.** Con el retraso real de los motores, bajar KP hizo el coche más rápido, porque dejó de tambalearse al salir de las curvas.