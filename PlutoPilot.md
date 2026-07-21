# PlutoPilot.h

The main entry point for user code. `PlutoPilot.h` is the single umbrella header
you include in `PlutoPilot.cpp`; it pulls in every MagisV2 API, and declares the
five lifecycle hooks the firmware calls into.

```cpp
#include "PlutoPilot.h"
```

## Lifecycle Hooks

You implement these five functions; the firmware calls them.

| Hook | When it runs |
|------|--------------|
| `plutoRxConfig()` | Once at startup, to select the receiver and map channels. |
| `plutoInit()` | Once at power-up, for hardware initialization. |
| `onLoopStart()` | Once when Developer Mode is activated (dev button pressed). |
| `plutoLoop()` | Repeatedly while Developer Mode is active. |
| `onLoopFinish()` | Once when Developer Mode is deactivated (after the loop exits). |

Flow: pressing the dev button in the Pluto app runs `onLoopStart()` once, then
`plutoLoop()` repeatedly; pressing it again exits the loop and runs
`onLoopFinish()` once.

### `void plutoRxConfig(void)`
Selects the receiver type and configures channel assignments. See **[RxConfig.h](RxConfig)**.

```cpp
void plutoRxConfig ( void ) {
    Receiver_Mode ( Rx_ESP );
    Receiver_Config_Arm ( Rx_AUX1, 1700, 2000 );
}
```

### `void plutoInit(void)`
Runs once at power-up. Initialize hardware and peripherals here.

```cpp
void plutoInit ( void ) {
    Oled_Init();
    XRanging.init();
}
```

### `void onLoopStart(void)`
Runs once when Developer Mode is activated. Do one-time setup before the loop
here (take ownership of peripherals, enable features, register tasks).

```cpp
void onLoopStart ( void ) {
    Oled_Mode ( User );
    Failsafe_enable ( LOW_BATTERY );
}
```

### `void plutoLoop(void)`
Runs repeatedly while Developer Mode is active. Put your per-loop reads, control
logic, and display updates here.

```cpp
void plutoLoop ( void ) {
    int16_t altitude = Estimate_Get ( Position, Z );
    Oled_Number ( 0, 0, altitude );
    Oled_Update();
}
```

### `void onLoopFinish(void)`
Runs once when Developer Mode is deactivated. Do cleanup here (stop motors, hand
peripherals back, clear tasks).

```cpp
void onLoopFinish ( void ) {
    Oled_Clear();
    Oled_Mode ( System );
}
```

## Included APIs

Including `PlutoPilot.h` gives you every API without further includes:

- **[RxConfig.h](RxConfig)**, **[RC-Interface.h](RC-Interface)** - receiver and RC input
- **[FC-Control.h](FC-Control)**, **[FC-Config.h](FC-Config)**, **[FC-Data.h](FC-Data)** - flight control, tuning, and state
- **[Motor.h](Motor)**, **[Peripherals.h](Peripherals)**, **[Serial-IO.h](Serial-IO)** - motors, GPIO/ADC/PWM, and buses
- **[BMS.h](BMS)**, **[XRanging.h](XRanging)** - battery and ranging sensors
- **[Oled.h](Oled)**, **[RGB-LED.h](RGB-LED)**, **[Status-LED.h](Status-LED)** - displays and LEDs
- **[Debugging.h](Debugging)**, **[Scheduler-Timer.h](Scheduler-Timer)** - monitor output and timing

## Usage Example

```cpp
#include "PlutoPilot.h"

// Select the receiver.
void plutoRxConfig ( void ) {
    Receiver_Mode ( Rx_ESP );
    Receiver_Config_Arm ( Rx_AUX1, 1700, 2000 );
}

// One-time hardware init.
void plutoInit ( void ) {
    Oled_Init();
    XRanging.init();
}

// One-time setup on dev-mode entry.
void onLoopStart ( void ) {
    Oled_Mode ( User );
}

// Repeated control loop.
void plutoLoop ( void ) {
    if ( FlightStatus_Check ( FS_ARMED ) ) {
        Command_TakeOff ( 150 );
    }
}

// Cleanup on dev-mode exit.
void onLoopFinish ( void ) {
    Oled_Clear();
    Oled_Mode ( System );
}
```
