# Hardware Documentation

Hardware architecture, bill of materials, pinout, wiring, timing, and calibration guide for the **VisionReflex (AI Vision-Motor & Sports Reflex Assessment and Training System)** hub.

> **Status:** Reference firmware ([`firmware/svs_hub/svs_hub.ino`](../firmware/svs_hub/svs_hub.ino)) is written against the [Hub MQTT data scheme](hub-mqtt-data-scheme.md) and pin plan, but has **not yet been compiled or run on physical hardware**. Until hardware is assembled, `python -m svs.simulator --discover` emulates the full hardware contract.

---

## 1. System Overview & Physical Layout

The hardware is organized around a central **ESP32-S3 hub** that drives visual stimuli and captures microsecond-accurate sensor events, paired with a **laptop/host** running the MQTT broker (`:1883`), FastAPI backend/gateway (`:8000`), and React dashboard over a shared Wi-Fi network (router or phone hotspot).

```text
        T1     T2     T3   T4     T5     T6     ← 6 touch-sensor targets on an arc
      −70°   −42°   −14°  +14°   +42°   +70°       (12-LED WS2812B ring + TTP223 each)
          ╲     ╲      ╲  ╱      ╱     ╱
              athlete  ← wrist IMU (MPU6050)
           [balance board]  ← 4 × 50 kg load cells + 4 × HX711
           [webcam on tripod] ← 1080p 30–60 fps (in-browser MediaPipe Pose)
```

---

## 2. Core Hardware Components

### A. Main Controller Hub
* **Microcontroller:** **ESP32-S3** (`esp32-s3-devkitc-1`, N16R8 variant: 16 MB Flash, 8 MB OPI PSRAM).
* **Role:** Controls LED target sequences, captures hardware-interrupt touch timestamps, samples the wrist IMU and balance board, and streams JSON telemetry over Wi-Fi/MQTT.
* **Firmware files:** [`firmware/svs_hub/svs_hub.ino`](../firmware/svs_hub/svs_hub.ino), [`firmware/svs_hub/config.example.h`](../firmware/svs_hub/config.example.h), [`firmware/platformio.ini`](../firmware/platformio.ini).

### B. LED Targets & Touch Sensors (`T1`–`T6`)
* **Visual Stimulus:** 6 × **WS2812B** 12-LED rings (`72` LEDs total) daisy-chained on a single data line via a **74AHCT125** 3.3 V-to-5 V logic level shifter.
  * Target mapping: `T1` = LEDs 0–11, `T2` = 12–23, `T3` = 24–35, `T4` = 36–47, `T5` = 48–59, `T6` = 60–71.
  * Power note: `LED_BRIGHTNESS` defaults to `120` (0–255); full white draws ~60 mA per LED.
* **Hit Detection:** 6 × **TTP223** digital capacitive touch sensor modules, each wired to its own dedicated GPIO interrupt pin.
  * Default polarity is active-high (`TOUCH_ACTIVE_HIGH = 1`).
  * Per-target software lockout: `150 ms` (`TOUCH_LOCKOUT_MS`) to prevent double-triggers.

### C. Wearable Wrist IMU
* **Sensor:** **MPU6050** 6-axis accelerometer + gyroscope on I2C Bus 0 (`0x68`, 400 kHz).
* **Configuration:** `±8 g` accelerometer range, `±1000 °/s` gyro range, `44 Hz` digital low-pass filter.
* **Sampling:** `100 Hz` default (`IMU_HZ`), sent in batches of `10` samples (`IMU_BATCH`) to `svs/{station}/stream/imu/wrist_r`. Raising `IMU_HZ` to `≥500 Hz` is recommended for `<5 ms` movement-onset resolution.
* **Purpose:** Detects hand movement onset (`T_onset`) to split total response time into **Decision Time** (`T_onset − T_stimulus`) and **Movement Time** (`T_hit − T_onset`).

### D. Smart Balance Board
* **Sensors:** 4 × **50 kg load cells** (front-left, front-right, back-left, back-right) connected to 4 × **HX711** 24-bit ADC amplifiers.
* **Wiring Design:** All four HX711 modules share a single `SCK` clock line (GPIO `42`) and output on 4 separate `DOUT` pins so all four corners are clocked and read in parallel.
* **Sampling:** `50 Hz` default (`BALANCE_HZ`; HX711 `RATE` pin high = 80 SPS), batched in groups of `10` (`BALANCE_BATCH`) to `svs/{station}/stream/balance/board`.
* **Purpose:** Computes **Centre of Pressure (CoP)** and postural sway during drills.

### E. Vision & Host Hardware
* **Webcam:** Standard 1080p webcam (30–60 fps) on a tripod facing the athlete. Runs **MediaPipe Pose** (33 body landmarks) directly in the browser—video is never recorded or uploaded.
* **Host Laptop / PC:** Runs the MQTT broker (`:1883`), FastAPI backend/gateway (`:8000`), and React dashboard.

### F. Optional / Planned Hardware Extensions
* **Battery Monitoring:** Optional 2S Li-ion pack (`6.4 V` empty – `8.4 V` full) via a `2:1` voltage divider on an ADC1 pin (`BATTERY_ADC_PIN`, currently `-1` / disabled).
* **Wireless Target Nodes:** Planned **ESP-NOW** sub-nodes for wide-area wall/court placement.
* **Force & Proximity:** Planned **FSR402** force-sensitive resistors (for hit force) and **HC-SR04P / VL53L0X** distance sensors.
* **Offline Storage:** Planned MicroSD card logging to replace the current 64-slot RAM offline event buffer.

---

## 3. ESP32-S3 Pinout & Wiring Table

| Subsystem | Signal / Function | ESP32-S3 GPIO | Notes |
|---|---|---|---|
| **Targets (LEDs)** | WS2812B Data (via `74AHCT125`) | `GPIO 16` | Chained `T1`→`T6` (12 LEDs each) |
| **Targets (Touch)** | `T1` Touch OUT | `GPIO 4` | Active-high interrupt (`TTP223`) |
| | `T2` Touch OUT | `GPIO 5` | Active-high interrupt (`TTP223`) |
| | `T3` Touch OUT | `GPIO 6` | Active-high interrupt (`TTP223`) |
| | `T4` Touch OUT | `GPIO 7` | Active-high interrupt (`TTP223`) |
| | `T5` Touch OUT | `GPIO 17` | Active-high interrupt (`TTP223`) |
| | `T6` Touch OUT | `GPIO 18` | Active-high interrupt (`TTP223`) |
| **Wrist IMU** | `I2C0_SDA` (`MPU6050` @ `0x68`) | `GPIO 8` | 400 kHz I2C |
| | `I2C0_SCL` (`MPU6050` @ `0x68`) | `GPIO 9` | 400 kHz I2C |
| **Balance Board** | `HX711_SCK` (Shared Clock) | `GPIO 42` | Clocks all 4 HX711s together |
| | `HX711_DOUT[0]` (Front-Left) | `GPIO 38` | Parallel data input |
| | `HX711_DOUT[1]` (Front-Right) | `GPIO 39` | Parallel data input |
| | `HX711_DOUT[2]` (Back-Left) | `GPIO 40` | Parallel data input |
| | `HX711_DOUT[3]` (Back-Right) | `GPIO 41` | Parallel data input |
| **Battery (Opt.)** | `BATTERY_ADC_PIN` | `-1` (disabled) | Assign an ADC1 pin with 2:1 divider |

> **Reserved / Unsafe GPIOs on ESP32-S3 N16R8:** Do **not** use `GPIO 0, 3, 45, 46` (strapping pins), `GPIO 19, 20` (USB D-/D+), or `GPIO 35–37` (Octal PSRAM).

---

## 4. Timing, Reliability & Calibration

1. **Microsecond Hardware Timestamping:** Reaction time is never measured using Wi-Fi arrival time. Every `t_us` is captured directly on the ESP32-S3 via `esp_timer_get_time()`:
   * `stimulus_on`: stamped immediately after `strip.show()` latches the LED frame.
   * `response` / `false_start`: stamped inside the GPIO touch ISR (`onTouch()`).
2. **Clock Synchronization:** The server sends `sync/ping` every 2 s and the hub replies with `sync/pong` (`t1`/`t2`) so the gateway can map hub microseconds to wall-clock time.
3. **Power-On Calibration Rules:**
   * **Touch Pads:** TTP223 modules auto-calibrate at power-up—**keep hands off all pads while the hub boots**.
   * **Balance Board:** All 4 HX711 channels are tared at boot—**keep the board empty during power-up**, and calibrate `HX711_SCALE` (default `21500.0f` counts/kg) in `config.h` using a known weight.
4. **Connection & Buffering:**
   * Broker discovery order: mDNS `_mqtt._tcp` (TXT `svs=1`) → `svs-gateway.local` → `FALLBACK_BROKER_IP`.
   * Events use MQTT QoS 1 with a 64-slot RAM ring buffer for brief disconnects (replayed with `backfill: true`).

---

## 5. Build & Estimated Cost

* **PlatformIO:** Run `pio run -t upload -t monitor` from `firmware/` (uses `pioarduino` Arduino-ESP32 core 3.x).
* **Arduino IDE 2.x:** Select *ESP32S3 Dev Module* (core 3.x, *OPI PSRAM*) with libraries `espMqttClient`, `ArduinoJson` 7, `Adafruit NeoPixel`, and `Adafruit MPU6050`.
* **Estimated Prototype Cost (Indian Market, from [`info/Sports Vision & Reflex System Documentation.md`](../info/Sports%20Vision%20&%20Reflex%20System%20Documentation.md)):**
  * **₹6,000 – ₹9,000** for the core wired system with the 4-load-cell balance board.
  * **₹15,000 – ₹20,000** for the full wireless MVP (including Raspberry Pi 5, webcam, and wireless ESP-NOW target pods).
