digital_twin

# Digital Twin Technology For Smart Agriculture

A smart farming system using Digital Twin Technology, IoT sensors, and weather forecast analysis for real-time crop monitoring, irrigation guidance, climate alerts, and harvest support.

The system creates a virtual representation of the farm using crop details, soil conditions, weather information, and sensor data to help farmers make informed farming decisions.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Flask + Python |
| Frontend | HTML, CSS, JavaScript, Jinja2 |
| Database | MySQL |
| Database Connector | PyMySQL |
| IoT Devices | Arduino UNO, ESP-12 / ESP8266 |
| Sensors | Soil Moisture Sensor, Soil Temperature Sensor, DHT11 Temperature and Humidity Sensor, Rain Sensor |
| IoT Data Platform | ThingSpeak |
| Weather API | OpenWeather API |
| Farmer Q&A | Google Gemini API |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn (Random Forest) |
| Programming Language | Python |

## Project Structure

```text
digital_twin/
├── app.py                         ← Main Flask application
├── db.py                          ← MySQL database operations
├── crop_ml.py                     ← Machine-learning-based crop recommendation
├── decision.py                    ← Crop and irrigation decision logic
├── digital_twin.py                ← Digital twin farm representation
├── farmer_qa.py                   ← Farmer Q&A using Google Gemini
├── sensor_data.py                 ← ThingSpeak sensor data integration
├── weather.py                     ← OpenWeather API integration
├── test_gemini.py                 ← Gemini API connection test
│
├── datasets/
│   ├── crop_recommendation.csv    ← Crop recommendation dataset
│   ├── cropgrowth_harvest.csv     ← Crop growth and harvest dataset
│   └── irrigation_management.csv  ← Irrigation management dataset
│
├── templates/
│   ├── logo.html                  ← Application logo page
│   ├── login.html                 ← Login page
│   ├── signup.html                ← Registration page
│   ├── verify_otp.html            ← Email OTP verification
│   ├── create_password.html       ← Password creation page
│   ├── dashboard.html             ← Main farm dashboard
│   ├── crop_recommendation.html   ← Crop recommendation page
│   ├── irrigation_management.html ← Irrigation management page
│   ├── digital_twin.html          ← Digital twin dashboard
│   ├── weather_alerts.html        ← Weather and climate alerts
│   ├── crop_growth.html           ← Crop growth and harvest page
│   ├── farmer_qa.html             ← Farmer Q&A page
│   ├── notification.html          ← Alerts and notifications page
│   └── ...                        ← Other account and profile pages
│
└── static/
    ├── css/
    │   └── style.css              ← Application styles
    ├── images/                    ← Application images
    ├── profile_pictures/          ← Profile images
    └── uploads/                   ← Uploaded files
```

## Features

| Feature | Description |
|---|---|
| 🌱 Crop Recommendation | Recommends suitable crops using environmental inputs and the crop recommendation dataset with a Random Forest model. |
| 💧 Sensor Monitoring | Displays soil moisture, soil temperature, air temperature, humidity, and rainfall readings received through ThingSpeak. |
| 🚿 Irrigation Management | Provides irrigation decisions, watering method guidance, and fertilizer and pesticide application records. |
| 🌦️ Weather and Climate Alerts | Retrieves current weather and forecast information and provides climate-related alerts. |
| 🌾 Crop Growth and Harvest | Tracks crop growth using crop details, sowing date, and the crop growth and harvest dataset. |
| 📊 Digital Twin Dashboard | Creates a virtual representation of farm conditions using crop details, sensor readings, and weather information. |
| 💬 Farmer Q&A | Provides farming-related answers using the Google Gemini API and available farm information. |
| 🔔 Notifications | Displays alerts and notifications related to farm activities and application updates. |
| 🔐 User Authentication | Provides login, registration, email OTP verification, password creation, and password reset. |

## Input Parameters

| Input | Description |
|---|---|
| 🌱 Crop Name | Crop selected by the farmer for monitoring. |
| 📅 Sowing Date | Used for crop growth tracking and harvest guidance. |
| 📍 Farm Location | Used to retrieve weather information and forecasts. |
| 🌡️ Soil Temperature | Used for crop-related analysis. |
| 🌡️ Air Temperature | Used for crop recommendation and farm monitoring. |
| 💧 Soil Moisture | Used for crop recommendation and irrigation analysis. |
| ☁️ Humidity | Used for crop recommendation and climate monitoring. |
| 🌧️ Rainfall | Used for farm condition monitoring and irrigation analysis. |
| 🌾 Previous Crop History | Used where available as part of crop recommendation context. |

## Setup

### 1. Clone / Open in VS Code

```bash
git clone https://github.com/Ruchitha0095/digital_twin.git
cd digital_twin
```

### 2. Create Virtual Environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / Mac
source venv/bin/activate
```

### 3. Install Required Libraries

```bash
pip install flask pymysql requests pandas numpy scikit-learn markdown google-genai
```

Note: Install the required Python libraries before running the application.

### 4. Configure OpenWeather API

Open `weather.py` and configure your OpenWeather API key.

Get an API key at: https://openweathermap.org/api

### 5. Configure Google Gemini API

Open `farmer_qa.py` and configure your Google Gemini API key for the Farmer Q&A feature.

### 6. Configure MySQL Database

Create a MySQL database and configure the connection details in `db.py`.

The application requires the database tables used by the project. Create the required tables before running the application. The ZIP file does not contain a database export or SQL schema file.

### 7. Configure ThingSpeak

Open `sensor_data.py` and configure the ThingSpeak channel details and Read API key.

Ensure that the Arduino hardware sends sensor readings to the corresponding ThingSpeak channel fields.

### 8. Configure Email OTP

Configure the sender email address and Gmail App Password used by the OTP email function in `app.py`.

Use your own credentials and do not publish API keys, passwords, or other secrets in a public repository.

### 9. Run the Application

```bash
python app.py
```

Application runs at:

```text
http://127.0.0.1:5000
```

## Usage

1. Open the application in a web browser.
2. Register a new account or log in using an existing account.
3. During registration, verify the email using the OTP and create a password.
4. After login, the dashboard displays farm information and sensor readings.
5. Add or update the crop name and sowing date in the My Crop section.
6. Open the required module:
   - Crop Recommendation
   - Irrigation Management
   - Digital Twin
   - Weather and Climate Alerts
   - Crop Growth and Harvest
   - Farmer Q&A
   - Notifications
7. View crop recommendations, irrigation guidance, weather alerts, crop progress, and digital twin information.
8. Use Farmer Q&A to ask agriculture-related questions.

## System Workflow

1. The farmer registers or logs in to the application.
2. The farmer provides farm and crop details where required.
3. Soil moisture, soil temperature, air temperature, humidity, and rainfall sensors collect farm data.
4. Arduino UNO reads the sensor values and communicates through the ESP-12 / ESP8266 Wi-Fi module.
5. Sensor readings are uploaded to ThingSpeak.
6. The Flask application retrieves the latest available sensor readings from ThingSpeak.
7. Weather information and forecast data are retrieved using the OpenWeather API.
8. The application processes sensor readings, crop details, datasets, and weather information.
9. Crop recommendations and irrigation guidance are generated by the relevant modules.
10. The digital twin module creates a virtual representation of the farm.
11. Crop growth information, climate alerts, and notifications are displayed on the dashboard.
12. Farmer Q&A provides agriculture-related information using the Google Gemini API.

## Modules

| Module | Description |
|---|---|
| IoT Monitoring Module | Collects and displays soil moisture, soil temperature, air temperature, humidity, and rainfall data through ThingSpeak. |
| Crop Recommendation Module | Recommends suitable crops using environmental parameters and the crop recommendation model. |
| Digital Twin Module | Creates a virtual representation of farm conditions using crop, sensor, and weather information. |
| Irrigation Management Module | Provides irrigation decisions and watering method guidance, and maintains fertilizer and pesticide application records. |
| Weather and Climate Alerts Module | Retrieves weather forecasts and generates alerts for relevant weather conditions. |
| Crop Growth and Harvest Module | Estimates crop growth stages and provides harvest-related information using crop details and the dataset. |
| Farmer Q&A Module | Answers agriculture-related questions using Google Gemini and relevant farm context. |
| Notification Module | Displays application and farm-related notifications. |

## Irrigation Recommendations

The Irrigation Management module uses sensor readings, crop information, irrigation rules, and available weather information to provide irrigation guidance.

The module also includes watering method information and fertilizer and pesticide application records. The hardware setup includes a water pump for irrigation.

## Hardware Requirements

### Client Side

- Smartphone / Laptop / Computer
- Internet connection

### IoT Hardware

- Arduino UNO
- ESP-12 / ESP8266 Wi-Fi module
- Soil Moisture Sensor
- Soil Temperature Sensor (Thermistor)
- DHT11 Temperature and Humidity Sensor
- Rain Sensor
- LCD Display
- Relay Module
- Water Pump
- Connecting Wires
- Power Supply

### Server Side

- Intel Core i3 Processor or above
- 8 GB RAM
- 256 GB SSD
- Stable Internet Connection

## Software Requirements

- Python
- Flask
- HTML
- CSS
- JavaScript
- Jinja2
- MySQL
- PyMySQL
- Pandas
- NumPy
- Scikit-learn
- ThingSpeak
- OpenWeather API
- Google Gemini API
- Arduino IDE
- Visual Studio Code
- Google Chrome / Microsoft Edge / Mozilla Firefox

## Output Generated

- Real-Time Sensor Readings
- Crop Recommendations
- Irrigation Decision and Watering Method Guidance
- Fertilizer and Pesticide Application Records
- Weather Forecast Information
- Climate Alerts
- Crop Growth Stage and Harvest Information
- Digital Twin Dashboard
- Farmer Q&A Responses
- Notifications

## Applications

- Smart Farming
- Precision Agriculture
- Crop Monitoring
- Irrigation Management
- Sustainable Agriculture
- Weather-Based Farming
- Digital Farm Monitoring

## Advantages

- Provides real-time farm condition monitoring.
- Helps farmers make informed crop and irrigation decisions.
- Supports efficient water management and helps reduce water wastage.
- Combines sensor readings and weather information in one application.
- Supports crop growth tracking and harvest guidance.
- Provides centralized access to farm information.
- Supports sustainable agricultural practices.

## Future Enhancements

- Direct integration of hardware pump status with the software dashboard.
- Mobile application support.
- Advanced crop disease detection.
- Improved predictive analytics.
- Expanded sensor integration.
- Enhanced digital twin visualization.

## Conclusion

The Digital Twin Technology for Smart Agriculture system provides a smart farming solution by combining IoT sensors, crop recommendation, irrigation management, weather forecasting, and digital twin technology. The platform monitors farm conditions, provides crop and irrigation guidance, generates climate alerts, and supports crop growth and harvest decisions. It helps farmers make informed decisions and promotes efficient and sustainable farming practices.

## Team

- J Nitya – 3BR23CD032
- K V Ruchitha – 3BR23CD039
- Kalyani – 3BR23CD040
- Keerthi – 3BR23CD044

**Guide:** Mr. K Bharath Kumar · Dept. of CSE (Data Science)
