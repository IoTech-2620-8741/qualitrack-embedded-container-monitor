# QualiTrack Embedded Container Monitor

Embedded Application of the **Container Monitor** of [QualiTrack](https://github.com/IoTech-2620-8741), the IoT
platform of IoTech for the quality control of pharmaceutical laboratories and warehouses. There is one Container Monitor
in each monitored container of drug lots: an ESP32 that measures temperature, humidity and luminosity, reads the RFID
tags of the people who open the container, evaluates the environmental profile of the container, acts locally
(ventilation or simulated cooling and the closing servo), shows its state on a display, an RGB LED and a buzzer, and
sends its readings and actions to the QualiTrack Edge Service of the facility.

The firmware is an Arduino sketch built on the [Modest IoT Nano Framework](https://github.com/modest-iot/modest-iot-nano-framework)
v1.3.0, and it runs on the ESP32 DevKit v1 and in the [Wokwi](https://wokwi.com) simulator.

## Responsibilities

| Story | Responsibility |
|-------|----------------|
| MS06 | Read the temperature and humidity of the container (DHT) |
| MS07 | Read the luminosity of the container (BH1750) |
| MS08 | Show the main data of the container on the OLED display |
| MS09 | Read the RFID tag of the person who opens the container (RC522) |
| MS10 | Turn the ventilation or simulated cooling on and off with hysteresis |
| MS11 | Open and close the container with the servo |
| MS12 | Send the telemetry of the container to the Edge API |
| MS13 | Send the actions executed by the container to the Edge API |
| MQTT | Publish the readings and actions to the MQTT broker of the station, and post them over HTTP when the broker does not take them |
| MS14 | Authenticate with the Edge API with its own identifier and API key |
| MS15 | Read its environmental profile (thresholds, actuation rules and version) from the Edge API |
| US71 | Let the operational staff check the data of the container on the device |
| US74 | Let the operational staff acknowledge a local alarm from the device |

The local reaction does not depend on the network: with no Edge or no profile yet, the node evaluates the readings
with its default profile (15–25 °C normal and 10–30 °C critical, 30–60 % normal and 20–70 % critical humidity, up to
200 lux normal and 500 lux critical, ventilation on temperature WARNING and cooling on temperature CRITICAL).

## Behavior

### Status LED

The RGB LED on the top frame shows the status of the node; the OLED repeats it as text.

| Status | Color | Pattern | Meaning |
|--------|-------|---------|---------|
| Normal operation | Green | Slow pulse | Temperature, humidity and luminosity inside the normal range |
| Warning | Yellow | Slow blink | A metric outside the normal range; the rules of WARNING act (ventilation) |
| Critical alert | Red | Fast blink | A metric outside the critical range; the rules act and the buzzer sounds |
| Needs review | Red | Solid | No answer of the Edge for 5 minutes, or a sensor fault: check the network or the power |
| Access granted | Green | Solid for 2 s | Authorized tag: the servo opens or closes the container |
| Access denied | Red | 3 flashes | Unknown tag: the servo stays closed and the buzzer sounds |
| Linking with the Edge | Blue | Soft pulse | The Edge has not accepted the node yet |

A critical alert has priority over the review signal, and the review signal over a warning.

### Automatic actions

| Event | Action |
|-------|--------|
| Temperature in WARNING | Ventilation: the fan on (`VENTILATION_ON`) |
| Temperature in CRITICAL | Ventilation and cooling, the fan on (`COOLING_ON`); the buzzer every 2 s |
| Authorized RFID tag | The servo opens the container (`SERVO_OPEN`) |
| Unknown RFID tag | Buzzer and red LED; the lock stays as it was |
| The tag that opened it again, or 2 minutes without it | The servo closes the container (`SERVO_CLOSE`) |
| The reading is NORMAL again | The action stops (`VENTILATION_OFF`, `COOLING_OFF`) |

The rules come from the profile: each one names a metric, a state and an action, and it keeps acting while the metric is
in that state or a worse one. A metric returns to a better state only once it is inside its range by the hysteresis
margin (0.5 °C, 2 % or 10 lux), so an action does not switch on and off around a limit (MS10). Ventilation and cooling
share the 5 V fan of the container: the node switches it on while either action is on and off when both stop. Wokwi has
no fan, so a relay module on GPIO 26 stands in for it there. The node reports every action to the Edge with its cause
(metric and state) and its result (`EXECUTED` or `FAILED`); an opening or closing because of a tag has no cause. A fan
action is `EXECUTED` when the fan was switched to the wanted state: the fan has no tachometer, so the node cannot tell
whether it turns.

The tag that opened the lock closes it when it is presented again, with a low tone. Another authorized tag keeps the
lock open and restarts the opening time but does not close it, and a lock that nobody closes closes by itself 2 minutes
after the last authorized tag, so a container is not left open (MS11).

An authorized tag presented while the container is CRITICAL also acknowledges the local alarm and silences the buzzer
until the container leaves CRITICAL (US74). The screen shows `ALARM ACK` meanwhile.

### Screen

The 0.96" OLED shows, in this order, the identifier of the container and its overall state (shortened to `WARN` or
`CRIT` when the identifier is too long to fit beside it); the temperature, humidity and luminosity (in lux, with no
unit after the number), each with its state (`FAULT` for a sensor fault); the active action (`AUTO` when no rule acts) and the
lock (`LOCKED` or `OPEN`); and the link with the Edge (`ONLINE`, `LINKING` or `OFFLINE`). When a tag is presented, it
shows `ACCESS GRANTED` or `ACCESS DENIED` with the UID and what the lock does (`OPENING...`, `CLOSING...`, `STAYS OPEN`
or `STAYS LOCKED`) for 3 seconds.

## Hardware

Circuit of report section 5.6 (Cirkit Designer). Cabinet of 450 × 450 × 600 mm in stainless steel with PU insulation.

| Component | Component pin | ESP32 connection | Notes |
|-----------|---------------|------------------|-------|
| ESP32 DevKit v1 (WROOM-32) | — | — | Wi-Fi 2.4 GHz, USB-C 5 V power (2 A for the servo and the fan) |
| OLED display SSD1306 0.96" | VDD / SCK / SDA / GND | 3V3 / GPIO 22 / GPIO 21 / GND | Shared I2C bus, address 0x3C |
| BH1750 light sensor | VCC / SCL / SDA / GND | 3V3 / GPIO 22 / GPIO 21 / GND | ADDR not connected (address 0x23) |
| RC522 RFID reader | 3.3V / GND / MOSI / MISO / SCK / SDA / RST | 3V3 / GND / GPIO 23 / 19 / 18 / 5 / 2 | SPI bus |
| DHT22 sensor | VCC / DATA / GND | 3V3 / GPIO 15 / GND | Temperature and humidity |
| SG90 servo | Signal / VCC / GND | GPIO 13 / 5V / GND | Latch of the container |
| 5 V fan | + / − | 5V / collector of the 2N2222 | Emitter of the 2N2222 to GND |
| 1N4007 diode | Cathode / anode | 5V / collector of the 2N2222 | Across the fan, against the spike when it stops |
| 2N2222 transistor | Base | GPIO 26 (1 kΩ) | Switches the fan on and off (a relay module in Wokwi) |
| RGB LED (common cathode) | R / G / B / GND | GPIO 4 / 16 / 17 (200 Ω each) / GND | Status LED |
| Buzzer | + / − | GPIO 25 / GND | Alarm and access denied sound |

GPIO 2 and 15 are strapping pins of the ESP32: if the RC522 causes problems at boot, move it to a free pin such as
GPIO 27 (report section 5.6) and change the pin constants at the top of `ContainerMonitor.ino`. The fan is on GPIO 26,
not on GPIO 12, because GPIO 12 sets the voltage of the flash at boot and a load on it can keep the board from
starting.

## Firmware

The node is one sketch, `ContainerMonitor/ContainerMonitor.ino`, as in the examples of the framework and like the
Environment Monitor:

| File | Role |
|------|------|
| `ContainerMonitor.ino` | The node: pins, profile, the `ContainerReading` and `ActuationEvent` telemetry packages, the `ClimateSensor`, `OledScreen` and `EdgeMqttGateway` that replace three classes of the framework, and the `ContainerMonitor` device |
| `secrets.example.h` | Settings of the node, with the authorized tags; copy it as `secrets.h` (ignored by Git) with the real values |
| `libraries.txt` | Libraries of the Wokwi project (the Arduino IDE ignores it) |
| `../diagram.json`, `../wokwi.toml` | Circuit and configuration of the local simulation, in the root of the repository (see [Simulate locally](#simulate-locally)) |
| `../wokwi/bh1750.chip.*` | Custom Wokwi chip of the BH1750, which Wokwi does not include (outside the sketch so the Arduino builder does not compile it): source (`.c`), definition (`.json`), compiled chip (`.wasm`) and the Wokwi API header (`wokwi-api.h`) |

The sketch writes what the framework asks an application to write: the telemetry packages with the fields of the Edge
and `ContainerMonitor`, a `Device` that reacts to the events of its sensors and tags, applies the rules, drives the
lock and the alarm, animates the status LED and lays out the screen. The rest comes from the framework:
`DigitalLightIntensitySensor`, `RfidSensor`, `ServoMotor`, `RelayActuator` (the fan), `RgbLed`, `Buzzer`,
`RulesEngine`, `WiFiConnectivityDriver`, `TimeSynchronizationDriver` and `HttpGatewayClient`. Two classes of the
framework do not work and cannot be fixed by a subclass (see the notes below), so the sketch also writes, on the
extension points of the framework, `ClimateSensor` (a `Sensor`, in place of `DhtSensor`) and `OledScreen` (an
`Actuator` with the drawing calls and the update command of `OledDisplay`). The profile read from the Edge on the
network task reaches the sampler task through `enqueueCommand()`: one command starts it, one carries each limit or
rule, and the last one applies it.

The fan follows the SmartFactoryAlarm example of the framework: the rules of the profile decide the action of the
fan, the device handles an event for that action, and the `RulesEngine` sends the command of the event. The fan is only
on or off, so ventilation and cooling send the same command.

| Event | Fan (`RelayActuator`, GPIO 26) |
|-------|--------------------------------|
| `FAN_STOP_EVENT` | `RELAY_OFF_COMMAND` (off) |
| `FAN_VENTILATION_EVENT` | `RELAY_ON_COMMAND` (on) |
| `FAN_COOLING_EVENT` | `RELAY_ON_COMMAND` (on) |

The example also joins the events of two sensors with the `EventAggregator`. The node does not use it: the fan depends
on the state of each metric, with hysteresis, and not on two events that happen within a time window.

The node classifies a reading with the rule of the cloud: a value beyond a critical limit is CRITICAL, beyond a normal
limit WARNING, and NORMAL otherwise. The luminosity is the moving average of its last 10 samples, one per second,
against the noise of the BH1750. The node sends the climate every 30 seconds and at once when the state of a metric
changes, each tag it reads, and each action it executes, but only once its clock is synchronized with NTP, because
the Edge needs the time of each observation.

Notes on the framework v1.3.0 (these classes keep the sources of v1.0.0). The faults of the `DhtSensor` and the
`OledDisplay` are in private, non-virtual methods, so a subclass cannot fix them:

- The `DhtSensor` drives the line high for 40 µs after the start signal and then switches the pin mode while the sensor
  already answers, and waits for the answer against one 120 µs limit for two phases. In Wokwi it never reads the
  DHT22: every attempt fails and the sensor goes to fault after the third one. It also reads each bit with loops that
  have no time limit (a sensor unplugged in the middle of a frame blocks the sampler task), never reports the recovery
  of a fault, and ignores the sign of negative DHT22 temperatures. `ClimateSensor` extends `Sensor` with the pin in
  open-drain mode, a limit per level of the protocol and the frame read in a critical section.
- The `ServoMotor` turns the angle into a share of the whole 20 ms period (pulse = angle / 180 × 20 ms), while an SG90
  needs 0.5–2.4 ms; the test of the framework expects those values (duty 4095 of 8191 at 90°). The node uses it with
  the "angles" that give the pulses of the latch: 5 gives about 0.55 ms (closed, about 4°) and 13 about 1.44 ms (open,
  about 89°).
- The `OledDisplay` keeps the index of its frame buffer in a `uint8_t` (`page * 128 + x` in `setPixel()`), so from the
  third page on every pixel wraps to the first two pages and only the top 16 rows can be drawn. Its `Ssd1306Driver`
  also writes each page in a transaction of 129 bytes, one more than the I2C buffer of the ESP32. `OledScreen` keeps
  the drawing calls of `OledDisplay` (`setText()`, `drawHorizontalLine()`, `drawRectangle()`, `clearFrameBuffer()`)
  and its `UPDATE_DISPLAY_COMMAND`, draws in its own frame buffer with the same font, and sends the setup in one
  transaction and the frame in 16-byte transactions. The sketch starts the I2C bus (GPIO 21 / 22, 400 kHz), and the
  screen is sent only when its text changes.
- The `DigitalLightIntensitySensor` raises an event only when the light crosses 10 lux, so the device reads the latest
  sample every second.
- The `RfidSensor` retries its 50 ms reset on every sample while no reader answers, so the device polls it only when
  the reader answered at boot.
- `HttpGatewayClient::sendTelemetryRecord()` adds the `timestamp` and `sequence` of the framework, which the Edge
  rejects, so the node writes each record with the `JsonTelemetryWriter` and posts it with `sendRequest()`. The writer
  does not escape the strings, so the node takes no quotes or backslashes in a tag typed on the serial monitor. The
  client sends only the `Authorization` header, so the API key goes as a Bearer token, which the Edge accepts since
  v0.4.0 (its ADR-0018).
- `HttpGatewayClient` keeps only 511 bytes of a response, and the configuration of a container (three thresholds and
  its rules) is longer, so the node reads it with the `HTTPClient` of the ESP32 core and the same Bearer token.
- On the ESP32 the `MODEST_LOG_*` macros go to the ESP-IDF log, which prints nothing at the default debug level, so
  the node writes its messages with `Serial`, as the examples of the framework do.
- `MqttGatewayClient` cannot reach the broker of the station. Its constructor builds its `MQTTClient` (MQTT library
  of 256dpi) as `mqttClient(networkClient)`, but that class only takes buffer sizes: the `Client` converts to `bool`
  and then to the size, so the buffers have 0 bytes while the socket is not connected and no packet fits. It also
  connects with `connect(clientId)`, and has no way to give a user and a password, which the broker requires. The
  sketch has its own `EdgeMqttGateway`, a `GatewayClient` with a 1024-byte `MQTTClient` that connects as
  `MQTT_USERNAME`.

## Readings and actions through the MQTT broker

The Edge station runs an Eclipse Mosquitto broker on port 1883 (Edge ADR-0022). The node connects to it with the
`qualitrack-node` account (`MQTT_USERNAME`, `MQTT_PASSWORD`) and its `DEVICE_ID` as client id, and publishes each
reading and action with QoS 1 to `qualitrack/nodes/{DEVICE_ID}/telemetry`. It also subscribes to
`qualitrack/nodes/{DEVICE_ID}/commands`, which the Edge does not use yet; a command there is only logged.

The message is the JSON the node posts to the Edge, plus `kind` (`container-readings` or `actuation-event`) and the API
key of the node, because MQTT 3.1.1 has no headers:

```json
{
  "kind": "actuation-event",
  "api_key": "<api key of the node>",
  "device_id": "CNT-001",
  "action": "COOLING_ON",
  "trigger_metric": "TEMPERATURE",
  "trigger_state": "CRITICAL",
  "result": "EXECUTED",
  "occurred_at": "2026-11-13T15:00:00Z",
  "profile_version": 3
}
```

The broker answers a publish once it holds the message, and keeps the messages for the Edge while the Edge restarts;
that answer also counts as contact with the Edge for the review pattern of the LED. When the broker is unreachable, or
does not take a record, the node posts that record over HTTP as before. The node tries the broker again 5 seconds
after a failure, and doubles the wait up to a minute. The sign-in and the configuration stay on HTTP.

`MQTT_BROKER_HOST` is empty in `secrets.example.h`, so the node posts every record over HTTP until it is set. Set it
only once `GET /api/v1/health` of the Edge shows `"mqtt": {"enabled": true, "connected": true}`: the broker answers a
publish to the node, not the Edge, so before the Edge has subscribed with `MQTT_ENABLED=true` the broker discards the
messages, and the node does not post them over HTTP.

## Build with the Arduino IDE

1. Install the ESP32 core (Espressif) 3.3.13. In the Library Manager, install `Modest-IoT-Nano-Framework` 1.3.0,
   which also installs MQTT, and ArduinoJson 7, which reads the configuration of the Edge (the framework no longer
   brings it). The framework 1.3.0 compiles on the cores 3.x and 4.x; the node is checked on the core 3.3.
2. Copy `ContainerMonitor/secrets.example.h` as `ContainerMonitor/secrets.h` and set the Wi-Fi network, the URL of
   the Edge, the identifier of the node, its API key, the address and the `qualitrack-node` password of the MQTT
   broker, the UIDs of the authorized tags, and `SERIAL_TAG_INPUT` to
   `false`.
3. Open `ContainerMonitor/ContainerMonitor.ino`, choose the board "ESP32 Dev Module" and upload it.

## Build with arduino-cli

The same steps from a terminal:

1. Install the ESP32 core 3.3.13, the framework v1.3.0 from the Arduino Library Manager, which also installs MQTT,
   and ArduinoJson:

   ```bash
   arduino-cli core install esp32:esp32@3.3.13
   arduino-cli lib install "Modest-IoT-Nano-Framework@1.3.0" ArduinoJson
   ```

2. Copy `ContainerMonitor/secrets.example.h` as `ContainerMonitor/secrets.h` and set the Wi-Fi network, the URL of
   the Edge, the identifier of the node, its API key, the address and the `qualitrack-node` password of the MQTT
   broker, the UIDs of the authorized tags, and `SERIAL_TAG_INPUT` to
   `false`.

3. Compile (and add `--upload --port <port>` to flash the board). The output goes to `ContainerMonitor/build`, where
   `wokwi.toml` looks for the firmware:

   ```bash
   arduino-cli compile --fqbn esp32:esp32:esp32 --output-dir ContainerMonitor/build ContainerMonitor
   ```

## Simulate in Wokwi

Open the published project: [qualitrack-container-monitor](https://wokwi.com/projects/480802699328400385). When the
sketch changes, update its files there, or build a new project with the steps below.

`libraries.txt` takes the framework v1.3.0 from the Arduino Library Manager, as arduino-cli does. Keep the version
written: Wokwi may still resolve the bare name to the framework 1.2.1, which does not compile on its ESP32 core 3.3.12
(`BLE.h: No such file or directory`).

1. Create a new ESP32 project in Wokwi.
2. Rename `sketch.ino` to `ContainerMonitor.ino`, as in the published project, and paste `ContainerMonitor.ino`,
   `diagram.json` and `libraries.txt` into the files of the same name.
3. Add `secrets.example.h` (without `secrets.h`, so the sketch takes `secrets.example.h`).
4. Add `wokwi/bh1750.chip.json` and `wokwi/bh1750.chip.c` with the same names: Wokwi has no BH1750, so this custom
   chip answers on address 0x23 with the luminosity of its slider.
5. Start the simulation. The first build compiles the whole framework and takes about two minutes.

What to expect (checked in Wokwi with the ESP32 core of the simulator):

- The LED pulses blue while the node looks for the Edge and the screen shows `CNT-001 NORMAL`, the three metrics and
  `AUTO - LOCKED`.
- Move the temperature of the DHT22 to 27 °C: the LED blinks yellow, the "Fan (relay)" module switches on (its LED1
  lights), and the screen shows `VENTILATION`. At 32 °C the LED blinks red, the relay stays on, the screen shows
  `VENT+COOL` and the buzzer sounds every two seconds. Back at 24.8 °C the container stays in WARNING (hysteresis); at
  24 °C it is NORMAL and the relay switches off. Wokwi has no fan, so the relay module stands in for it.
- Click the MFRC522 reader, choose a card and press `TAP`. The Blue Card has the authorized UID `DE:AD:BE:EF` (set in
  `diagram.json`): green LED for 2 s, `ACCESS GRANTED` and `OPENING...`, the servo opens, and in CRITICAL the alarm is
  acknowledged. Tap it again to close the servo (`CLOSING...`); left open, the servo closes by itself 2 minutes later.
  The other cards keep the UIDs of Wokwi and are denied (3 red flashes, `ACCESS DENIED`). UIDs can also be typed in the
  serial monitor, one per line.
- Move the slider of the BH1750 to 300 lux: the luminosity reaches WARNING about 5 seconds later, when the average of
  its last 10 samples passes 200 lux.
- The simulator reaches the internet through `Wokwi-GUEST` but not a local network, so the requests to the Edge fail
  with status -1 unless the Edge has a public address; after 5 minutes without the Edge the LED turns solid red
  (needs review) unless the container is CRITICAL.
- Keep the browser tab in front: a hidden tab slows the simulation to about 1 % of real time.

## Simulate locally

Besides the published project, the repository can be simulated on the computer with the Wokwi extension for VS Code or
the Wokwi plugin for CLion. `wokwi.toml` and `diagram.json` are in the root of the repository, and the same circuit is
used on wokwi.com.

1. Build the firmware as in [Build with arduino-cli](#build-with-arduino-cli): the core 3.3.13, the framework
   v1.3.0 and the command with `--output-dir ContainerMonitor/build`. `secrets.h` is optional: without it the sketch
   takes `secrets.example.h`. The `build` folder is not versioned, so it has to exist before the simulation starts.
2. Get a free Wokwi Community license:
   - VS Code: install the Wokwi Simulator extension and run `Wokwi: Request a New License` from the command palette.
   - CLion: install the Wokwi Simulator plugin, activate the license, and choose `wokwi.toml` and `diagram.json` of
     the root with the folder icon of its settings.
3. Open `diagram.json` and start the simulation. `wokwi.toml` points to
   `ContainerMonitor/build/ContainerMonitor.ino.merged.bin` and `.elf`, and declares the custom chip
   `wokwi/bh1750.chip.wasm`. The BH1750 shows up wired to GPIO 21 and 22, and the screen shows `LUX 120` until the
   slider of the chip changes.

Notes:

- BLE does not work in the simulator. In the published project the Edge and its MQTT broker are reachable only if they
  have a public address; locally, Wokwi reaches the computer at `host.wokwi.internal` (see below).
- Build the firmware again, and restart the simulation, after every change in the sketch.
- The compiled chip `wokwi/bh1750.chip.wasm` is versioned so that nobody needs the WASI toolchain just to simulate. To
  rebuild it after changing `bh1750.chip.c`, install [wasi-sdk](https://github.com/WebAssembly/wasi-sdk) and run it
  from the root of the repository:

  ```powershell
  & "C:\wasi-sdk\bin\clang.exe" --target=wasm32-wasip1 --sysroot "C:\wasi-sdk\share\wasi-sysroot" -nostartfiles `
    "-Wl,--import-memory" "-Wl,--export-table" "-Wl,--no-entry" `
    -O2 -s -o wokwi\bh1750.chip.wasm wokwi\bh1750.chip.c
  ```

  On Linux or macOS, with wasi-sdk in `/opt/wasi-sdk`:

  ```bash
  /opt/wasi-sdk/bin/clang --target=wasm32-wasip1 --sysroot=/opt/wasi-sdk/share/wasi-sysroot -nostartfiles \
    -Wl,--import-memory -Wl,--export-table -Wl,--no-entry \
    -O2 -s -o wokwi/bh1750.chip.wasm wokwi/bh1750.chip.c
  ```

  Older wasi-sdk releases use `--target=wasm32-wasi`. The editors mark errors in the `.ino` and in
  `bh1750.chip.c` because they do not know the include paths of the ESP32 core or of the Wokwi API: the build is the
  reference.

### Test the broker with a local Edge

Wokwi for VS Code and CLion runs the simulation on the computer, where its private gateway reaches the services of
that computer at `host.wokwi.internal`. Start the Edge and its broker there (`docker compose up -d` in the Edge
Service, with the accounts of the broker created as its README tells and `MQTT_ENABLED=true`), wait until
`http://localhost:5000/api/v1/health` shows `"connected": true` under `mqtt`, register the node in the Edge, and create
`ContainerMonitor/secrets.h` with:

```cpp
static constexpr const char* EDGE_BASE_URL = "http://host.wokwi.internal:5000";
static constexpr const char* MQTT_BROKER_HOST = "host.wokwi.internal";
```

and the API key of the node and the `qualitrack-node` password. Build the firmware and start the simulation: the
serial monitor shows `Connected to the MQTT broker`, and in the Edge station

```bash
docker compose exec mosquitto mosquitto_sub -u qualitrack-edge -P '<edge password>' -t 'qualitrack/nodes/+/telemetry' -v
```

prints each reading and action. Never point the node at a public broker: the messages carry the API key of the node.

## Contract with the Edge API

The node talks to the QualiTrack Edge Service (`http://<local station>:5000`) over the local network with JSON over
HTTP. It sends its `device_id` (the identifier registered in QualiTrack, for example `CNT-001`) in the body or the path
and the API key the Edge issued for it as a Bearer token: `Authorization: Bearer <api key>` (the Edge also accepts it
in `X-API-Key`).

| Endpoint | Use |
|----------|-----|
| `POST /api/v1/auth/sign-in` | Check the identifier and the API key of the node |
| `POST /api/v1/monitoring/container-readings` | Send the temperature, humidity, luminosity and RFID tag measured at one moment, when the MQTT broker does not take them |
| `POST /api/v1/control/actuation-events` | Send an action the container executed (`VENTILATION_ON`, `VENTILATION_OFF`, `COOLING_ON`, `COOLING_OFF`, `SERVO_OPEN`, `SERVO_CLOSE`), when the MQTT broker does not take it |
| `GET /api/v1/configurations/{deviceId}` | Read the thresholds, the actuation rules and the version of the environmental profile |

Example of a reading and of an action:

```json
{
  "device_id": "CNT-001",
  "measured_at": "2026-11-13T15:00:00Z",
  "temperature": 21.5,
  "humidity": 48.0,
  "luminosity": 120.0,
  "profile_version": 3
}
```

```json
{
  "device_id": "CNT-001",
  "action": "VENTILATION_ON",
  "trigger_metric": "TEMPERATURE",
  "trigger_state": "WARNING",
  "result": "EXECUTED",
  "occurred_at": "2026-11-13T15:00:05Z",
  "profile_version": 3
}
```

The node sends `profile_version` once it has a profile of the Edge, and the Edge answers `404` to the configuration
while it has no profile of the cloud for the node. The Edge answers `201` when it stores the data,
`200` for an identical retry, `400` for invalid data, `401` for a missing or rejected API key and `409` when a retry
changes stored data. See the [Edge Service](https://github.com/IoTech-2620-8741/qualitrack-edge-service) for the full
contract.

## Technologies

C++ with the Arduino framework for the ESP32, the Modest IoT Nano Framework v1.3.0 and ArduinoJson 7, built with
the Arduino IDE or arduino-cli and simulated in Wokwi.

## Branches and Commits

The repository follows GitFlow: `main` keeps the released versions, `develop` integrates the work, and each change is
made in a `feature/*` branch created from `develop`. Commit messages follow Conventional Commits.

## Changelog and License

- [CHANGELOG.md](CHANGELOG.md) lists the changes of every version, following Keep a Changelog.
- QualiTrack is proprietary software of IoTech; see [LICENSE.md](LICENSE.md). The Modest IoT Nano Framework and
  ArduinoJson keep their own licenses (Apache-2.0 and MIT).

## Related Repositories

- [qualitrack-embedded-environment-monitor](https://github.com/IoTech-2620-8741/qualitrack-embedded-environment-monitor): Embedded Application of the Environment Monitor.
- [qualitrack-edge-service](https://github.com/IoTech-2620-8741/qualitrack-edge-service): Edge Service that receives the readings and actions of the nodes.
- [qualitrack-platform](https://github.com/IoTech-2620-8741/qualitrack-platform): Cloud REST API of QualiTrack.
- [modest-iot-nano-framework](https://github.com/modest-iot/modest-iot-nano-framework): framework of the firmware.
