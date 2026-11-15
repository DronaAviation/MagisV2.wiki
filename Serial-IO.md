# Serial-IO.h

Talk to external devices over **UART2**, the **I2C** sensor bus, and **SPI2**.

Included by `PlutoPilot.h`.

> **The I2C bus is the flight sensors' bus.** Never write to the onboard devices' addresses ( see
> [Onboard I2C addresses](#onboard-i2c-addresses) ): a write to the IMU at 0x68 can reconfigure the gyro and
> accelerometer the drone is flying on.

## Enumerations

<!-- wiki-check: skip -->
```cpp
typedef enum {
  BAUD_RATE_4800, BAUD_RATE_9600, BAUD_RATE_14400, BAUD_RATE_19200, BAUD_RATE_38400,
  BAUD_RATE_57600, BAUD_RATE_115200, BAUD_RATE_128000, BAUD_RATE_256000, BAUD_RATE_420000
} UART_Baud_Rate_e;

typedef enum { UART2 } UART_Port_e;                          // the only user UART

typedef enum SPImode_s { MODE0 = 0, MODE1, MODE2, MODE3 } SPImode_t;    // SPI modes 0 to 3 ( CPOL / CPHA )
typedef enum SPIfirst_bit_s { LSBFIRST = 0, MSBFIRST } SPIfirst_bit_t;
```

## UART

UART2 on **`GPIO_18` ( TX, PA2 )** and **`GPIO_17` ( RX, PA3 )**, 8 data bits, no parity, 1 stop bit. It is separate
from the app link, so it does not use the app's print budget.

### `void Uart_Init ( UART_Port_e PORT, UART_Baud_Rate_e BAUD )`

Opens UART2 at the given baud rate. **Call it once, in `plutoInit ( )`.**

**When the port is already taken, it is not opened:** with `Receiver_Mode ( Rx_ELRS )` ( UART2 is then the app
port, see [RxConfig.h](RxConfig) ), with UWB localisation ( see [Localisation.h](Localisation) ), or on a **second**
`Uart_Init` call. **Every other `Uart_*` call then uses an invalid port: the behaviour is undefined and the firmware
can crash** ( see Known limitations ). Never call it from `onLoopStart ( )`, which runs again after every Wi-Fi stall.

```cpp
void plutoInit ( void ) {
  Uart_Init ( UART2, BAUD_RATE_115200 );
}
```

### `bool Uart_rxBytesWaiting ( UART_Port_e PORT )`

`true` if at least one received byte is waiting. It does not say how many.

### `uint8_t Uart_Read8 ( UART_Port_e PORT )`

Reads one received byte. **Call it only after `Uart_rxBytesWaiting ( )` returned `true`:** reading an empty buffer
returns an old byte and corrupts the count of waiting bytes.

```cpp
void plutoLoop ( void ) {
  uint8_t count = 0;
  while ( Uart_rxBytesWaiting ( UART2 ) && count < 32 ) {    // at most 32 bytes per call
    uint8_t c = Uart_Read8 ( UART2 );
    Uart_Write ( UART2, c );                                  // echo it back
    count++;
  }
}
```

### `uint16_t Uart_Read16 ( UART_Port_e PORT )` and `uint32_t Uart_Read32 ( UART_Port_e PORT )`

Read 2 or 4 bytes and join them, the first byte lowest ( little-endian ). **They do not check that the bytes have
arrived**, and `Uart_rxBytesWaiting ( )` only tells you that one has. Prefer `Uart_Read8 ( )` byte by byte, and join
the bytes yourself once your message is complete.

### `void Uart_Write ( UART_Port_e PORT, uint8_t data )`, `( PORT, const char *str )`, `( PORT, uint8_t *data, uint16_t length )`

Queue one byte, a null-terminated string, or `length` bytes for sending. The send buffer holds 256 bytes and **a write
does not check for room**: writing more than is free overwrites bytes not yet sent. Keep what one `plutoLoop ( )`
call writes well under 256 bytes.

```cpp
void plutoLoop ( void ) {
  uint8_t frame [ 3 ] = { 0xAA, 0x01, 0x55 };    // example: a 3-byte binary frame
  Uart_Write ( UART2, frame, 3 );
  Uart_Write ( UART2, "ok\r\n" );                 // a string
}
```

### `bool Uart_txBytesFree ( UART_Port_e PORT )`

`true` if the send buffer has room for at least one byte. It does not say how much.

## I2C

The user I2C calls use **I2C1 ( SCL PB8, SDA PB9 )**, the bus the IMU, barometer, compass, OLED, battery sensor and
lasers are on. Addresses are 7-bit.

- **Each call blocks the flight loop** until the transfer ends or times out ( the bus is polled ). Keep transfers short
  and few per loop.
- **A timeout resets the bus**, which the flight sensors share. A device that holds the bus, or one powered at 5 V,
  can stall every sensor.

### Onboard I2C addresses

Never write to these; read them only if you know the device.

| Address | Device |
|---|---|
| 0x0C | compass ( AK09916, inside the IMU ) |
| 0x29 | VL53L0X / VL53L1X lasers, at power-up |
| 0x2A to 0x2E | side lasers after start-up ( 0x2A + n, see [XRanging.h](XRanging) ) |
| 0x30 | the down-laser after start-up |
| 0x3C | OLED display |
| 0x40 | INA219 battery current sensor |
| 0x63 | ICP-10111 barometer |
| 0x68 | IMU ( ICM-20948 gyro and accelerometer ) |

The laser addresses are in use only when lasers are fitted and enabled.

### `bool I2C_Read ( uint8_t device_add, uint8_t reg, uint8_t &value )`

Reads one byte from register `reg` of the device at `device_add` into `value`. Returns `true` on success.

### `int16_t I2C_Read ( uint8_t device_add, uint8_t reg, uint32_t length, uint8_t *buffer )`

Reads `length` bytes, from register `reg` on, into `buffer`. Returns the number of bytes read ( `length` ) on
success and 0 on failure; never negative. `length` must be 1 to 255: it is sent as one byte, so 256 reads nothing.

### `bool I2C_Write ( uint8_t device_add, uint8_t reg, uint8_t data )`

Writes one byte to register `reg`. Returns `true` on success.

### `bool I2C_Write ( uint8_t device_add, uint8_t reg, uint32_t length, uint8_t *data )`

Writes `length` bytes, 1 to 255, from register `reg` on. Returns `true` on success.

The examples use a TMP102 temperature sensor wired to the I2C pads at its default address, 0x48. Replace the address
and registers with your device's.

```cpp
#define TMP102_ADDR 0x48    // your external device, not an onboard one

void plutoLoop ( void ) {
  uint8_t buf [ 2 ];
  if ( I2C_Read ( TMP102_ADDR, 0x00, 2, buf ) == 2 ) {    // register 0: temperature, 2 bytes
    int16_t raw = ( int16_t ) ( ( buf [ 0 ] << 4 ) | ( buf [ 1 ] >> 4 ) );    // 1/16 deg C steps
    Monitor_Println ( "Temp x16:", raw );
  }
}
```

## SPI

SPI2 on **`GPIO_7` ( SCK, PB13 )**, **`GPIO_6` ( MISO, PB14 )** and **`GPIO_5` ( MOSI, PB15 )**, with the chip select on
**`GPIO_13` ( PB5 )**, which `SPI_Enable ( )` and `SPI_Disable ( )` drive. The firmware starts SPI2 at power-up; it
shares the bus with the on-board flash chip, whose chip select is `GPIO_8`.

- **`SPI_Init ( mode, ... )` does not set the chip-select pin up.** Make it an output first:
  `Peripheral_Init ( GPIO_13, OUTPUT )`.
- **SPI2 is switched off whenever XRanging or X1Ranging is used.** After start-up every SPI call then does nothing and
  `SPI_Read ( )` returns 0. SPI calls made inside `plutoInit ( )` still work.
- **Each read or write blocks the flight loop for at least 350 us** ( fixed delays around the transfer ).
- **The register address convention is fixed:** reads send it with bit 7 cleared, writes with bit 7 set. A device that
  expects bit 7 set for a read cannot be used with these calls.

### `void SPI_Init ( )`

> **Not available in FW 3.15:** a call does not link ( `undefined reference to SPI_Init()` ). Use the three-argument
> form below; SPI2 is already started at power-up.

### `void SPI_Init ( SPImode_t mode, uint16_t speed, SPIfirst_bit_t bit )`

Sets the SPI mode, clock and bit order, enables SPI2 and sets the chip select high. **`speed` is a code in kHz**, one of
the values below; **any other value runs at the fastest rate, 18 MHz.**

| `speed` | 140 | 281 | 562 | 1125 | 2250 | 4500 | 9000 | 18000 |
|---|---|---|---|---|---|---|---|---|
| Clock | 140.6 kHz | 281.3 kHz | 562.5 kHz | 1.125 MHz | 2.25 MHz | 4.5 MHz | 9 MHz | 18 MHz |

```cpp
void plutoInit ( void ) {
  Peripheral_Init ( GPIO_13, OUTPUT );    // the chip-select pin
  SPI_Init ( MODE0, 1125, MSBFIRST );     // mode 0, 1.125 MHz, MSB first
}
```

### `void SPI_Enable ( void )` and `void SPI_Disable ( void )`

Drive the chip select low ( device selected ) or high. `SPI_Read ( )` and `SPI_Write ( )` already do this themselves;
use these only for transfers of your own.

### `uint8_t SPI_Read ( uint8_t register_address )`

Selects the device, sends `register_address` with bit 7 cleared, reads one byte, deselects. Returns the byte, or 0 when
SPI2 is off.

### `void SPI_Read ( uint8_t register_address, int16_t length, uint8_t *buffer )`

As above, reading `length` bytes into `buffer`.

### `void SPI_Write ( uint8_t register_address, uint8_t data )`

Selects the device, sends `register_address` with bit 7 set, then `data`, and deselects.

```cpp
void onLoopStart ( void ) {
  Monitor_Println ( "Device ID:", SPI_Read ( 0x0F ) );    // example: an ID register at 0x0F
}
```

## Known limitations

- In FW 3.15, `SPI_Init ( )` with no arguments does not link ( see above ).
- In FW 3.15, the `Uart_*` calls are undefined, and can crash the firmware, if `Uart_Init ( )` did not open the port
  ( see above ).
- In FW 3.15, the multi-byte `I2C_Read ( )` returns 0 on failure, never the negative error code its header comment
  mentions, and reads nothing for a `length` of 256 or more.

## Usage Example

Each example is a complete `PlutoPilot.cpp`. To use two of them together, merge the bodies of the hooks that have
the same name.

### Send the altitude on UART2 and echo what comes back

```cpp
#include "PlutoPilot.h"

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );    // not Rx_ELRS: ELRS takes UART2
}

void plutoInit ( void ) {
  Uart_Init ( UART2, BAUD_RATE_115200 );    // once, here
}

void onLoopStart ( void ) {
}

void plutoLoop ( void ) {
  uint8_t count = 0;
  while ( Uart_rxBytesWaiting ( UART2 ) && count < 32 ) {
    Uart_Write ( UART2, Uart_Read8 ( UART2 ) );
    count++;
  }
  Uart_Write ( UART2, "tick\r\n" );
}

void onLoopFinish ( void ) {
}
```

### Read an external I2C temperature sensor

```cpp
#include "PlutoPilot.h"

#define TMP102_ADDR 0x48    // a TMP102 on the I2C pads; not an onboard address

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
}

void onLoopStart ( void ) {
}

void plutoLoop ( void ) {
  uint8_t buf [ 2 ];
  if ( I2C_Read ( TMP102_ADDR, 0x00, 2, buf ) == 2 ) {
    int16_t raw = ( int16_t ) ( ( buf [ 0 ] << 4 ) | ( buf [ 1 ] >> 4 ) );    // 1/16 deg C steps
    Monitor_Println ( "Temp x16:", raw );
  } else {
    Monitor_Println ( "TMP102 not answering" );
  }
}

void onLoopFinish ( void ) {
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
