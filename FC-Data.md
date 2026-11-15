# FC-Data.h

Sensor readings and flight estimates: barometric pressure and temperature, the accelerometer, gyroscope and
magnetometer axes, and the drone's rotation rate, attitude, altitude and vertical speed.

Included by `PlutoPilot.h`.

## Enumerations

### `FC_Sensors_e`, `BARO_Data_e`, `FC_Estimate_e`

<!-- wiki-check: skip -->
```cpp
typedef enum { Accelerometer, Gyroscope, Magnetometer, Barometer } FC_Sensors_e;    // Sensor_Get
typedef enum { Pressure, Temperature } BARO_Data_e;                                 // Sensor_Get ( Barometer, ... )
typedef enum { Angle, Rate, Position, Velocity } FC_Estimate_e;                     // Estimate_Get
```

### `axis_e` and `angle_e`

<!-- wiki-check: skip -->
```cpp
typedef enum { X = 0, Y, Z, Net_Acc } axis_e;              // Net_Acc: accelerometer only
typedef enum { AG_ROLL = 0, AG_PITCH, AG_YAW } angle_e;    // Estimate_Get ( Angle, ... )
```

## Functions

### `int32_t Sensor_Get ( FC_Sensors_e _sensor, BARO_Data_e _data )`

Barometer readings. `_sensor` must be `Barometer`; anything else, or an unknown `_data`, returns 0.

| `_data` | Unit | What it returns | Example |
|---|---|---|---|
| `Pressure` | Pa ( = mbar x100 ) | Pressure at the board, rounded to the nearest Pa. | `101242` = 1012.42 mbar |
| `Temperature` | deg C x100 | Temperature of the barometer chip, rounded to the nearest 0.01 C. | `3270` = 32.70 C |

- **It is the chip temperature, not the air.** The board warms up after power-on, so it reads a few degrees above the
  room and rises for the first minutes.
- These are the values altitude hold uses. Both read 0 before the first barometer reading after power-up.
- To get degrees with decimals, divide as a float with an explicit cast:
  `( float ) Sensor_Get ( Barometer, Temperature ) / 100.0f`.

```cpp
void onLoopStart ( void ) {
  Monitor_Print ( "Baro T x100:", ( int ) Sensor_Get ( Barometer, Temperature ) );
  Monitor_Println ( " Pa:", ( int ) Sensor_Get ( Barometer, Pressure ) );
}
```

> **Since API 1.8.1:** `Temperature` returns deg C x100, as documented. Before, it returned whole degrees ( `32` for
> 32.70 C ). Code written for the old value must now divide by 100.

### `int32_t Sensor_Get ( FC_Sensors_e _sensor, axis_e _axis )`

Accelerometer, gyroscope and magnetometer readings for one axis.

| `_sensor` | `_axis` | Unit | What it returns |
|---|---|---|---|
| `Accelerometer` | `X` / `Y` / `Z` | cm/s^2 | Filtered acceleration on that axis, gravity included: 980 on the axis pointing up at rest. |
| `Accelerometer` | `Net_Acc` | g^2 x100 | The **squared** size of the acceleration over all three axes: 100 at rest ( 1 g ), 400 at 2 g. |
| `Gyroscope` | `X` / `Y` / `Z` | deg/s x10 | Rotation rate ( `900` = 90 deg/s ). The same rate and signs as `Estimate_Get ( Rate, ... )`, which rounds instead of truncating. 0 while the gyro calibrates after power-up. |
| `Magnetometer` | `X` / `Y` / `Z` | relative | A calibration-scaled value. Use it for its sign and its changes, not as a unit. **0 if the compass has never been calibrated in the app.** |
| any other | | | 0 |

All axes read 0 until the first sensor update after power-up, so also inside `plutoInit ( )`, and 0 when the sensor is
not fitted. Pass `Net_Acc` with the accelerometer only ( see [Known limitations](#known-limitations) ).

```cpp
void plutoLoop ( void ) {
  Monitor_Println ( "AccZ cm/s^2:", ( int ) Sensor_Get ( Accelerometer, Z ) );
}
```

### `int16_t Estimate_Get ( FC_Estimate_e _estimateOf, axis_e _axis )`

Rotation rate, position and velocity estimates.

| `_estimateOf` | `_axis` | Unit | What it returns |
|---|---|---|---|
| `Rate` | `X` / `Y` / `Z` | deg/s x10 | Measured rotation rate from the gyro: roll on `X`, pitch on `Y`, yaw on `Z`, rounded ( `900` = 90 deg/s ). The value the rate loop uses. |
| `Position` | `Z` | cm | Estimated altitude, the value altitude hold flies. On the barometer it is about 0 on the ground: the reference follows the ground while disarmed and is frozen at arming. With the down laser it is the height above the floor. |
| `Velocity` | `Z` | cm/s | Estimated vertical speed, climbing positive. |
| `Position` | `X` / `Y` | cm | Horizontal position. **0 unless a UWB positioning sensor feeds the estimator.** |
| `Velocity` | `X` / `Y` | cm/s | Horizontal speed. **0 unless UWB.** |
| any other | | | 0, also `Net_Acc` |

**Rate signs:**

| Axis | Positive when | Compared with the angle |
|---|---|---|
| `X` | rolling right ( right side going down ) | same sign as `Angle AG_ROLL` |
| `Y` | pitching nose down | same sign as `Angle AG_PITCH` |
| `Z` | turning **left** ( anticlockwise seen from above ) | **opposite** to the heading: a right turn reads negative while the heading counts up |

To compare the yaw rate with a heading change, negate it: `int32_t yawRateCw = - Estimate_Get ( Rate, Z );` ( stored
in an `int32_t`: the negation is an `int`, and storing it back in an `int16_t` gives a conversion warning ).

```cpp
void plutoLoop ( void ) {
  Monitor_Print ( "Alt cm:", ( int ) Estimate_Get ( Position, Z ) );
  Monitor_Println ( " Vz cm/s:", ( int ) Estimate_Get ( Velocity, Z ) );
}
```

> **Since API 1.8.2:** `Rate` returns the measured rotation rate. Before, it returned the stick-rate setting ( `75`
> on every axis, whatever the drone did ).

### `int16_t Estimate_Get ( FC_Estimate_e _estimateOf, angle_e _angle )`

The drone's attitude. `_estimateOf` must be `Angle`; anything else returns 0.

| `_angle` | Unit | Range | Positive when |
|---|---|---|---|
| `AG_ROLL` | deci-degrees | -1800 to 1800 | right side down ( `100` = 10 degrees ) |
| `AG_PITCH` | deci-degrees | -900 to 900 | nose down |
| `AG_YAW` | whole degrees | 0 to 359 | heading, rising clockwise seen from above |

These are also the signs `setDesiredAngle ( )` uses ( see [FC-Config.h](FC-Config) ).

```cpp
void plutoLoop ( void ) {
  Monitor_Print ( "Roll:", ( int ) Estimate_Get ( Angle, AG_ROLL ) );     // deci-degrees
  Monitor_Print ( " Pitch:", ( int ) Estimate_Get ( Angle, AG_PITCH ) );  // deci-degrees
  Monitor_Println ( " Hdg:", ( int ) Estimate_Get ( Angle, AG_YAW ) );    // degrees
}
```

## Behaviour and limits

- **All values are live.** Read them in `plutoLoop ( )`; a value read in `onLoopStart ( )` is a snapshot.
- **Before the first sensor update after power-up**, so also inside `plutoInit ( )`, the sensor and estimate values
  read 0.
- **Printing.** Keep everything one `plutoLoop ( )` call prints under about 130 bytes ( see [Debugging.h](Debugging) ):
  four or five values per call is a safe line.

## Known limitations

- In FW 3.15, `Sensor_Get ( Gyroscope, Net_Acc )` and `Sensor_Get ( Magnetometer, Net_Acc )` return an undefined
  value. Pass only `X`, `Y` or `Z` with these two sensors.
- The magnetometer scale is not confirmed against the sensor's datasheet, so `Sensor_Get ( Magnetometer, ... )` has no
  unit. Use the heading, `Estimate_Get ( Angle, AG_YAW )`, for direction.

## Usage Example

Each example is a complete `PlutoPilot.cpp`. To use two of them together, merge the bodies of the hooks that have
the same name.

### One flight-data line per loop

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
}

void onLoopStart ( void ) {
}

void plutoLoop ( void ) {
  Monitor_Print ( "Alt:", ( int ) Estimate_Get ( Position, Z ) );         // cm
  Monitor_Print ( " Vz:", ( int ) Estimate_Get ( Velocity, Z ) );         // cm/s
  Monitor_Print ( " Roll:", ( int ) Estimate_Get ( Angle, AG_ROLL ) );    // deci-degrees
  Monitor_Println ( " Hdg:", ( int ) Estimate_Get ( Angle, AG_YAW ) );    // degrees
}

void onLoopFinish ( void ) {
}
```

### Count clockwise turns from the yaw rate

```cpp
#include "PlutoPilot.h"

static int32_t  turnedDeciDeg = 0;    // deci-degrees turned clockwise since power-up
static uint32_t lastMs        = 0;

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
  turnedDeciDeg = 0;    // zeroed once at power-up, not on every Developer Mode start
}

void onLoopStart ( void ) {
  lastMs = millis ( );    // do not count the time spent outside the loop
}

void plutoLoop ( void ) {
  uint32_t nowMs     = millis ( );
  int32_t  yawRateCw = - Estimate_Get ( Rate, Z );    // deg/s x10, clockwise positive like the heading
  turnedDeciDeg += yawRateCw * ( int32_t ) ( nowMs - lastMs ) / 1000;
  lastMs = nowMs;
  Monitor_Println ( "Turned deg:", ( int ) ( turnedDeciDeg / 10 ) );
}

void onLoopFinish ( void ) {
}
```

The count is zeroed in `plutoInit ( )`, not in `onLoopStart ( )`: over Wi-Fi a late RC frame re-runs `onLoopStart ( )`,
which would reset it in the middle of a turn. Turning while Developer Mode is off is not counted, and the integer
division drops up to 0.1 degree per call, so use it for whole turns, not for a precise heading.

---

*Verified against API 1.8.10 / FW 3.15.12.*
