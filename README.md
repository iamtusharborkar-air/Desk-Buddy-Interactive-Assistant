# ESP32-C3 Interactive Desk Buddy

An interactive, compact desktop companion assistant that tracks environmental data and states, displaying real-time metrics alongside a dynamic digital expression system. Built with efficiency in mind using the low-profile ESP32-C3 architecture.

## 🛠️ Hardware Components
* **Microcontroller:** ESP32-C3 Super Mini
* **Display:** 0.96" I2C OLED Display (SSD1306)
* **Real-Time Clock:** DS3231 RTC Module (for persistent, high-accuracy timekeeping)
* **Sensor:** BMP280 Barometric Pressure & Temperature Sensor

## 💻 Technical Features
* **I2C Bus Multiplexing:** Multiple sensor modules communicating simultaneously over a shared I2C data line.
* **Dynamic Expression System:** A state machine built in C++ to render custom facial emotions on the OLED screen based on system states or timers.
* **Environmental Data Logging:** Real-time altitude, pressure, and temperature calculation from raw sensor data.

## 📁 Repository Structure
* `/Desk_Buddy_Main.ino` -> Core application code managing the display loop, time fetching, and sensor polling.
