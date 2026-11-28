# 🌊 Road-Mounted IoT Flood Prediction System (Flood Sentry)

An **IoT-based road-mounted flood monitoring and prediction system** that collects live water-level and rainfall telemetry from ESP32 sensor nodes, forecasts future water depth and flood severity using a **Python Machine Learning (Flask) API** combined with **OpenWeatherMap forecasts**, and visualizes real-time flood conditions, flow direction, and emergency alerts on a **Node.js + Leaflet.js live map dashboard**.

> **Note:** The **`V3/`** directory is the final, active version of the project. `V1(trash)/` and `V2(trash)/` are archived earlier prototypes (`V2(trash)/sensor_nodes/node_1/node_1.ino` contains the reference ESP32 node firmware).

---

## 📸 Project Images

<div align="center">

<img width="850" alt="Road-Mounted Flood Prediction System" src="https://github.com/user-attachments/assets/b0831f6b-af58-45ab-a9a2-a808de312da4" />

<br><br>

<img width="800" alt="Flood Prediction System" src="https://github.com/user-attachments/assets/dfb4d662-309f-47ab-a9a2-a808de312da4" />

</div>

---

## 🎥 Demo

<div align="center">

https://github.com/user-attachments/assets/c3bafeed-6ec3-4491-87a2-07ae66c4539b

</div>

---

## ✨ Key Features

- **Real-Time IoT Sensing:** ESP32 nodes read 3× ultrasonic water-level sensors and an analog rain sensor, auto-discover the server via **UDP broadcast (port `4210`)**, and stream telemetry over HTTP.
- **AI Depth Forecasting & Severity Classification:** A Flask ML microservice (`predict.py`) uses a trained `RandomForestRegressor` (`depth_forecast_model.pkl`) plus live **OpenWeatherMap 3-hour rainfall forecasts** to predict 6-hour future water depth and classify flood risk into 5 severity tiers.
- **Interactive Live Map Dashboard (`Flood Sentry`):** Built with Leaflet.js and Socket.IO, featuring:
  - Color-coded directional flow arrows for every sensor node
  - **AI Prediction Timeline Slider** (switch between `LIVE DATA` and `+1` to `+6 HOURS` AI-predicted views)
  - **Dark / Light Theme** toggle
  - **Presentation Mute Mode** (`🔊 ALARMS ON` / `🔇 ALARMS MUTED`) to silence auto-alert popups during demos
  - **Manual Emergency SOS** broadcast overlay & **Alert History** modal backed by CSV logs
- **400-Node Flood Grid Simulator (`sim.js`):** Simulates a 20×20 spatial grid with an S-curve river channel, converging runoff, and flash-flood divergence for full-stack testing without physical hardware.

---

## 📁 Project Directory Structure

```text
college_project_road_mounted_flood_prediction_system/
├── README.md
├── LICENSE
├── V1(trash)/                         # Archived V1 prototype (Android app, early server & node)
├── V2(trash)/                         # Archived V2 prototype
│   └── sensor_nodes/node_1/node_1.ino # Reference ESP32 firmware (UDP discovery + HTTP POST)
└── V3/                                # ✅ Final Version
    ├── flood_ml_projecct/             # Python ML pipeline & Flask prediction API
    │   ├── data/
    │   │   ├── sensor_data.csv        # Raw / synthetic sensor dataset
    │   │   └── processed_data.csv     # Feature-engineered dataset
    │   ├── depth_forecast_model.pkl   # Trained Random Forest 6h depth forecast model
    │   ├── flood_model.pkl            # Trained flood model artifact
    │   ├── generate_data.py           # Synthetic dataset generator
    │   ├── preprocessing.py           # Feature engineering (depth, rate, flow, rain)
    │   ├── train_depth_model.py       # Trains & saves depth_forecast_model.pkl
    │   ├── train_model.py             # Alternate training script for depth_forecast_model.pkl
    │   ├── predict.py                 # Flask AI Prediction API (Port 5000)
    │   └── requirements.txt           # Python dependencies
    │
    ├── server/                        # Node.js backend & web dashboard
    │   ├── server.js                  # Express + Socket.IO + UDP Beacon + AI Bridge (Port 3000)
    │   ├── index.html                 # Flood Sentry live map dashboard (Leaflet.js)
    │   ├── sensor_alerts.csv          # Server-side automated sensor alert logs
    │   ├── user_alerts.csv            # Server-side manual SOS alert logs
    │   ├── package.json
    │   └── package-lock.json
    │
    ├── sim.js                         # 20×20 (400-node) flood & river flow simulator
    ├── sensor_alerts.csv              # Root-level sensor alert log
    ├── user_alerts.csv                # Root-level user alert log
    ├── package.json                   # Simulator dependencies (axios)
    └── package-lock.json
```

---

## 🔄 Complete System Architecture

```text
              ┌─────────────────────────────────────┐
              │       ESP32 Nodes / sim.js          │
              │  3× Ultrasonic + Rain Sensor        │
              │  (UDP Auto-Discovery on Port 4210)  │
              └──────────────────┬──────────────────┘
                                 │ HTTP POST /api/data
                                 ▼
              ┌─────────────────────────────────────┐
              │       Node.js Server (Port 3000)    │
              │  • Express REST API & CSV Logging   │
              │  • UDP Broadcast Beacon (Port 4210) │
              │  • 3s Offline Watchdog              │
              └──────────┬───────────────┬──────────┘
                         │               │ POST /api/predict
                         │               ▼
                         │    ┌─────────────────────────────────┐
                         │    │  Python Flask AI API (Port 5000)│
                         │    │  • depth_forecast_model.pkl     │
                         │    │  • OpenWeatherMap 3h Forecast   │
                         │    │  • Accumulation Index & Tiers   │
                         │    └──────────────────┬──────────────┘
                         │                       │ JSON Forecast
                         │◄──────────────────────┘
                         │ Socket.IO (map-update / sos-broadcast)
                         ▼
              ┌─────────────────────────────────────┐
              │   Flood Sentry Web Dashboard        │
              │   • Leaflet.js Live Map & Arrows    │
              │   • +6h AI Prediction Slider        │
              │   • Alert History & Emergency SOS   │
              └─────────────────────────────────────┘
```

---

## 🤖 Machine Learning / AI Pipeline

Located in `V3/flood_ml_projecct/`:

### Training Pipeline

```text
generate_data.py ──▶ data/sensor_data.csv
                          │
                          ▼
preprocessing.py ──▶ data/processed_data.csv
                          │
                          ▼
train_depth_model.py ──▶ depth_forecast_model.pkl
```

- **Features:** `water_depth` (`95.0 - u1_distance`), `depth_rate`, `flow_direction` (`-1`, `0`, `1`), `rain_local` (normalized `0–1`).
- **Model:** `RandomForestRegressor(n_estimators=200)` predicting `future_depth_6h`.
- **Pre-trained Models Included:** `depth_forecast_model.pkl` and `flood_model.pkl` are already committed, so you can run `predict.py` immediately without retraining.

### Prediction API (`POST http://localhost:5000/api/predict`)

`predict.py` combines live sensor inputs with the **OpenWeatherMap 3-hour rainfall forecast**, predicts `future_depth_cm`, and computes an **Accumulation Index**:

```text
accumulation_index = future_depth + 0.6 * rain_6h + flow_factor
```

| Accumulation Index | Severity | Color Code |
| :--- | :--- | :--- |
| `< 5` | `NO ACCUMULATION` | `GREEN` |
| `5 – 9.99` | `MINOR POOLING` | `YELLOW` |
| `10 – 19.99` | `WATER ACCUMULATED` | `ORANGE` |
| `20 – 29.99` | `FLOODED AREA` | `RED` |
| `≥ 30` | `SEVERE FLOODING` | `DARK RED` |

---

## 🛠️ Complete Installation & Running Locally

### 1. Clone the Repository

```bash
git clone https://github.com/sangrechy/college_project_road_mounted_flood_prediction_system.git
cd college_project_road_mounted_flood_prediction_system/V3
```

### 2. Start the Python AI Prediction Server (Terminal 1)

```bash
cd flood_ml_projecct
python3 -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

*(Optional)* Regenerate data and retrain the model:

```bash
python3 generate_data.py
python3 preprocessing.py
python3 train_depth_model.py
```

Run the Flask AI server (starts on `http://localhost:5000`):

```bash
python3 predict.py
```

### 3. Start the Node.js Flood Server & Dashboard (Terminal 2)

```bash
cd V3/server
npm install
node server.js
```

Open the dashboard URL printed in the terminal (default: `http://localhost:3000` or `http://<YOUR_LOCAL_IP>:3000`).

### 4. *(Optional)* Run the 400-Node Flood Simulator (Terminal 3)

Test the full map, flow arrows, and AI predictions without physical ESP32 hardware:

```bash
cd V3
npm install
node sim.js
```

`sim.js` simulates a 20×20 grid of road/river nodes and posts readings to `http://localhost:3000/api/data` every 4 seconds. After tick 10, the river overflows and land flow vectors diverge outward.

---

## 🌐 Node.js Server API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Serves the Flood Sentry Leaflet.js live map dashboard (`index.html`) |
| `POST` | `/api/data` | Ingests telemetry (`id`, `s1`, `s2`, `s3`, `rain`, optional `lat`, `lon`, `flowDir`), queries the AI API, logs alerts, and emits `map-update` |
| `GET` | `/api/all` | Returns live state of all active sensor nodes |
| `GET` | `/api/view/:id` | Returns live data for a specific node ID |
| `GET` | `/api/alerts` | Returns the 20 most recent sensor and manual SOS alerts from CSV logs |
| `POST` | `/api/toggle-mute` | Toggles Presentation Mode (`{ "mute": true/false }`) to mute auto-triggered SOS popups |

---

## 📡 ESP32 Sensor Node Hardware & Firmware

Reference firmware is located at `V2(trash)/sensor_nodes/node_1/node_1.ino`.

### How ESP32 Connects

1. Connects to your local Wi-Fi network (update `ssid`, `password`, and `nodeID` in the `.ino` file).
2. Listens on **UDP port `4210`** for the Node.js server beacon (`FLOOD_SERVER|<SERVER_IP>`).
3. Once discovered, blinks the onboard status LED 5 times and begins posting JSON payloads to `http://<SERVER_IP>:3000/api/data`:

```json
{
  "id": "NODE_02",
  "s1": 25.43,
  "s2": 28.21,
  "s3": 31.55,
  "rain": 1850
}
```

### 🔌 ESP32 Pinout

| Component | Pin | ESP32 GPIO |
| :--- | :--- | :--- |
| **Status LED** | Anode (built-in) | `GPIO 2` |
| **Ultrasonic Sensor 1** | `TRIG` / `ECHO` | `GPIO 5` / `GPIO 18` |
| **Ultrasonic Sensor 2** | `TRIG` / `ECHO` | `GPIO 19` / `GPIO 21` |
| **Ultrasonic Sensor 3** | `TRIG` / `ECHO` | `GPIO 25` / `GPIO 26` |
| **Rain Sensor** | `AO` (Analog Out) | `GPIO 34` |
| **Rain Sensor (Optional)** | `DO` (Digital Out) | `GPIO 27` |
| **Power** | `VCC` / `GND` | `5V` (Ultrasonic) / `3.3V` (Rain) / `GND` |

> **Important:** ESP32 GPIO pins use **3.3 V logic**. If your ultrasonic sensor's `ECHO` pin outputs 5 V (e.g., HC-SR04), use a voltage divider or logic-level shifter before connecting to the ESP32.

```text
ESP32
├── GPIO 2  ───── Status LED
├── GPIO 5  ───── TRIG1 (Ultrasonic 1)
├── GPIO 18 ───── ECHO1 (Ultrasonic 1)
├── GPIO 19 ───── TRIG2 (Ultrasonic 2)
├── GPIO 21 ───── ECHO2 (Ultrasonic 2)
├── GPIO 25 ───── TRIG3 (Ultrasonic 3)
├── GPIO 26 ───── ECHO3 (Ultrasonic 3)
├── GPIO 34 ───── Rain Sensor AO
└── GPIO 27 ───── Rain Sensor DO (Optional)
```

### 📶 Wi-Fi Configuration

In `node_1.ino`, update the credentials to match the same Wi-Fi network as the Node.js server:

```cpp
const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";
const char* nodeID = "NODE_01";
```

---

## 🚨 Alert Logging

Alert history is persisted automatically in CSV files:

- **Automated Sensor Alerts:** `V3/server/sensor_alerts.csv` (triggered when any ultrasonic reading is between `45`–`200` cm or `rain < 1500` for more than 3 seconds)
- **Manual User SOS Alerts:** `V3/server/user_alerts.csv` (stale `ACTIVE` alerts from prior sessions are automatically marked `EXPIRED` on server restart)

---

## ⚠️ Troubleshooting

### Python dependency errors
Make sure you activated your virtual environment and installed from `requirements.txt`:
```bash
cd V3/flood_ml_projecct
source venv/bin/activate
pip install -r requirements.txt
```

### "AI Forecast Unavailable" on the map dashboard
Ensure the Python Flask server (`predict.py`) is running on port `5000` before or alongside `V3/server/server.js`.

### Node.js dependency errors
```bash
cd V3/server
rm -rf node_modules
npm install
```

### Missing ML model `.pkl` file
Verify `V3/flood_ml_projecct/depth_forecast_model.pkl` exists, or regenerate it:
```bash
cd V3/flood_ml_projecct
python3 train_depth_model.py
```

### ESP32 not discovering the server
- Verify the ESP32 and the Node.js server are on the **same Wi-Fi / LAN subnet**.
- Check that your firewall allows **UDP port `4210`** (auto-discovery beacon) and **TCP port `3000`** (HTTP API).
- Open the Arduino Serial Monitor at **`115200` baud** to inspect Wi-Fi and beacon logs.

---

## 📄 License

This project is licensed under the terms of the [LICENSE](LICENSE) file.
