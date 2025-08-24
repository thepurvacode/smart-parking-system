Project: Smart Parking System

Author: PURVA BHATI

🔧 Components:

ESP32 Dev Kit

IR Proximity Sensors (2)

LCD (I2C)

2x LEDs (Green, Red)

2x 220-ohm resistors

Breadboard and Jumper wires

📖 Description:

This project monitors the availability of parking slots using IR sensors. It indicates the slot status using LEDs and displays real-time parking information on an LCD screen.

💡 Features:

Real-time detection of available or occupied parking slots

Green LED for available, Red LED for occupied

LCD display shows slot availability

Future scalability for web dashboard via Wi-Fi

🔌 Circuit Summary:

IR Sensor 1:

VCC → 3.3V

GND → GND

OUT → GPIO12

IR Sensor 2:

VCC → 3.3V

GND → GND

OUT → GPIO13

Green LED → 220Ω Resistor → GPIO25

Red LED → 220Ω Resistor → GPIO26

LCD (I2C):

SDA → GPIO21

SCL → GPIO22

VCC → 5V

GND → GND

📷 Simulation Platform:

Wokwi IoT Simulator