# FC-Config.h

Configuration and setpoints from user code: the `plutoLoop ( )` period, the PID gains, a held tilt or heading, the
stick rates, the altitude target, and the built-in failsafe switches.

Included by `PlutoPilot.h`.

## Structures

### `PID`

The three gains of one controller, 0 to 255 each.

<!-- wiki-check: skip -->
```cpp
typedef struct {
  uint8_t p;    // proportional gain
  uint8_t i;    // integral gain
  uint8_t d;    // derivative gain
} PID;
```

## Enumerations

### `pid_profile_e`

Which gains `get_PIDProfile ( )` and `set_PIDProfile ( )` act on.

<!-- wiki-check: skip -->
```cpp
typedef enum {
  PID_ROLL,     // roll    ( default 40 / 10 / 30 )
  PID_PITCH,    // pitch   ( default 40 / 10 / 30 )
  PID_YAW,      // yaw     ( default 150 / 70 / 50 )
  PID_ALT,      // altitude hold ( default 128 / 0 / 30 )
  PID_USER      // velocity gains of UWB position control, Localisation.h ( default 60 / 30 / 5 )
} pid_profile_e;
```

### `failsafe_e`

Which protection `Failsafe_enable ( )` and `Failsafe_disable ( )` switch.

<!-- wiki-check: skip -->
```cpp
typedef enum {
  LOW_BATTERY,             // no effect: nothing in the firmware reads it. Use INFLIGHT_LOW_BATTERY
  INFLIGHT_LOW_BATTERY,    // every battery level, on the ground and in flight, and the critical landing
  CRASH,                   // the crash disarm
  ALL                      // all three
} failsafe_e;
```

### `angle_e` and `axis_e`

The axes the angle, rate and position functions take.

<!-- wiki-check: skip -->
```cpp
typedef enum { AG_ROLL = 0, AG_PITCH, AG_YAW } angle_e;    // angle and rate functions
typedef enum { X = 0, Y, Z, Net_Acc } axis_e;              // position functions act on Z ( altitude ) only
```

## Functions

### `void setUserLoopFrequency ( float frequency )`

Sets how often `plutoLoop ( )` runs. **Despite its name, the value is the period in milliseconds**, from 3.5 to 2000;
values outside that range are clamped. The default is 100 ( every 100 ms, 10 times a second ). The new period
starts after the next `plutoLoop ( )` call.

A shorter period means more prints per second: the print budget of about 130 bytes applies to each call of
`plutoLoop ( )` ( see [Debugging.h](Debugging) ).

```cpp
void plutoInit ( void ) {
  setUserLoopFrequency ( 50 );    // plutoLoop ( ) every 50 ms, 20 times a second
}
```

### `void get_PIDProfile ( pid_profile_e PROFILE, PID *pid )`

Copies the gains of one profile into `pid`. These are the gains in use right now.

```cpp
void onLoopStart ( void ) {
  PID roll;
  get_PIDProfile ( PID_ROLL, &roll );
  Monitor_Print ( "Roll P:", roll.p );
  Monitor_Print ( " I:", roll.i );
  Monitor_Println ( " D:", roll.d );
}
```

### `void set_PIDProfile ( pid_profile_e PROFILE, PID *pid )`

Writes the gains of one profile. They are read live on every loop, so **a change while armed changes the tuning in
flight**: set them in `plutoInit ( )`, or while disarmed.

The change is made in RAM only. A power cycle brings back the stored gains, unless something saves the settings
first: a save from the app, a stick trim, an accelerometer or compass calibration, or a profile change.

With the non-default LuxFloat controller ( `pidController` 2, chosen only through the stored settings ), roll, pitch
and yaw use separate gains, and the values written here have no effect on those three.

```cpp
void plutoInit ( void ) {
  PID roll = { 45, 10, 30 };    // example: roll P raised from the default 40
  set_PIDProfile ( PID_ROLL, &roll );
}
```

### `void setDefault_PIDProfile ( void )`

Restores the firmware defaults of the five profiles above ( see [`pid_profile_e`](#pid_profile_e) ). The firmware's
internal gains ( level, velocity, position, navigation and heading ) are not touched. Like `set_PIDProfile ( )`, the
change is in RAM only and acts at once, so call it from `plutoInit ( )` or while disarmed.

```cpp
void plutoInit ( void ) {
  setDefault_PIDProfile ( );    // fly the firmware defaults, whatever the app stored
}
```

> **Since API 1.8.5:** only the five profiles listed are restored. Before, the call also overwrote the internal level
> and altitude gains with wrong values.

### `int32_t getDesiredAngle ( angle_e ANGLE )`

For `AG_ROLL` and `AG_PITCH`, returns the angle the attitude controller is asked for, in deci-degrees: the pilot's
stick plus the tilt being flown from `setDesiredAngle ( )`. It is the request **before** the angle limit, so it can be
larger than the angle the drone actually flies. For `AG_YAW` it returns 0. For the measured attitude use
`Estimate_Get ( Angle, ... )` ( see [FC-Data.h](FC-Data) ).

```cpp
void plutoLoop ( void ) {
  Monitor_Println ( "Roll request ( deg x10 ): ", ( int ) getDesiredAngle ( AG_ROLL ) );
}
```

### `void setDesiredAngle ( angle_e ANGLE, int32_t angle )`

**Roll and pitch: a held tilt.** The drone tilts by `angle` deci-degrees ( 50 is 5 degrees ) and holds the tilt until
a new call replaces it; `setDesiredAngle ( AG_ROLL, 0 )` levels it. One call is enough.

- **Signs:** `AG_ROLL` positive puts the right side down, so the drone moves right. `AG_PITCH` positive puts the nose
  down, so it moves forward. Negative values are the other way. These are the signs of `Estimate_Get ( Angle, ... )`.
- **The pilot's stick adds to it**, and the sum keeps the pilot's angle limit ( `max_angle_inclination`, 20 degrees by
  default ). With a 15 degree tilt held, the pilot can add only 5 more the same way.
- **A held tilt keeps the drone accelerating** that way for as long as it is held. Hold it briefly and level again.
- **It is flown only** in ANGLE mode, once the drone is airborne ( throttle raised and at least 20 cm above where it
  armed ), while Developer Mode runs ( a stall up to 0.6 s keeps it; a longer one levels the drone until the link
  returns ), and outside a flip or a landing. Otherwise it is kept but not flown. It needs the default PID controller.
- **It is dropped** when Developer Mode is switched off ( the drone levels ) and when the drone disarms. A tilt set
  while disarmed waits until the drone is airborne.
- Do not set a tilt in `onLoopStart ( )`: it re-runs after every Wi-Fi stall and would tilt the drone again after your
  code had levelled it.

**Yaw: a held heading.** For `AG_YAW`, `angle` is a compass bearing in whole degrees, 0 to 359; other values are
wrapped ( 450 is 90, -90 is 270 ). The drone turns to the bearing the short way and holds it. Heading hold is switched
on for you while Developer Mode is on and a target is held, whatever the app's heading-hold switch says ( a
pilot-selected HEADFREE is kept, since it holds heading too ). Without a magnetometer there is no heading hold, and
yaw targets have no effect. The current heading is `Estimate_Get ( Angle, AG_YAW )`.

- **The pilot's yaw stick wins** while it is pushed more than 60 % of its travel to one side. Once it is released and
  the drone has almost stopped turning ( under about 17 degrees/s ), the drone turns back to the bearing.
- **Calling it on every loop with the same bearing does no harm**: it only replaces the target.

```cpp
static uint32_t leanStart = 0;    // file level: not reset by onLoopStart ( ) re-runs
static uint8_t  leanStep  = 0;

void plutoLoop ( void ) {
  bool airborne = FlightStatus_Check ( FS_ARMED ) && Estimate_Get ( Position, Z ) > 50;
  if ( leanStep == 0 && airborne ) {
    setDesiredAngle ( AG_ROLL, 50 );    // 5 degrees, right side down, held
    leanStart = millis ( );
    leanStep  = 1;
  } else if ( leanStep == 1 && millis ( ) - leanStart >= 1000 ) {
    setDesiredAngle ( AG_ROLL, 0 );     // level again after 1 s
    leanStep = 2;
  }
}
```

> **Since API 1.8.6:** roll and pitch really tilt the drone. Before, the call wrote the measured attitude, which the
> next sensor update overwrote, and the drone never tilted.
>
> **Since API 1.6.0:** a yaw target engages heading hold by itself, and yaw values are wrapped into 0 to 359 ( a value
> such as 900 used to make the drone spin without stopping ).

### `void DesiredAngle_setRelative ( angle_e ANGLE, int32_t angle )`

Turns the drone by `angle` whole degrees from where it points: positive is clockwise ( right ), negative
anticlockwise. Only `AG_YAW` acts; `AG_ROLL` and `AG_PITCH` are ignored. Heading hold is engaged for you, as for
`setDesiredAngle ( AG_YAW, ... )`.

- **Calls add up exactly.** Each call adds to the target, not to the heading of the moment, so four calls of +90 come
  back to exactly the starting bearing, even if a call comes before the last turn has finished. The first call after
  Developer Mode turns on is measured from the drone's actual heading.
- **Never call it on every loop.** At the default 100 ms period, +90 on every call asks for 900 degrees/s and the drone
  never settles. Guard it with a timer, a counter or an event.
- **Not in `onLoopStart ( )`:** a Wi-Fi stall re-runs it but keeps the target, so each stall adds another turn.
- **After the pilot's yaw stick is released**, the target moves to where the pilot left the nose: the drone does not
  swing back, and the next relative call is measured from there.
- Do not combine a yaw target with a yaw `RcCommand_Set ( )` override: use one or the other.

```cpp
static uint32_t lastTurn = 0;    // file level: not reset by onLoopStart ( ) re-runs
static uint8_t  turns    = 0;

void plutoLoop ( void ) {
  // A square: four turns of 90 degrees, 3 s apart, only once airborne
  bool airborne = FlightStatus_Check ( FS_ARMED ) && Estimate_Get ( Position, Z ) > 50;
  if ( turns < 4 && airborne && millis ( ) - lastTurn >= 3000 ) {
    DesiredAngle_setRelative ( AG_YAW, 90 );
    lastTurn = millis ( );
    turns++;
  }
}
```

> **Since API 1.6.0:** new.

**When a heading target ends** ( `setDesiredAngle ( AG_YAW, ... )` and `DesiredAngle_setRelative ( )` ):

| Event | What happens |
|---|---|
| Developer Mode switched off | The target is dropped. The drone holds the heading it points at; it does not finish a half-done turn. |
| Disarm ( landing, crash, ARM switch ) | The target is dropped. A target set **while disarmed** is kept until take-off. |
| A Wi-Fi stall | The target is kept, and a turn in progress continues. |
| RC loss ( the failsafe landing ) | The target is kept and flown while the drone lands. |

### `int32_t getDesiredRate ( angle_e ANGLE )`

Returns the stick-rate setting of an axis: the value the last `setDesiredRate ( )` call holds, or with no call the
rate in use ( 75 for roll and pitch, and the stored setting for yaw, 0 by default ). It is a setting, not how fast the
drone turns: for the measured rotation use `Estimate_Get ( Rate, ... )`. Any other axis value returns 0.

```cpp
void onLoopStart ( void ) {
  Monitor_Print ( "roll:", ( int ) getDesiredRate ( AG_ROLL ) );
  Monitor_Print ( " pitch:", ( int ) getDesiredRate ( AG_PITCH ) );
  Monitor_Println ( " yaw:", ( int ) getDesiredRate ( AG_YAW ) );
}
```

With no `setDesiredRate ( )` call this prints `roll:75 pitch:75 yaw:0` on a drone with the default settings.

### `void setDesiredRate ( angle_e ANGLE, int32_t rate )`

Sets how fast the drone turns at full stick. It does not change how the drone flies with the sticks centred, and it
does not make the drone turn by itself.

| Axis | Range ( clamped ) | Default ( no call ) | Where it acts, with the default PID controller |
|---|---|---|---|
| `AG_ROLL`, `AG_PITCH` | 0 to 100 | 75 | only outside ANGLE mode, for example after `FlightMode_Set ( RATE )`. **In ANGLE mode, the default, it has no effect**: to lean the drone use `setDesiredAngle ( )` |
| `AG_YAW` | 0 to 255 | the stored setting, 0 by default | every mode. The full-stick turn rate grows with `rate + 20`, so 20 doubles the default and 255 is about 14 times it |

- **It holds until the next call or a reboot**: through arming, disarming, flips, and Developer Mode on and off. It is
  not dropped when Developer Mode is switched off, so set it back in `onLoopFinish ( )` if the pilot should not keep it.
- **During a flip**, a roll or pitch call is kept ( `getDesiredRate ( )` returns it at once ) but applied only when
  the flip ends, so it cannot change the flip's spin rate.
- **It is not saved**, but if the settings are saved while it is set ( a save from the app, a profile change, a stick
  trim, a calibration ) it is stored with them and comes back after a reboot.
- If the PID controller has been changed from the default through the app or the CLI, the rates also scale that
  controller's gains in every mode, ANGLE included.

```cpp
static int32_t stockYaw = 0;

void plutoInit ( void ) {
  stockYaw = getDesiredRate ( AG_YAW );    // before any setDesiredRate ( ): the stored setting
}

void onLoopStart ( void ) {
  setDesiredRate ( AG_YAW, 40 );           // three times the default yaw stick
}

void onLoopFinish ( void ) {
  setDesiredRate ( AG_YAW, stockYaw );     // the pilot gets the stored setting back
}
```

`onLoopStart ( )` and `onLoopFinish ( )` also run on a Wi-Fi stall, so the rate may switch back and forth for a
moment. That is harmless: setting the same value again changes nothing.

> **Since API 1.8.7:** the value holds ( roll and pitch were overwritten with 75 on every disarmed loop and after every
> flip ), `getDesiredRate ( )` returns the setting, a call during a flip waits for the flip to end, and values outside
> the range are clamped instead of wrapping.

### `int32_t getDesiredPositions ( axis_e AXIS )`

For `Z`, returns the altitude target altitude hold is flying to, in cm, in the same frame as
`Estimate_Get ( Position, Z )`. For any other axis it returns 0.

```cpp
void plutoLoop ( void ) {
  Monitor_Print ( "Target cm:", ( int ) getDesiredPositions ( Z ) );
  Monitor_Println ( " now cm:", Estimate_Get ( Position, Z ) );
}
```

### `void setDesiredPosition ( axis_e AXIS, int32_t position )`

For `Z`, sets the altitude target to `position` cm, in the same frame as `Estimate_Get ( Position, Z )`: above the
point where the drone armed on the barometer, above the floor with the down laser. Other axes are ignored.

- **It is flown only in ALT HOLD** ( `FlightMode_Check ( ATLTITUDEHOLD )` ). Use it once the drone is airborne; to take
  off, use `Command_TakeOff` ( see [FC-Control.h](FC-Control) ).
- **The target is not jumped to.** The drone travels to it at up to 60 cm/s climbing and 30 cm/s descending, and slows
  down to stop on it.
- **The pilot's throttle stick cancels it.** Moving the stick out of the centre band hands the altitude back to the
  stick.
- **There is no height limit.** The drone climbs to whatever height you give. Check the value.
- One call is enough. Calling it on every loop keeps sending the drone back to that height each time the pilot centres
  the stick.

```cpp
static bool sent = false;    // once per flight

void plutoLoop ( void ) {
  if ( ! FlightStatus_Check ( FS_ARMED ) ) {
    sent = false;
    return;
  }
  // Once airborne in ALT HOLD, hover at 120 cm
  if ( ! sent && FlightMode_Check ( ATLTITUDEHOLD ) && Estimate_Get ( Position, Z ) > 50 ) {
    setDesiredPosition ( Z, 120 );
    sent = true;
  }
}
```

### `void DesiredPosition_setRelative ( axis_e AXIS, int32_t position )`

For `Z`, sets the altitude target to `position` cm above ( or, if negative, below ) **the drone's estimated altitude at
the moment of the call**, not above the current target. Other axes are ignored. It is flown like
`setDesiredPosition ( )`: only in ALT HOLD, travelled to at a limited speed, cancelled by the throttle stick, and with
no height limit.

**Never call it on every loop**: each call adds `position` to where the drone is now, so the target walks away and the
drone keeps climbing. Call it once per event.

```cpp
static bool     climbed = false;    // once per flight
static uint32_t armedAt = 0;

void plutoLoop ( void ) {
  if ( ! FlightStatus_Check ( FS_ARMED ) ) {
    climbed = false;
    armedAt = 0;
    return;
  }
  if ( armedAt == 0 ) {
    armedAt = millis ( );
  }
  // 5 s after arming ( a take-off has finished ), climb 50 cm, once
  if ( ! climbed && millis ( ) - armedAt > 5000 && FlightMode_Check ( ATLTITUDEHOLD ) ) {
    DesiredPosition_setRelative ( Z, 50 );
    climbed = true;
  }
}
```

### `void Failsafe_enable ( failsafe_e FAILSAFE )` and `void Failsafe_disable ( failsafe_e FAILSAFE )`

Switch one of the firmware's protections on or off; `ALL` switches all three. **Each call changes only the failsafe
you name.**

| Value | What it protects | When it is off |
|---|---|---|
| `LOW_BATTERY` | **Nothing.** Nothing in the firmware reads it; it is kept so old code still compiles. | No change. |
| `INFLIGHT_LOW_BATTERY` | Every battery level, on the ground and in flight: the low and critical statuses and beepers, **the automatic landing at critical**, and the arming refusal until the battery is changed ( see [BMS.h](BMS) ). | No level is ever raised: no warning, no landing, and the drone can be armed on a flat battery. |
| `CRASH` | The crash disarm: while armed in ANGLE mode and not in a flip, a tilt past 70 degrees or a hard impact disarms the drone. | The drone is never disarmed for a crash, and the motors keep running after an impact. |

- **All three are on at power-up.** Code that never calls these functions has every protection.
- **A setting holds until the next call or a reboot.** Disarming, landing and switching Developer Mode off do not reset
  it, and it is not saved: after a reboot all three are on again. There is no call that reads the state back.
- **The crash switch acts at once.** The battery switch only stops a level from being raised: once the low or critical
  level has been reached, switching it off does not lower the level, and the critical landing still happens.

```cpp
void onLoopStart ( void ) {
  Failsafe_disable ( CRASH );    // no crash disarm while the drone is tied to a test stand
}

void onLoopFinish ( void ) {
  Failsafe_enable ( CRASH );     // back on; the battery protection is not touched
}
```

> **Since API 1.8.8:** `Failsafe_enable ( X )` changes only X. Before, it also switched the other two off, so
> `Failsafe_enable ( CRASH )` silently removed the low-battery landing.

## Behaviour and limits

How long each setting lasts:

| Setting | Developer Mode off | Disarm | Reboot |
|---|---|---|---|
| Roll / pitch tilt ( `setDesiredAngle` ) | dropped, the drone levels | dropped | gone |
| Heading target ( `setDesiredAngle ( AG_YAW )`, `DesiredAngle_setRelative` ) | dropped, the heading is held | dropped | gone |
| Stick rates ( `setDesiredRate` ) | kept | kept | gone, unless the settings were saved meanwhile |
| PID gains ( `set_PIDProfile`, `setDefault_PIDProfile` ) | kept | kept | gone, unless the settings were saved meanwhile |
| Failsafe switches | kept | kept | all back on |
| Loop period ( `setUserLoopFrequency` ) | kept | kept | back to 100 ms |

- A Wi-Fi stall does not end any of these. It does re-run `onLoopStart ( )` and `onLoopFinish ( )`, so a call placed
  there runs again ( see [PlutoPilot.h](PlutoPilot) ).

## Known limitations

- In FW 3.15, the name `setUserLoopFrequency` and its header comment say "frequency in Hz", but the firmware uses the
  value as the period in milliseconds, as described above.
- In FW 3.15, these cases have not been flight-tested: a negative roll tilt ( left side down ); a pilot yaw during a
  relative turn; switching Developer Mode off in the middle of a turn; a Wi-Fi stall during a turn; HEADFREE with a
  heading target. Try them at a safe height before relying on them.

## Usage Example

Each example is a complete `PlutoPilot.cpp`. To use two of them together, merge the bodies of the hooks that have
the same name.

### Fly a square, then lean right for 1 s

Needs ALT HOLD and ANGLE mode on in the app, a magnetometer, and the drone already hovering when Developer Mode is
switched on.

```cpp
#include "PlutoPilot.h"

static uint32_t lastStep = 0;    // file level: not reset by onLoopStart ( ) re-runs
static uint8_t  step     = 0;

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
}

void onLoopStart ( void ) {
}

void plutoLoop ( void ) {
  if ( step < 4 && millis ( ) - lastStep >= 3000 ) {    // four turns of 90 degrees, 3 s apart
    DesiredAngle_setRelative ( AG_YAW, 90 );
    lastStep = millis ( );
    step++;
  } else if ( step == 4 && millis ( ) - lastStep >= 3000 ) {
    setDesiredAngle ( AG_ROLL, 50 );                      // lean 5 degrees right
    lastStep = millis ( );
    step     = 5;
  } else if ( step == 5 && millis ( ) - lastStep >= 1000 ) {
    setDesiredAngle ( AG_ROLL, 0 );                       // level again
    step = 6;
  }
}

void onLoopFinish ( void ) {
}
```

### Tune at power-up and read the gains back

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
  setUserLoopFrequency ( 50 );           // plutoLoop ( ) every 50 ms
  setDefault_PIDProfile ( );             // start from the firmware defaults
  PID roll = { 45, 10, 30 };             // example: roll P raised from 40
  set_PIDProfile ( PID_ROLL, &roll );
}

void onLoopStart ( void ) {
  PID roll;
  get_PIDProfile ( PID_ROLL, &roll );
  Monitor_Print ( "Roll P:", roll.p );
  Monitor_Print ( " I:", roll.i );
  Monitor_Println ( " D:", roll.d );
}

void plutoLoop ( void ) {
}

void onLoopFinish ( void ) {
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
