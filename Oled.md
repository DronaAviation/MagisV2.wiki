# Oled.h

The OLED API controls an I2C OLED display: text, shapes, and built-in telemetry
visualizations. It has two ownership modes and uses a diff-based framebuffer, so
you draw a frame and call `Oled_Update()` to push only the changed pixels.

Typical flow in `User` mode: take ownership once in `onLoopStart()`, then each
`plutoLoop()` clear or erase, draw, and call `Oled_Update()`.

## Enumerations

### `Oled_mode_e`
Selects who owns the display.

```cpp
typedef enum {
  System,   // firmware telemetry
  User      // your custom drawing
} Oled_mode_e;
```

## Setup & Mode Control

### `void Oled_Init(void)`
Enables the OLED subsystem. Call once at startup.

```cpp
void plutoInit ( void ) {
    Oled_Init();
}
```

### `void Oled_Mode(Oled_mode_e mode)`
Switches between `System` (firmware telemetry) and `User` (custom drawing). Take
ownership once on entry.

```cpp
void onLoopStart ( void ) {
    Oled_Mode ( User );   // take over the display
}
```

### `bool Oled_Is_Mode(Oled_mode_e mode)`
Returns `true` if the OLED is currently in the given mode.

```cpp
void plutoLoop ( void ) {
    if ( Oled_Is_Mode ( User ) ) {
        Oled_Text ( 0, 0, "User mode" );
        Oled_Update();
    }
}
```

### `void Oled_Clear(void)`
Clears the whole display. Automatically skipped while the drone is armed (to
avoid I2C contention). Hand the display back to the firmware on exit.

```cpp
void onLoopFinish ( void ) {
    Oled_Clear();
    Oled_Mode ( System );   // return control to firmware telemetry
}
```

### `void Oled_Update(void)`
Finalizes the frame and transmits only the changed pixels. Call at the end of
every `plutoLoop()` that draws.

```cpp
void plutoLoop ( void ) {
    Oled_Text ( 0, 0, "Hello" );
    Oled_Update();          // push the frame to the display
}
```

## Text & Data Rendering

### `void Oled_Print(uint8_t col, uint8_t row, const char *text)`
Prints text on the character grid: `col` 0-20, `row` 1-6 (rows 0 and 7 are
reserved for status). Intended for `System` mode.

```cpp
void plutoLoop ( void ) {
    Oled_Print ( 0, 1, "Battery OK" );
    Oled_Update();
}
```

### `void Oled_Text(int16_t x, int16_t y, const char *text, bool inverted = false)`
Draws text at a pixel position (x 0-127, y 0-63; ~21 chars per line). Set
`inverted` to `true` to draw the glyphs in black (e.g. on top of a filled shape);
the default `false` draws normally.

```cpp
void plutoLoop ( void ) {
    Oled_Text ( 0, 0, "NORMAL" );
    Oled_Rect ( 0, 10, 44, 9 );
    Oled_Text ( 2, 11, "INVERTED", true );   // black text over the filled rect
    Oled_Update();
}
```

### `void Oled_Number(int16_t x, int16_t y, int16_t number)`
Draws a signed integer at a pixel position (handles the negative sign).

```cpp
void plutoLoop ( void ) {
    Oled_Number ( 0, 0, Estimate_Get ( Angle, AG_YAW ) );   // live heading
    Oled_Update();
}
```

## Shape Drawing

All shape calls go inside `plutoLoop()` in `User` mode, followed by
`Oled_Update()`. Coordinates are x 0-127, y 0-63.

- `void Oled_Pixel(int16_t x, int16_t y)` - single pixel.
- `void Oled_Line(int16_t x0, int16_t y0, int16_t x1, int16_t y1)` - line between two points.
- `void Oled_Rect(int16_t x, int16_t y, int16_t w, int16_t h)` - filled rectangle.
- `void Oled_RoundRect(int16_t x, int16_t y, int16_t w, int16_t h, int16_t r)` - filled rounded rectangle (`r` 0 = sharp, 6-10 smooth).
- `void Oled_Circle(int16_t cx, int16_t cy, int16_t r)` - filled circle.
- `void Oled_RectOutline(int16_t x, int16_t y, int16_t w, int16_t h)` - rectangle outline.
- `void Oled_RoundRectOutline(int16_t x, int16_t y, int16_t w, int16_t h, int16_t r)` - rounded rectangle outline.
- `void Oled_CircleOutline(int16_t cx, int16_t cy, int16_t r)` - circle outline.
- `void Oled_Erase(int16_t x, int16_t y, int16_t w, int16_t h)` - erase (blacken) a rectangular area.

```cpp
void plutoLoop ( void ) {
    Oled_RectOutline ( 0, 0, 60, 30 );      // border
    Oled_Line ( 0, 0, 60, 30 );             // diagonal
    Oled_Circle ( 90, 20, 10 );             // filled circle
    Oled_RoundRect ( 70, 40, 40, 16, 6 );   // rounded box
    Oled_Update();
}
```

## High-Level Visualizations

Draw these in `plutoLoop()` and finish with `Oled_Update()`.

- `void Oled_RobotEyes(int8_t pupilX, int8_t pupilY)` - boxy eyes; pupil offset -5 to +5 (0 = center).
- `void Oled_RoundEyes(int8_t pupilX, int8_t pupilY)` - round eyes; pupil offset -5 to +5.
- `void Oled_DeadEyes(void)` - X-shaped "dead"/error eyes.
- `void Oled_Joysticks(uint16_t throttle, uint16_t yaw, uint16_t roll, uint16_t pitch)` - dual RC sticks; values 1000-2000 (left = yaw/throttle, right = roll/pitch).
- `void Oled_PitchLine(int16_t pitch)` - horizontal pitch line; pitch -90 to +90 degrees.
- `void Oled_RollLine(int16_t roll)` - vertical roll line; roll -90 to +90 degrees.

```cpp
void plutoLoop ( void ) {
    Oled_RobotEyes ( 0, 0 );    // eyes looking straight ahead
    Oled_Update();
}
```

## Usage Example

Take the display in `onLoopStart()`, draw a live HUD each `plutoLoop()`, and hand
it back in `onLoopFinish()`.

```cpp
#include "PlutoPilot.h"

// Power-up: enable the OLED subsystem.
void plutoInit ( void ) {
    Oled_Init();
}

// Dev button pressed: take ownership of the display.
void onLoopStart ( void ) {
    Oled_Mode ( User );
}

// While active: draw a simple live HUD.
void plutoLoop ( void ) {
    Oled_Clear();

    Oled_Text ( 0, 0, "ALT:" );
    Oled_Number ( 30, 0, Estimate_Get ( Position, Z ) );    // altitude

    Oled_Text ( 0, 12, "HDG:" );
    Oled_Number ( 30, 12, Estimate_Get ( Angle, AG_YAW ) ); // heading

    Oled_RollLine ( Estimate_Get ( Angle, AG_ROLL ) / 10 ); // deci-deg to deg

    Oled_Update();
}

// Dev button released: hand the display back to the firmware.
void onLoopFinish ( void ) {
    Oled_Clear();
    Oled_Mode ( System );
}
```
