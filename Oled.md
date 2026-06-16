# Oled.h

The OLED API provides comprehensive functions for controlling an I2C OLED display, including text rendering, shape drawing, and built-in telemetry visualizations.

## Enumerations

### `Oled_mode_e`
```cpp
typedef enum {
  System,   // System mode (firmware telemetry)
  User      // User mode (custom drawing)
} Oled_mode_e;
```

## Setup & Mode Control

### `void Oled_Init(void)`
Enables the OLED subsystem. Should be called once during application initialization (typically in `plutoInit`).

### `void Oled_Mode(Oled_mode_e mode)`
Sets the current OLED operation mode between `System` and `User` mode.

### `bool Oled_Is_Mode(Oled_mode_e mode)`
Checks if the OLED is currently in a specific mode.

### `void Oled_Clear(void)`
Clears the entire OLED display. Automatically skipped if the drone is armed to prevent I2C contention.

### `void Oled_Update(void)`
Finalizes the current frame and updates the display. Transmits only changed pixels over I2C.

## Text & Data Rendering

### `void Oled_Print(uint8_t col, uint8_t row, const char *text)`
Prints text directly to the OLED grid. Intended for `System` mode.

### `void Oled_Text(int16_t x, int16_t y, const char *text)`
Draws text at a specific pixel position (0-127 X, 0-63 Y).

### `void Oled_Number(int16_t x, int16_t y, int16_t number)`
Draws a signed integer number at a pixel position. Automatically handles negative signs.

## Shape Drawing

### `void Oled_Pixel(int16_t x, int16_t y)`
Draws a single pixel.

### `void Oled_Line(int16_t x0, int16_t y0, int16_t x1, int16_t y1)`
Draws a line between two specified points.

### `void Oled_Rect(int16_t x, int16_t y, int16_t w, int16_t h)`
Draws a filled rectangle.

### `void Oled_RoundRect(int16_t x, int16_t y, int16_t w, int16_t h, int16_t r)`
Draws a filled rectangle with rounded corners.

### `void Oled_Circle(int16_t cx, int16_t cy, int16_t r)`
Draws a filled circle.

### `void Oled_RectOutline(int16_t x, int16_t y, int16_t w, int16_t h)`
Draws the outline of a rectangle.

### `void Oled_RoundRectOutline(int16_t x, int16_t y, int16_t w, int16_t h, int16_t r)`
Draws the outline of a rounded rectangle.

### `void Oled_CircleOutline(int16_t cx, int16_t cy, int16_t r)`
Draws the outline of a circle.

### `void Oled_Erase(int16_t x, int16_t y, int16_t w, int16_t h)`
Erases a specific rectangular area by drawing it black.

## High-Level Visualizations

### `void Oled_RobotEyes(int8_t pupilX, int8_t pupilY)`
Draws two robot-style boxy eyes centered on the screen. Pupils track with the provided offset.

### `void Oled_RoundEyes(int8_t pupilX, int8_t pupilY)`
Draws two round cartoon-style eyes centered on the screen. Pupils track with the provided offset.

### `void Oled_DeadEyes(void)`
Draws two X-shaped eyes to indicate a "dead" or error state.

### `void Oled_Joysticks(uint16_t throttle, uint16_t yaw, uint16_t roll, uint16_t pitch)`
Draws a visualization of dual RC joysticks.

### `void Oled_PitchLine(int16_t pitch)`
Draws a horizontal line indicating the current pitch.

### `void Oled_RollLine(int16_t roll)`
Draws a vertical line indicating the current roll.
