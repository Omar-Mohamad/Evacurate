# Evacurate — Smart Emergency Exit System

An Arduino-based intelligent emergency evacuation prototype designed for a two-room building model with two automated exit doors. Using infrared flame sensors and MQ-2 gas/smoke sensors in each room, **Evacurate** detects fire or combustible gas hazards in real time, automatically opens both exit doors via servo motors, switches visual status LEDs from green to red, sounds differentiated audible alerts, and displays live room-by-room diagnostics on a 16×2 I2C LCD.

> **Disclaimer:** This project is an educational hardware prototype developed for a Physics & Electronics course and is not a certified life-safety appliance.

---

## Live Simulation & Links

* **Tinkercad Interactive Simulation:** [Smart Emergency Exit Simulation](https://www.tinkercad.com/things/24eXI0Nyjd1-smart-emergency-exit-simulation?sharecode=QobTnE11ZpvVHIsty8xoRQfNblRxFRsoLzp6GKO8SU0)
* **GitHub Repository:** `https://github.com/Omar-Mohamad/Evacurate.git`

---

## Key Features

* **Dual-Hazard Room Monitoring:** Independent flame (`D0` digital) and gas/smoke (`AO` analog) sensing for **Room 1** and **Room 2**.
* **Fail-Safe Door Actuation:** Both exit doors (**Door A** and **Door B**) automatically open to `90°` during sensor warm-up and any active alarm so occupants are never locked in.
* **Noise & Glitch Filtering:** Non-blocking `200 ms` polling loop with multi-sample software debouncing (`2` consecutive `HIGH` samples for flame; `3` consecutive samples `> 400` ADC threshold for gas).
* **Alarm Priority & Differentiated Audio:** Fire hazards override gas hazards (`FIRE > GAS > SAFE`), triggering distinct audible buzzer patterns (`200 ms` fast pulse for fire vs. `400 ms ON / 600 ms OFF` pulse for gas).
* **Non-Volatile EEPROM Persistence:** Active alarm states are stored in EEPROM (addresses `0–2`, signature `0xA5`) so latched emergencies survive unexpected power loss and reboot straight into an active evacuation state.
* **Safety-Gated Manual Reset:** Clearing an alarm requires holding the tactile Reset button (`A3`) for **1 full second** *after* all flame and gas readings have returned to safe levels for at least 1 second.
* **Real-Time LCD & Serial Telemetry:** Displays system state (`SYSTEM STATUS`, `SENSORS WARMING`, `FIRE - EVACUATE`, `GAS - EVACUATE`) and per-room status (`R1:SAFE/GAS/FIRE`, `R2:SAFE/GAS/FIRE`) on a 16×2 I2C LCD and at `9600` baud over Serial.

---

## Hardware Bill of Materials

| # | Component | Qty | Notes |
| :-: | :--- | :-: | :--- |
| 1 | **Arduino Uno R3** (ATmega328P) + USB Cable | 1 | Powered via Type-A/B USB |
| 2 | **MQ-2 Gas / Smoke Sensor Module** | 2 | Analog output (`AO`), powered by external `5V/2A` rail |
| 3 | **IR Flame Sensor Module** | 2 | Digital output (`D0`: `HIGH` = Fire, `LOW` = Clear), powered by Arduino `5V` |
| 4 | **SG90 Micro Servo Motor (9g)** | 2 | Exit Door A & Exit Door B actuators, powered by external `5V/2A` rail |
| 5 | **16×2 LCD Display with I2C Backpack** | 1 | I2C address `0x27` |
| 6 | **5V Active Buzzer** | 1 | Audible alarm output |
| 7 | **BC547 NPN Transistor + 1 kΩ Resistor** | 1 each | Low-side switching driver for the active buzzer |
| 8 | **5 mm LEDs (2 Green, 2 Red)** | 4 | Room/corridor visual status indicators |
| 9 | **330 Ω Resistors** | 4 | Individual current-limiting resistors (1 per LED) |
| 10 | **Tactile Push Button** | 1 | Manual alarm reset (`INPUT_PULLUP`) |
| 11 | **External 5V / 2A DC Power Supply + DC Jack** | 1 each | Dedicated power rail for servos and MQ-2 heaters |
| 12 | **830-Point Breadboard & Jumper Wires** | 1 set | Solderless prototyping with shared common `GND` |

---

## Pin Mapping & Power Architecture

### Arduino Uno R3 Pinout

| Subsystem | Component | Arduino Pin | Signal / Notes |
| :--- | :--- | :---: | :--- |
| **Gas Sensing** | Room 1 MQ-2 (`AO`) | `A0` | Analog input (`0–1023`, threshold `> 400`) |
| **Gas Sensing** | Room 2 MQ-2 (`AO`) | `A1` | Analog input (`0–1023`, threshold `> 400`) |
| **Flame Sensing** | Room 1 IR Flame (`D0`) | `D2` | Digital input (`HIGH` = Fire, `LOW` = Clear) |
| **Flame Sensing** | Room 2 IR Flame (`D0`) | `D3` | Digital input (`HIGH` = Fire, `LOW` = Clear) |
| **Visual Alerts** | 2× Green Status LEDs | `D5` | Digital output (each LED through its own `330 Ω` resistor) |
| **Visual Alerts** | 2× Red Alert LEDs | `D6` | Digital output (each LED through its own `330 Ω` resistor) |
| **Audible Alert** | Active Buzzer Driver | `D8` | `D8` → `1 kΩ` → BC547 Base; Emitter → `GND`; Collector → Buzzer(`-`) |
| **Door Actuation** | Exit Door A Servo | `D9` | PWM (`0°` = Closed, `90°` = Open) |
| **Door Actuation** | Exit Door B Servo | `D10` | PWM (`0°` = Closed, `90°` = Open) |
| **User Control** | Reset Push Button | `A3` | `INPUT_PULLUP` connected between `A3` and `GND` (`1s` hold) |
| **Display** | 16×2 I2C LCD (`0x27`) | `A4` / `A5` | `A4` = `SDA`, `A5` = `SCL` |

### Dual-Rail Power Distribution
* **Arduino USB 5V Rail:** Powers the Arduino Uno board, 2× IR flame sensors, 16×2 I2C LCD, 4× status LEDs, and the active buzzer (`+`).
* **External 5V / 2A DC Supply:** Powers the 2× SG90 servo motors and 2× MQ-2 sensor heaters to prevent voltage brownouts on the microcontroller.
* **Common Ground:** The `GND` of the external `5V/2A` supply and the Arduino Uno `GND` **must** be tied together on the breadboard.

---

## Repository Structure

```text
Evacurate/
├── Evacurate.ino    # Main two-room Arduino firmware
└── README.md        # Project documentation, wiring guide, and setup instructions
```

---

## Setup & Usage Instructions

1. **Install Required Arduino Libraries:**
   Open the Arduino IDE and install **`LiquidCrystal_I2C`** via **Sketch → Include Library → Manage Libraries** (`Wire.h`, `Servo.h`, and `EEPROM.h` are built into the standard Arduino AVR core).
2. **Wire the Circuit:**
   Connect all sensors, LEDs, the BC547 buzzer driver, servos, I2C LCD, and Reset button according to the pin table above. Verify common `GND` between the Arduino and the external `5V/2A` supply before powering on.
3. **Upload Firmware:**
   Open `Evacurate.ino`, select **Board: Arduino Uno** and your active **COM Port**, and click **Upload**.
4. **Startup Warm-Up (`30 Seconds`):**
   Power on both the external `5V/2A` adapter and USB connection. During the initial 30-second MQ-2 stabilization window, the LCD displays `SENSORS WARMING`, Red LEDs stay lit, and both exit doors remain open. Once complete, the doors close (`0°`), Green LEDs illuminate, and the LCD shows `SYSTEM STATUS / R1:SAFE R2:SAFE`.
5. **Resetting After an Alarm:**
   Remove the flame or gas source, wait at least 1 second for sensor readings to stabilize below thresholds, and hold the Reset button (`A3`) for **1 second** until the system returns to `SAFE`.

---

## Team Contributions (Group G14)

| Member | Student ID | Role & Contributions |
| :--- | :---: | :--- |
| **Omar Mohamed Abdelkader Mohamed Mostafa** *(Leader)* | `26030268` | Physical maquette design and construction, door fabrication, component mounting, and team coordination |
| **Omar Mohamed Abdelhakeem Wahba Neama** | `26030004` | Tinkercad simulation, `Evacurate.ino` firmware development, BC547 driver & power rail design, and full hardware wiring |
| **Mazen Abd El Moaty Ibrahim Mohamed Mahmoud** | `26030149` | Architectural maquette assembly, door hinge mechanics, and wire routing |
| **Kareem Sameh Ahmed** | `26030139` | End-to-end functional testing, sensor threshold validation, and scenario verification |