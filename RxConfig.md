# RxConfig.h

Choose the receiver, and for PPM and ELRS receivers which AUX channel switches each flight mode. All of it belongs in
`plutoRxConfig ( )`.

Included by `PlutoPilot.h`.

> `plutoRxConfig ( )` runs at power-up, and again each time the settings are saved or reset, or the profile changes.
> Put only `Receiver_*` calls in it ( see [PlutoPilot.h](PlutoPilot) ).

## Enumerations

### `rx_mode_e`

<!-- wiki-check: skip -->
```cpp
typedef enum {
  Rx_ESP,    // the Pluto app over the on-board Wi-Fi ( ESP )
  Rx_PPM,    // a PPM receiver
  Rx_CAM,    // the Wi-Fi camera
  Rx_ELRS    // an ExpressLRS ( CRSF ) receiver on USART1
} rx_mode_e;
```

### `rx_channel_e`

The AUX channels a mode can be switched from.

<!-- wiki-check: skip -->
```cpp
typedef enum {
  Rx_AUX1 = 4,
  Rx_AUX2,
  Rx_AUX3,
  Rx_AUX4,
  Rx_AUX5
} rx_channel_e;
```

> **Internal:** `flight_mode`, `DevModeAUX`, `DevModeMinRange`, `DevModeMaxRange` and `STM_PB3_ESP_IO14_Init ( )` are
> used by the firmware; do not use them from user code.

## Functions

### `void Receiver_Mode ( rx_mode_e rxMode )`

Selects the receiver and loads that receiver's channel map. Call it first in `plutoRxConfig ( )`.

| | `Rx_ESP` | `Rx_CAM` | `Rx_PPM` | `Rx_ELRS` |
|---|---|---|---|---|
| Link | Pluto app, Wi-Fi | Wi-Fi camera | PPM receiver | ELRS ( CRSF ) receiver on USART1 |
| ARM | AUX4, 1300 to 2100 | AUX4, 1300 to 2100 | AUX2, 1300 to 2100 | AUX1, 1300 to 2100 |
| ANGLE | AUX4, 900 to 2100: always on | AUX4: always on | AUX2, 900 to 2100: always on | AUX2, 1300 to 2100 ( below: RATE ) |
| ALT HOLD | AUX3, 1300 to 2100 | AUX3, 1300 to 2100 | AUX3, 1300 to 2100 | AUX5, 1500 to 2100 ( below: THROTTLE mode ) |
| MAG ( heading hold ) | AUX1, 900 to 1300 | AUX1, 900 to 1300 | AUX1, 900 to 1300 | AUX3, 1500 to 2100 |
| HEADFREE | AUX1, 1300 to 1700 | AUX1, 1300 to 1700 | AUX1, 1300 to 1700 | not set: the stored setting is kept |
| Developer Mode | AUX2, 1450 to 1550 | AUX2, 1450 to 1550 | AUX4, 1500 to 2100 | AUX4, 1500 to 2100 |
| `Receiver_Config_*` calls | **ignored** | **ignored** | allowed | allowed |
| On-board Wi-Fi ( ESP ) | on | **off** | on | **off** |

**`Rx_ELRS` changes more than the channel map:**

- USART1 becomes the ELRS input, and **USART2 becomes the app ( MSP ) port**, so the `Uart_*` functions are not
  available ( see [Serial-IO.h](Serial-IO) );
- the throttle must be below 1050 to arm, and channel values from 885 to 2115 us are accepted;
- **the battery capacity is set to 800 mAh**, each time `plutoRxConfig ( )` runs ( see [BMS.h](BMS) );
- the on-board Wi-Fi is switched off, since the ESP shares USART1.

```cpp
void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );    // the Pluto app over Wi-Fi
}
```

### `void Receiver_Config_Arm ( rx_channel_e rxChannel, uint16_t minRange, uint16_t maxRange )`

### `void Receiver_Config_Mode_Angle ( rx_channel_e rxChannel, uint16_t minRange, uint16_t maxRange )`

### `void Receiver_Config_Mode_Baro ( rx_channel_e rxChannel, uint16_t minRange, uint16_t maxRange )`

### `void Receiver_Config_Mode_Mag ( rx_channel_e rxChannel, uint16_t minRange, uint16_t maxRange )`

### `void Receiver_Config_Mode_HeadFree ( rx_channel_e rxChannel, uint16_t minRange, uint16_t maxRange )`

### `void Receiver_Config_Mode_Dev ( rx_channel_e rxChannel, uint16_t minRange, uint16_t maxRange )`

Each sets which AUX channel switches one mode on ( ARM, ANGLE, ALT HOLD, MAG, HEADFREE or Developer Mode ), and the
channel range, in us, over which it is on.

- **Only with `Rx_PPM` or `Rx_ELRS`.** With `Rx_ESP` and `Rx_CAM` the map is fixed and these calls do nothing.
- **Call them after `Receiver_Mode ( )`**, which loads the mode's map and would overwrite them.
- Ranges are limited to 900 to 2100 and rounded down to 25 us steps, except the Developer Mode range, which is used
  as given.

```cpp
void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_PPM );                         // load the PPM map first
  Receiver_Config_Arm ( Rx_AUX2, 1700, 2100 );     // ARM on AUX2 high only ( AUX1 is MAG / HEADFREE )
  Receiver_Config_Mode_Dev ( Rx_AUX4, 1700, 2100 ); // Developer Mode on AUX4 high
}
```

## Behaviour and limits

- **The code is the setting.** `plutoRxConfig ( )` applies the receiver and its map at every power-up and after every
  settings save, whatever the stored settings say.
- **Developer Mode needs the Developer Mode switch on and RC frames arriving** ( see [PlutoPilot.h](PlutoPilot) ).
- With `Rx_ESP` and `Rx_CAM`, the mode switches are the buttons of the app or camera, fixed to the map above.

## Usage Example

Each example is a complete `PlutoPilot.cpp`. To use two of them together, merge the bodies of the hooks that have
the same name.

### A PPM receiver with ARM and Developer Mode on switches of your choice

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_PPM );
  Receiver_Config_Arm ( Rx_AUX2, 1700, 2100 );          // ARM: AUX2 high ( AUX1 stays MAG / HEADFREE )
  Receiver_Config_Mode_Baro ( Rx_AUX3, 1700, 2100 );    // ALT HOLD: AUX3 high
  Receiver_Config_Mode_Dev ( Rx_AUX4, 1700, 2100 );     // Developer Mode: AUX4 high
}

void plutoInit ( void ) {
}

void onLoopStart ( void ) {
}

void plutoLoop ( void ) {
}

void onLoopFinish ( void ) {
}
```

### An ELRS receiver with its default map

```cpp
#include "PlutoPilot.h"

// ARM AUX1, ANGLE AUX2 ( low = RATE ), MAG AUX3, Developer Mode AUX4, ALT HOLD AUX5 ( low = THROTTLE mode )
void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ELRS );
}

void plutoInit ( void ) {
}

void onLoopStart ( void ) {
}

void plutoLoop ( void ) {
}

void onLoopFinish ( void ) {
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
