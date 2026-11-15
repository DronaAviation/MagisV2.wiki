# Status-LED.h

Switch the three onboard LEDs ( red, green, blue ) from your code, and stop or resume the firmware's status pattern
that normally drives them.

Included by `PlutoPilot.h`.

> For an addressable WS2812B LED strip, see [RGB-LED.h](RGB-LED) instead. `Set_LED ( )` does not touch the strip.

## Enumerations

### `led_status_e`

Selects what `Set_LED ( )` acts on: one of the three onboard LEDs, or `STATUS`, the firmware's status pattern.

<!-- wiki-check: skip -->
```cpp
typedef enum {
  GREEN,     // onboard green LED
  BLUE,      // onboard blue LED
  RED,       // onboard red LED
  STATUS     // the firmware status pattern, not an LED
} led_status_e;
```

### `led_state_e`

<!-- wiki-check: skip -->
```cpp
typedef enum {
  OFF = 0,
  ON,
  TOGGLE     // flips an LED; does nothing on STATUS
} led_state_e;
```

> **Internal:** `LedStatusState` is `true` while the status pattern runs. Change it only through
> `Set_LED ( STATUS, ... )`.

## The status pattern

The firmware shows the drone's state on the three LEDs, Developer Mode or not. Every 100 to 120 ms it writes the
LEDs again:

| Drone state | LEDs |
|---|---|
| Ready to arm, RC connected | green |
| Not ready to arm, RC connected | red, blinking |
| Armed, RC connected | blue |
| No RC link yet | green, green + blue, all three, off, in turn |
| Low battery | red, solid or blinking |
| RC link lost | blue, blinking |
| Crash | green and red, in turn |
| Calibrating the accelerometer | red + blue, blinking |
| Calibrating the magnetometer | red + green, blinking or alternating with blue |

**While the pattern runs, it overwrites your LEDs**: a `Set_LED ( RED, ON )` shows for at most about 100 ms, until the
pattern's next step. To drive the LEDs yourself, stop the pattern first with `Set_LED ( STATUS, OFF )`.

## Functions

### `void Set_LED ( led_status_e _led_status, led_state_e _state )`

On `GREEN`, `BLUE` or `RED`: switches that LED `ON` or `OFF`, or flips it with `TOGGLE`. It acts at once.

On `STATUS`:

- `OFF` stops the status pattern and switches all three LEDs off. The LEDs are then yours.
- `ON` resumes the pattern from its next step.

The pattern stays stopped until `Set_LED ( STATUS, ON )` or a power cycle: switching Developer Mode off does not
resume it, so call `Set_LED ( STATUS, ON )` in `onLoopFinish ( )`.

> **Not available in FW 3.15:** `Set_LED ( STATUS, TOGGLE )` does nothing. Use `Set_LED ( STATUS, OFF )` and
> `Set_LED ( STATUS, ON )`.

```cpp
void onLoopStart ( void ) {
  Set_LED ( STATUS, OFF );    // stop the status pattern; all three LEDs off
  Set_LED ( GREEN, ON );      // now stays on
}

void onLoopFinish ( void ) {
  Set_LED ( STATUS, ON );     // the status pattern again
}
```

## Behaviour and limits

- **While the pattern is stopped, the onboard LEDs show no drone state**: low battery, RC link lost and "not ready to
  arm" are not shown. Resume the pattern in `onLoopFinish ( )`. That hook also runs when the RC link stalls, so the
  pattern shows the stall, and `onLoopStart ( )` stops it again when the link returns.
- `STATUS` only concerns the three onboard LEDs. An RGB LED strip has its own status display ( `RGB_Control ( )` on
  [RGB-LED.h](RGB-LED) ).
- The LEDs can be switched from any hook. Writes made in `plutoInit ( )` are overwritten within about 100 ms, since
  the pattern is running then.

## Known limitations

- In FW 3.15, `Set_LED ( STATUS, TOGGLE )` does nothing ( see above ).

## Usage Example

Each example is a complete `PlutoPilot.cpp`. To use two of them together, merge the bodies of the hooks that have
the same name.

### Your own LED signals while Developer Mode is on

Blue while armed, green once above 1 m, red blinking otherwise; the status pattern comes back when Developer Mode goes
off.

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
}

void onLoopStart ( void ) {
  Set_LED ( STATUS, OFF );    // the LEDs are ours now, all off
}

void plutoLoop ( void ) {
  if ( ! FlightStatus_Check ( FS_ARMED ) ) {
    Set_LED ( BLUE, OFF );
    Set_LED ( GREEN, OFF );
    Set_LED ( RED, TOGGLE );                     // blinks: one flip per plutoLoop tick
  } else {
    Set_LED ( RED, OFF );
    Set_LED ( BLUE, ON );                        // armed
    if ( Estimate_Get ( Position, Z ) > 100 ) {  // cm
      Set_LED ( GREEN, ON );
    } else {
      Set_LED ( GREEN, OFF );
    }
  }
}

void onLoopFinish ( void ) {
  Set_LED ( STATUS, ON );     // hand the LEDs back to the status pattern
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
