# Scheduler-Timer.h

Timing utilities and task scheduling: read the system clock, throttle work with
the `Interval` helper, or run periodic callbacks with the scheduler.

## Type Definitions

### `task_fn_t`
Signature for a scheduled task (no arguments, returns void).

```cpp
typedef void (*task_fn_t)(void);
```

## Structures

### `ScheduledFn`
One node in the scheduler's task list.

```cpp
typedef struct ScheduledFn {
    task_fn_t task_function;     // function to execute
    uint32_t interval_ms;        // execution interval (ms)
    uint32_t last_run_ms;        // last execution time
    bool repeat;                 // whether the task repeats
    struct ScheduledFn *next;    // next task in the list
} ScheduledFn;
```

### `Scheduler_Task`
The scheduler handle you pass to the scheduler functions.

```cpp
typedef struct {
    uint32_t _cookie;     // lazy-init guard
    ScheduledFn *head;    // head of the task list
} Scheduler_Task;
```

## Timing Functions

### `uint32_t micros(void)`
Returns the elapsed time since boot in microseconds.

```cpp
void plutoLoop ( void ) {
    uint32_t start = micros();
    // ... work ...
    uint32_t elapsed = micros() - start;
    Monitor_Print ( "us: ", ( int ) elapsed );
}
```

### `uint32_t millis(void)`
Returns the elapsed time since boot in milliseconds.

```cpp
void plutoLoop ( void ) {
    Monitor_Print ( "ms: ", ( int ) millis() );
}
```

## Interval Class

A lightweight non-blocking timer (C++ only). Declare it globally, then poll it in
`plutoLoop()`.

### `bool set(uint32_t time, bool repeat)`
Configures the interval (`time` in ms, clamped to 1 - 5000) and returns `true`
when it has elapsed. Calling it each loop makes a self-configuring throttle.

```cpp
Interval sensorTick;

void plutoLoop ( void ) {
    if ( sensorTick.set ( 50, true ) ) {   // true once every 50 ms
        Monitor_Println ( "tick" );
    }
}
```

### `void reset(void)`
Resets the interval's timing state.

```cpp
Interval tick;

void onLoopStart ( void ) {
    tick.reset();   // start timing fresh on entry
}
```

### `bool check(void)`
Returns `true` if the interval has elapsed (without reconfiguring it).

```cpp
Interval tick;

void plutoLoop ( void ) {
    if ( tick.check() ) {
        Monitor_Println ( "elapsed" );
    }
}
```

## Scheduler Functions

Register periodic callbacks once, then drive the scheduler every loop.

> `Scheduler_Add` allocates memory, so register tasks once (in `onLoopStart`),
> never inside `plutoLoop()`.

### `bool Scheduler_Add(Scheduler_Task *t, task_fn_t _task_function, uint32_t interval_ms, bool repeat)`
Adds a task that runs every `interval_ms`. Returns `true` on success.

```cpp
Scheduler_Task scheduler;
void sensorTask ( void ) { /* ... */ }

void onLoopStart ( void ) {
    Scheduler_Add ( &scheduler, sensorTask, 100, true );   // every 100 ms
}
```

### `void Execute_Scheduled(Scheduler_Task *t)`
Runs any due tasks. Call it every loop.

```cpp
void plutoLoop ( void ) {
    Execute_Scheduled ( &scheduler );
}
```

### `bool Scheduler_Cancel(Scheduler_Task *t, task_fn_t _task_function)`
Removes a specific task. Returns `true` if it was found and cancelled.

```cpp
void onLoopFinish ( void ) {
    Scheduler_Cancel ( &scheduler, sensorTask );
}
```

### `void Scheduler_Clear(Scheduler_Task *t)`
Removes all scheduled tasks (frees the list).

```cpp
void onLoopFinish ( void ) {
    Scheduler_Clear ( &scheduler );
}
```

## Usage Examples

### Interval throttling

```cpp
#include "PlutoPilot.h"

Interval sensorTick;
Interval statusTick;

void plutoLoop ( void ) {
    if ( sensorTick.set ( 50, true ) ) {          // every 50 ms
        int32_t accelX = Sensor_Get ( Accelerometer, X );
        Monitor_Print ( "AccelX: ", accelX );
    }

    if ( statusTick.set ( 1000, true ) ) {        // every second
        Monitor_Println ( "Status OK" );
    }
}
```

### Periodic tasks with the scheduler

```cpp
#include "PlutoPilot.h"

Scheduler_Task scheduler;

// Task callbacks: no arguments, return void.
void sensorTask ( void ) {
    int32_t accelX = Sensor_Get ( Accelerometer, X );
    Monitor_Print ( "AccelX: ", accelX );
}

// Register tasks once when Developer Mode starts.
void onLoopStart ( void ) {
    Scheduler_Add ( &scheduler, sensorTask, 100, true );   // every 100 ms
}

// Drive the scheduler every loop.
void plutoLoop ( void ) {
    Execute_Scheduled ( &scheduler );
}

// Clean up on exit.
void onLoopFinish ( void ) {
    Scheduler_Clear ( &scheduler );
}
```
