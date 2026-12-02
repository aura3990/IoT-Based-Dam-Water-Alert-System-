# 🌊 ESP32 Smart Dam Water Level Monitor & Spillway Control

[![Platform](https://img.shields.io/badge/Platform-ESP32--WROOM-blue.svg)](https://www.espressif.com/)
[![Simulation](https://img.shields.io/badge/Wokwi-Live%20Demo-brightgreen.svg)](https://wokwi.com/projects/482219059297374209)
[![Framework](https://img.shields.io/badge/Framework-Arduino%20C%2B%2B-00979D.svg)](https://www.arduino.cc/)

An IoT reservoir monitoring and automated flood-prevention system built on the **ESP32 DevKitC V4**. It measures water levels via an ultrasonic sensor, triggers multi-stage OLED/RGB/buzzer alerts, actuates a servo spillway gate automatically at overflow thresholds, and serves a live dark-mode web dashboard with manual override controls.

🔗 **Live Wokwi Simulation:** [https://wokwi.com/projects/482219059297374209](https://wokwi.com/projects/482219059297374209)

---

## ✨ Features
- **Ultrasonic Level Sensing:** Calibrated for a `100 cm` tank (`0–100%` fill capacity).
- **Automated Spillway Gate:** Opens servo gate (`90°`) at `≥ 80%` capacity and closes (`0°`) below threshold.
- **Web Dashboard & Manual Override:** Single-file dark-mode UI hosted from ESP32 `PROGMEM` with 1s live polling and **AUTO / OPEN GATE / CLOSE GATE** buttons.
- **Local Telemetry & Alerts:** `128×64` I2C OLED display, Common-Cathode RGB LED, and Piezo Buzzer running on non-blocking `millis()` timers.
- **Dual Wi-Fi Fallback:** Connects to router (`Nikunj_IoT`) and automatically falls back to `Wokwi-GUEST` in simulation.

---

## 🛠️ Components & Pinout

| Component | ESP32 Pin | Details |
| :--- | :--- | :--- |
| **HC-SR04 Ultrasonic** | `TRIG: GPIO 5`, `ECHO: GPIO 18`, `5V`, `GND` | Non-contact distance sensing |
| **SSD1306 OLED (128×64)** | `SDA: GPIO 21`, `SCL: GPIO 22`, `3V3`, `GND` | I2C Address `0x3C` |
| **Micro Servo Motor** | `PWM: GPIO 13`, `5V`, `GND` | `0°` = Closed, `90°` = Open |
| **Piezo Buzzer** | `GPIO 19`, `GND` | `1200 Hz` warning / `2000 Hz` alarm |
| **RGB LED (Common Cathode)** | `R: 25`, `G: 26`, `B: 27`, `COM: GND` | Via `3× 220 Ω` resistors |

---

## ⚙️ Alert Logic

| Capacity | Status | RGB LED | Buzzer | Auto Gate |
| :--- | :--- | :--- | :--- | :--- |
| **`< 40%`** | `SAFE` | Solid **Green** *(+ Blue if manually open)* | Silent | Closed (`0°`) |
| **`40% – 79%`** | `WARNING` | Solid **Yellow** (`Red + Green`) | Double-beep (`1200 Hz`) | Closed (`0°`) |
| **`≥ 80%`** | `OVERFLOW!` | Fast-blinking **Red** (`150 ms`) | Continuous (`2000 Hz`) | Open (`90°`) |

---

## 🌐 API Endpoints
- `GET /` — Serves the dark-mode HTML/CSS/JS control interface.
- `GET /data` — Returns live JSON telemetry (`level`, `percent`, `status`, `gate`, `mode`).
- `GET /mode?val={0|1|2}` — Sets gate mode (`0` = Auto, `1` = Force Open, `2` = Force Close).

---

## 📦 Libraries Required

<img width="1920" height="1079" alt="image" src="https://github.com/user-attachments/assets/8423bf6b-de64-4897-a23a-2ad59c5935e1" />
<img width="1920" height="1079" alt="Screenshot 2026-12-01 205510" src="https://github.com/user-attachments/assets/9f858f21-b854-4225-9f69-49875e8bb6f9" />
<img width="2362" height="1672" alt="SCH_Schematic1_1-P1_2026-12-02" src="https://github.com/user-attachments/assets/ead3ea60-eb6a-441e-981a-672a0d980fd7" />
<img width="1905" height="899" alt="image" src="https://github.com/user-attachments/assets/88ae640b-3894-4162-a15e-30146c8f2fc8" />
<img width="1914" height="924" alt="image" src="https://github.com/user-attachments/assets/bbd74641-89ab-4b0e-8ee6-d5e9d0253b59" />






- `Adafruit GFX Library`
- `Adafruit SSD1306`
- `ESP32Servo`

## 👨‍💻 Author
**Nikunj Shrivastava** — [Wokwi Project Link](https://wokwi.com/projects/482219059297374209)
