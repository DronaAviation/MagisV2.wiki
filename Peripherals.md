# Peripherals.h

Use the expansion pins as digital inputs and outputs ( GPIO ), analog inputs ( ADC ), and PWM or servo outputs.

Included by `PlutoPilot.h`.

## The pins

Each pin has one `GPIO_n` name; some also have an `ADC_n` and a `PWM_n` name. Use one function per pin at a time.

| GPIO | Pin | ADC | PWM ( timer ) | Also used by |
|---|---|---|---|---|
| `GPIO_1` | PA8 | | `PWM_1` ( TIM1 ) | PPM receiver input; `RGB_1` |
| `GPIO_2` | PB2 | `ADC_1` | | down-laser XSHUT option |
| `GPIO_3` | PB6 | | `PWM_2` ( TIM4 ) | `RGB_2` |
| `GPIO_4` | PB7 | | `PWM_3` ( TIM4 ) | down-laser XSHUT option |
| `GPIO_5` | PB15 | `ADC_2` | `PWM_4` ( TIM15 ) | SPI2 MOSI; FRONT laser LED; down-laser XSHUT option |
| `GPIO_6` | PB14 | `ADC_3` | `PWM_5` ( TIM15 ) | SPI2 MISO; LEFT laser LED; `RGB_3` |
| `GPIO_7` | PB13 | `ADC_4` | | SPI2 SCK; LEFT laser XSHUT |
| `GPIO_8` | PB12 | `ADC_5` | | flash chip select; BACK laser LED; down-laser XSHUT option |
| `GPIO_9` | PA4 | `ADC_6` | | RIGHT laser XSHUT |
| `GPIO_10` | PA13 | | `PWM_6` ( TIM4 ) | **SWD debug ( SWDIO )**; RIGHT laser LED; `RGB_4` |
| `GPIO_11` | PA14 | | `PWM_7` ( TIM8 ) | **SWD debug ( SWCLK )**; UWB localisation; `RGB_5` |
| `GPIO_12` | PB4 | | `PWM_8` ( TIM3 ) | motor M1's timer channel; `RGB_6` |
| `GPIO_13` | PB5 | | `PWM_9` ( TIM17 ) | SPI chip select; `RGB_7` |
| `GPIO_14` | PA5 | `ADC_7` | | EXTERNAL laser XSHUT |
| `GPIO_15` | PB3 | | | the on-board Wi-Fi ( ESP ) enable; BACK laser XSHUT |
| `GPIO_16` | PA15 | | `PWM_10` ( TIM8 ) | FRONT laser XSHUT; `RGB_8` |
| `GPIO_17` | PA3 | `ADC_8` | | UART2 RX |
| `GPIO_18` | PA2 | `ADC_9` | | UART2 TX |

- **`GPIO_15` is the on-board Wi-Fi enable** ( PB3 ): the firmware drives it at start-up, LOW to switch the Wi-Fi on.
  Do not use it as a general pin.
- **`GPIO_10` and `GPIO_11` are the SWD debug pins**: using them stops a debugger from connecting.
- **The down-laser's XSHUT pin** ( `XRanging.initAlt` / `X1Ranging.initAlt` ) is reserved after start-up: GPIO, ADC
  and PWM calls on it, or on its ADC / PWM name, are ignored.

## Enumerations

<!-- wiki-check: skip -->
```cpp
typedef enum peripheral_gpio { GPIO_1, GPIO_2, /* ... */ GPIO_18, GPIO_COUNT } peripheral_gpio_pin_e;
typedef enum gpio_mode { INPUT, INPUT_PULL_UP, INPUT_PULL_DOWN, OUTPUT } GPIO_Mode_e;    // OUTPUT is push-pull
typedef enum gpio_state { STATE_LOW, STATE_HIGH, STATE_TOGGLE } GPIO_State_e;
typedef enum peripheral_adc { ADC_1, ADC_2, /* ... */ ADC_9 } peripheral_adc_pin;
typedef enum peripheral_pwm { PWM_1, PWM_2, /* ... */ PWM_10 } peripheral_pwm_pin_e;
```

> **Internal:** `Peripheral_ADC_Channel`, `_isAdcEnable`, `_adcDmaIndex`, the `_adcNValues` arrays, the
> `ADC*_CHANNEL_COUNT` constants and `APIAdcInit ( )` are used by the firmware; do not use them from user code. The
> firmware calls `APIAdcInit ( )` itself.

## GPIO

### `void Peripheral_Init ( peripheral_gpio_pin_e _gpio_pin, GPIO_Mode_e _mode )`

Sets a pin up as an input ( floating, pull-up or pull-down ) or a push-pull output.

### `bool Peripheral_Read ( peripheral_gpio_pin_e _gpio_pin )`

`true` if the pin is high.

### `void Peripheral_Write ( peripheral_gpio_pin_e _gpio_pin, GPIO_State_e _state )`

Drives an output pin `STATE_LOW` or `STATE_HIGH`, or flips it with `STATE_TOGGLE`.

```cpp
void plutoInit ( void ) {
  Peripheral_Init ( GPIO_2, INPUT_PULL_UP );    // a button to ground
  Peripheral_Init ( GPIO_4, OUTPUT );           // an LED
}

void plutoLoop ( void ) {
  bool pressed = ! Peripheral_Read ( GPIO_2 );    // LOW while pressed
  Peripheral_Write ( GPIO_4, pressed ? STATE_HIGH : STATE_LOW );
}
```

## ADC

### `void Peripheral_Init ( peripheral_adc_pin _pin )`

Enables a pin as an analog input. **Call it in `plutoInit ( )`:** the firmware sets the analog converters up once,
right after `plutoInit ( )` returns, with the pins enabled by then. A pin enabled later is never sampled: it reads the
first enabled pin of its converter, or 0.

The pins share four converters, each read by a DMA channel: `ADC_1`, `ADC_6`, `ADC_7` share one, `ADC_2`, `ADC_3`,
`ADC_5` another, `ADC_8` and `ADC_9` a third, and `ADC_4` is alone. If that DMA channel is already in use, the pin is
left off and reads 0. The RGB LED strip uses DMA too: `RGB_2` and `RGB_7` share `ADC_8` / `ADC_9`'s channel, and
`RGB_5` shares `ADC_4`'s. Call `RGB_Init ( )` first, or the strip stays dark ( see [RGB-LED.h](RGB-LED) ).

### `uint16_t Peripheral_Read ( peripheral_adc_pin _pin )`

The latest reading, 12-bit: 0 to 4095 across 0 V to 3.3 V. Converted continuously, so reading never waits.

```cpp
void plutoInit ( void ) {
  Peripheral_Init ( ADC_1 );    // GPIO_2, PB2
}

void plutoLoop ( void ) {
  uint16_t raw = Peripheral_Read ( ADC_1 );                  // 0 to 4095
  uint32_t mV  = ( uint32_t ) raw * 3300u / 4095u;           // 0 to 3300 mV
  Monitor_Println ( "ADC_1 mV:", ( int ) mV );
}
```

## PWM and servo

### `void Peripheral_Init ( peripheral_pwm_pin_e _pin, uint16_t pwmRate = 50 )`

Sets a pin up as a PWM output at `pwmRate` Hz, at least 16 Hz. It starts at once with a 1.5 ms pulse ( a servo's
centre ). A pin is set up only once: a second call on the same pin is ignored, so its rate cannot be changed later.

**Pins on the same timer share one rate**: the last one set up sets the rate of all of them. TIM4: `PWM_2`, `PWM_3`,
`PWM_6`. TIM15: `PWM_4`, `PWM_5`. TIM8: `PWM_7`, `PWM_10`. `PWM_8` uses timer 3, like the extra motors M1 and M2
( see [Motor.h](Motor) ).

### `void Peripheral_Write ( peripheral_pwm_pin_e _pwm_pin, uint16_t _pwm_value )`

Sets the pulse to **`_pwm_value` x 0.2 ms**, with `_pwm_value` clamped to 0 to 100: 0 to 20 ms high per period.

- **It is a true 0 to 100 % duty cycle only at the default 50 Hz** ( a 20 ms period ). At a faster rate the pulse fills
  the period sooner: at 100 Hz, 50 is already 100 %; at 1 kHz, 5 is.
- A pin that was not set up is ignored.

```cpp
void plutoInit ( void ) {
  Peripheral_Init ( PWM_2, 50 );    // GPIO_3, 50 Hz
}

void plutoLoop ( void ) {
  Peripheral_Write ( PWM_2, 25 );    // 5 ms high every 20 ms: 25 % at 50 Hz
}
```

### `void Servo_Write ( peripheral_pwm_pin_e _pwm_pin, uint16_t _pwm_value )`

Sets a servo pulse from `_pwm_value` 1000 to 2000 us. **It has only six positions:** the pulse is rounded down to a
whole 200 us step, so 1000 to 1199 give 1000 us, 1200 to 1399 give 1200 us, and so on up to 2000. `1500` gives 1400 us.
Use it with a pin set up at 50 Hz.

```cpp
void plutoInit ( void ) {
  Peripheral_Init ( PWM_3, 50 );    // GPIO_4, 50 Hz for a servo
}

void onLoopStart ( void ) {
  Servo_Write ( PWM_3, 1000 );      // one end of travel
}
```

## Behaviour and limits

- **Set pins up in `plutoInit ( )`.** It runs once at power-up; ADC pins must be enabled there, and a PWM pin's rate is
  fixed at its first set-up.
- **Do not use a pin that something else on the drone already uses** ( the "Also used by" column ): lasers, the RGB LED
  strip, SPI, UART2 and the PPM input all take pins over.

## Known limitations

- In FW 3.15, `Peripheral_Write ( PWM_n, ... )` is a percentage only at 50 Hz, and `Servo_Write ( )` has 200 us steps
  ( see above ).
- In FW 3.15, an ADC pin enabled after `plutoInit ( )` is never sampled: it reads another pin's value, or 0.

## Usage Example

Each example is a complete `PlutoPilot.cpp`. To use two of them together, merge the bodies of the hooks that have
the same name.

### A battery-voltage divider on an analog pin, and a warning LED

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
  Peripheral_Init ( ADC_1 );            // GPIO_2: a voltage divider from your payload battery
  Peripheral_Init ( GPIO_4, OUTPUT );   // a warning LED
}

void onLoopStart ( void ) {
}

void plutoLoop ( void ) {
  uint32_t mV = ( uint32_t ) Peripheral_Read ( ADC_1 ) * 3300u / 4095u;    // at the pin
  Peripheral_Write ( GPIO_4, mV < 1500 ? STATE_HIGH : STATE_LOW );          // LED on below 1.5 V
}

void onLoopFinish ( void ) {
  Peripheral_Write ( GPIO_4, STATE_LOW );
}
```

### A servo that opens a gripper while Developer Mode is on

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
  Peripheral_Init ( PWM_3, 50 );    // GPIO_4, 50 Hz
}

void onLoopStart ( void ) {
  Servo_Write ( PWM_3, 2000 );      // open
}

void plutoLoop ( void ) {
}

void onLoopFinish ( void ) {
  Servo_Write ( PWM_3, 1000 );      // closed
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
