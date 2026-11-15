# BMS.h

Battery information: voltage, current, charge used and left, state of charge, the low-battery level and the pack
resistance, all from `Bms_Get ( )`.

Included by `PlutoPilot.h`.

> **At the critical level the firmware lands the drone by itself** ( see
> [Low-battery auto-land](#low-battery-auto-land) ). Your code does not need to.

## Enumerations

### `BMS_Option_e`

What `Bms_Get ( )` returns. `Battery_Capicity` keeps its historical spelling.

<!-- wiki-check: skip -->
```cpp
typedef enum BMS_Option {
  Voltage,               // mV, averaged
  Current,               // mA, averaged
  mAh_Consumed,          // mAh drawn since power-up
  mAh_Remain,            // mAh left
  Battery_Capicity,      // mAh, the capacity set in the app
  Estimated_Capacity,    // mAh in the pack at plug-in, from its resting voltage
  SoC,                   // state of charge, 0 to 100 %
  Warning_Level,         // 0 OK, 1 low battery, 2 critical
  Resistance             // mOhm, 0 until measured
} BMS_Option_e;
```

## Functions

### `uint16_t Bms_Get ( BMS_Option_e _bms_option )`

Returns one battery value; 0 for an option that is not in the list. On boards with current sensing ( PRIMUS_X2_v1,
PRIMUS_V5 ):

| Option | Unit | What it returns | Valid from |
|---|---|---|---|
| `Voltage` | mV | Battery voltage, averaged over about 1 s. It sags under load. | about 0.1 s after power-up |
| `Current` | mA | Battery current, averaged over about 1 s. About 125 mA with the board idle, 4 to 5 A in hover. | power-up |
| `mAh_Consumed` | mAh | Charge drawn since power-up. | power-up |
| `mAh_Remain` | mAh | Charge left: the plug-in estimate minus `mAh_Consumed`, lowered by the voltage check near empty. It never rises while the drone stays powered. | about 1 s after power-up |
| `Battery_Capicity` | mAh | The capacity set in the app for the pack in use ( for example 600 or 800 ). | power-up |
| `Estimated_Capacity` | mAh | Charge in the pack at plug-in, from its resting voltage on the LiPo curve, times `Battery_Capicity`. 0 for a pack at or below 3.27 V at rest. | about 1 s after power-up |
| `SoC` | % | State of charge, 0 to 100: `mAh_Remain` / `Battery_Capicity`, rounded. The app shows the same value truncated, so it can read 1 lower. | about 1 s after power-up |
| `Warning_Level` | | 0 = OK, 1 = low battery, 2 = critical. The level the app and the beeper use. | power-up |
| `Resistance` | mOhm | Resistance seen by the battery sensor: the pack, its connector, the board wiring and the shunt, measured once per power-up under sustained load. It reads about 25 to 60 mOhm above a charger's figure for the same pack. 0 until measured. | after about 35 s of flight |

```cpp
void plutoLoop ( void ) {
  Monitor_Print ( "SoC:", Bms_Get ( SoC ) );               // %
  Monitor_Println ( " Level:", Bms_Get ( Warning_Level ) );  // 0 OK, 1 low, 2 critical
}
```

> **Since API 1.4.0:** `SoC`, `Warning_Level` and `Resistance` are new; `Voltage` is exact mV ( it was in 0.1 V
> steps ); `Current` and `mAh_Consumed` are the measured values, about 5 % higher than before; `mAh_Remain` stops at 0
> instead of wrapping on an empty pack; and the drone lands at critical.

## The low-battery level

- **Low battery** at about 15 % left, **critical** at about 5 %. Either the charge count or the pack voltage can raise
  the level, whichever comes first.
- **The voltage check runs in flight only** ( armed and drawing at least 1.5 A ). It corrects the voltage for the load
  using the pack resistance and compares it with 3.745 V ( low ) and 3.60 V ( critical ) per cell. On the ground only
  the charge count can raise the level.
- A level must hold for 1.5 s before it is raised, and once raised it **stays until the battery is unplugged**.
- **In the first ~35 s of flight**, before the pack resistance is measured, the voltage check acts only once the
  count shows 40 % or less left. A level it raises that the count does not support is provisional: it can drop back
  when you land, and a provisional critical does not land the drone.
- **The levels need the in-flight low-battery failsafe on** ( the default ). With
  `Failsafe_disable ( INFLIGHT_LOW_BATTERY )` there is no level, no beeper and **no auto-land**. `LOW_BATTERY` has no
  effect ( see [FC-Config.h](FC-Config) ).

## Low-battery auto-land

When the level reaches **critical while the drone is armed, the firmware lands it**: the throttle is ramped down,
touchdown is detected and the drone disarms.

- Roll, pitch and yaw stay with the pilot, or with your code, during the landing; only the throttle is taken over.
  A throttle `RcCommand_Set ( )` has no effect while any landing runs.
- It cannot be cancelled: `Command_TakeOff ( )` and `Command_Flip ( )` are ignored during it.
- `Bms_Get ( Warning_Level )` reads 2 from the moment critical is reached. The app shows "low battery" until the drone
  has landed, then "critical".
- **After the landing the drone does not arm again until the battery is changed.**

## Behaviour and limits

- **Right after power-up**, for about 0.5 to 1 s, `SoC`, `mAh_Remain` and `Estimated_Capacity` read 0 while the plug-in
  voltage settles. Wait about 1 s before using them.
- **Plug the pack in rested.** A pack straight off the charger reads slightly high, one plugged in right after a flight
  reads low: the estimate assumes a rested pack.
- **Set the capacity in the app** to the pack in use. A wrong capacity shifts `mAh_Remain` and `SoC`; the voltage check
  still catches the end of the pack.
- **One shunt.** The current is measured across one 20 mOhm shunt. A board with a second shunt fitted reads every
  current and mAh value at half.
- **Without current sensing** ( the legacy PRIMUSX2, or current sensing switched off ): `Current`, `mAh_Consumed` and
  `Resistance` stay 0 when it is switched off; `SoC` and `mAh_Remain` follow the voltage on the LiPo curve ( they can
  rise on the ground as the pack recovers ); and the level comes from the loaded voltage alone, in flight only: low at
  3.10 V and critical at 3.00 V per cell.

## Usage Example

Each example is a complete `PlutoPilot.cpp`. To use two of them together, merge the bodies of the hooks that have
the same name.

### Battery line, and a message when the level changes

```cpp
#include "PlutoPilot.h"

static uint16_t lastLevel = 0;    // file level: not reset by onLoopStart ( ) re-runs

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
}

void onLoopStart ( void ) {
  Monitor_Print ( "Pack mAh:", Bms_Get ( Estimated_Capacity ) );
  Monitor_Println ( " of ", Bms_Get ( Battery_Capicity ) );
}

void plutoLoop ( void ) {
  Monitor_Print ( "mV:", Bms_Get ( Voltage ) );
  Monitor_Print ( " mA:", Bms_Get ( Current ) );
  Monitor_Println ( " SoC:", Bms_Get ( SoC ) );

  uint16_t level = Bms_Get ( Warning_Level );
  if ( level != lastLevel ) {
    if ( level == 1 ) {
      Monitor_Println ( "Battery low: land soon" );
    } else if ( level == 2 ) {
      Monitor_Println ( "Battery critical: landing" );    // the firmware lands by itself
    }
    lastLevel = level;
  }
}

void onLoopFinish ( void ) {
}
```

### Pack resistance after a flight

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
}

void onLoopStart ( void ) {
  // 0 means not measured yet: less than about 35 s of flight at 1.5 A or more since power-up,
  // or no current sensing on this board.
  Monitor_Println ( "R mOhm:", Bms_Get ( Resistance ) );
}

void plutoLoop ( void ) {
}

void onLoopFinish ( void ) {
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
