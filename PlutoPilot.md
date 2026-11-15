# PlutoPilot.h

The entry point for user code. You write your program in `PlutoPilot.cpp` by filling in five functions, the hooks,
which the firmware calls at fixed moments. `PlutoPilot.h` declares the five hooks and includes the user APIs.

The `PlutoPilot.cpp` template already starts with this line; keep it:

<!-- wiki-check: skip -->
```cpp
#include "PlutoPilot.h"
```

## Lifecycle hooks

`PlutoPilot.cpp` must define all five hooks, even the ones you leave empty: the firmware calls each of them, and a
missing one stops the build at the link step.

| Hook | Runs | Use it for |
|---|---|---|
| `plutoRxConfig ( )` | At power-up, before `plutoInit ( )`, and **again each time the settings are saved or reset, or the profile changes**. | Choosing the receiver and its channels, nothing else. |
| `plutoInit ( )` | Once at power-up, whether or not Developer Mode is ever used. | Setting up hardware: display, pins, buses, lasers. |
| `onLoopStart ( )` | When Developer Mode turns on, **and again each time the RC link comes back after a stall**. | Set-up that does no harm if it runs again. |
| `plutoLoop ( )` | Every 100 ms by default, while Developer Mode is on. | Reading sensors, printing, setpoints, RC overrides, one-time commands guarded by a flag. |
| `onLoopFinish ( )` | When Developer Mode turns off, **and each time the RC link stalls**, even in flight. | Clean-up that does no harm if it runs again in the air. |

Developer Mode is on while the Developer Mode switch is on ( the dev button in the Pluto app, or the AUX channel set
in `plutoRxConfig ( )` ) **and** RC frames are arriving. A frame more than 200 ms late with the Pluto app over Wi-Fi,
or more than 100 ms late with an ELRS or PPM receiver, counts as a stall: `onLoopFinish ( )` runs at once, and
`onLoopStart ( )` runs again with the next frame. Short Wi-Fi stalls are normal, so both hooks can run several times
in one flight.

> **Never put a flight command in `onLoopStart ( )` or `onLoopFinish ( )`.** `Command_Land` or `Command_DisArm` in
> `onLoopFinish ( )` lands the drone, or stops the motors in the air, at the first Wi-Fi stall. `Command_Arm` or
> `Command_TakeOff` in `onLoopStart ( )` takes off again after a landing. The same goes for anything that adds up when
> it repeats, such as `Scheduler_Add`, `DesiredAngle_setRelative` and `DesiredPosition_setRelative`. Send flight commands from
> `plutoLoop ( )`, once, behind a flag: see [One take-off per ARM switch-on](#one-take-off-per-arm-switch-on).

## Functions

The example under each hook shows that hook only. A complete `PlutoPilot.cpp` is in the [Usage Example](#usage-example).

### `void plutoRxConfig ( void )`

Chooses the receiver with `Receiver_Mode ( )`, and for PPM and ELRS receivers the channel ranges with the
`Receiver_Config_*` functions. With the Pluto app ( `Rx_ESP` ) or the Wi-Fi camera ( `Rx_CAM` ) the channel map is
fixed and `Receiver_Config_*` calls are ignored. See [RxConfig.h](RxConfig).

It runs again each time the settings are saved, so it must only choose values. Do not start hardware here.

```cpp
void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );    // the Pluto app over Wi-Fi
}
```

### `void plutoInit ( void )`

Runs once at power-up, near the end of start-up, whether or not Developer Mode is ever used. Set up hardware here.
The laser start-up ( [XRanging.h](XRanging), [X1Ranging.h](X1Ranging) ) runs right after `plutoInit ( )` returns, so
laser set-up calls belong here.

Prints made here usually happen before the app has connected, so you will not see them.

```cpp
void plutoInit ( void ) {
  Oled_Init ( );    // turn the OLED display on
}
```

### `void onLoopStart ( void )`

Runs when Developer Mode turns on, before the first `plutoLoop ( )`, and again each time the RC link comes back after a
stall. Use it for set-up that does no harm if it runs again: choosing a display mode, printing a header, resetting your
own variables.

```cpp
void onLoopStart ( void ) {
  Oled_Mode ( User );                   // take the OLED for your own drawing
  Monitor_Println ( "Dev mode on" );    // printed again after every RC link stall
}
```

### `void plutoLoop ( void )`

Runs every 100 ms while Developer Mode is on. `setUserLoopFrequency ( )` changes the period: despite its name, its
argument is the period in milliseconds, from 3.5 to 2000 ( see [FC-Config.h](FC-Config) ).

`onLoopStart ( )`, `plutoLoop ( )` and `onLoopFinish ( )` run inside the flight loop. Return quickly: no delay loops
and no waiting for a sensor, or attitude control stalls with your code.

```cpp
void plutoLoop ( void ) {
  int16_t altitude = Estimate_Get ( Position, Z );    // cm

  Oled_Clear ( );                     // start from an empty frame in RAM
  Oled_Number ( 0, 0, altitude );
  Oled_Update ( );                    // queue the frame; it reaches the panel over the next loops
  Monitor_Println ( "Alt cm: ", altitude );
}
```

### `void onLoopFinish ( void )`

Runs when Developer Mode turns off, and each time the RC link stalls, even in flight. Just before it runs, the firmware
drops every RC override set with `RcCommand_Set ( )`. Use it for clean-up that does no harm if it runs again in the
air.

```cpp
void onLoopFinish ( void ) {
  Oled_Mode ( System );    // give the OLED back to the firmware's status screen
}
```

## Behaviour and limits

- **Between two `plutoLoop ( )` calls** the firmware keeps flying and keeps applying what your code set: RC overrides,
  flight modes and the heading target. An RC override expires unless your code sets it again: after 250 ms, or after
  two `plutoLoop ( )` periods if that is longer. Set it on every call ( see [RC-Interface.h](RC-Interface) ).
- **If the RC link stays down**, the firmware lands the drone about 2.5 s after the last frame, whatever your code
  does.
- **Printing.** With the app connected, keep everything one `plutoLoop ( )` call prints under about 130 bytes, or the
  app disconnects ( see [Debugging.h](Debugging) ).
- **Variables that live between calls** should be plain types: `int`, `bool`, arrays, structs. The firmware does not
  run C++ start-up code, so a file-level object whose constructor has to run code is left zeroed instead of
  constructed. Values the compiler can fill in ( such as `static int count = 5;` ) are fine.

## Known limitations

- In FW 3.15, if Developer Mode is first switched on more than about 35.8 minutes after power-up, or is left off for
  more than 35.8 minutes between two sessions, `onLoopStart ( )` and `plutoLoop ( )` do not start until about
  71.6 minutes after power-up, or after the end of the previous session. Workaround: if the drone has been on for
  more than 30 minutes, power it off and on ( for example by changing the battery ) before switching Developer Mode on.

## Included APIs

`PlutoPilot.h` includes these headers, so their functions need no other include:

- **[RxConfig.h](RxConfig)**, **[RC-Interface.h](RC-Interface)**: receiver choice and RC input
- **[FC-Control.h](FC-Control)**, **[FC-Config.h](FC-Config)**, **[FC-Data.h](FC-Data)**: flight commands and status,
  tuning and setpoints, sensor data and estimates
- **[Motor.h](Motor)**, **[Peripherals.h](Peripherals)**, **[Serial-IO.h](Serial-IO)**: extra motors, GPIO / ADC / PWM,
  UART / I2C / SPI
- **[BMS.h](BMS)**: battery
- **[XRanging.h](XRanging)**, **[X1Ranging.h](X1Ranging)**: VL53L0X and VL53L1X laser sensors
- **[Oled.h](Oled)**, **[RGB-LED.h](RGB-LED)**, **[Status-LED.h](Status-LED)**: display and LEDs
- **[Debugging.h](Debugging)**, **[Scheduler-Timer.h](Scheduler-Timer)**: printing to the app, timing and scheduling

> **Since API 1.8.0:** `X1Ranging.h` is included.

Two user headers are not included. Add the line yourself when you use them:

| Header | For | Line to add |
|---|---|---|
| `Localisation.h` | UWB positioning ( experimental, see [Localisation.h](Localisation) ) | `#include "src/main/API/Localisation.h"` |
| `oled_display.h` | the advanced OLED framebuffer functions ( see [Oled.h](Oled) ) | `#include "src/main/io/oled_display.h"` |

## Usage Example

Each example is a complete `PlutoPilot.cpp`. To use two of them together, merge the bodies of the hooks that have
the same name.

### Show the altitude on the OLED

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
  Oled_Init ( );
}

void onLoopStart ( void ) {
  Oled_Mode ( User );
  Monitor_Println ( "Dev mode on" );
}

void plutoLoop ( void ) {
  int16_t altitude = Estimate_Get ( Position, Z );    // cm

  Oled_Clear ( );
  Oled_Number ( 0, 0, altitude );
  Oled_Update ( );
  Monitor_Println ( "Alt cm: ", altitude );
}

void onLoopFinish ( void ) {
  Oled_Mode ( System );
}
```

### One take-off per ARM switch-on

Flight commands go in `plutoLoop ( )`, behind flags that are reset only when the ARM switch goes off. The flags live
at file level, not in `onLoopStart ( )`, because `onLoopStart ( )` runs again after every Wi-Fi stall. The full rules
for flight commands are on [FC-Control.h](FC-Control).

```cpp
#include "PlutoPilot.h"

// One flight per ARM switch-on. The flags live here, not in onLoopStart ( ), because
// onLoopStart ( ) runs again after every Wi-Fi stall.
static bool     takeOffSent = false;
static bool     landSent    = false;
static uint32_t armedAt     = 0;

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
}

void onLoopStart ( void ) {
}

void onLoopFinish ( void ) {
}

void plutoLoop ( void ) {
  if ( ! App_isArmSwitchOn ( ) ) {    // ARM switch off: ready for the next flight
    takeOffSent = landSent = false;
    armedAt     = 0;
    return;
  }
  if ( ! takeOffSent ) {
    takeOffSent = true;
    Command_TakeOff ( 100 );    // arms the drone and climbs 100 cm
  }
  if ( FlightStatus_Check ( FS_ARMED ) ) {
    if ( armedAt == 0 ) {
      armedAt = millis ( );
    }
    if ( ! landSent && millis ( ) - armedAt > 10000 ) {    // hover 10 s, then land
      Command_Land ( 5 );
      landSent = true;
    }
  }
}
```

Before the drone will fly this:

1. Put it on the floor and turn **ALT HOLD** on in the app. Leave the throttle stick **centred**.
2. Turn **Developer Mode** on.
3. Turn the **ARM** switch on: the drone arms and climbs, hovers for 10 s, then lands. For the next flight, switch ARM
   off and on again.

---

*Verified against API 1.8.10 / FW 3.15.12.*
