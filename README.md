# 🌉 Bridge Health Monitor

An ESP32-based system that monitors bridge structural health in real time using three sensors — a load cell, ultrasonic water level sensor, and simulated half-cell corrosion sensor. Data is uploaded to ThingSpeak for live cloud monitoring.

---

## 📋 What It Does

| Sensor | What It Measures |
|---|---|
| HX711 + Load Cell | Structural load / weight on the bridge (grams) |
| HC-SR04 Ultrasonic | Distance to water surface below bridge (cm) |
| Potentiometer (simulated) | Steel corrosion risk via half-cell potential (mV) |

Every 20 seconds, readings are printed to the Serial Monitor and uploaded to ThingSpeak.

---

## 🛒 Hardware Required

- ESP32 development board
- HX711 load cell amplifier + load cell
- HC-SR04 ultrasonic distance sensor
- 10kΩ potentiometer (simulates half-cell probe)
- Jumper wires + breadboard
- USB cable for programming

---

## 🔌 Wiring / Pin Connections

### HX711 Load Cell Amplifier
| HX711 Pin | ESP32 Pin |
|---|---|
| DT (Data) | GPIO 21 |
| SCK (Clock) | GPIO 22 |
| VCC | 3.3V |
| GND | GND |

### HC-SR04 Ultrasonic Sensor
| HC-SR04 Pin | ESP32 Pin |
|---|---|
| TRIG | GPIO 16 |
| ECHO | GPIO 17 |
| VCC | 5V (or 3.3V if your module supports it) |
| GND | GND |

### Potentiometer (Half-Cell Simulation)
| Potentiometer Pin | ESP32 Pin |
|---|---|
| Left leg | 3.3V |
| Right leg | GND |
| Middle (wiper) | GPIO 34 (analog input) |

---

## ⚙️ Software Setup

### 1. Install Arduino IDE
Download from: https://www.arduino.cc/en/software

### 2. Add ESP32 board support
- Open Arduino IDE → File → Preferences
- Paste this URL into "Additional Boards Manager URLs":
  ```
  https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
  ```
- Go to Tools → Board → Boards Manager → search "esp32" → Install

### 3. Install required libraries
Go to Sketch → Include Library → Manage Libraries, then install:
- **HX711** by Bogdan Necula

### 4. Configure your credentials
Open the `.ino` file and fill in your details:
```cpp
const char* ssid     = "YourWiFiName";
const char* password = "YourWiFiPassword";
const char* apiKey   = "YourThingSpeakAPIKey";
```

### 5. Set your calibration factor
The default is `2300.0`. To find the correct value for your load cell:
1. Upload the code with `set_scale()` having no argument
2. Place a known weight on the sensor
3. Note the raw reading, then divide: `calibration = raw_reading / known_weight_in_grams`
4. Update `scale.set_scale(yourValue);`

---

## ☁️ ThingSpeak Setup

1. Create a free account at https://thingspeak.com
2. Create a new Channel with 3 fields:
   - Field 1: Load (g)
   - Field 2: Water Distance (cm)
   - Field 3: Half-Cell Potential (mV)
3. Go to API Keys tab and copy your **Write API Key**
4. Paste it into `apiKey` in the code

> ⚠️ Free ThingSpeak accounts require **minimum 15 seconds** between updates. This code uses 20 seconds to be safe.

---

## 🟢 Corrosion Risk Scale

The half-cell potential reading indicates corrosion risk in the steel reinforcement:

| Reading (mV) | Risk Level |
|---|---|
| Greater than -200 mV | 🟢 Low risk |
| -200 to -350 mV | 🟡 Intermediate risk |
| Below -350 mV | 🔴 HIGH RISK |

Based on ASTM C876 standard for half-cell potential measurements.

---

## 📁 Project Structure

```
bridge-health-monitor/
│
├── bridge_health_monitor.ino   ← Main Arduino sketch
└── README.md                   ← This file
```

---

## 🚀 How to Upload

1. Connect ESP32 to your computer via USB
2. In Arduino IDE: Tools → Board → select "ESP32 Dev Module"
3. Tools → Port → select the correct COM port
4. Click the Upload button (→ arrow)
5. Open Serial Monitor (Ctrl+Shift+M) at baud rate **115200** to see live readings

---

## 📊 Example Serial Output

```
=== Bridge Health Monitor Starting ===
Load cell ready
Ultrasonic sensor ready
Potentiometer ready
WiFi connected successfully
IP address: 192.168.1.42
=== System ready ===

--- Sensor Readings ---
Load:              1540.3 g
Water distance:    84.6 cm
Half-cell (sim):   -273.5 mV
Corrosion status:  Intermediate risk

ThingSpeak updated successfully
```

---

## 📄 License

This project is open source and free to use for educational and research purposes.
