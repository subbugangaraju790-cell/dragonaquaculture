# 🐉 DRAGON AQUACULTURE
## IoT-Based Smart Aquaculture Monitoring System with Automatic Aerator ON/OFF

**Tagline:** Smart Water. Healthy Fish. Better Farming.

## 1. Project Overview

DRAGON AQUACULTURE is an IoT-based water quality monitoring system designed for aquaculture and fish farming.

It monitors water quality using sensors and sends readings to the ThingSpeak cloud platform through an ESP32.

The system automatically controls an aerator based on dissolved oxygen (DO) readings.

## 2. Hardware Components

| S.No. | Component | Quantity | Purpose |
|---|---|---:|---|
| 1 | ESP32 DevKit | 1 | Main controller |
| 2 | Dissolved Oxygen Sensor | 1 | Measures oxygen in water |
| 3 | pH Sensor Module | 1 | Measures water pH |
| 4 | DS18B20 Temperature Sensor | 1 | Measures water temperature |
| 5 | Turbidity Sensor | 1 | Measures water clarity |
| 6 | OLED Display 0.96 inch | 1 | Displays sensor readings |
| 7 | Relay Module | 1 | Controls aerator |
| 8 | Aerator / Air Pump | 1 | Supplies oxygen to water |
| 9 | Buzzer | 1 | Provides warning alerts |
| 10 | 4.7kΩ Resistor | 1 | DS18B20 pull-up resistor |
| 11 | Jumper Wires | As needed | Circuit connections |
| 12 | Breadboard / PCB | 1 | Circuit assembly |
| 13 | Power Supply | 1 | Powers the system |

## 3. ESP32 Pin Connections

| Component | ESP32 Pin |
|---|---|
| DO Sensor Analog Output | GPIO 34 |
| pH Sensor Analog Output | GPIO 35 |
| Turbidity Analog Output | GPIO 32 |
| DS18B20 Data | GPIO 4 |
| OLED SDA | GPIO 21 |
| OLED SCL | GPIO 22 |
| Relay IN | GPIO 26 |
| Buzzer Positive | GPIO 27 |

**Important:** Connect DS18B20 data to 3.3V through a 4.7kΩ pull-up resistor. Connect all compatible low-voltage circuit grounds together.

Check each sensor module's operating voltage and output range. ESP32 GPIO pins are not 5V tolerant. Use suitable voltage conditioning if an analog output can exceed 3.3V.

## 4. Software Requirements

- Arduino IDE
- ESP32 Board Package
- ThingSpeak IoT Platform
- HTML
- CSS
- JavaScript
- Chart.js
- VS Code
- Live Server Extension

## 5. ThingSpeak Configuration

| Field | Sensor Data | Unit |
|---|---|---|
| Field 1 | Dissolved Oxygen | mg/L |
| Field 2 | pH | pH |
| Field 3 | Temperature | °C |
| Field 4 | Turbidity | NTU |
| Field 5 | Aerator Status | 1 = ON, 0 = OFF |

The web dashboard reads the sensor values from ThingSpeak and displays live charts and alerts.

## 6. Automatic Aerator Operation

Example control logic:

- DO below 4 mg/L: Aerator ON.
- DO above 5 mg/L: Aerator OFF.
- DO between 4 and 5 mg/L: Maintain previous state.

These are demonstration thresholds. Final values must be selected according to the cultured species, water conditions and calibrated DO sensor.

## 7. System Working

1. Sensors collect water quality readings.
2. ESP32 reads the sensor values.
3. ESP32 processes the readings.
4. The aerator is controlled according to DO levels.
5. Sensor information is uploaded to ThingSpeak.
6. The web dashboard displays live readings.
7. Alerts indicate low oxygen or missing sensor data.

## 8. Safety Precautions

- Calibrate DO and pH sensors before actual use.
- Use a suitable isolated relay or contactor for the aerator.
- Never connect mains voltage directly to ESP32.
- Keep electrical connections protected from water.
- Use a properly rated power supply.
- Verify relay active-LOW or active-HIGH operation.

## 9. Project Advantages

- Real-time water quality monitoring.
- Automatic aerator control.
- IoT cloud connectivity.
- Remote dashboard monitoring.
- Reduced need for continuous manual checking.
- Early warning of water quality problems.

## 10. Future Scope

- Mobile application integration.
- SMS and WhatsApp alerts.
- AI-based water quality prediction.
- Multiple pond monitoring.
- Automatic feeding system.
- Solar-powered operation.

## 11. Project Identity

**Project Name:** DRAGON AQUACULTURE  
**Category:** AgriTech / IoT / Smart Farming  
**Controller:** ESP32  
**Cloud Platform:** ThingSpeak  
**Dashboard:** HTML, CSS, JavaScript  
**Application:** Aquaculture and Fish Farming

---

**DRAGON AQUACULTURE**  
*Smart Water. Healthy Fish. Better Farming.*
