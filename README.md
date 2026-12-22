Smart Sewer Gas Monitoring and Alert System

📌 Project Overview

The Smart Sewer Gas Monitoring and Alert System is an Arduino-based mini project designed to monitor gas levels in sewer environments and provide instant alerts when the detected gas value exceeds a predefined threshold.

The system uses a gas sensor to measure the surrounding air quality and displays the readings on an LCD screen. Based on the sensor readings, LED indicators provide a visual warning to identify normal and potentially hazardous conditions.

This project aims to support safer sewer monitoring by providing a simple, real-time gas detection and alert mechanism.

🎯 Objectives

- Monitor gas levels in sewer environments.
- Display real-time sensor readings on an LCD.
- Identify potentially unsafe gas levels using a predefined threshold.
- Provide visual alerts through LED indicators.
- Demonstrate a low-cost and simple gas monitoring system.

🛠️ Components Required

Component| Quantity
Arduino Uno| 1
Gas Sensor| 1
16×2 I2C LCD Display| 1
Red LED| 1
Green LED| 1
Resistors| As required
Jumper Wires| As required
Breadboard| 1
USB Cable / Power Supply| 1

⚙️ Technology Used

- Microcontroller: Arduino Uno
- Programming Language: Embedded C / Arduino C++
- Communication Protocol: I2C
- Display: 16×2 LCD with I2C module
- Sensor Interface: Analog Input

🔌 Pin Connections

Component| Arduino Pin
Gas Sensor Output| A0
Red LED| Digital Pin 9
Green LED| Digital Pin 12
LCD SDA| A4
LCD SCL| A5
LCD VCC| 5V
LCD GND| GND

🔄 Working Principle

1. The gas sensor continuously measures the surrounding air and generates an analog output.
2. Arduino reads the sensor value through analog pin A0.
3. The measured value is displayed on the 16×2 LCD.
4. The Arduino compares the sensor reading with a predefined threshold value of 400.
5. If the reading is 400 or above:
   - Red LED turns ON.
   - Green LED turns OFF.
   - LCD displays GAS ALERT!
6. If the reading is below 400:
   - Green LED turns ON.
   - Red LED turns OFF.
   - LCD displays STATUS: NORMAL.

The monitoring process repeats every 500 milliseconds.

🚦 Alert Indications

Condition| Red LED| Green LED| LCD Display
Normal| OFF| ON| STATUS: NORMAL
Gas Alert| ON| OFF| GAS ALERT!

💻 Demonstration Mode

The program includes a demonstration mode that allows testing without relying on actual sensor readings.

#define DEMO_MODE 0

- "DEMO_MODE = 0" – Uses actual gas sensor readings.
- "DEMO_MODE = 1" – Uses a simulated sensor value.

The simulated value can be modified using:

int demoAirValue = 300;

This feature helps demonstrate both normal and alert conditions during project presentations.

📊 Expected Outcomes

- Continuous monitoring of gas sensor readings.
- Real-time display of air quality values.
- Automatic identification of readings above the configured threshold.
- Immediate visual alerts through red and green LEDs.
- A simple monitoring mechanism that can support sewer safety awareness.

🚀 Future Enhancements

- Integrate a buzzer for audio alerts.
- Add GSM or Wi-Fi connectivity for remote notifications.
- Develop an IoT dashboard to monitor gas readings remotely.
- Store sensor readings for historical analysis.
- Include multiple gas sensors to monitor different gases.
- Add battery backup for uninterrupted operation.

⚠️ Safety Note

This project is an educational prototype. The sensor reading and threshold are dependent on the selected sensor and its calibration. The system is not a certified gas detector and must not be used as the sole safety mechanism for actual sewer entry or hazardous environments.

👩‍💻 Project Team

KPR Institute of Engineering and Technology
Department of Computer Science and Engineering

- Harshitha Sri I J – Team Leader
- Shubiksha M.
- Dharshana S.
- Kanisga P
- Preetika S I.

Project Supervisor: Dr. P. Arokkia Saibe

📄 Project Type

Mini Project – December 2026

---

⭐ Developed as an academic mini project to demonstrate sensor-based monitoring and alert systems using Arduino.
