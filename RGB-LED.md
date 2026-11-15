# RGB-LED.h

Drive an addressable **WS2812B** LED strip of up to 64 LEDs from one of eight data pins: set colours yourself, play
built-in animations, or let the firmware show the drone's status on it.

Included by `PlutoPilot.h`.

> For the three onboard LEDs, see [Status-LED.h](Status-LED) instead.

## Enumerations

### `peripheral_rgb_pin_e`

The data pin of the strip. Pass one to `RGB_Init ( )`; see [Choosing the data pin](#choosing-the-data-pin).

<!-- wiki-check: skip -->
```cpp
typedef enum { RGB_1 = 0, RGB_2, RGB_3, RGB_4, RGB_5, RGB_6, RGB_7, RGB_8 } peripheral_rgb_pin_e;
```

### `rgb_control_e`

Who drives the strip.

<!-- wiki-check: skip -->
```cpp
typedef enum {
  RGB_USER = 0,    // your RGB_* calls drive the strip
  RGB_SYSTEM,      // the firmware shows the drone status ( the default after RGB_Init )
} rgb_control_e;
```

### `RGB_Animation_e`

The built-in animations for `RGB_StartAnimation ( )`.

<!-- wiki-check: skip -->
```cpp
typedef enum {
  RGB_ANIM_NONE = 0,
  RGB_ANIM_CHASE,            // one LED runs along the strip
  RGB_ANIM_METEOR,           // one LED with a fading tail
  RGB_ANIM_DUAL_CHASE,       // two LEDs from opposite ends
  RGB_ANIM_BOUNCE,           // one LED back and forth
  RGB_ANIM_COLOR_WIPE,       // fill one by one, then clear
  RGB_ANIM_FILL_DRAIN,       // fill up, then drain
  RGB_ANIM_DROP,             // LEDs fall and stack up
  RGB_ANIM_HOURGLASS,        // top empties, bottom fills
  RGB_ANIM_SWEEP_STACK,      // sweep and stack
  RGB_ANIM_SWEEP_UNSTACK,    // the reverse of SWEEP_STACK
  RGB_ANIM_CONVERGE,         // two LEDs meet in the middle
  RGB_ANIM_EXPAND,           // grow out from the middle, then back
  RGB_ANIM_BREATHE,          // fade in and out
  RGB_ANIM_BLINK,            // all on, all off
  RGB_ANIM_ALTERNATE_BLINK,  // even and odd LEDs in turn
  RGB_ANIM_SPARKLE,          // random sparkles
  RGB_ANIM_FIRE,             // warm flicker
  RGB_ANIM_RAINBOW,          // rotating rainbow ( ignores the colour )
  RGB_ANIM_THEATER_CHASE,    // marquee dots
  RGB_ANIM_WAVE,             // brightness ripple
  RGB_ANIM_DUAL_SCAN,        // two LEDs scan from the ends and back
} RGB_Animation_e;
```

### `RGB_Direction_e`

<!-- wiki-check: skip -->
```cpp
typedef enum {
  RGB_DIR_FORWARD = 0,    // LED 0 towards the last LED
  RGB_DIR_REVERSE,        // the last LED towards LED 0
} RGB_Direction_e;
```

`RGB_MAX_LEDS` is 64.

## Choosing the data pin

One strip at a time. The strip takes the pin, **its whole timer** ( every PWM pin on that timer then runs at the strip's
rate ) and one DMA channel ( shared with some analog pins, see `RGB_Init ( )` ). Pin names are those of
[Peripherals.h](Peripherals).

| Slot | Pin | Same pin as | Timer | Also takes away |
|---|---|---|---|---|
| `RGB_1` | PA8 | `GPIO_1`, `PWM_1` | TIM1 | the PPM receiver input |
| `RGB_2` | PB6 | `GPIO_3`, `PWM_2` | TIM4 | `PWM_3`, `PWM_6`; `ADC_8`, `ADC_9` |
| `RGB_3` | PB14 | `GPIO_6`, `PWM_5`, `ADC_3` | TIM15 | `PWM_4`; SPI2 ( the onboard flash and the SPI API ); the LEFT laser LED |
| `RGB_4` | PA13 | `GPIO_10`, `PWM_6` | TIM4 | `PWM_2`, `PWM_3`; **SWD debugging**; the RIGHT laser LED |
| `RGB_5` | PA14 | `GPIO_11`, `PWM_7` | TIM8 | `PWM_10`; `ADC_4`; **SWD debugging**; UWB localisation |
| `RGB_6` | PB4 | `GPIO_12`, `PWM_8` | TIM3 | **motors M1 and M2** of [Motor.h](Motor) |
| `RGB_7` | PB5 | `GPIO_13`, `PWM_9` | TIM17 | `ADC_8`, `ADC_9`; the SPI API chip select |
| `RGB_8` | PA15 | `GPIO_16`, `PWM_10` | TIM8 | `PWM_7`; the FRONT laser XSHUT |

- **Lose the least:** `RGB_6` if you do not use motors M1 / M2; `RGB_1` if you do not use a PPM receiver; `RGB_8` if
  you use neither `PWM_7` / `PWM_10` nor a FRONT laser.
- **`RGB_6` and `Motor_Init ( M1 / M2 )` cannot be used together**: both use timer 3, and M1 the same channel.
- **`RGB_8` and a FRONT laser cannot be used together**: PA15 is that laser's XSHUT pin ( [XRanging.h](XRanging) ).

## Setup and ownership

### `void RGB_Init ( peripheral_rgb_pin_e pin, uint8_t led_count )`

Sets the strip up on `pin` with `led_count` LEDs, 1 to 64 ( more is clamped to 64 ). The strip starts in `RGB_SYSTEM`:
the firmware shows the drone status on it. **Call it once, in `plutoInit ( )`, before any other `RGB_` call.**

- **The first call fixes the pin** until power-off. A later call keeps that pin, takes the new `led_count`, clears the
  colours, stops any animation, resets the brightness to 100 and hands the strip back to `RGB_SYSTEM`.
- **Call it before any `Peripheral_Init ( ADC_n )` that shares its DMA channel** ( `RGB_2` and `RGB_7` with `ADC_8` /
  `ADC_9`, `RGB_5` with `ADC_4` ). The analog pin is then left off and reads 0. In the other order the strip and the
  analog pins fight over the channel and the strip stays dark. Better: do not combine them.

```cpp
void plutoInit ( void ) {
  RGB_Init ( RGB_6, 8 );    // 8 LEDs on PB4
}
```

### `void RGB_Control ( rgb_control_e mode )`

`RGB_USER`: your `RGB_` calls drive the strip, and the status display stops. **Take the strip before drawing on
it**: in `RGB_SYSTEM`, colours and animations you draw are painted over within about 100 ms. `RGB_SYSTEM`: stops any running
animation and hands the strip back to the status display, which repaints it within about 100 ms.

The firmware never takes the strip back by itself: switching Developer Mode off leaves it in `RGB_USER`. Call
`RGB_Control ( RGB_SYSTEM )` or `RGB_Release ( )` in `onLoopFinish ( )`.

```cpp
void onLoopStart ( void ) {
  RGB_Control ( RGB_USER );
}

void onLoopFinish ( void ) {
  RGB_Control ( RGB_SYSTEM );
}
```

### `void RGB_Release ( void )`

Stops any animation, switches all LEDs off, sets the brightness back to 100 and hands the strip back to `RGB_SYSTEM`.
The strip keeps its pin, timer and DMA channel: they are not freed until power-off.

```cpp
void onLoopFinish ( void ) {
  RGB_Release ( );    // LEDs off, status display again
}
```

### `uint8_t RGB_GetLedCount ( void )`

The `led_count` of the last `RGB_Init ( )` ( after clamping ), or 0 before `RGB_Init ( )`.

## Colours

The colour functions only fill a buffer: **nothing changes on the strip until `RGB_Show ( )`**. Colours are 0 to 255
per channel. Index 0 is the LED nearest the data pin; an index at or above the LED count is ignored.

### `void RGB_SetColor ( uint8_t index, uint8_t r, uint8_t g, uint8_t b )`

One LED.

### `void RGB_SetColorAll ( uint8_t r, uint8_t g, uint8_t b )`

Every LED.

### `void RGB_SetColorHSV ( uint8_t index, uint16_t h, uint8_t s, uint8_t v )`

One LED from hue `h` 0 to 359 deg ( 0 red, 120 green, 240 blue; above 359 is 359 ), saturation `s` and value `v`
0 to 255.

### `void RGB_FillColor ( uint8_t start, uint8_t end, uint8_t r, uint8_t g, uint8_t b )`

LEDs `start` to `end`, both included; `end` past the last LED stops at the last LED, and `start` past it does
nothing.

### `void RGB_SetBrightness ( uint8_t percent )`

Scales the colours set **after** it, 0 to 100 % ( above 100 is 100 ). Colours already in the buffer keep their
brightness, so set it first.

### `void RGB_Clear ( void )`

Every LED off in the buffer.

### `void RGB_Show ( void )`

Sends the buffer to the strip. Sending takes about 2 ms; a `RGB_Show ( )` made while the previous frame is still being
sent is **dropped**, not queued, so call it once per tick, after all colour changes.

```cpp
void plutoInit ( void ) {
  RGB_Init ( RGB_6, 8 );
}

void onLoopStart ( void ) {
  RGB_Control ( RGB_USER );
}

void plutoLoop ( void ) {
  RGB_SetBrightness ( 50 );          // before the colours
  RGB_SetColor ( 0, 255, 0, 0 );     // LED 0 red
  RGB_SetColor ( 1, 0, 255, 0 );     // LED 1 green
  RGB_Show ( );
}
```

## Animations

An animation runs without blocking: start it once, then call `RGB_UpdateAnimation ( )` every `plutoLoop ( )` tick.

### `void RGB_StartAnimation ( RGB_Animation_e animation, uint16_t speed_ms, RGB_Direction_e direction, uint8_t r, uint8_t g, uint8_t b )`

Starts `animation` with one step every `speed_ms` ms, in `direction`, in colour `r`, `g`, `b`; it replaces any running
animation and clears the strip. `RGB_ANIM_RAINBOW` ignores the colour.

- **Steps come only on `plutoLoop ( )` ticks**, when it calls `RGB_UpdateAnimation ( )`: every 100 ms by default
  ( `setUserLoopFrequency ( )` on [FC-Config.h](FC-Config) ). The step time is `speed_ms` rounded up to whole ticks:
  at 100 ms ticks, 50 steps every 100 ms and 150 every 200 ms.
- **Call `RGB_Control ( RGB_USER )` first.** In `RGB_SYSTEM` the status display paints over the animation every
  100 ms.

### `void RGB_UpdateAnimation ( void )`

Draws the next step if it is due, and sends it to the strip itself: do not call `RGB_Show ( )` while an animation runs.
Does nothing when no animation runs.

### `void RGB_StopAnimation ( void )`

Stops the animation and switches all LEDs off at once.

### `bool RGB_IsAnimating ( void )`

`true` while an animation is running.

```cpp
void plutoInit ( void ) {
  RGB_Init ( RGB_6, 8 );
}

void onLoopStart ( void ) {
  RGB_Control ( RGB_USER );
  RGB_StartAnimation ( RGB_ANIM_CHASE, 200, RGB_DIR_FORWARD, 0, 0, 255 );    // blue, 200 ms per step
}

void plutoLoop ( void ) {
  RGB_UpdateAnimation ( );
}

void onLoopFinish ( void ) {
  RGB_Release ( );
}
```

## The status display ( `RGB_SYSTEM` )

| Drone state | Strip |
|---|---|
| Ready to arm, RC connected | green |
| Not ready to arm, RC connected | red, blinking |
| Armed, RC connected | blue |
| No RC link yet | green, cyan, white, off, in turn |
| Low battery | red, solid or blinking |
| RC link lost | blue, blinking |
| Crash | green and red, in turn |
| Calibrating the accelerometer | magenta, blinking |
| Calibrating the magnetometer | yellow, blinking |

It runs whether Developer Mode is on or not, and does not depend on `Set_LED ( STATUS, ... )`.

## Behaviour and limits

- **Take the strip in `onLoopStart ( )` and give it back in `onLoopFinish ( )`.** Both also run when the RC link
  stalls, so the strip shows the status display during a stall and returns to your colours after it.
- **Choose a pin nothing else on your drone uses** ( the table above ). The strip takes over its pin, timer and DMA
  channel without a warning.
- The firmware drives the strip only after `RGB_Init ( )`; with no `RGB_Init ( )`, none of the eight pins is touched.

## Usage Example

Each example is a complete `PlutoPilot.cpp`. To use two of them together, merge the bodies of the hooks that have
the same name.

### A rainbow while Developer Mode is on

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
  RGB_Init ( RGB_6, 8 );    // 8 LEDs on PB4; status display until Developer Mode
}

void onLoopStart ( void ) {
  RGB_Control ( RGB_USER );
  RGB_StartAnimation ( RGB_ANIM_RAINBOW, 100, RGB_DIR_FORWARD, 0, 0, 0 );
}

void plutoLoop ( void ) {
  RGB_UpdateAnimation ( );
}

void onLoopFinish ( void ) {
  RGB_Release ( );          // LEDs off, status display again
}
```

### An altitude bar

The strip fills up as the drone climbs: one LED per 25 cm, green, red above 1.5 m.

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
  RGB_Init ( RGB_6, 8 );
}

void onLoopStart ( void ) {
  RGB_Control ( RGB_USER );
  RGB_SetBrightness ( 40 );
}

void plutoLoop ( void ) {
  int16_t z = Estimate_Get ( Position, Z );                       // cm
  uint8_t lit = 0;
  if ( z > 0 ) {
    lit = ( uint8_t ) ( z / 25 > 8 ? 8 : z / 25 );                 // 0 to 8 LEDs
  }

  RGB_Clear ( );
  if ( lit > 0 ) {
    if ( z > 150 ) {
      RGB_FillColor ( 0, ( uint8_t ) ( lit - 1 ), 255, 0, 0 );    // red
    } else {
      RGB_FillColor ( 0, ( uint8_t ) ( lit - 1 ), 0, 255, 0 );    // green
    }
  }
  RGB_Show ( );                                                   // once per tick
}

void onLoopFinish ( void ) {
  RGB_Release ( );
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
