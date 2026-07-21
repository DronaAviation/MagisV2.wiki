# XRanging.h

Laser ranging (time-of-flight) interface for distance measurement and obstacle
detection. Accessed through the global `XRanging` object.

> **Units note:** `getRange()` returns the distance in **millimeters** (the raw
> VL53L0X reading). The trigger threshold and object-avoidance distance are
> compared directly against that value, so they are effectively in millimeters
> too. (The header doc comments label them "cm"; the implementation uses mm.)

## Enumerations

### `laser_e`
```cpp
typedef enum laser_sensors {
    LEFT = 0,     // Left-facing laser
    RIGHT,        // Right-facing laser
    FRONT,        // Front-facing laser
    BACK,         // Back-facing laser
    EXTERNAL      // External laser
} laser_e;
```

## XRanging Class

Global instance: `XRanging`

### `void XRanging.init(void)`
Initializes the LEFT, RIGHT, FRONT, and BACK lasers with default thresholds. Do
it once at startup.

```cpp
void plutoInit ( void ) {
    XRanging.init();
}
```

### `void XRanging.init(laser_e laser, int16_t threshold = 20)`
Initializes a single laser with a trigger `threshold` (in mm; default 20).

```cpp
void plutoInit ( void ) {
    XRanging.init ( FRONT, 300 );   // FRONT laser, trigger under 300 mm
    XRanging.init ( LEFT );         // LEFT laser, default threshold
}
```

### `int16_t XRanging.getRange(laser_e laser)`
Returns the measured distance in **millimeters**, or `-1` if the laser is not
initialized or has no reading. Read it in the loop.

```cpp
void plutoLoop ( void ) {
    int16_t front = XRanging.getRange ( FRONT );   // mm, or -1
    Monitor_Print ( "Front mm: ", front );
}
```

### `bool XRanging.isTriggered(laser_e laser)`
Returns `true` when the laser's range is below its trigger threshold. Also drives
the laser's LED GPIO if one is configured.

```cpp
void plutoLoop ( void ) {
    if ( XRanging.isTriggered ( FRONT ) ) {
        Monitor_Println ( "Obstacle ahead!" );
    }
}
```

### `void XRanging.initObjectAvoidance(uint16_t _avoidDist, laser_e _laser1, laser_e _laser2 = -1, laser_e _laser3 = -1, laser_e _laser4 = -1)`
Configures automatic object avoidance: sets the avoidance distance (mm) and the
lasers to watch (1 to 4). Do it once at startup.

```cpp
void plutoInit ( void ) {
    // Avoid at 400 mm using the FRONT and BACK lasers.
    XRanging.initObjectAvoidance ( 400, FRONT, BACK );
}
```

### `void XRanging.enableOA(void)`
Enables the object-avoidance behaviour. Turn it on when entering Developer Mode.

```cpp
void onLoopStart ( void ) {
    XRanging.enableOA();
}
```

### `void XRanging.disableOA(void)`
Disables object avoidance and turns off the laser LEDs. Turn it off on exit.

```cpp
void onLoopFinish ( void ) {
    XRanging.disableOA();
}
```

## Usage Example

Initialize the lasers at startup, read them each loop, and run object avoidance
while Developer Mode is active.

```cpp
#include "PlutoPilot.h"

// Power-up: initialize lasers and configure avoidance.
void plutoInit ( void ) {
    XRanging.init ( FRONT, 300 );
    XRanging.init ( LEFT );
    XRanging.initObjectAvoidance ( 400, FRONT, BACK );
}

// Dev button pressed: enable object avoidance.
void onLoopStart ( void ) {
    XRanging.enableOA();
}

// While active: read distances and react.
void plutoLoop ( void ) {
    int16_t front = XRanging.getRange ( FRONT );   // mm, or -1
    Monitor_Print ( "Front mm: ", front );

    if ( XRanging.isTriggered ( FRONT ) ) {
        Monitor_Println ( "Obstacle ahead!" );
    }
}

// Dev button released: disable object avoidance.
void onLoopFinish ( void ) {
    XRanging.disableOA();
}
```
