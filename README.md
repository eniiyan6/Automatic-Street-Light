# Automatic Street Light (Without Microcontroller)

![License](https://img.shields.io/badge/License-MIT-yellow)

A smart, energy-saving automatic street light system built using pure electronics—**no Arduino or microcontroller required**. The system detects approaching motion/vehicles and turns on street lights automatically to save power.

## Preview

### Physical Model
![Automatic Street Light Physical Model](<IMG_20260907_160208208.jpg>)

### Circuit Prototype (Tinkercad)
![Circuit Diagram](<automatic motion detect light.png>)

## Features

- **No microcontroller needed:** Runs entirely on simple hardware/analog sensor logic.
- **Energy efficient:** Lights only turn on when motion or an object is detected.
- **Low-cost & beginner-friendly:** Easy to build using commonly available sensors and a 9V battery.
- **Scalable:** Demonstrated as both a single-light prototype (Tinkercad) and a 3-lamp road model.

## Components Used

### Tinkercad Prototype (Single Light)
- 1 × 9V Battery with clip
- 1 × 5V Voltage Regulator (7805)
- 1 × PIR Motion Sensor
- 1 × LDR (Light Dependent Resistor)
- 1 × LED
- Connecting wires

### Physical Model (3-Lamp Road)
- 3 × IR Proximity Sensor modules
- 3 × LEDs
- Cardboard road base & paper lampposts
- Power supply & connecting wires

## How It Works

1. **Power Regulation:** A 9V battery powers the circuit, and a **5V voltage regulator (7805)** steps the voltage down safely for the sensor.
2. **Motion / Object Detection:**
   - In the **Tinkercad prototype**, the PIR motion sensor detects movement and drives the LED through the LDR.
   - In the **physical model**, three IR proximity sensors placed along the road detect approaching vehicles/objects and trigger their corresponding streetlights.
3. **Power Savings:** When no object is detected, the lights stay off, reducing unnecessary energy consumption.

## Recommended Circuit Improvements (For Real Hardware)

If you are building the Tinkercad PIR + LDR design on a breadboard:
- **Add a current-limiting resistor:** Place a **220 Ω – 330 Ω** resistor in series with the LED to prevent it from burning out.
- **Invert the LDR logic:** An LDR has *low* resistance in bright light and *high* resistance in darkness. To make the light turn on *only at night*, pair the LDR with a fixed resistor (voltage divider) and an NPN transistor (such as BC547 or 2N2222).

## Repository Files

- `README.md` — Project documentation
- `project 1.jpg` — Physical 3-lamp road model photo
- `automatic motion detect light.png` — Tinkercad circuit diagram
- `LICENSE` — MIT License

## License

This project is licensed under the [MIT License](LICENSE).
