# Motor.h

Two extra brushed-motor outputs, **M1** and **M2**, each with a speed ( PWM ) pin and a direction pin, for a payload
motor, a winch or a gripper. For projects that do not fly ( a rover, a test stand ), **M5** to **M8** also drive the
four flight-motor outputs directly ( see [M5 to M8](#m5-to-m8-the-flight-motor-outputs-for-projects-that-do-not-fly) ).

Included by `PlutoPilot.h`.

> **M1 and M2 are not stopped by the firmware.** Disarming, switching Developer Mode off and losing the RC link do not
> stop them. Stop them yourself ( see [the example](#run-m1-only-while-developer-mode-is-on) ).

## Enumerations

<!-- wiki-check: skip -->
```cpp
typedef enum motor_direction { CLOCK_WISE = 0, ANTICLOCK_WISE } motor_direction_e;
typedef enum bidirectional_motor { M1, M2, M5, M6, M7, M8 } bidirectional_motor_e;
```

`CLOCK_WISE` drives the direction pin LOW and `ANTICLOCK_WISE` drives it HIGH; which way the motor turns depends on how
it and its driver are wired.

> **Internal:** `usingMotorAPI` is used by the firmware; do not use it from user code.

## Pins

| Motor | Speed ( PWM ) | Direction |
|---|---|---|
| M1 | PA6, timer 3 channel 1 | PB0, starts LOW |
| M2 | PA7, timer 3 channel 2 | PB1, starts HIGH |

The PWM runs at the motor PWM rate, 20 kHz by default. **Timer 3 also drives `PWM_8` and `RGB_6`** ( PB4, timer 3
channel 1, see [Peripherals.h](Peripherals) and [RGB-LED.h](RGB-LED) ): do not use either of them together with M1 or
M2.

## Functions

### `void Motor_Init ( bidirectional_motor_e _motor )`

Sets up the speed and direction pins of `M1` or `M2`, with the motor stopped. **Call it once, in `plutoInit ( )`**,
before any `Motor_Set ( )`. Other values do nothing.

```cpp
void plutoInit ( void ) {
  Motor_Init ( M1 );
}
```

### `void Motor_Set ( bidirectional_motor_e _motor, int16_t pwmValue )`

Sets the speed of `M1` or `M2`: `pwmValue` 1000 is stopped and 2000 is full speed, a duty cycle that rises in
proportion between them. Values outside 1000 to 2000 are clamped. It acts at once, whether the drone is armed or not.

- **Call `Motor_Init ( )` for that motor first.** Before it, the call uses an invalid pointer: the behaviour is
  undefined and the firmware can crash.

On `M5` to `M8` it drives a flight-motor output instead, only while the ARM switch is off: see
[M5 to M8](#m5-to-m8-the-flight-motor-outputs-for-projects-that-do-not-fly).

```cpp
void plutoInit ( void ) {
  Motor_Init ( M1 );
}

void plutoLoop ( void ) {
  Motor_Set ( M1, 1500 );    // half speed
}
```

### `void Motor_SetDir ( bidirectional_motor_e motor, motor_direction_e direction )`

Sets the direction pin of `M1` or `M2`. Slow the motor down before reversing it. **Call `Motor_Init ( )` for that
motor first**: before it, the call writes through an invalid pointer ( undefined, it can crash ).

> **Not available in FW 3.15 for `M5` to `M8`:** they have no direction pin set up, and the call writes through an
> invalid pointer ( undefined, it can crash ).

```cpp
void plutoInit ( void ) {
  Motor_Init ( M1 );
}

void onLoopStart ( void ) {
  Motor_SetDir ( M1, ANTICLOCK_WISE );
}
```

## Known limitations

- In FW 3.15, `Motor_Set ( )` or `Motor_SetDir ( )` on `M1` or `M2` before `Motor_Init ( )` is undefined and can crash
  the firmware.
- In FW 3.15, `Motor_SetDir ( )` on `M5` to `M8` is undefined and can crash the firmware.
- In FW 3.15 on the PRIMUSX2 board, `Motor_Set ( M5..M8 )` followed by an ARM switch-on can crash the firmware.

## M5 to M8: the flight-motor outputs, for projects that do not fly

> **Unsafe on a drone that flies. You use these at your own risk.** They spin the propeller motors of a disarmed
> drone, and the firmware does not stop them. Use them only when the flight controller drives something that does not
> fly, such as a rover or a test stand, or with the propellers removed.

`Motor_Set ( M5..M8, pwmValue )` sets one of the four flight-motor outputs, 1000 stopped to 2000 full: `M7` is motor
output 1, `M8` output 2, `M6` output 3 and `M5` output 4, in the firmware's motor order.

- **Only while the ARM switch is off.** The first `Motor_Set ( )` with the ARM switch on stops all four ( 1000 ) and
  the call does nothing else; once armed, the flight controller drives the motors.
- **The value is kept until it is written again**: by your code, by a `Motor_Set ( )` call made while the ARM switch
  is on ( it stops all four ), or by a connected configurator or CLI. Switching Developer Mode off does not stop the
  motor, and after a disarm the output goes back to the last value you set unless a call with the ARM switch on has
  stopped it since. So:
  - while the ARM switch is on, call `Motor_Set ( Mx, 1000 )` on every tick, as the example does;
  - write 1000 to every output you used in `onLoopFinish ( )`, which runs at Developer Mode off and at an RC link
    stall, but not at a disarm.
- They have no direction pin: `Motor_SetDir ( M5..M8 )` is not available ( see above ).

```cpp
// A rover on the flight-motor outputs: never on a drone that flies
void plutoLoop ( void ) {
  if ( ! App_isArmSwitchOn ( ) ) {
    Motor_Set ( M7, 1300 );    // output 1 at 30 %
    Motor_Set ( M8, 1300 );    // output 2 at 30 %
  } else {
    Motor_Set ( M7, 1000 );    // ARM switch on: this call stops all four outputs
    Motor_Set ( M8, 1000 );
  }
}

void onLoopFinish ( void ) {
  Motor_Set ( M7, 1000 );      // stopped: Developer Mode off, or an RC link stall
  Motor_Set ( M8, 1000 );
}
```

## Usage Example

### Run M1 only while Developer Mode is on

A winch that turns while a condition holds, and stops when Developer Mode goes off or the RC link stalls.

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
  Motor_Init ( M1 );    // once, stopped
}

void onLoopStart ( void ) {
  Motor_SetDir ( M1, CLOCK_WISE );
}

void plutoLoop ( void ) {
  if ( FlightStatus_Check ( FS_ARMED ) && Estimate_Get ( Position, Z ) > 50 ) {
    Motor_Set ( M1, 1400 );    // 40 % while airborne
  } else {
    Motor_Set ( M1, 1000 );    // stopped otherwise
  }
}

void onLoopFinish ( void ) {
  Motor_Set ( M1, 1000 );    // stop: Developer Mode off, or an RC link stall
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
