# Smart-Baby-Cot-Systen-Using-Arduino-Uno

Smart Baby Cot System (Arduino-Based) 


This project presents a Smart Baby Cot designed to automate and simplify baby care using Arduino. The system integrates multiple sensors and actuators to monitor and respond to a baby’s needs in real time.

The cot automatically swings when the baby cries, activates a fan when temperature rises, and alerts caregivers through a buzzer if moisture (urination) is detected. All environmental and status data (temperature, humidity, sound, moisture) are logged onto an SD card and displayed on an LCD screen for real-time monitoring.

⚙️ Features

Automatic cradle swing when the baby cries

Moisture detection and alert using a buzzer

Temperature and humidity control through a cooling fan

Real-time data display on LCD

Data logging to SD card for analysis

🧠 Components Used

Arduino UNO

DHT11 Temperature & Humidity Sensor

LW393 Sound Sensor

Raindrop Moisture Sensor (HW-103 module)

A4988 Motor Driver + Gearbox Motor

LCD Module (I2C)

SD Card Module

Fan, Buzzer, Power Supply (5V DC)

🔄 Workflow Overview

Sound Detection → Cradle swings for 10 seconds if crying is detected.

Moisture Detection → Triggers a buzzer alert when urination occurs.

Temperature Regulation → Fan activates when temperature exceeds 28°C.

Data Management → Sensor readings are stored in CSV format and displayed live on the LCD.

📊 Results

Cradle activates within 1 second of baby cry detection.

Accurate temperature and humidity readings with stable fan control.

Reliable data logging and quick alert response.

🚀 Future Enhancements

Integration with a mobile app for remote monitoring

Wireless communication via Wi-Fi or Bluetooth

Use of machine learning for predictive baby behavior analysis
