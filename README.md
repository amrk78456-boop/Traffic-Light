# 🚦 Arduino Traffic Light Simulation

An embedded systems project designed to simulate a standard **Traffic Light Control System** using an **Arduino Uno**. The project demonstrates sequential state control, accurate timing logic, and interfacing multiple outputs with a microcontroller.

## ⚙️ How It Works
The system continuously cycles through the standard traffic light sequence using custom delays for realistic timing:
1. **Red Light:** Vehicles stop (lasts for 5 seconds).
2. **Yellow Light:** Vehicles prepare to change state (lasts for 2 seconds).
3. **Green Light:** Vehicles move (lasts for 5 seconds).

## 🛠️ Components Used
* **Microcontroller:** Arduino Uno Board (ATmega328P)
* **Outputs:**
  * 1x Red LED (Stop)
  * 1x Yellow LED (Warning)
  * 1x Green LED (Go)
* **Current-Limiting Resistors:** 3x 330Ω Resistors (one for each LED)
* **Ground (GND) Connection**

## 📂 Repository Contents
* `traffic_light.ino`: The Arduino C++ source code containing the sequential logic.
* `New Project.pdsprj`: The Proteus schematic showing the physical routing and LEDs.
* `traffic_light.ino.hex`: The compiled binary file used by Proteus for live simulation.

## 💻 Microcontroller Schematic & Pins
* **Red LED:** Connected to digital pin `12` via a 330Ω resistor.
* **Yellow LED:** Connected to digital pin `11` via a 330Ω resistor.
* **Green LED:** Connected to digital pin `10` via a 330Ω resistor.
* **Cathodes:** All LED short legs share a common connection to the Arduino's `GND` pin.
