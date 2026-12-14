# 🤖 APEX ROVER — ESP32 IoT Environmental Monitoring & Live-Vision Rover

**APEX ROVER** is a smart safety and environmental monitoring rover built using **ESP32** and **ESP32-CAM**. Designed for hazardous or hard-to-reach environments, the system combines real-time Bluetooth manual control, cloud-based multi-sensor telemetry via **Blynk IoT**, and a low-latency **MJPEG Live Video Dashboard** hosted on a dual-port HTTP server.

<p align="center">
  <img src="assets/rover_front.jpg" width="45%" alt="APEX ROVER Front View" />
  <img src="assets/rover_night.jpg" width="45%" alt="APEX ROVER Night Vision & Headlights" />
</p>

---

## ✨ Key Features

### 1. Motion & Actuator Control (ESP32)
* **Bluetooth Serial Control:** Responsive wireless driving (`F`, `B`, `L`, `R`, `S`) with dynamic PWM speed adjustment (`0`–`9`) via an **L298N** dual H-bridge motor driver.
* **Smart Lighting & Horn:** Automatic headlights triggered by ambient light thresholds (LDR) and manual horn control via an active buzzer.

### 2. Multi-Sensor Environmental Telemetry (Blynk IoT)
Real-time sensor fusion transmitted over Wi-Fi to virtual pins (`V0`–`V8`):
* **Air Quality & Hazardous Gases:**
  * **MQ-2:** Flammable gases (LPG, Methane, Butane) & smoke (`V3`).
  * **MQ-7:** Carbon Monoxide (CO) detection (`V4`).
  * **MQ-135:** Air quality & pollutants (`NH3`, `NOx`, `Benzene`, `CO2`) (`V5`).
* **Climate & Atmospheric Data:**
  * **DHT11:** Ambient Temperature (`V0`) & Relative Humidity (`V1`).
  * **BMP280 (I2C):** Barometric Pressure in hPa (`V2`).
* **Safety & Navigation:**
  * **HC-SR04 Ultrasonic:** Obstacle distance measurement in cm (`V6`) using a `10kΩ/20kΩ` voltage divider for 3.3V logic protection.
  * **IR Flame Sensor:** Early fire detection (`V7`).
  * **LDR Sensor:** Light intensity monitoring (`V8`).

### 3. Live Vision System (ESP32-CAM)
* **Dual-Port HTTP Server:** Separates the web UI (`Port 80`) from the MJPEG video stream (`Port 81`) to ensure zero frame drops during UI interaction.
* **Custom Dark HUD Interface:** Embedded responsive HTML/CSS/JS dashboard featuring onboard Flash LED toggling, 180° image flip, and stream reconnection.

---

## 🛠️ Hardware Architecture & Pinout

### Main Controller (ESP32)
| Component | Pin | Interface / Notes |
| :--- | :--- | :--- |
| **L298N Motor Driver** | `GPIO 18, 25, 26, 13, 14, 27` | PWM (`ENA`, `ENB`) + Direction Pins |
| **MQ-2 / MQ-7 / MQ-135** | `GPIO 32, 34, 35` | Analog (`ADC1` - Wi-Fi safe) |
| **LDR Light Sensor** | `GPIO 33` | Analog (`ADC1`) |
| **BMP280 Sensor** | `GPIO 21 (SDA), 22 (SCL)` | I2C (`0x76`) |
| **DHT11 Sensor** | `GPIO 19` | Digital |
| **HC-SR04 Ultrasonic** | `GPIO 5 (Trig), 4 (Echo)` | Echo stepped down via voltage divider |
| **Flame Sensor** | `GPIO 15` | Digital (Active Low) |
| **Headlight LED / Buzzer** | `GPIO 23` / `GPIO 2` | Digital Output |

### Vision Module (ESP32-CAM AI-Thinker)
* Standard AI-Thinker camera pinout with onboard Flash LED on `GPIO 4` and PSRAM enabled for `VGA (640x480)` streaming.

---

## 🚀 Getting Started
1. Install required libraries in Arduino IDE: `Blynk`, `Adafruit BMP280`, `Adafruit Unified Sensor`, `DHT sensor library`.
2. Replace `YOUR_WIFI_SSID`, `YOUR_WIFI_PASSWORD`, and `YOUR_BLYNK_AUTH_TOKEN` in both sketches.
3. For the **ESP32-CAM**, select **AI Thinker ESP32-CAM** board and set **PSRAM: Enabled** before uploading.
