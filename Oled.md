# Oled.h

Draw text, numbers, shapes and ready-made displays ( eyes, sticks, attitude lines ) on a 128 x 64 I2C OLED display,
or print text on the firmware's own status screen.

Included by `PlutoPilot.h`.

## How the display works

- **Two owners.** In `System` mode the firmware draws its status screen. In `User` mode your code draws the screen.
- **You draw into a frame in RAM.** Every drawing call, and `Oled_Clear ( )`, only changes that frame: nothing is sent
  to the display. `Oled_Update ( )` then queues the frame.
- **The firmware sends the frame a little at a time.** The display shares its I2C bus with the flight sensors, so
  every byte sent holds up the flight loop. Once per flight loop the firmware sends at most 16 changed bytes. A
  changed line of text shows within a few loops; a full new screen takes about 0.25 s. This is the same armed or
  disarmed, so the display can stay live in flight.
- **The screen is 128 x 64 pixels**, x 0 to 127 left to right, y 0 to 63 top to bottom. A character is 6 pixels wide
  and 7 high, so about 21 fit on a line. Pixels outside the screen are not drawn.

## Enumerations

### `Oled_mode_e`

<!-- wiki-check: skip -->
```cpp
typedef enum {
  System,    // the firmware's status screen
  User       // your drawing
} Oled_mode_e;
```

## Setup and mode

### `void Oled_Init ( void )`

Enables the display. **Call it in `plutoInit ( )`:** the firmware starts the display right after `plutoInit ( )`
returns, and only if `Oled_Init ( )` was called by then. Without it, or called later, nothing is ever shown.

```cpp
void plutoInit ( void ) {
  Oled_Init ( );
}
```

### `void Oled_Mode ( Oled_mode_e mode )`

Hands the display to `User` ( your code ) or back to `System` ( the status screen ). Either way the screen starts from
a blank frame: in `User` mode it stays blank until your next `Oled_Update ( )`; in `System` mode the status screen is
redrawn on the next loop.

The firmware never switches the mode by itself: hand the display back in `onLoopFinish ( )`.

```cpp
void onLoopStart ( void ) {
  Oled_Mode ( User );      // take the display
}

void onLoopFinish ( void ) {
  Oled_Mode ( System );    // the status screen again
}
```

### `bool Oled_Is_Mode ( Oled_mode_e mode )`

`true` if the display is in `mode`.

### `void Oled_Clear ( void )`

Blanks your frame in RAM. Sends nothing; the display changes at the next `Oled_Update ( )`. The frame keeps everything
drawn into it until cleared or erased, so start each frame with `Oled_Clear ( )`.

### `void Oled_Update ( void )`

Queues your frame for the display; the firmware then sends it over the next loops. Call it once at the end of each
frame. **`User` mode only:** in `System` mode it does nothing.

```cpp
void plutoLoop ( void ) {
  Oled_Clear ( );
  Oled_Text ( 0, 0, "Hello" );
  Oled_Update ( );
}
```

## Text on the status screen

### `void Oled_Print ( uint8_t col, uint8_t row, const char *text )`

Prints `text` on the firmware's status screen, on its grid of 21 columns and 8 rows: `col` 0 to 20, `row` 1 to 6 ( rows
0 and 7 are the screen's status rows ).

- **`System` mode only:** in `User` mode it does nothing. A `NULL` text, a `col` above 20 or a `row` outside 1 to 6
  is ignored.
- **While Developer Mode is on, rows 1 to 6 are free.** With Developer Mode off, the status screen redraws rows 2 to 5
  every 200 ms and overwrites your text there.
- Text past column 20 is cut. Each character replaces the one under it, but a shorter text leaves the end of a longer
  one: pad your texts to one length.

> **Since API 1.8.10:** `Oled_Print ( )` can be called from user code. In earlier versions a call did not link.

```cpp
void plutoLoop ( void ) {
  Oled_Print ( 0, 2, "TEST 3 RUNNING" );
}
```

## Text and numbers

### `void Oled_Text ( int16_t x, int16_t y, const char *text, bool inverted = false )`

Draws `text` with its top-left corner at pixel `x`, `y`. With `inverted` `true` the letters are drawn black ( pixels
cleared ), to label a filled shape; no background is drawn either way.

### `void Oled_Number ( int16_t x, int16_t y, int16_t number )`

Draws `number`, -32767 to 32767, with a minus sign if negative ( -32768 does not print correctly ).

```cpp
void plutoLoop ( void ) {
  Oled_Clear ( );
  Oled_RoundRect ( 0, 0, 60, 14, 4 );
  Oled_Text ( 6, 4, "ARMED", true );                     // black letters on the white box
  Oled_Text ( 0, 20, "Z cm:" );
  Oled_Number ( 36, 20, Estimate_Get ( Position, Z ) );
  Oled_Update ( );
}
```

## Shapes

Filled:

- `void Oled_Pixel ( int16_t x, int16_t y )`: one pixel.
- `void Oled_Line ( int16_t x0, int16_t y0, int16_t x1, int16_t y1 )`: a line between two points.
- `void Oled_Rect ( int16_t x, int16_t y, int16_t w, int16_t h )`: a filled rectangle, top-left corner `x`, `y`.
- `void Oled_RoundRect ( int16_t x, int16_t y, int16_t w, int16_t h, int16_t r )`: a filled rectangle with corner
  radius `r` ( 0 is square; 6 to 10 look smooth ).
- `void Oled_Circle ( int16_t cx, int16_t cy, int16_t r )`: a filled circle, centre `cx`, `cy`.

Outlines:

- `void Oled_RectOutline ( int16_t x, int16_t y, int16_t w, int16_t h )`
- `void Oled_RoundRectOutline ( int16_t x, int16_t y, int16_t w, int16_t h, int16_t r )`
- `void Oled_CircleOutline ( int16_t cx, int16_t cy, int16_t r )`

Erasing:

- `void Oled_Erase ( int16_t x, int16_t y, int16_t w, int16_t h )`: blanks a rectangle of the frame.

```cpp
void plutoLoop ( void ) {
  Oled_Clear ( );
  Oled_RectOutline ( 0, 0, 60, 30 );
  Oled_Line ( 0, 0, 59, 29 );
  Oled_Circle ( 90, 20, 10 );
  Oled_RoundRect ( 70, 40, 40, 16, 6 );
  Oled_Update ( );
}
```

## Ready-made displays

- `void Oled_RobotEyes ( int8_t pupilX, int8_t pupilY )`: two square eyes; pupils offset -5 to +5 ( 0 centred ).
- `void Oled_RoundEyes ( int8_t pupilX, int8_t pupilY )`: two round eyes; pupils offset -5 to +5.
- `void Oled_DeadEyes ( void )`: two crossed-out eyes.
- `void Oled_Joysticks ( uint16_t throttle, uint16_t yaw, uint16_t roll, uint16_t pitch )`: the two sticks, values
  1000 to 2000; left stick yaw ( x ) and throttle ( y ), right stick roll ( x ) and pitch ( y ).
- `void Oled_PitchLine ( int16_t pitch )`: a horizontal line that moves with `pitch`, -90 to +90 deg ( at +90 the line
  is just below the screen ).
- `void Oled_RollLine ( int16_t roll )`: a vertical line that moves with `roll`, -90 to +90 deg ( at +90 the line is
  just right of the screen ).

The roll and pitch estimates are in deg x10, so divide them by 10 for these two.

```cpp
void plutoLoop ( void ) {
  Oled_Clear ( );
  Oled_Joysticks ( ( uint16_t ) RcData_Get ( RC_THROTTLE ), ( uint16_t ) RcData_Get ( RC_YAW ),
                   ( uint16_t ) RcData_Get ( RC_ROLL ), ( uint16_t ) RcData_Get ( RC_PITCH ) );    // 1000 to 2000
  Oled_Update ( );
}
```

## Behaviour and limits

- **Draw in `plutoLoop ( )`, take the display in `onLoopStart ( )`, give it back in `onLoopFinish ( )`.** Both of those
  hooks also run at an RC link stall, so the status screen shows during a stall and your drawing returns after it.
- **One `Oled_Update ( )` per frame.** Drawing faster than the display can take it is harmless: only the latest frame
  is sent, but a screen that changes completely every tick never finishes drawing. Change only what needs changing.
- **If the display stops answering** ( 3 failed writes in a row, or more than about 1 write in 5 failing ), the
  firmware switches it off until the next power-up, so a loose connector cannot slow the flight loop.
- At power-up, the firmware shows a start-up page for 2 s.

## Advanced: your own frame buffer

For several frames kept side by side, or the lower-level drawing calls, draw into your own 1024-byte buffer and queue
it with `Oled_display_Update ( )`. These calls are not part of `PlutoPilot.h`: add `#include "io/oled_display.h"`.

- `void Oled_display_Update ( uint8_t *buf )` queues `buf`, in `User` mode only. **The firmware reads the buffer over
  the next loops, so it must stay valid after the call: make it `static` or global, never a local array.**
- `Oled_DrawText ( buf, x, y, text )`, `Oled_DrawTextColor ( buf, x, y, text, on )`, `Oled_FillRect ( buf, x, y, w, h, on )`
  and the other `Oled_Draw*` / `Oled_Fill*` calls in that header draw into `buf`; `on` `false` clears pixels.
- Do not call `Oled_display_Clear ( )`, which writes the display directly.

```cpp
#include <string.h>
#include "io/oled_display.h"

static uint8_t frame [ 1024 ];    // static: the firmware reads it after Oled_display_Update ( ) returns

void onLoopStart ( void ) {
  Oled_Mode ( User );
}

void plutoLoop ( void ) {
  memset ( frame, 0, sizeof ( frame ) );
  Oled_DrawText ( frame, 0, 0, "OWN BUFFER" );
  Oled_FillRect ( frame, 0, 12, 40, 8, true );
  Oled_display_Update ( frame );
}

void onLoopFinish ( void ) {
  Oled_Mode ( System );
}
```

## Usage Example

Each example is a complete `PlutoPilot.cpp`. To use two of them together, merge the bodies of the hooks that have
the same name.

### A live flight display while Developer Mode is on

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
}

void plutoLoop ( void ) {
  Oled_Clear ( );

  Oled_Text ( 0, 0, "ALT cm:" );
  Oled_Number ( 48, 0, Estimate_Get ( Position, Z ) );
  Oled_Text ( 0, 12, "HDG:" );
  Oled_Number ( 48, 12, Estimate_Get ( Angle, AG_YAW ) );                  // deg, 0 to 359

  Oled_RollLine ( ( int16_t ) ( Estimate_Get ( Angle, AG_ROLL ) / 10 ) );  // deg x10 to deg

  Oled_Update ( );
}

void onLoopFinish ( void ) {
  Oled_Mode ( System );
}
```

### A message on the status screen

The firmware's screen stays, with your text on row 3 while Developer Mode is on.

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
  Oled_Init ( );
}

void onLoopStart ( void ) {
}

void plutoLoop ( void ) {
  if ( FlightStatus_Check ( FS_ARMED ) ) {
    Oled_Print ( 0, 3, "FLYING   " );    // padded to 9 letters
  } else {
    Oled_Print ( 0, 3, "ON GROUND" );
  }
}

void onLoopFinish ( void ) {
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
