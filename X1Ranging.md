# X1Ranging.h

Laser ranging with **VL53L1X** sensors: a downward laser for altitude hold, up to five side lasers, their ranges and
health, and object avoidance. Everything goes through the `X1Ranging` object. It works like
[XRanging.h](XRanging) ( VL53L0X ): the same laser names, status values, pins and object avoidance.

Included by `PlutoPilot.h`. It uses `laser_e` and `laser_status_e` from [XRanging.h](XRanging).

> **Units:** distances you **set** ( trigger threshold, avoidance distance ) are in **cm**. `getRange ( )` **returns
> mm**.

## Choosing X1Ranging or XRanging

There is no build switch: the same firmware drives either sensor family. **Your `plutoInit ( )` chooses**, by the API
it enables lasers through. A call counts when it enables a laser: `init`, `initObjectAvoidance` with a side laser, or
an accepted `initAlt`. Reading calls and `enableOA` / `disableOA` do not count.

| `plutoInit ( )` enables lasers through | The firmware starts | Altitude hold with `initAlt` |
|---|---|---|
| only `X1Ranging` | the VL53L1X lasers | VL53L1X laser fusion |
| only `XRanging` | the VL53L0X lasers | VL53L0X laser fusion |
| neither | no laser | barometer |
| **both** | **no laser: both are refused** | barometer |

The choice is made once, right after `plutoInit ( )`. When both APIs are used, every request is dropped, even an
`initAlt` that returned `true`: `getRange ( )` returns -1, `getStatus ( )` returns `LASER_NOT_ENABLED`, `isTriggered ( )`
returns `false`, object avoidance never runs, and SPI2 and the flash stay on. VL53L0X and VL53L1X sensors cannot be
mixed on one drone: both start at I2C address 0x29.

## The lasers

| `laser_e` | XSHUT pin | Status LED | I2C address after start-up |
|---|---|---|---|
| `LEFT` | `GPIO_7` | `GPIO_6` | 0x2A + n |
| `RIGHT` | `GPIO_9` | `GPIO_10` | 0x2A + n |
| `FRONT` | `GPIO_16` | `GPIO_5` | 0x2A + n |
| `BACK` | `GPIO_15` | `GPIO_8` | 0x2A + n |
| `EXTERNAL` | `GPIO_14` | none | 0x2A + n |
| `DOWN` | the pin given to `initAlt ( )`, or none | none | 0x30 |

`n` counts the side lasers enabled before it, in the table's order. The firmware holds every enabled laser in reset and
brings them up one at a time, `DOWN` first.

Every VL53L1X ranges in **Medium** mode with a 45 ms timing budget and **a new sample every 50 ms**. The shortest valid
range is 15 mm. How far it reaches depends on the surface: in flight tests looking down at a floor, every sample was
valid up to 180 cm, about half at 190 to 200 cm, and almost none above 210 cm.

## Functions

All `init...` calls only **record** what you want. The lasers start once, right after `plutoInit ( )` returns, and the
choice is fixed until power-off. **Call them from `plutoInit ( )`.**

### `bool X1Ranging.initAlt ( peripheral_gpio_pin_e xshutGpio )`

Uses the downward laser for altitude hold: the laser, and the laser / barometer fusion, together. `xshutGpio` is the
pin wired to the down-laser's XSHUT. Returns `false` if refused, and then changes nothing.

- **Without `initAlt`, altitude hold uses the barometer alone.**
- **With it**, altitude hold uses the laser below **190 cm** and the barometer above. The switch moves the whole
  altitude frame, so the drone does not jump. A sudden change of the surface underneath ( a table, an object ) is held
  on the barometer for 2.5 s before the frame is moved.
- **Back from the barometer to the laser:** below 170 cm after a climb, and below 190 cm after a laser dropout, once 3
  good samples in a row have arrived. In the air a laser sample counts only if it is within 50 cm of the barometer's
  estimate; if the two disagree by a steady amount ( within 25 cm ) for 2.5 s, the laser's reading is taken as the new
  floor. This keeps ceiling-fan blades and passing objects from pulling the height.
- **Refused** if called after `plutoInit ( )`; if the pin is a side laser's XSHUT ( `GPIO_7`, `9`, `14`, `15`, `16` );
  if it is an RGB-LED data slot or a UART2 pin ( `GPIO_1`, `3`, `6`, `10` to `13`, `16` to `18` ); or if its ADC or PWM
  alias is in use. That leaves **`GPIO_2`, `GPIO_4`, `GPIO_5` and `GPIO_8`**. A refused call keeps an earlier accepted
  request.
- The pin is checked again after `plutoInit ( )`: an ADC or PWM enabled on it later in `plutoInit ( )`, or an
  XRanging laser, cancels it, and `getStatus ( DOWN )` then reads `LASER_NOT_ENABLED`.
- **After start-up the pin belongs to the down-laser.** `Peripheral_Init` and `Peripheral_Write` on it, or on its ADC
  or PWM alias, are ignored. With `initAlt ( GPIO_5 )` `FRONT` has no LED, and with `initAlt ( GPIO_8 )` `BACK` has none.
- If the laser fails to start after an accepted `initAlt`, altitude hold flies on the barometer as for a laser dropout.
  `getStatus ( DOWN )` tells you.

Prints from `plutoInit ( )` are not seen ( the app is not connected yet ), so keep the result and print it later:

```cpp
static bool altAccepted = false;

void plutoInit ( void ) {
  altAccepted = X1Ranging.initAlt ( GPIO_5 );    // down-laser XSHUT wired to GPIO_5
}

void onLoopStart ( void ) {
  Monitor_Print ( "initAlt:", altAccepted ? 1 : 0 );
  Monitor_Println ( " DOWN status:", ( int ) X1Ranging.getStatus ( DOWN ) );
}
```

### `bool X1Ranging.initAlt ( void )`

As above, for a down-laser with **no** XSHUT wire. The firmware moves it from 0x29 to 0x30 before the side lasers
start, and finds it at 0x30 after a reflash or reset that does not cut power.

```cpp
void plutoInit ( void ) {
  X1Ranging.initAlt ( );    // down-laser with no XSHUT wire
}
```

### `void X1Ranging.init ( void )`

Enables `LEFT`, `RIGHT`, `FRONT` and `BACK`, each with a 20 cm trigger threshold.

```cpp
void plutoInit ( void ) {
  X1Ranging.init ( );
}
```

### `void X1Ranging.init ( laser_e laser, int16_t threshold = 20 )`

Enables one side laser with a trigger threshold in **cm** ( used by `isTriggered ( )` ). `DOWN` is ignored here: use
`initAlt`.

```cpp
void plutoInit ( void ) {
  X1Ranging.init ( FRONT, 30 );    // trigger below 30 cm
}
```

### `int16_t X1Ranging.getRange ( laser_e laser )`

The laser's latest range in **mm**. `-100` while it has no valid sample ( nothing in reach, no new sample for 160 ms,
or the laser failed ); `-1` if that laser was not enabled, or if XRanging is used too.

It returns a stored sample and never waits on the I2C bus. The firmware checks `DOWN` every 10 ms and reads a new
sample when one is ready ( every 50 ms ); the side lasers are read one per 10 ms in turn, so each is updated about
every 50 ms on average.

```cpp
void plutoLoop ( void ) {
  Monitor_Print ( "Down mm:", X1Ranging.getRange ( DOWN ) );
  Monitor_Println ( " Front mm:", X1Ranging.getRange ( FRONT ) );
}
```

### `bool X1Ranging.isTriggered ( laser_e laser )`

`true` if a side laser's range is below the threshold set with `init ( )`. It also switches that laser's status LED on
or off to match. It returns `false`, and leaves the LED as it was, while the laser has no valid sample. It always
returns `false` for a laser enabled only through `initObjectAvoidance ( )`, which sets no threshold.

```cpp
void plutoLoop ( void ) {
  if ( X1Ranging.isTriggered ( FRONT ) ) {
    Monitor_Println ( "Something within 30 cm in front" );
  }
}
```

### `laser_status_e X1Ranging.getStatus ( laser_e laser )`

The laser's health, `DOWN` included.

| `laser_status_e` | Meaning |
|---|---|
| `LASER_OK` | Ranging; the last sample is valid. A side laser also reads OK for up to 160 ms after start-up, before its first sample, while `getRange ( )` returns -100. |
| `LASER_OUT_OF_RANGE` | Ranging, but the last sample had no valid range: nothing in reach, under 15 mm, or no new sample for 160 ms. Normal for a side laser facing open space. `DOWN` reads this from start-up until its first sample. |
| `LASER_NOT_ENABLED` | Not requested, refused ( always, when XRanging is used too ), or not started yet. |
| `LASER_BOOT_FAILED` | Did not answer, or failed its start-up, including another chip already answering at 0x29. Not retried. |
| `LASER_I2C_ERROR` | Stopped answering after a good start. That laser stays out until power-off; the others keep working. |

```cpp
void plutoLoop ( void ) {
  Monitor_Print ( "D:", ( int ) X1Ranging.getStatus ( DOWN ) );
  Monitor_Println ( " F:", ( int ) X1Ranging.getStatus ( FRONT ) );
}
```

### `void X1Ranging.initObjectAvoidance ( uint16_t _avoidDist, laser_e _laser1, laser_e _laser2 = DOWN, laser_e _laser3 = DOWN, laser_e _laser4 = DOWN )`

Enables up to four side lasers for object avoidance, which reacts to an obstacle closer than `_avoidDist` **cm**.
Unused arguments stay `DOWN`, which is ignored here.

### `void X1Ranging.enableOA ( void )` and `void X1Ranging.disableOA ( void )`

Turn object avoidance on or off. `disableOA ( )` also switches the side lasers' LEDs off. `enableOA ( )` has no effect
when XRanging is used too.

- **It steers only while Developer Mode runs**, because it steers through the same path as `RcCommand_Set ( )`. It
  checks the lasers every 100 ms.
- **It uses `LEFT`, `RIGHT`, `FRONT` and `BACK` only.** `EXTERNAL` is started if you pass it, but never avoided.
- A side laser closer than `_avoidDist` pushes the drone away for 0.5 s, then brakes for 0.5 s; while the obstacle stays
  in range, the push and brake repeat.
- **While it acts, the pilot's roll and pitch stick is scaled to 30 %** ( 20 % while braking ).
- A laser that is not working counts as "no obstacle". One that reads out of range keeps its last distance for two more
  checks, then counts as "no obstacle", so a removed obstacle is released within about 0.3 s.
- **While enabled it rewrites those lasers' LEDs every 100 ms**, Developer Mode or not, so it overrides what
  `isTriggered ( )` set.
- With about 50 ms between samples per side laser, a fast approach is seen later than with a VL53L0X. Approach slowly.

```cpp
void plutoInit ( void ) {
  X1Ranging.initObjectAvoidance ( 50, LEFT, RIGHT, FRONT, BACK );    // avoid within 50 cm
  X1Ranging.enableOA ( );
}
```

## Behaviour and limits

- **Enable every laser that is fitted.** A fitted side laser that is not enabled is never held in reset, so it stays
  awake at 0x29, and the firmware then refuses the lasers after it ( `LASER_BOOT_FAILED` ), the down-laser included.
  Without an XSHUT wire on the down-laser ( `initAlt ( )` ) this cannot even be detected.
- **The side lasers' XSHUT pins are not reserved.** Do not drive `GPIO_7`, `9`, `14`, `15` or `16` from user code while
  that laser is enabled: a LOW resets it, and it then reads out of range or fails.
- **SPI2 is switched off whenever X1Ranging is used** ( at least one laser still requested after start-up ). `GPIO_5`
  to `GPIO_8` are SPI2's pins. After start-up every user SPI call does nothing ( `SPI_Read` returns 0 ) and the
  on-board flash reports size 0. SPI calls made inside `plutoInit ( )` still work ( see [Serial-IO.h](Serial-IO) ).
- **Only `DOWN` reaches altitude hold.** A hand or a wall in front of a side laser does not move the height.
- `GPIO_8`, `BACK`'s LED, is also the flash chip-select: driving it LOW selects the flash chip.

## Known limitations

- In FW 3.15, a laser that stops answering ( `LASER_I2C_ERROR` ) or fails to start ( `LASER_BOOT_FAILED` ) is not
  restarted until power-off. If the down-laser stops, altitude hold stays on the barometer until then. Check
  `getStatus ( )` before relying on a laser.
- In FW 3.15, the laser handover is at 190 / 170 cm and cannot be raised: above about 2 m, looking down at a floor,
  almost every VL53L1X sample is invalid. Laser altitude hold covers heights up to about 1.9 m.

## Moving from XRanging

On a drone whose lasers were changed from VL53L0X to VL53L1X, rename `XRanging` to `X1Ranging` in `PlutoPilot.cpp`.
The laser names, pins, thresholds and return values stay the same. Do not leave any `XRanging` call behind: using both
APIs refuses both.

> **Since API 1.8.0:** new. Before, a VL53L1X could only be a down-laser chosen at build time ( `LASER_TOF_L1x` +
> `LASER_ALT` in `target.h`, now build errors ), with no user API and no side lasers.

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
  altAccepted = X1Ranging.initAlt ( GPIO_5 );                       // down-laser, XSHUT on GPIO_5
  X1Ranging.initObjectAvoidance ( 50, LEFT, RIGHT, FRONT, BACK );    // every fitted side laser
  X1Ranging.enableOA ( );
}

void onLoopStart ( void ) {
  Monitor_Print ( "initAlt:", altAccepted ? 1 : 0 );
  Monitor_Println ( " DOWN status:", ( int ) X1Ranging.getStatus ( DOWN ) );
}

void plutoLoop ( void ) {
  Monitor_Print ( "Down mm:", X1Ranging.getRange ( DOWN ) );
  Monitor_Println ( " Front mm:", X1Ranging.getRange ( FRONT ) );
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
  X1Ranging.init ( FRONT, 30 );    // the only laser fitted; triggers below 30 cm
}

void onLoopStart ( void ) {
}

void plutoLoop ( void ) {
  if ( X1Ranging.isTriggered ( FRONT ) ) {    // the FRONT LED follows the trigger
    Monitor_Println ( "Hand in front" );
  }
}

void onLoopFinish ( void ) {
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
