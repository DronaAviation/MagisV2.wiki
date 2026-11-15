# Debugging.h

Print text and numbers from your code to the PlutoMonitor window of the Pluto app with `Monitor_Print ( )` and
`Monitor_Println ( )`.

Included by `PlutoPilot.h`.

> For text on an OLED display, see [Oled.h](Oled).

## Functions

| Function | Prints |
|---|---|
| `Monitor_Print ( msg )` | a text |
| `Monitor_Println ( msg )` | a text, then a line end |
| `Monitor_Print ( tag, number )` | a tag and a whole number ( `int` ) |
| `Monitor_Println ( tag, number )` | a tag and a whole number, then a line end |
| `Monitor_Print ( tag, number, precision )` | a tag and a decimal number ( `double` ) with `precision` digits after the point |
| `Monitor_Println ( tag, number, precision )` | a tag and a decimal number, then a line end |

### `void Monitor_Print ( const char *msg )`

### `void Monitor_Println ( const char *msg )`

Prints `msg`, a text ending in `'\0'` as every string literal does. A `NULL` pointer counts as an empty text. Texts longer than
255 characters are cut, but keep them short ( see [How much you can print](#how-much-you-can-print) ).

```cpp
void onLoopStart ( void ) {
  Monitor_Println ( "Test 3: hover at 1 m" );
}
```

### `void Monitor_Print ( const char *tag, int number )`

### `void Monitor_Println ( const char *tag, int number )`

Prints `tag` and then `number`, with no space between them. Every `int` prints in full, -2147483648 to 2147483647.
Cast other integer types to `int`: `( int ) millis ( )`. An unsigned value above 2147483647 prints as negative.

```cpp
void plutoLoop ( void ) {
  Monitor_Println ( "Roll ddeg:", ( int ) Estimate_Get ( Angle, AG_ROLL ) );
}
```

### `void Monitor_Print ( const char *tag, double number, uint8_t precision )`

### `void Monitor_Println ( const char *tag, double number, uint8_t precision )`

Prints `tag` and then `number` with `precision` digits after the point.

| `precision` | Prints | 3.14159 prints |
|---|---|---|
| 0 | no decimal point | `3` |
| 1 to 4 | that many digits after the point | `3.1`, `3.14`, `3.142`, `3.1416` |
| 5 or more | 4 digits, as 4 | `3.1416` |

- **Rounding:** the last digit is rounded half away from zero. `2.5` at 0 digits prints `3`, `-2.5` prints `-3`, and
  `1.99999` at 2 digits prints `2.00`.
- **Small negative values keep their sign:** `-0.0001` at 2 digits prints `-0.00`.
- **Range:** -4294967040 to 4294967040. Beyond that the number prints as `overflow`, a NaN as `not a number`, and plus
  or minus infinity as `infinite`.
- A `float` can be passed as it is: it converts to `double` without a warning. A `float` holds about 7 significant
  digits, so on large values the last decimals mean nothing.

> **Since API 1.8.9:** every digit after the point is printed ( `3.14159` at 3 digits prints `3.142` ), and
> `precision` is limited to 4.

```cpp
void plutoLoop ( void ) {
  float volts = ( float ) Bms_Get ( Voltage ) / 1000.0f;    // mV to V
  Monitor_Println ( "Batt V:", ( double ) volts, 2 );        // Batt V:3.95
}
```

### `void BlackBox_setVar ( char *varName, int32_t &reference )`

> **Not available in FW 3.15:** the Black Box logger is not built into this firmware, so the function does not exist
> and a call does not compile. Print the value with `Monitor_Println ( )` instead.

## How the output looks in PlutoMonitor

- **Every call shows on its own line**, with the time it arrived: `Monitor_Print ( "a:", 1 )` then
  `Monitor_Println ( " b:", 2 )` shows two lines, `a:1` and `b:2`. One value per call, named in its tag, reads best.
- The tag and the number are joined with no space: `Monitor_Print ( "Alt:", 57 )` shows `Alt:57`. Leading spaces in a
  tag are not shown.
- The line end that `Monitor_Println ( )` sends does not show as an empty line.

## How much you can print

The prints share the link that carries the app's own messages, through a 256-byte send buffer. If one
`plutoLoop ( )` tick prints more than the link can take, the buffer overflows: the start of a line is lost, or the
app's messages are corrupted and **the app disconnects**.

**Keep everything one `plutoLoop ( )` tick prints under about 130 bytes** with the app connected. In tests, 115 to
135 bytes per tick ran clean and about 180 bytes disconnected the app. The bytes of each call:

| Call | Bytes |
|---|---|
| `Monitor_Print ( msg )` | 4 + the length of `msg` |
| `Monitor_Print ( tag, number )` | 5 + the length of `tag` + the digits, + 1 for a minus sign |
| `Monitor_Print ( tag, number, precision )` | 5 + the length of `tag` + the digits before the point + `precision`, + 1 for the point if `precision` is above 0, + 1 for a minus sign |
| any `Monitor_Println ( )` | the same as its `Monitor_Print ( )`, + 5 for the line end |

For example, `Monitor_Print ( "Alt cm:", 57 )` is 5 + 7 + 2 = **14 bytes**, and
`Monitor_Println ( " Batt V:", 3.95, 2 )` is 5 + 8 + 1 + 2 + 1 + 5 = **22 bytes**.

- **The budget was measured at the default 100 ms `plutoLoop ( )` period.** With a shorter period
  ( `setUserLoopFrequency ( )` on [FC-Config.h](FC-Config) ), print less per tick, or print only every few ticks.
- **A call sends at most 255 characters** of tag and number together; a longer tag is shortened so the number still
  fits. That is a limit of the message format, not a safe length: a 255-character call is 259 bytes, more than the
  whole send buffer. Keep tags to a few characters.

## Behaviour and limits

- **Print in `plutoLoop ( )`.** Prints in `plutoInit ( )` are lost: the app is not connected yet at power-up.
- **Prints in `onLoopStart ( )` and `onLoopFinish ( )` repeat at every RC link stall**, since both hooks run again
  then. A line printed there is a useful marker in a log, but it is not a once-only message.

## Known limitations

- **A decimal number with no `precision` prints as a whole number.** `Monitor_Print ( "v:", 3.7f )` has two arguments,
  so it calls the `int` version and prints `v:3`. The build warns, but the drone prints the wrong value. Always pass the
  precision: `Monitor_Print ( "v:", 3.7, 1 )`.
- In FW 3.15, `BlackBox_setVar ( )` is not available ( see above ).

## Usage Example

### A telemetry line every tick

About 50 bytes per tick: altitude and vertical speed as whole numbers, the battery with 2 decimals.

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
}

void onLoopStart ( void ) {
  Monitor_Println ( "== START" );                                          // 4 + 8 + 5 = 17 bytes
}

void plutoLoop ( void ) {
  float volts = ( float ) Bms_Get ( Voltage ) / 1000.0f;                   // mV to V

  Monitor_Print ( "alt:", ( int ) Estimate_Get ( Position, Z ) );         // 5 + 4 + up to 4 = 13
  Monitor_Print ( " vz:", ( int ) Estimate_Get ( Velocity, Z ) );         // 5 + 4 + up to 4 = 13
  Monitor_Println ( " V:", ( double ) volts, 2 );                          // 5 + 3 + 4 + 5 = 17
}

void onLoopFinish ( void ) {
  Monitor_Println ( "== STOP" );                                           // also shows at an RC link stall
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
