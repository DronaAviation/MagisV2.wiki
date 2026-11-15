# Welcome to MagisV2 Flight Controller API

MagisV2 is the flight controller firmware of the Pluto drones by Drona Aviation. Its API lets you write your own flight
behaviour in one file, `PlutoPilot.cpp`. This wiki documents every user-facing API header.

**This wiki describes API 1.8.10 / FW 3.15.12.** Each page ends with the version it was checked against.

## Quick Start

📖 **[Introduction](Introduction)** - an overview of the firmware blocks and the five `PlutoPilot.cpp` hooks

📖 **[PlutoPilot.h](PlutoPilot)** - when each hook runs and what to put in it; read it before writing code

## API Documentation

### 🚁 Core System
- **[PlutoPilot.h](PlutoPilot)** - the five hooks of `PlutoPilot.cpp` and the headers they include

### ✈️ Flight Control
- **[FC-Control.h](FC-Control)** - flight status, flight modes, arm / take-off / land / flip commands, head-free
- **[FC-Config.h](FC-Config)** - PID values, the user loop period, desired angles, rates and altitude, failsafes
- **[FC-Data.h](FC-Data)** - raw sensor values and the estimated angle, rate, position and velocity

### 📡 Sensors & Data
- **[BMS.h](BMS)** - battery voltage, current, capacity and fuel gauge
- **[XRanging.h](XRanging)** - VL53L0X laser distance sensors and laser altitude
- **[X1Ranging.h](X1Ranging)** - VL53L1X laser distance sensors and laser altitude
- **[Localisation.h](Localisation)** - external position systems ( experimental, not working in FW 3.15 )

### 📻 Communication
- **[RC-Interface.h](RC-Interface)** - reading the sticks and overriding them from code
- **[RxConfig.h](RxConfig)** - receiver type and channel map
- **[Serial-IO.h](Serial-IO)** - UART, I2C and SPI

### ⚙️ Hardware
- **[Motor.h](Motor)** - the two extra brushed-motor outputs M1 and M2, and the flight-motor outputs for projects that do not fly
- **[Peripherals.h](Peripherals)** - the expansion pins: GPIO, ADC, PWM and servo
- **[Status-LED.h](Status-LED)** - the three onboard LEDs and the firmware status pattern
- **[RGB-LED.h](RGB-LED)** - an addressable WS2812B LED strip

### 🛠️ Utilities
- **[Debugging.h](Debugging)** - printing to the PlutoMonitor window of the app
- **[Oled.h](Oled)** - drawing on an I2C OLED display
- **[Scheduler-Timer.h](Scheduler-Timer)** - the clock, intervals and scheduled tasks

---

**Get Started:** begin with the [Introduction](Introduction), then [PlutoPilot.h](PlutoPilot), then the pages you
need.
