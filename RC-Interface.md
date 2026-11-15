# RC-Interface.h

Read the RC channels and the commands the flight controller computes from the sticks, override roll, pitch, yaw and
throttle from user code, and read the app's heading and the ARM switch.

Included by `PlutoPilot.h`.

## Enumerations

### `rc_channel_e`

<!-- wiki-check: skip -->
```cpp
typedef enum {
  RC_ROLL,        // 0
  RC_PITCH,       // 1
  RC_YAW,         // 2
  RC_THROTTLE,    // 3
  RC_AUX1,        // 4: AUX switches ( ARM, flight modes, Developer Mode, see RxConfig.h )
  RC_AUX2,        // 5
  RC_AUX3,        // 6
  RC_AUX4,        // 7
  RC_USER1,       // 8
  RC_USER2,       // 9
  RC_USER3        // 10
} rc_channel_e;
```

## Functions

### `int16_t RcData_Get ( rc_channel_e CHANNEL )`

The received value of one channel, 1000 to 2000 ( 1500 centred for the sticks ), before any curve. Use it for the AUX
switches and the raw sticks.

The throttle can differ from the pilot's stick: a throttle override from `RcCommand_Set ( )`, a landing and the
altitude limit all write into the throttle channel.

```cpp
void plutoLoop ( void ) {
  Monitor_Print ( "AUX2:", RcData_Get ( RC_AUX2 ) );
  Monitor_Println ( " Thr:", RcData_Get ( RC_THROTTLE ) );
}
```

### `int16_t *RcData_Get ( void )`

> **Not available in FW 3.15:** it returns NULL, so reading through the pointer gives unrelated numbers. Use
> `RcData_Get ( channel )` for each channel instead.

### `int16_t *RcCommand_Get ( void )`

The four primary commands, as computed from the pilot's sticks, as one array indexed by `RC_ROLL`, `RC_PITCH`,
`RC_YAW` and `RC_THROTTLE`. The pointer is never NULL.

| Element | Value | Range ( default settings ) |
|---|---|---|
| `[ RC_ROLL ]`, `[ RC_PITCH ]` | 1500 + the command | 1500 centred, about 1050 / 1950 at full stick; about 860 to 2140 in HEADFREE |
| `[ RC_YAW ]` | 1500 + the command | 1500 centred, 1000 / 2000 at full stick |
| `[ RC_THROTTLE ]` | the throttle command | 1100 to 2000: the throttle channel through the throttle curve |

- **Signs.** Roll and pitch keep the stick's sign: a roll or pitch channel above 1500 reads above 1500. **Yaw is
  inverted:** yaw stick right reads below 1500.
- **Stick curve.** Roll and pitch go through the rate and expo curve, so half stick reads only about 1500 +/- 120.
- **One shared array**, refilled on every call. Read or copy what you need before the next call, and do not write to
  it.
- **Roll, pitch and yaw are the pilot's sticks** when read before your first `RcCommand_Set ( )` in that call: a set
  writes its value at once, so a read after it returns your own value.
- **Throttle** is normally the stick, but it shows the landing throttle during a landing, at most 1500 above the
  altitude limit, and your own throttle override. Every landing, the RC-loss landing included, shows the landing
  throttle. In ALT HOLD it is not the hover
  throttle: altitude hold writes that after your code has run.

```cpp
void plutoLoop ( void ) {
  int16_t *rc = RcCommand_Get ( );
  Monitor_Print ( "R:", ( int ) rc [ RC_ROLL ] );
  Monitor_Print ( " P:", ( int ) rc [ RC_PITCH ] );
  Monitor_Print ( " Y:", ( int ) rc [ RC_YAW ] );
  Monitor_Println ( " T:", ( int ) rc [ RC_THROTTLE ] );
}
```

> **Since API 1.8.3:** it links and returns the four commands. Before, it was an undefined reference, and the version
> that existed returned NULL.

### `int16_t RcCommand_Get ( rc_channel_e CHANNEL )`

One command: 1500 + the command for `RC_ROLL`, `RC_PITCH` and `RC_YAW`, with the ranges and signs above. It returns 0
for any channel after `RC_THROTTLE`. **Do not use it for `RC_THROTTLE`** ( see
[Known limitations](#known-limitations) ): use `RcCommand_Get ( ) [ RC_THROTTLE ]`.

```cpp
void plutoLoop ( void ) {
  if ( RcCommand_Get ( RC_YAW ) < 1400 ) {    // yaw right reads below 1500
    Monitor_Println ( "Yaw stick right" );
  }
}
```

### `void RcCommand_Set ( rc_channel_e CHANNEL, int16_t rcValue )`

Overrides one of `RC_ROLL`, `RC_PITCH`, `RC_YAW`, `RC_THROTTLE`. `rcValue` is a stick value, clamped to 1000 to 2000,
1500 centred. Channels after `RC_THROTTLE` are ignored.

- **It is not sticky.** The override is dropped unless it is set again within 250 ms, or within two `plutoLoop ( )`
  periods if that is longer. Call it on every `plutoLoop ( )` for as long as you want the channel, and stop calling it
  to hand the channel back.
- **The pilot keeps authority.** The override is cross-faded against the pilot's stick by how far it is deflected: the
  override alone with the stick centred, a mix with the stick partly deflected, and the pilot alone at 200 counts off
  centre ( a little under half stick ). For the throttle, deflection is measured from where the stick sat when the
  override started, since it does not self-centre.
- **It acts only while Developer Mode runs.** Every override is dropped when the RC link stalls and when Developer Mode
  is switched off.
- **Yaw** uses the same convention as `RcCommand_Get ( )`: `RcCommand_Set ( RC_YAW, 1600 )` asks for the same turn as
  yaw stick left. Do not combine a yaw override with a heading target ( see [FC-Config.h](FC-Config) ).
- **The throttle override has no effect while any landing runs** ( `Command_Land`, the RC-loss or the low-battery
  landing ).
- **With object avoidance enabled** ( [XRanging.h](XRanging), [X1Ranging.h](X1Ranging) ), avoidance writes roll and
  pitch through the same path, so it replaces your roll and pitch overrides.

```cpp
void plutoLoop ( void ) {
  // Once airborne, hold the yaw stick centred. Re-sent on every call; the pilot can still
  // turn with more than half stick, and the override ends at once when this stops calling.
  if ( FlightStatus_Check ( FS_ARMED ) && Estimate_Get ( Position, Z ) > 50 ) {
    RcCommand_Set ( RC_YAW, 1500 );
  }
}
```

### `void RcCommand_Set ( int16_t *rcValueArray )`

Overrides all four channels at once from an array of four values: roll, pitch, yaw, throttle. The same rules apply.
**It always sets the throttle too**: to leave a channel to the pilot, use the one-channel form instead.

```cpp
void plutoLoop ( void ) {
  // Airborne in ALT HOLD: centred sticks and a centred throttle mean "level, hold the height".
  if ( FlightMode_Check ( ATLTITUDEHOLD ) && FlightStatus_Check ( FS_ARMED )
       && Estimate_Get ( Position, Z ) > 50 ) {
    int16_t centred [ 4 ] = { 1500, 1500, 1500, 1500 };
    RcCommand_Set ( centred );
  }
}
```

Never send a centred throttle in THROTTLE mode ( ALT HOLD off ): there it is half throttle, and the drone climbs.

### `int16_t App_getAppHeading ( void )`

The heading the Pluto app last sent, in degrees. 0 until the app has sent one.

```cpp
void plutoLoop ( void ) {
  Monitor_Println ( "App heading:", App_getAppHeading ( ) );
}
```

### `bool App_isArmSwitchOn ( void )`

`true` while the ARM switch is on ( the ARM button in the app, or the ARM channel set in `plutoRxConfig ( )` ), whether
or not the drone is armed. Use it to send a flight command once per ARM switch-on ( see
[FC-Control.h](FC-Control#one-flight-per-arm-switch-on) ).

```cpp
void plutoLoop ( void ) {
  if ( App_isArmSwitchOn ( ) && ! FlightStatus_Check ( FS_ARMED ) ) {
    Monitor_Println ( "ARM switch on, not armed yet" );
  }
}
```

## Known limitations

- In FW 3.15, `RcCommand_Get ( RC_THROTTLE )` reads 2600 to 3500: it adds 1500 to a throttle that is already 1100 to
  2000. Use `RcCommand_Get ( ) [ RC_THROTTLE ]`, or subtract 1500.
- In FW 3.15, `RcData_Get ( )` with no argument returns NULL ( see above ).

## Usage Example

Each example is a complete `PlutoPilot.cpp`. To use two of them together, merge the bodies of the hooks that have
the same name.

### Stick monitor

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
  int16_t *rc = RcCommand_Get ( );
  Monitor_Print ( "R:", ( int ) rc [ RC_ROLL ] );
  Monitor_Print ( " P:", ( int ) rc [ RC_PITCH ] );
  Monitor_Print ( " Y:", ( int ) rc [ RC_YAW ] );
  Monitor_Print ( " T:", ( int ) rc [ RC_THROTTLE ] );
  Monitor_Println ( " ARM:", App_isArmSwitchOn ( ) ? 1 : 0 );
}

void onLoopFinish ( void ) {
}
```

### Nudge right once, when airborne

```cpp
#include "PlutoPilot.h"

static uint32_t nudgeStart = 0;    // file level: not reset by onLoopStart ( ) re-runs
static bool     nudged     = false;

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
}

void onLoopStart ( void ) {
}

void plutoLoop ( void ) {
  if ( nudged ) {
    return;    // once per power-up
  }
  // Only once the drone is armed and at least 50 cm up
  if ( ! FlightStatus_Check ( FS_ARMED ) || Estimate_Get ( Position, Z ) < 50 ) {
    return;
  }
  if ( nudgeStart == 0 ) {
    nudgeStart = millis ( );
  }
  if ( millis ( ) - nudgeStart < 1000 ) {
    RcCommand_Set ( RC_ROLL, 1550 );    // a gentle roll right, re-sent on every call for 1 s
  } else {
    nudged = true;                      // stop calling: roll goes back to the pilot
  }
}

void onLoopFinish ( void ) {
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
