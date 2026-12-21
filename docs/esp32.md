# ESP32-CAM

Este documento describe la arquitectura, configuración, protocolo de comunicación y funcionamiento interno del firmware desarrollado para la placa **AI Thinker ESP32-CAM** en la práctica **P4FollowLine** .

---

## 1. Rol del ESP32-CAM en la Arquitectura

El sistema del robot está dividido en dos microcontroladores con responsabilidades separadas:

* **Arduino UNO (Control en tiempo real):** Ejecuta FreeRTOS para leer los sensores infrarrojos y ultrasónicos, aplicar el control PD de seguimiento de línea, gobernar la máquina de estados y accionar los motores.
* **ESP32-CAM (Pasarela de comunicaciones IoT):** Funciona con el bucle estándar de Arduino (`setup()` / `loop()`, sin FreeRTOS) y actúa como puente entre el puerto serie del Arduino UNO y el servidor MQTT a través de la red Wi-Fi empresarial `eduroam`.

Sus funciones principales son:
1. Establecer y mantener la conexión con la red `eduroam` (`WPA2_AUTH_PEAP`).
2. Conectarse y mantenerse sincronizado con el broker MQTT de la asignatura.
3. Gestionar el *handshake* de arranque con el Arduino UNO (`READY` / `START`).
4. Recibir los eventos por `Serial2`, traducirlos a formato **JSON** y publicarlos en el topic correspondiente.
5. Encolar los mensajes temporalmente en caso de caída puntual de la conexión MQTT para evitar pérdida de telemetría.

---

## 2. Estructura de Archivos

| Archivo | Responsabilidad |
| :--- | :--- |
| `esp32.ino` | Punto de entrada (`setup()` y `loop()`). Desactiva el detector de *brownout*, inicializa los gestores y controla el envío periódico de `READY` durante el *handshake*. |
| `src/Config.h` | Configuración centralizada: nombre e ID del equipo, host/puerto/topic MQTT, selección de red (`WIFI_USE_EDUROAM`), pines y baudios de `Serial2`. Incluye `secrets.h`. |
| `src/secrets.h` | Credenciales privadas (no subidas al repositorio) para `eduroam` o la red Wi-Fi doméstica. |
| `src/WiFi/WiFiManager.h/.cpp` | Máquina de estados de conexión Wi-Fi (`WPA2_AUTH_PEAP` para `eduroam` o estándar para casa) con reconexión automática no bloqueante cada `10 s`. |
| `src/MQTT/MQTTManager.h/.cpp` | Cliente MQTT basado en `Adafruit_MQTT_Client`, formateo de los eventos a JSON y cola circular FIFO de reintentos (`PENDING_CAPACITY = 10`). |
| `src/Communication/SerialProtocol.h/.cpp` | Lectura no bloqueante de `Serial2` (`9600` baudios), parseo de tramas delimitadas por `\n` y disparo de publicaciones MQTT. |

---

## 3. Configuración Hardware y de Red

### 3.1. Pines y UART
* **Switch `S1` del shield Elegoo:** Debe colocarse en la posición **`CAM`** durante la operación normal para conectar el puerto serie del Arduino UNO con el ESP32-CAM.
* **`Serial` (USB):** `115200` baudios, reservado exclusivamente para trazas de depuración (`[ESP] -> READY`, `[UNO] ...`).
* **`Serial2` (Enlace con Arduino UNO):** `9600` baudios, `SERIAL_8N1`, con pines:
  * `RXD2 = 33`
  * `TXD2 = 4`

### 3.2. Parámetros Wi-Fi y MQTT
* **Red Wi-Fi:** `eduroam` mediante autenticación empresarial `WPA2_AUTH_PEAP` (o red de casa si `WIFI_USE_EDUROAM` vale `0`).
* **Equipo:** `DEVICE_NAME = "FurgonetaConChuches"`, `DEVICE_ID = 16`.
* **Broker MQTT:** `193.147.79.117:21883`
* **Topic de publicación:** `/SETR/2026/16/`

---

## 4. Protocolo Serie y Flujo de *Handshake*

### 4.1. Inicio sincronizado (*Handshake*)
Para garantizar que el robot no empiece la vuelta antes de tener telemetría operativa:
1. El ESP32-CAM comprueba que tanto Wi-Fi (`WIFI_CONNECTED`) como MQTT (`MQTT_CONNECTED`) estén listos.
2. Mientras no haya recibido `START`, envía la línea `READY\n` por `Serial2` cada **`500 ms`**.
3. Al recibir `READY`, el Arduino UNO da paso a la vuelta y responde con `START\n`.
4. El ESP32-CAM activa `startReceived = true`, deja de enviar `READY` y publica `START_LAP` en MQTT.

> **Protección ante duplicados y estados terminales:** Los mensajes `START` repetidos se ignoran. Además, el ESP32-CAM descarta cualquier línea recibida antes del primer `START` o después de haber procesado `END:`.

### 4.2. Tabla de correspondencia UART $\rightarrow$ MQTT

| Trama recibida por `Serial2` (desde UNO) | Acción MQTT (`action`) | Campos adicionales JSON |
| :--- | :--- | :--- |
| `START` | `START_LAP` | — |
| `PING:<ms>` | `PING` | `"time": <ms>` |
| `LOST` | `LINE_LOST` | — |
| `SEARCH_START` | `INIT_LINE_SEARCH` | — |
| `SEARCH_STOP` | `STOP_LINE_SEARCH` | — |
| `FOUND` | `LINE_FOUND` | — |
| `END:<cm>:<pct*100>:<ms>` | `OBSTACLE_DETECTED` | `"distance": <cm>` |
| *(generado desde `END`)* | `END_LAP` | `"time": <ms>` |
| *(generado desde `END`)* | `VISIBLE_LINE` | `"value": <pct / 100.0>` (2 decimales) |

Ejemplo de JSON publicado:
```json
{"team_name":"FurgonetaConChuches","id":"16","action":"PING","time":4002}
```

---

## 5. Decisiones Técnicas y Robustez

### 5.1. Desactivación del detector de *brownout*
En `setup()` se ejecuta:
```cpp
WRITE_PERI_REG(RTC_CNTL_BROWN_OUT_REG, 0);
```
Los módulos ESP32-CAM presentan picos de consumo muy bruscos al iniciar la radio Wi-Fi. Desactivar el detector de caída de tensión evita reinicios prematuros por micro-caídas puntuales en la línea de alimentación de `5 V`.

### 5.2. Reconexión Wi-Fi no bloqueante
En `WiFiManager.cpp`, si la conexión falla (`WL_CONNECT_FAILED`, `WL_NO_SSID_AVAIL`) o se pierde, se reintenta la conexión cada **`10 s`** usando `millis()`, evitando el uso de `delay()` para no bloquear la lectura de `Serial2`.

### 5.3. Cola circular FIFO en MQTT
`MQTTManager.cpp` implementa una cola circular de hasta **10 mensajes JSON** (`pendingJson[10]`):
* Un evento solo se publica directamente si `mqttState == MQTT_CONNECTED` y la cola está vacía (`pendingCount == 0`), preservando siempre el **orden cronológico (FIFO)**.
* Si el broker no responde o la publicación falla, el mensaje se encola. En caso de llenarse la cola, se descarta el mensaje más antiguo.
* En cada ciclo conectado de `updateMQTTManager()`, la función `flushPending()` intenta vaciar los mensajes pendientes antes de aceptar nuevas publicaciones directas.

---

## 6. Compilación y Puesta en Marcha

1. Copiar la plantilla `secrets.h.example` como `src/secrets.h` y rellenar las credenciales de `eduroam` (`EAP_IDENTITY`, `EAP_USERNAME`, `EAP_PASSWORD`).
2. En Arduino IDE, seleccionar la placa **AI Thinker ESP32-CAM** y asegurarse de tener instalada la librería **Adafruit MQTT Library**.
3. Para subir el firmware, verificar la posición del switch `S1` según el adaptador/shield utilizado; una vez grabado, colocar **`S1` en `CAM`** para comunicar con el Arduino UNO.
4. Abrir el Monitor Serie a **`115200` baudios** para comprobar la conexión Wi-Fi, MQTT y el intercambio `[ESP] -> READY` / `[UNO] START`.