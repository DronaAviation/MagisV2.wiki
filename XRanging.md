# XRanging.h

Laser ranging with **VL53L0X** sensors: a downward laser for altitude hold, up to five side lasers, their ranges and
health, and object avoidance. Everything goes through the `XRanging` object.

Included by `PlutoPilot.h`. For **VL53L1X** sensors use [X1Ranging.h](X1Ranging) instead.

> **Units:** distances you **set** ( trigger threshold, avoidance distance ) are in **cm**. `getRange ( )` **returns
> mm**.

## Choosing XRanging or X1Ranging

The same firmware drives either sensor family. It picks the family once, after `plutoInit ( )`, from the API your
`plutoInit ( )` enabled lasers through: `init`, `initObjectAvoidance` with a side laser, or an accepted `initAlt`.

**If `plutoInit ( )` enables lasers through both XRanging and X1Ranging, both are refused:** no laser starts,
`getRange ( )` returns -1, `getStatus ( )` returns `LASER_NOT_ENABLED`, object avoidance never runs, and altitude hold
uses the barometer.

## Enumerations

### `laser_e`

<!-- wiki-check: skip -->
```cpp
typedef enum laser_sensors {
  LEFT = 0,
  RIGHT,
  FRONT,
  BACK,
  EXTERNAL,
  DOWN    // the downward altitude laser, enabled only with initAlt ( )
} laser_e;
```

### `laser_status_e`

<!-- wiki-check: skip -->
```cpp
typedef enum laser_status {
  LASER_NOT_ENABLED = 0,    // not requested, refused, or not started yet
  LASER_OK,                 // ranging, last sample valid
  LASER_BOOT_FAILED,        // did not answer or failed its start-up; not retried
  LASER_I2C_ERROR,          // stopped answering after a good start; not retried until power-off
  LASER_OUT_OF_RANGE        // ranging, but the last sample had no valid range
} laser_status_e;
```

## The lasers

| `laser_e` | XSHUT pin | Status LED | I2C address after start-up |
|---|---|---|---|
| `LEFT` | `GPIO_7` | `GPIO_6` | 0x2A + n |
| `RIGHT` | `GPIO_9` | `GPIO_10` | 0x2A + n |
| `FRONT` | `GPIO_16` | `GPIO_5` | 0x2A + n |
| `BACK` | `GPIO_15` | `GPIO_8` | 0x2A + n |
| `EXTERNAL` | `GPIO_14` | none | 0x2A + n |
| `DOWN` | the pin given to `initAlt ( )`, or none | none | 0x30 |

`n` counts the side lasers enabled before it, in the table's order. Every VL53L0X starts at address 0x29; the firmware
holds every enabled laser in reset and brings them up one at a time.

## Functions

All `init...` calls only **record** what you want. The lasers start once, right after `plutoInit ( )` returns, and the
choice is fixed until power-off. **Call them from `plutoInit ( )`.**

### `bool XRanging.initAlt ( peripheral_gpio_pin_e xshutGpio )`

Uses the downward laser for altitude hold: the laser, and the laser / barometer fusion, together. `xshutGpio` is the
pin wired to the down-laser's XSHUT. Returns `false` if refused, and then changes nothing.

- **Without `initAlt`, altitude hold uses the barometer alone.**
- **With it**, altitude hold uses the laser below 160 cm and the barometer above, switching back below 140 cm. The
  switch moves the whole altitude frame, so the drone does not jump.
- **Refused** if called after `plutoInit ( )`; if the pin is a side laser's XSHUT ( `GPIO_7`, `9`, `14`, `15`, `16` );
  if it is an RGB-LED data slot or a UART2 pin ( `GPIO_1`, `3`, `6`, `10` to `13`, `16` to `18` ); or if its ADC or PWM
  alias is in use. That leaves **`GPIO_2`, `GPIO_4`, `GPIO_5` and `GPIO_8`**. A refused call keeps an earlier accepted
  request.
- The pin is checked again after `plutoInit ( )`: an ADC or PWM enabled on it later in `plutoInit ( )`, or an
  X1Ranging laser, cancels it, and `getStatus ( DOWN )` then reads `LASER_NOT_ENABLED`.
- **After start-up the pin belongs to the down-laser.** `Peripheral_Init` and `Peripheral_Write` on it, or on its ADC
  or PWM alias, are ignored: a LOW would reset the laser in flight. With `initAlt ( GPIO_5 )`, `FRONT` has no LED; with
  `initAlt ( GPIO_8 )`, `BACK` has none.
- If the laser fails to start after an accepted `initAlt`, altitude hold flies on the barometer as for a laser dropout.
  `getStatus ( DOWN )` tells you.

Prints from `plutoInit ( )` are not seen ( the app is not connected yet ), so keep the result and print it later:

```cpp
static bool altAccepted = false;

void plutoInit ( void ) {
  altAccepted = XRanging.initAlt ( GPIO_5 );    // down-laser XSHUT wired to GPIO_5
}

void onLoopStart ( void ) {
  Monitor_Print ( "initAlt:", altAccepted ? 1 : 0 );
  Monitor_Println ( " DOWN status:", ( int ) XRanging.getStatus ( DOWN ) );
}
```

> **Since API 1.5.0:** the down-laser is chosen at run time with `initAlt`, and runs together with the side lasers.

### `bool XRanging.initAlt ( void )`

As above, for a down-laser with **no** XSHUT wire. The firmware moves it from 0x29 to 0x30 before the side lasers
start, and finds it at 0x30 after a reflash or reset that does not cut power.

```cpp
void plutoInit ( void ) {
  XRanging.initAlt ( );    // down-laser with no XSHUT wire
}
```

### `void XRanging.init ( void )`

Enables `LEFT`, `RIGHT`, `FRONT` and `BACK`, each with a 20 cm trigger threshold.

```cpp
void plutoInit ( void ) {
  XRanging.init ( );
}
```

### `void XRanging.init ( laser_e laser, int16_t threshold = 20 )`

Enables one side laser with a trigger threshold in **cm** ( used by `isTriggered ( )` ). `DOWN` is ignored here: use
`initAlt`.

```cpp
void plutoInit ( void ) {
  XRanging.init ( FRONT, 30 );    // trigger below 30 cm
}
```

### `int16_t XRanging.getRange ( laser_e laser )`

The laser's latest range in **mm**. `-100` while it has no valid sample ( nothing in reach, or the laser failed );
`-1` if that laser was not enabled.

It returns a stored sample and never waits on the I2C bus: the firmware reads the lasers itself, `DOWN` every 33 ms and
the side lasers one per 10 ms in turn ( about every 40 ms each with four fitted ).

```cpp
void plutoLoop ( void ) {
  Monitor_Print ( "Down mm:", XRanging.getRange ( DOWN ) );
  Monitor_Println ( " Front mm:", XRanging.getRange ( FRONT ) );
}
```

### `bool XRanging.isTriggered ( laser_e laser )`

`true` if a side laser's range is below the threshold set with `init ( )`. It also switches that laser's status LED on
or off to match. It returns `false` for a laser with no valid sample, and always for a laser enabled only through
`initObjectAvoidance ( )`, which sets no threshold.

```cpp
void plutoLoop ( void ) {
  if ( XRanging.isTriggered ( FRONT ) ) {
    Monitor_Println ( "Something within 30 cm in front" );
  }
}
```

### `laser_status_e XRanging.getStatus ( laser_e laser )`

The laser's health, `DOWN` included.

| `laser_status_e` | Meaning |
|---|---|
| `LASER_OK` | Ranging; the last sample is valid. Also reported just after start-up, before the first sample, while `getRange ( )` still returns -100. |
| `LASER_OUT_OF_RANGE` | Ranging, but the last sample had no valid range. Normal for a side laser facing open space. |
| `LASER_NOT_ENABLED` | Not requested, refused, or not started yet. |
| `LASER_BOOT_FAILED` | Did not answer, or failed its start-up, including another chip already answering at 0x29. Not retried. |
| `LASER_I2C_ERROR` | Stopped answering after a good start. That laser stays out until power-off; the others keep working. |

```cpp
void plutoLoop ( void ) {
  Monitor_Print ( "D:", ( int ) XRanging.getStatus ( DOWN ) );
  Monitor_Println ( " F:", ( int ) XRanging.getStatus ( FRONT ) );
}
```

> **Since API 1.5.0:** new. One laser's error stops only that laser; before, it stopped every laser for good.

### `void XRanging.initObjectAvoidance ( uint16_t _avoidDist, laser_e _laser1, laser_e _laser2 = DOWN, laser_e _laser3 = DOWN, laser_e _laser4 = DOWN )`

Enables up to four side lasers for object avoidance, which reacts to an obstacle closer than `_avoidDist` **cm**.
Unused arguments stay `DOWN`, which is ignored here.

### `void XRanging.enableOA ( void )` and `void XRanging.disableOA ( void )`

Turn object avoidance on or off. `disableOA ( )` also switches the side lasers' LEDs off.

- **It steers only while Developer Mode runs**, because it steers through the same path as `RcCommand_Set ( )`. It
  checks the lasers every 100 ms.
- **It uses `LEFT`, `RIGHT`, `FRONT` and `BACK` only.** `EXTERNAL` is started if you pass it, but never avoided.
- **While enabled it rewrites those lasers' LEDs every 100 ms**, Developer Mode or not, so it overrides what
  `isTriggered ( )` set.
- A side laser closer than `_avoidDist` pushes the drone away for 0.5 s, then brakes for 0.5 s.
- **While it acts, the pilot's roll and pitch stick is scaled to 30 %** ( 20 % while braking ), so the drone drifts more
  and is harder to correct by hand.
- A laser that is not working counts as "no obstacle". One that reads out of range keeps its last distance for two more
  checks, then counts as "no obstacle", so a removed obstacle is released within about 0.3 s.

```cpp
void plutoInit ( void ) {
  XRanging.initObjectAvoidance ( 50, LEFT, RIGHT, FRONT, BACK );    // avoid within 50 cm
  XRanging.enableOA ( );
}
```

> **Since API 1.8.0:** an out-of-range side laser is released after about 0.3 s ( before, its last near distance was
> kept and the push repeated ). Unused arguments default to `DOWN`.

## Behaviour and limits

- **Enable every laser that is fitted.** A fitted side laser that is not enabled is never held in reset, so it stays
  awake at 0x29, and the firmware then refuses the lasers after it ( `LASER_BOOT_FAILED` ), the down-laser included.
  Without an XSHUT wire on the down-laser ( `initAlt ( )` ) this cannot even be detected: the two chips' readings mix.
- **SPI2 is switched off whenever XRanging is used** ( at least one laser still requested after start-up ). `GPIO_5` to
  `GPIO_8` are SPI2's pins. After start-up every user SPI call does nothing ( `SPI_Read` returns 0 ) and the on-board
  flash reports size 0. SPI calls made inside `plutoInit ( )` still work ( see [Serial-IO.h](Serial-IO) ).
- **The side lasers' XSHUT pins are not reserved.** Do not drive `GPIO_7`, `9`, `14`, `15` or `16` from user code while
  that laser is enabled: a LOW resets it, and it then reads out of range or fails.
- **Only `DOWN` reaches altitude hold.** A hand or a wall in front of a side laser does not move the height.
- `GPIO_8`, `BACK`'s LED, is also the flash chip-select: driving it LOW selects the flash chip.

## Known limitations

- In FW 3.15, a laser that stops answering ( `LASER_I2C_ERROR` ) or fails to start ( `LASER_BOOT_FAILED` ) is not
  restarted until power-off. Check `getStatus ( )` before relying on a laser.

## Usage Example

Each example is a complete `PlutoPilot.cpp`. To use two of them together, merge the bodies of the hooks that have
the same name.

### Laser altitude hold and object avoidance

```cpp
#include "PlutoPilot.h"

static bool altAccepted = false;

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
  altAccepted = XRanging.initAlt ( GPIO_5 );                       // down-laser, XSHUT on GPIO_5
  XRanging.initObjectAvoidance ( 50, LEFT, RIGHT, FRONT, BACK );    // every fitted side laser
  XRanging.enableOA ( );
}

void onLoopStart ( void ) {
  Monitor_Print ( "initAlt:", altAccepted ? 1 : 0 );
  Monitor_Println ( " DOWN status:", ( int ) XRanging.getStatus ( DOWN ) );
}

void plutoLoop ( void ) {
  Monitor_Print ( "Down mm:", XRanging.getRange ( DOWN ) );
  Monitor_Println ( " Front mm:", XRanging.getRange ( FRONT ) );
}

void onLoopFinish ( void ) {
}
```

### A side laser as a switch

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
  XRanging.init ( FRONT, 30 );    // the only laser fitted; triggers below 30 cm
}

void onLoopStart ( void ) {
}

void plutoLoop ( void ) {
  if ( XRanging.isTriggered ( FRONT ) ) {    // the FRONT LED follows the trigger
    Monitor_Println ( "Hand in front" );
  }
}

void onLoopFinish ( void ) {
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
