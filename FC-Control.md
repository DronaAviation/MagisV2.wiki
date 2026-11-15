# FC-Control.h

Flight status, flight modes and flight commands from user code: arm, take off, land, flip and disarm.

Included by `PlutoPilot.h`.

> **Flight commands go in `plutoLoop ( )`, once, behind a flag.** Never in `onLoopStart ( )` or `onLoopFinish ( )`:
> both run again every time the RC link stalls, which is normal over Wi-Fi. A `Command_Land` or `Command_DisArm` there
> lands the drone, or stops the motors in the air, at the first stall. See
> [One flight per ARM switch-on](#one-flight-per-arm-switch-on) and [PlutoPilot.h](PlutoPilot).

## Enumerations

### `flightstatus_e`

The statuses read by `FlightStatus_Get ( )` and `FlightStatus_Check ( )`. The number of a status is **not** its
priority: see [Flight status](#flight-status).

<!-- wiki-check: skip -->
```cpp
typedef enum {
  FS_ACCEL_GYRO_CALIBRATION = 0,    // accelerometer / gyro calibration running
  FS_MAG_CALIBARATION,              // 1: magnetometer not calibrated
  FS_LOW_BATTERY,                   // 2: battery at the warning level
  FS_INFLIGHT_LOW_BATTERY,          // 3: battery at the critical level
  FS_CRASHED,                       // 4: the crash detector has just disarmed the drone
  FS_SIGNAL_LOSS,                   // 5: RC link lost while armed
  FS_NOT_OK_TO_ARM,                 // 6
  FS_OK_TO_ARM,                     // 7
  FS_ARMED                          // 8
} flightstatus_e;
```

### `flight_mode_e`

The modes read by `FlightMode_Check ( )` and set by `FlightMode_Set ( )`. They come in three pairs, and setting one
mode of a pair turns the other off.

<!-- wiki-check: skip -->
```cpp
typedef enum {
  ANGLE,            // self-levelling ( pair: RATE )
  RATE,             // ANGLE off: the sticks set rotation rates ( acro )
  MAGHOLD,          // heading hold ( pair: HEADFREE )
  HEADFREE,         // the sticks act in a fixed direction, whatever way the drone points
  ATLTITUDEHOLD,    // altitude hold, on the barometer or the down laser ( pair: THROTTLE_MODE )
  THROTTLE_MODE     // altitude hold off: the stick sets the throttle
} flight_mode_e;
```

### `flip_direction_e`

<!-- wiki-check: skip -->
```cpp
typedef enum {
  BACK_FLIP    // the only flip
} flip_direction_e;
```

## Functions

### `flightstatus_e FlightStatus_Get ( void )`

Returns the most important status that is active, the first one in the [Flight status](#flight-status) table.
Several statuses can be active at once, for example crashed and not OK to arm.

Right after a disarm ( a landing, `Command_DisArm ( )` ) with the ARM switch still on, one read can find no status
active: it then returns 0xFFFF, which matches no `FS_` value. Treat that as not armed.

The app shows the same status, except that while armed it is told low battery instead of critical ( the app would
switch ARM off on critical ).

> **Since API 1.8.4:** a crash reads `FS_CRASHED` and the battery levels read `FS_LOW_BATTERY` /
> `FS_INFLIGHT_LOW_BATTERY`. Before, these three came back as each other's values.

```cpp
void plutoLoop ( void ) {
  flightstatus_e status = FlightStatus_Get ( );
  if ( status == FS_INFLIGHT_LOW_BATTERY ) {
    Monitor_Println ( "Battery critical" );
  }
}
```

### `bool FlightStatus_Check ( flightstatus_e status )`

Returns `true` if that one status is active, whatever its priority, and `false` for a value that is not a
`flightstatus_e`. Use it to test arming: `FlightStatus_Check ( FS_ARMED )` is `true` while armed even when
`FlightStatus_Get ( )` returns `FS_LOW_BATTERY`.

`FS_CRASHED` is cleared about 0.3 s after the crash disarm, as soon as the drone is level, so read it on every
`plutoLoop ( )` and keep your own flag if you need it longer:

```cpp
static bool crashed = false;    // file level, so it survives onLoopStart ( ) re-runs

void plutoLoop ( void ) {
  if ( FlightStatus_Check ( FS_CRASHED ) ) {    // active for about 0.3 s once the drone is level
    crashed = true;
  }
  if ( FlightStatus_Check ( FS_ARMED ) ) {
    crashed = false;
  }
  if ( crashed ) {
    Monitor_Println ( "Crashed: check the drone before arming" );
  }
}
```

> **Since API 1.8.4:** `FS_CRASHED`, `FS_LOW_BATTERY` and `FS_INFLIGHT_LOW_BATTERY` test the status they name.

### `bool FlightMode_Check ( flight_mode_e MODE )`

Returns `true` if the mode is active. `RATE` is `true` whenever `ANGLE` is off, and `THROTTLE_MODE` whenever altitude
hold is off.

```cpp
void plutoLoop ( void ) {
  if ( FlightMode_Check ( ATLTITUDEHOLD ) ) {
    Monitor_Println ( "Altitude hold on" );
  }
}
```

### `void FlightMode_Set ( flight_mode_e MODE )`

Turns a mode on at once, and the other mode of its pair off: `ANGLE` / `RATE`, `MAGHOLD` / `HEADFREE`,
`ATLTITUDEHOLD` / `THROTTLE_MODE`.

- **It overrides the app's switch, with one gap.** The firmware reads the app's switches on every RC frame and
  applies your choice again on the flight loops between your `plutoLoop ( )` ticks. On a tick that follows an RC frame,
  the app's switch wins for that one flight loop, unless your `plutoLoop ( )` itself calls `FlightMode_Set ( )`, which
  runs before the flight control of that loop. **Call it at the start of every `plutoLoop ( )` tick**, or set the app's
  switch the same way.
- With `MAGHOLD` set and the app's MAG switch off, each such gap drops the held heading to where the nose points.
- **It is kept until you set the other mode of the pair, or until power-off.** There is no call that hands the mode
  back to the app's switch. The choice is applied again in every later Developer Mode session, from its first
  `plutoLoop ( )` tick on. While Developer Mode is off, the app's switches work as usual.

> **Not available in FW 3.15 for `ATLTITUDEHOLD` and `THROTTLE_MODE`:** altitude hold switched on from code starts
> without resetting its height target, and while the app's ALT HOLD switch is off the firmware switches it off again on
> every RC frame, so the drone can sink instead of holding its height. Switch ALT HOLD from the app, before take-off, and
> check it with `FlightMode_Check ( ATLTITUDEHOLD )`.

Setting the same mode again does no harm, so call it first thing in every tick:

```cpp
void plutoLoop ( void ) {
  FlightMode_Set ( ANGLE );            // self-levelling, applied again every tick: no gap for the app's switch
}
```

### `void Command_TakeOff ( uint16_t height = 150 )`

Takes off, climbs `height` cm ( 100 to 250 ) and holds it. Fly it with **ALT HOLD on**: with altitude hold off the
take-off has no height to fly to.

- **Disarmed:** it waits until the ARM switch is on **and the throttle stick is centred**, then arms the drone and
  climbs.
- **Already armed** ( by `Command_Arm ( )` or the ARM switch ): it climbs if it comes within 3 s of arming, or while the
  drone idles on the floor after the ARM switch armed it with the stick at the bottom.
- **In the air** ( more than 3 s after arming ): it sets no height. To climb from where the drone is, use
  `DesiredPosition_setRelative ( Z, cm )` ( see [FC-Config.h](FC-Config) ).
- **Once per arm.** A second take-off in the same flight is ignored; after a disarm it works again.
- **The throttle must be centred** ( 1460 to 1540, the altitude-hold deadband ) when the height is set. On a drone
  that is already armed, an off-centre stick uses the take-off up with no height.
- **Dropped** if the ARM switch is on but arming is refused for 2 s ( calibrating, critical battery ), and at a
  Developer Mode switch-off while it is still waiting. **Ignored** while a landing is in progress.
- **The height** is measured from the current height on the barometer, and from the floor with the down laser
  ( `XRanging.initAlt ( )` ). A 100 cm climb takes about 2 to 2.5 s.

The full once-per-ARM pattern is the [Usage Example](#one-flight-per-arm-switch-on). Arming first and taking off
within 3 s also works:

```cpp
static bool flown = false;    // once per ARM switch-on

void plutoLoop ( void ) {
  if ( ! App_isArmSwitchOn ( ) ) {
    flown = false;
    return;
  }
  if ( ! flown && Command_Arm ( ) ) {
    flown = true;
    Command_TakeOff ( 120 );    // within 3 s of arming: climbs 120 cm
  }
}
```

> **Since API 1.7.0:** a take-off right after `Command_Arm ( )` climbs ( it used to skim the floor ), the height is
> set once per arm and only with the stick centred, and a take-off that cannot arm is dropped instead of waiting for
> ever.

### `void Command_Land ( uint8_t landSpeed = 105 )`

Descends, confirms touchdown and disarms. Accepted only while the drone is armed, no other command is running and no
flip is in progress; otherwise the call is ignored.

- **The descent.** The throttle starts at 1305 - `landSpeed` and is lowered steadily to 1150. In ALT HOLD the descent
  rate is ( 1500 - throttle ) / 4 cm/s, at most 100 cm/s.

  | `landSpeed` | Start | Descent at the start |
  |---|---|---|
  | 5 | 1300 | about 50 cm/s, like the RC-loss landing |
  | 105 ( default ) | 1200 | about 75 cm/s |

- **Touchdown** is confirmed when the descent has stopped at a low throttle for 300 ms, and never earlier than 1 s after
  the start. A firm impact disarms the drone at once. After 30 s the landing disarms the drone wherever it is.
- **It cannot be interrupted** from user code except by `Command_DisArm ( )`: `Command_TakeOff` and `Command_Flip` are
  ignored until the drone has disarmed.

A repeated `Command_Land` is ignored while the landing runs and once the drone is disarmed, so calling it on every
tick while your condition holds is safe, and it retries by itself after a flip:

```cpp
void plutoLoop ( void ) {
  // Land at the battery warning level, before the firmware's own landing at critical.
  if ( FlightStatus_Check ( FS_ARMED ) && FlightStatus_Check ( FS_LOW_BATTERY ) ) {
    Command_Land ( 5 );    // gentle: about 50 cm/s
  }
}
```

> **Since API 1.7.0:** touchdown needs at least 1 s of landing ( the default landing could disarm in the air ), and a
> landing sent during a flip is ignored.

### `void Command_Flip ( flip_direction_e direction )`

Starts a back flip. It runs only in MAG ( heading hold ) mode and when no flip is in progress; otherwise it is ignored.
It is also ignored while a landing is in progress. A flip ends after at most 8 s: in level flight if the drone is within
70 degrees of level, otherwise the drone is disarmed. `Command_Land` sent during a flip is ignored, so send it again
afterwards.

Flip only in the air, with room around and above the drone:

```cpp
static bool     flipped = false;    // once per ARM switch-on
static uint32_t armedAt = 0;

void plutoLoop ( void ) {
  if ( ! App_isArmSwitchOn ( ) ) {
    flipped = false;
    armedAt = 0;
    return;
  }
  if ( ! FlightStatus_Check ( FS_ARMED ) ) {
    return;
  }
  if ( armedAt == 0 ) {
    armedAt = millis ( );
  }
  // Wait 5 s after arming, so a take-off has finished: a flip would replace it. Then flip
  // once, at least 100 cm up, in MAG mode.
  if ( ! flipped && millis ( ) - armedAt > 5000 && FlightMode_Check ( MAGHOLD )
       && Estimate_Get ( Position, Z ) >= 100 ) {
    Command_Flip ( BACK_FLIP );
    flipped = true;
  }
}
```

> **Since API 1.7.0:** a flip that never finishes ends after 8 s, and a flip sent during a landing is ignored.

### `bool Command_Arm ( void )`

Arms the drone now, if the ARM switch is on and arming is allowed: the drone is calibrated and the battery is not
critical. With the battery OK, arming is allowed again right after a landing, with the ARM switch still on. Returns
`true` when the drone is armed. A `Command_TakeOff` within 3 s still climbs ( see the example under
`Command_TakeOff` ).

Arm once per ARM switch-on, from `plutoLoop ( )`, never from `onLoopStart ( )`: a re-run after a Wi-Fi stall would
re-arm the drone after a landing.

### `bool Command_DisArm ( void )`

Disarms the drone at once, **in the air too: the motors stop and the drone falls**. To come down, use `Command_Land`.
Returns `true` when the drone is disarmed.

```cpp
static uint32_t armedAt     = 0;
static bool     leftFloor   = false;
static bool     sawDisarmed = false;    // only act on an arm this code has seen happen

void plutoLoop ( void ) {
  if ( ! FlightStatus_Check ( FS_ARMED ) ) {
    armedAt     = 0;
    leftFloor   = false;
    sawDisarmed = true;
    return;
  }
  if ( ! sawDisarmed ) {
    return;    // already armed when Developer Mode came on: it may be flying
  }
  if ( armedAt == 0 ) {
    armedAt = millis ( );
  }
  if ( Estimate_Get ( Position, Z ) > 30 ) {
    leftFloor = true;    // it has flown: from now on, never disarm it here
  }
  // Armed for 5 s and never left the floor: stop the idling motors.
  if ( ! leftFloor && millis ( ) - armedAt > 5000 ) {
    Command_DisArm ( );
  }
}
```

### `void setheadFreeModeHeading ( int16_t heading )`

Sets the "forward" direction for HEADFREE mode, as a compass heading in degrees ( 0 to 359, the same scale as the
drone's heading ). It takes effect **at the next arm**; until it is called, HEADFREE uses the direction the drone faces
when it is armed. It is kept until power-off. The app's head-adjust switch can still take a new direction in flight,
and so does switching ALT HOLD on in flight: HEADFREE then takes the direction the drone faces at that moment.

```cpp
void onLoopStart ( void ) {
  setheadFreeModeHeading ( 90 );    // from the next arm, "forward" is heading 90
}
```

## Flight status

`FlightStatus_Get ( )` returns the first active status in this table.

| Priority | Status | Value | Active when |
|---|---|---|---|
| 1 | `FS_ACCEL_GYRO_CALIBRATION` | 0 | the accelerometer or gyro calibration is running |
| 2 | `FS_MAG_CALIBARATION` | 1 | the magnetometer is not calibrated ( arming is refused ). Never with an ELRS receiver |
| 3 | `FS_CRASHED` | 4 | the crash detector has just disarmed the drone |
| 4 | `FS_LOW_BATTERY` | 2 | the battery is at the warning level |
| 5 | `FS_INFLIGHT_LOW_BATTERY` | 3 | the battery is at the critical level |
| 6 | `FS_SIGNAL_LOSS` | 5 | the RC link was lost while armed: the drone lands |
| 7 | `FS_NOT_OK_TO_ARM` | 6 | disarmed, and at the last check with the ARM switch off the drone was not level or not calibrated |
| 8 | `FS_OK_TO_ARM` | 7 | disarmed with the RC link up |
| 9 | `FS_ARMED` | 8 | armed |

**Compare statuses by name, never with `<` or `>`:** `FS_CRASHED` is 4 but outranks `FS_LOW_BATTERY` ( 2 ).

- **Crashed.** The crash detector runs while armed in ANGLE mode, not during a flip, with the crash failsafe on ( the
  default, see [FC-Config.h](FC-Config) ). It disarms the drone when it tilts past 70 degrees or takes a hard impact.
  `FS_CRASHED` is cleared about 0.3 s after the disarm, as soon as the drone is level.
- **Battery.** Both battery statuses need the in-flight low-battery failsafe on ( the default ). Once the critical
  level is confirmed, the drone lands, `FS_INFLIGHT_LOW_BATTERY` is reported again after the landing, and arming is
  refused until the battery is changed ( see [BMS.h](BMS) ).
- **OK to arm is not a full check.** With the ARM switch on, `FS_OK_TO_ARM` can be active on a drone that is not level,
  and `FS_NOT_OK_TO_ARM` can stay active from the last ARM-off check. Arming does not use these two statuses.
- **Signal loss.** Your code runs only while the RC link is live, so it sees `FS_SIGNAL_LOSS` only when the link comes
  back during the RC-loss landing, or for about 0.2 s after it.

## Behaviour and limits

- **Commands are queued.** Each call records the request and the firmware carries it out at the end of the loop. One
  command runs at a time. A second `Command_TakeOff` while one is waiting is ignored, so the first height stays. A
  `Command_Flip` replaces a take-off that is still waiting for the ARM switch.
- **After a landing the drone can take off again at once.** With the battery OK, arming is allowed again right after
  the landing's disarm, even with the ARM switch still on. A take-off or `Command_Arm ( )` sent then re-arms the drone
  and climbs. Only your code can prevent this: send them once per ARM switch-on.
- **Do not call `Command_TakeOff` on every tick.** It is ignored during the flight, but after a landing it takes off
  again.
- **Landings by the firmware** ( RC loss, critical battery ) cannot be interrupted from user code either.
- **The app's take-off button** follows the same rules, except that switching Developer Mode off does not drop it.

## Known limitations

- In FW 3.15, `FlightMode_Set ( ATLTITUDEHOLD )` and `FlightMode_Set ( THROTTLE_MODE )` are not available: switch
  ALT HOLD from the app ( see `FlightMode_Set` above ).

## Usage Example

Each example is a complete `PlutoPilot.cpp`. To use two of them together, merge the bodies of the hooks that have
the same name.

### One flight per ARM switch-on

Take off, hover for 10 s and land, once each time the ARM switch is turned on. The flags live at file level, not in
`onLoopStart ( )`, because `onLoopStart ( )` runs again after every Wi-Fi stall.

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

### Report the flight status

Prints the status when it changes, and remembers a crash until the next arm.

```cpp
#include "PlutoPilot.h"

static bool           crashed    = false;
static flightstatus_e lastStatus = FS_ARMED;

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
}

void onLoopStart ( void ) {
}

void plutoLoop ( void ) {
  flightstatus_e status = FlightStatus_Get ( );
  if ( status != lastStatus ) {
    Monitor_Println ( "Status: ", ( int ) status );    // compare by name: the value is not the priority
    lastStatus = status;
  }
  if ( FlightStatus_Check ( FS_CRASHED ) ) {
    crashed = true;
  }
  if ( FlightStatus_Check ( FS_ARMED ) ) {
    crashed = false;
  }
  if ( crashed ) {
    Monitor_Println ( "Crashed: check the drone before arming" );
  }
}

void onLoopFinish ( void ) {
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
