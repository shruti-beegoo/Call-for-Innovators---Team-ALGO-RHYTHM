# Call-for-Innovators---Team-ALGO-RHYTHM
# AquaHarvest Mauritius

> An AI-assisted smart irrigation and sustainable growing prototype for small gardens in Mauritius.

## Project Status

**Under development** for the **STEM & Sustainable AI Artefacts Competition 2026 – University Edition**, organised by the AI Unit of the Ministry of Information Technology, Communication and Innovation.

## Overview

AquaHarvest Mauritius is a hybrid STEM and artificial intelligence project that combines a physical sensor-based irrigation prototype with a web dashboard.

A soil-moisture sensor measures the condition of a demonstration planter and sends readings through an ESP32 microcontroller to the dashboard. A machine-learning model analyses recent measurements and growing conditions to forecast soil moisture and recommend when watering may be required.

The dashboard also allows users to record water consumption, harvests and growing costs. This helps demonstrate how efficient irrigation and local food production may contribute to food affordability.

A land-to-sea awareness section explains how responsible watering, fertiliser use and waste management can help prevent pollutants from reaching drains, beaches and lagoons.

## Project Objectives

The objectives of AquaHarvest Mauritius are to:

- Monitor soil-moisture and environmental conditions.
- Reduce unnecessary watering in small gardens.
- Use AI to forecast near-future soil moisture.
- Provide understandable watering recommendations.
- Record water consumption, harvest quantities and growing costs.
- Explore the relationship between efficient growing and food affordability.
- Promote practices that help protect beaches and lagoons.
- Demonstrate how sensors, electronics, AI and software can work together.

## Main Features

- Live soil-moisture monitoring
- Temperature and humidity monitoring
- ESP32 Wi-Fi data transmission
- Interactive web dashboard
- Historical sensor charts
- Watering-event recording
- Harvest and growing-cost records
- AI-based soil-moisture forecasting
- Rule-based watering recommendations
- Model performance and limitation information
- CSV data export
- Land-to-sea sustainability guidance
- Offline-friendly exhibition mode

## System Architecture

```mermaid
flowchart LR
    A[Soil-moisture sensor] --> B[ESP32]
    C[Temperature and humidity sensor] --> B
    B -->|HTTP and JSON| D[Flask API]
    D --> E[(SQLite database)]
    E --> F[AI prediction model]
    F --> G[Watering recommendation]
    E --> H[Web dashboard]
    G --> H
    H --> I[User]
```

### Data Flow

1. Sensors measure the soil and surrounding environment.
2. The ESP32 processes and sends the readings over Wi-Fi.
3. The Flask API validates the received JSON data.
4. Valid readings are stored in an SQLite database.
5. The AI model forecasts soil moisture approximately two hours ahead.
6. The forecast and safety rules produce a watering recommendation.
7. The dashboard displays the current status, history and recommendation.

## Technology Stack

| Layer | Technology |
|---|---|
| Microcontroller | ESP32 DevKit |
| Firmware | Arduino C++ |
| Communication | Wi-Fi, HTTP and JSON |
| Backend | Python and Flask |
| Database | SQLite |
| Frontend | HTML, CSS, Bootstrap and JavaScript |
| Visualisation | Chart.js |
| Data processing | pandas and NumPy |
| Machine learning | scikit-learn |
| Model storage | joblib |
| Testing | pytest and Postman/Thunder Client |
| Collaboration | Git and GitHub |

## Hardware Requirements

### Essential Components

- 1 × ESP32 development board
- 1 × capacitive soil-moisture sensor
- 1 × BME280 temperature and humidity sensor
- 1 × breadboard
- Jumper wires
- USB data cable
- Demonstration planter
- Soil and a suitable herb or leafy plant
- Water reservoir
- Protective water tray

### Optional Pump Demonstration

- Mini low-voltage DC water pump
- Water tubing
- 3.3 V-compatible MOSFET driver
- Flyback diode
- Suitable regulated power supply
- Water-level float switch
- Graduated measuring container

> **Safety notice:** The pump must never be powered directly from an ESP32 GPIO pin. Water and electronics must remain physically separated, and only low-voltage DC equipment should be used near the planter.

## Proposed Project Structure

```text
aquaharvest/
│
├── firmware/
│   └── esp32_sensor.ino
│
├── routes/
│   ├── readings.py
│   ├── dashboard.py
│   └── records.py
│
├── services/
│   ├── features.py
│   ├── prediction.py
│   └── recommendation.py
│
├── models/
│   └── moisture_model.joblib
│
├── notebooks/
│   └── train_model.ipynb
│
├── templates/
│   ├── dashboard.html
│   ├── records.html
│   └── ai_details.html
│
├── static/
│   ├── css/
│   │   └── app.css
│   └── js/
│       └── dashboard.js
│
├── data/
│   └── sample_readings.csv
│
├── tests/
├── app.py
├── database.py
├── requirements.txt
└── README.md
```

## Installation

### Prerequisites

Install the following software:

- Python 3
- Git
- Arduino IDE
- Visual Studio Code or another code editor

### 1. Clone the repository

```bash
git clone https://github.com/USERNAME/aquaharvest-mauritius.git
cd aquaharvest-mauritius
```

Replace `USERNAME` with the GitHub username or organisation that owns the repository.

### 2. Create a virtual environment

#### Windows

```bash
py -m venv .venv
.venv\Scripts\activate
```

#### macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install the dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the Flask application

```bash
python app.py
```

The dashboard should then be available at:

```text
http://127.0.0.1:5000
```

## ESP32 Configuration

1. Open `firmware/esp32_sensor.ino` in Arduino IDE.
2. Install the ESP32 board package.
3. Select the correct ESP32 board and communication port.
4. Enter the Wi-Fi details used by the demonstration laptop.
5. Set the Flask API address.
6. Connect the sensors to the documented pins.
7. Compile and upload the firmware.
8. Use the Serial Monitor to check the readings and connection status.

Example configuration:

```cpp
const char* WIFI_SSID = "YOUR_WIFI_NAME";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
const char* API_URL = "http://LAPTOP_IP:5000/api/readings";
```

Do not commit real Wi-Fi passwords or other secrets to GitHub.

## API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/readings` | `POST` | Receive sensor measurements from the ESP32 |
| `/api/status` | `GET` | Return the latest values and recommendation |
| `/api/history` | `GET` | Return historical readings for charts |
| `/api/watering` | `POST` | Record a watering event |
| `/api/harvests` | `POST` | Record a harvest |
| `/api/costs` | `POST` | Record a growing cost |
| `/api/export.csv` | `GET` | Export project data |

### Example Sensor Request

```json
{
  "device_id": "planter-01",
  "moisture_pct": 42.6,
  "temperature_c": 27.8,
  "humidity_pct": 71.0,
  "sample_count": 10
}
```

### Example Status Response

```json
{
  "current_moisture_pct": 42.6,
  "predicted_moisture_pct": 37.4,
  "prediction_horizon_minutes": 120,
  "recommendation": "Monitor",
  "model_available": true,
  "data_status": "valid"
}
```

## Artificial Intelligence Approach

### Prediction Objective

The planned model will predict the planter’s soil-moisture percentage approximately two hours into the future.

### Possible Input Features

- Current soil moisture
- Moisture change over 15 minutes
- Moisture change over 30 minutes
- Moisture change over 60 minutes
- Rolling average moisture
- Temperature
- Humidity
- Hour of the day
- Time since the last watering
- Recent watering amount

### Model Development

The team will compare:

1. A baseline that assumes future moisture will equal the latest reading.
2. A linear regression model.
3. A Random Forest regression model.

The simpler model will be preferred unless the more complex model produces a meaningful improvement on unseen data.

### Evaluation

The dataset will be divided chronologically:

- Earliest 70% for training
- Following 15% for validation
- Latest 15% for testing

The main evaluation metric will be **Mean Absolute Error (MAE)**, measured in soil-moisture percentage points.

Random splitting will be avoided because it could allow future measurements to influence the model’s training data.

## Watering Recommendation Logic

The AI forecast supports the decision but does not act alone.

| Situation | Recommendation |
|---|---|
| Invalid or stale sensor data | AI unavailable; inspect the sensor |
| Forecast below the lower threshold | Water soon |
| Forecast close to the threshold | Continue monitoring |
| Forecast safely above the threshold | No watering required |
| Model unavailable | Use the calibrated threshold-based rule |

The initial prototype will require human confirmation before activating a pump.

## Sensor Calibration

The soil-moisture sensor must be calibrated for the actual sensor, soil and planter used in the demonstration.

The calibration procedure should include:

1. Record the raw reading in dry soil.
2. Water the soil thoroughly and allow excess water to drain.
3. Record the wet-soil reference.
4. Convert readings between these references into an approximate percentage.
5. Clamp displayed results between 0% and 100%.
6. Recalibrate whenever the sensor, soil or planter changes.

The displayed percentage is a prototype calibration value and should not automatically be interpreted as scientifically measured volumetric water content.

## Sustainability and Land-to-Sea Awareness

AquaHarvest promotes the following practices:

- Avoid unnecessary overwatering.
- Apply only the required amount of fertiliser.
- Avoid fertiliser application before heavy rain.
- Keep fertiliser and garden chemicals away from drains.
- Secure packaging and dispose of litter responsibly.
- Use mulch to reduce evaporation and soil movement.
- Prevent soil, nutrients and waste from being washed into drainage systems.

These practices help explain the connection between household growing activities, drains, rivers, beaches and lagoons.

## Responsible AI and Limitations

AquaHarvest is an educational prototype and not a commercial agricultural system.

Current limitations may include:

- A relatively small dataset
- Results specific to one sensor and planter
- Sensor noise and calibration drift
- Limited environmental variables
- No long-term seasonal evaluation
- Predictions that may not generalise to other crops or soil types
- Water-saving benefits that require controlled trials before percentages can be claimed

The dashboard should display when data is missing, invalid or stale. If the model is unavailable, the system should fall back to a calibrated threshold rule.

## Testing

Testing should cover:

- Sensor-value validation
- Missing or malformed JSON
- Database insertion
- API responses
- Stale-reading detection
- Recommendation boundaries
- AI model loading
- Prediction range checks
- Dashboard behaviour without hardware
- Pump timeout and manual-stop behaviour

Run the Python tests with:

```bash
pytest
```

## Development Roadmap

- [ ] Confirm hardware and component availability
- [ ] Create the Flask application structure
- [ ] Create the SQLite database
- [ ] Implement the sensor-reading API
- [ ] Connect and calibrate the moisture sensor
- [ ] Send live ESP32 readings to Flask
- [ ] Build the dashboard
- [ ] Add water, harvest and cost records
- [ ] Collect a clean sensor dataset
- [ ] Train and compare prediction models
- [ ] Display AI performance information
- [ ] Add the land-to-sea awareness section
- [ ] Test the optional pump safely
- [ ] Prepare an offline demonstration dataset
- [ ] Record a backup demonstration video
- [ ] Complete exhibition testing

## Team

| Team member | Responsibility |
|---|---|
| `[Name]` | Integration and project coordination |
| `[Name]` | Embedded systems and hardware |
| `[Name]` | Backend and database |
| `[Name]` | Frontend and user experience |
| `[Name]` | AI, testing and project evidence |

Team responsibilities may be combined depending on the final number of members.

## Contributing

1. Create a new branch for the task:

```bash
git checkout -b feature/task-name
```

2. Make and test the changes.
3. Commit with a descriptive message:

```bash
git commit -m "Add sensor-reading API"
```

4. Push the branch:

```bash
git push origin feature/task-name
```

5. Open a pull request for review.
6. Obtain approval from at least one teammate before merging into `main`.

## Screenshots

Dashboard screenshots, prototype photographs and the system architecture diagram will be added as development progresses.

```text
docs/
├── dashboard-home.png
├── moisture-trend.png
├── prototype-photo.jpg
└── architecture.png
```

## Competition

This project is being developed for the:

**STEM & Sustainable AI Artefacts Competition 2026 – University Edition**

The competition is organised by the AI Unit of the Ministry of Information Technology, Communication and Innovation, Mauritius.

## Acknowledgements

We acknowledge the organisers of the competition and the AI Innovation Lab for supporting university students in developing practical STEM and artificial intelligence solutions for a smarter and more sustainable Mauritius.

## Licence

The licence for this project has not yet been selected. Until a licence is added, the source code should not be assumed to be available for unrestricted reuse.