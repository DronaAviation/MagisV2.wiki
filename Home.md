# Welcome to MagisV2 Flight Controller API

MagisV2 is a comprehensive flight controller API designed for drone and UAV applications by Drona Aviation. This wiki provides complete documentation for all API components.

## Quick Start

📖 **[Introduction](Introduction)** - Complete overview of MagisV2 architecture and features

## API Documentation

### 🚁 Core System
- **[PlutoPilot.h](PlutoPilot)** - Main system interface and loop management
- **[API-Utils.h](API-Utils)** - System utilities and global variables
- **[Specifiers.h](Specifiers)** - Pin specification definitions

### ✈️ Flight Control
- **[FC-Control.h](FC-Control)** - Flight status, modes, and commands
- **[FC-Config.h](FC-Config)** - PID configuration and system settings
- **[FC-Data.h](FC-Data)** - Sensor data access and state estimation

### 📡 Sensors & Data
- **[BMS.h](BMS)** - Battery management system
- **[XRanging.h](XRanging)** - Laser ranging sensors
- **[Localisation.h](Localisation)** - Position tracking systems

### 📻 Communication
- **[RC-Interface.h](RC-Interface)** - Remote control interface
- **[RxConfig.h](RxConfig)** - Receiver configuration
- **[Serial-IO.h](Serial-IO)** - UART, I2C, and SPI protocols

### ⚙️ Hardware
- **[Motor.h](Motor)** - Motor control interface
- **[Peripherals.h](Peripherals)** - GPIO, ADC, and PWM control
- **[Status-LED.h](Status-LED)** - Status LED control
- **[RGB-LED.h](RGB-LED)** - Addressable WS2812B RGB LED strip control

### 🛠️ Utilities
- **[Debugging.h](Debugging)** - Debug output and OLED display
- **[Oled.h](Oled)** - OLED display control and rendering
- **[Scheduler-Timer.h](Scheduler-Timer)** - Timing and task scheduling

---

**Get Started:** Begin with the [Introduction](Introduction) to understand the MagisV2 architecture, then explore individual API components based on your needs.