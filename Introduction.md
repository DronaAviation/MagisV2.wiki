# MagisV2 API Documentation

**API 1.8.10 / FW 3.15.12.**

## Overview

MagisV2 is a comprehensive flight controller API designed for drone and UAV applications. Built by Drona Aviation, this API provides a complete software framework for controlling autonomous flight systems, managing sensors, handling communication protocols, and interfacing with various hardware peripherals.

## Architecture

The MagisV2 flight controller is built around primary blocks responsible for reading sensor data, calculating the drone's state, receiving user input, and controlling the motors. The system architecture ensures real-time performance and modular design for easy integration.

#### Diagram
<img src="images/magisv2-architecture.png" alt="MagisV2 API Architecture" style="max-width: 100%; height: auto;">

### Primary Flight Control Blocks

#### 1. FC-Data (Flight Control Data)
Responsible for obtaining and processing the drone's current state through a complete sensor fusion pipeline:

- **Sensors**: Raw, noisy data from hardware sensors
  - Accelerometer (X, Y, Z, Net_Acc)
  - Gyroscope (X, Y, Z) 
  - Magnetometer (X, Y, Z)
  - Barometer (Pressure, Temperature)

- **Filters**: Processing stage using filtering algorithms (Complementary Filter) to remove noise

- **Estimate**: Filtered and stable state variables
  - Angle (Roll, Pitch, Yaw)
  - Rate (X, Y, Z)
  - Position (X, Y, Z): altitude on Z; X and Y read 0 in FW 3.15 ( they need UWB )
  - Velocity (X, Y, Z): as Position

#### 2. FC-Config (Flight Control Configuration)
Holds key parameters and target values for the control system:

- **User Loop Period**: how often `plutoLoop ( )` runs ( 100 ms by default )
- **Altitude PID**: holds the height ( there is no X / Y position control in FW 3.15 )
- **Rotational PIDs**: Control rotational movement with Desired Angle and Desired Rate
- **Failsafe Configuration**: Safety mechanisms and thresholds

#### 3. FC-Control (Flight Control)
Manages user commands and high-level flight logic:

- **Commands**: ARM/DISARM, Takeoff/Land/Flip operations
- **Flight Status**: Current operational state (Landed, Flying, Armed)
- **FC-Interface**: Processes user input (RC-Data/APP) into RC-Commands
- **Rx-Config**: Communication receiver configuration (ESP, ELRS/CRSF, PPM, CAM, Channel Config)
- **Flight Modes**: Angle Mode, Rate Mode, Altitude Hold, etc.
- **HeadFree Mode**: Reference orientation storage

#### 4. Motors
Translates control outputs into motor power signals:

- **Flight motors**: the four propeller motors, driven by the firmware from the PID output
- **Extra motors (M1-M2)**: two brushed-motor outputs with a direction pin, for a payload, set up with `Motor_Init ( )`

### Supporting and Peripheral Blocks

#### 5. BMS (Battery Management System)
Real-time battery health and usage monitoring:

- Voltage and Current readings
- mAh Consumed & Remaining tracking
- Battery Capacity (rated) and Estimated Capacity

#### 6. Peripherals and Serial Communication
Low-level hardware interfaces:

- **Peripherals**: ADC, GPIO, PWM interfaces
- **Serial**: I2C, SPI, UART communication protocols

#### 7. Add-Ons
External features and expansion modules:

- **OLED**: Display screen interface
- **RGB LED**: Addressable WS2812B LED strip (status indicator and animations)
- **XRanging / X1Ranging**: VL53L0X / VL53L1X laser distance sensors, and laser altitude
- **Localisation**: Position tracking systems (UWB, WHYCON, VICON); experimental, not working in FW 3.15

#### 8. Debugging
Monitoring and logging utilities:

- **Monitor print**: text and numbers in the PlutoMonitor window of the app ( [Debugging.h](Debugging) )
- **OLED Display**: your own drawing or the firmware status screen ( [Oled.h](Oled) )
- **Black Box**: not built into FW 3.15

## Key Features

- **Real-time Performance**: a configurable `plutoLoop ( )` period, 3.5 to 2000 ms
- **Multi-mode Flight Control**: Manual, stabilized, and autonomous modes
- **Advanced Sensor Fusion**: Noise filtering and state estimation
- **Comprehensive Safety**: Failsafe systems and health monitoring
- **Modular Design**: Clean API separation for easy integration
- **Hardware Abstraction**: Unified peripheral access

## Getting Started

### Basic Usage Pattern

All user code lives in `PlutoPilot.cpp` and hooks into these lifecycle functions:

```cpp
#include "PlutoPilot.h"

// Selects the receiver. Runs at start-up and again each time the settings are re-read ( for example a save
// from the app ), so put only receiver settings here.
void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

// Runs once at power-up: set up pins, sensors and displays.
void plutoInit ( void ) {
}

// Runs when Developer Mode is switched on, and again after every RC link stall.
void onLoopStart ( void ) {
}

// Runs every user loop period ( 100 ms by default ) while Developer Mode is on.
void plutoLoop ( void ) {
}

// Runs when Developer Mode is switched off, and at every RC link stall.
void onLoopFinish ( void ) {
}
```

Which code belongs in which hook, and why, is on the [PlutoPilot.h](PlutoPilot) page.

### Development Workflow

1. **Configuration**: Set up receiver modes, flight parameters, and hardware interfaces
2. **Initialization**: Initialize required sensors, communication interfaces, and peripherals  
3. **Control Loop**: Implement your flight control logic in the main loop
4. **Monitoring**: Use debugging tools to monitor system performance and sensor data

## API Documentation

The MagisV2 API documentation is organized by header file:

### Core System
- **[PlutoPilot.h](PlutoPilot)**: the five hooks of `PlutoPilot.cpp` and the headers they include

### Flight Control
- **[FC-Control.h](FC-Control)**: flight status, modes and commands
- **[FC-Config.h](FC-Config)**: PID values, loop period, desired angles, rates and altitude, failsafes
- **[FC-Data.h](FC-Data)**: sensor data and state estimation

### Sensors & Data
- **[BMS.h](BMS)**: battery management system
- **[XRanging.h](XRanging)**: VL53L0X laser distance sensors
- **[X1Ranging.h](X1Ranging)**: VL53L1X laser distance sensors
- **[Localisation.h](Localisation)**: position tracking systems ( experimental )

### Communication
- **[RC-Interface.h](RC-Interface)**: remote control interface
- **[RxConfig.h](RxConfig)**: receiver configuration
- **[Serial-IO.h](Serial-IO)**: UART, I2C and SPI

### Hardware Peripherals
- **[Motor.h](Motor)**: the extra motors M1 and M2, and the flight-motor outputs for projects that do not fly
- **[Peripherals.h](Peripherals)**: GPIO, ADC, PWM and servo
- **[Status-LED.h](Status-LED)**: the onboard LEDs
- **[RGB-LED.h](RGB-LED)**: addressable WS2812B RGB LED strip

### Utilities & Debugging
- **[Debugging.h](Debugging)**: printing to the app
- **[Oled.h](Oled)**: OLED display
- **[Scheduler-Timer.h](Scheduler-Timer)**: timing and task scheduling

## Safety Considerations

- Always test in a safe environment before deploying on actual aircraft
- Implement proper failsafe mechanisms for critical operations
- Monitor battery levels and system health continuously
- Follow proper arming/disarming procedures
- Ensure proper calibration of sensors before flight

## License

MagisV2 is released under the GNU General Public License v3.0 or later. See the license headers in individual files for complete terms.
