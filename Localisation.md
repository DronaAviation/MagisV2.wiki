# Localisation.h

> **Experimental:** position tracking does not work in FW 3.15. `Localisation.get ( )` returns 0 on every axis, and
> the drone never flies to a position from it. `Localisation.init ( UWB )` still takes over UART2 and `GPIO_11` ( see
> below ).

An interface for an external positioning system: UWB, WhyCon or Vicon.

**Not included by `PlutoPilot.h`:** add `#include "API/Localisation.h"` to your `PlutoPilot.cpp`.

## Enumerations

### `localisation_type`

<!-- wiki-check: skip -->
```cpp
typedef enum {
  UWB,       // Ultra-Wideband tags
  WHYCON,    // WhyCon camera markers
  VICON      // Vicon motion capture
} localisation_type;
```

## Functions

The object is `Localisation`, already declared by the header.

### `void Localisation.init ( localisation_type localisation )`

Selects the positioning system. Call it in `plutoInit ( )`.

With `UWB`, right after `plutoInit ( )` the firmware also:

- opens **UART2** at 115200 baud ( `GPIO_17` / `GPIO_18` ): do not use UART2 from your own code;
- sets **`GPIO_11`** ( PA14, also the SWD debug clock ) as an input with pull-down: SWD debugging stops working, and
  the pin cannot be used for anything else.

`WHYCON` and `VICON` take no pins.

### `int16_t Localisation.get ( axis_e AXIS )`

The position on axis `X`, `Y` or `Z`. **Always 0 in FW 3.15.** Pass only `X`, `Y` or `Z`: any other value is
undefined.

```cpp
#include "API/Localisation.h"

void plutoInit ( void ) {
  Localisation.init ( WHYCON );    // no pins taken
}

void plutoLoop ( void ) {
  Monitor_Println ( "pos X:", ( int ) Localisation.get ( X ) );    // 0 in FW 3.15
}
```

## Known limitations

- In FW 3.15, the positions are never read: `get ( )` returns 0 on every axis whatever the system, and there is no
  call that makes the drone hold or fly to a position.
- In FW 3.15, `init ( UWB )` still reserves UART2 and `GPIO_11` ( see above ).

## Usage Example

### Read the positions

A complete `PlutoPilot.cpp`: it only prints the three axes, and does not move the drone.

```cpp
#include "PlutoPilot.h"
#include "API/Localisation.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
  Localisation.init ( WHYCON );
}

void onLoopStart ( void ) {
}

void plutoLoop ( void ) {
  Monitor_Print ( "X:", ( int ) Localisation.get ( X ) );
  Monitor_Print ( " Y:", ( int ) Localisation.get ( Y ) );
  Monitor_Println ( " Z:", ( int ) Localisation.get ( Z ) );
}

void onLoopFinish ( void ) {
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
