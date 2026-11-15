# Scheduler-Timer.h

Read the clock, run code every so often with an `Interval`, or let the scheduler call your functions at a set rate.

Included by `PlutoPilot.h`.

## Clock

### `uint32_t micros ( void )`

Time since power-up in microseconds. It wraps to 0 after about 71.6 minutes, so compare times by subtracting them
( `micros ( ) - start` ), which stays right across the wrap.

### `uint32_t millis ( void )`

Time since power-up in milliseconds. It wraps after about 49.7 days.

```cpp
void plutoLoop ( void ) {
  uint32_t start = micros ( );
  int16_t z      = Estimate_Get ( Position, Z );
  uint32_t took  = micros ( ) - start;                  // right even across the wrap

  Monitor_Print ( "z:", ( int ) z );
  Monitor_Println ( " us:", ( int ) took );
}
```

## `Interval`

A timer you poll: `set ( )` returns `true` once its time is up. C++ only.

**Declare it at file level** ( or `static` in a function ): it then starts zeroed. A local `Interval` holds garbage.

### `bool Interval.set ( uint32_t time, bool repeat )`

On the first call, starts a period of `time` ms ( clamped to 1 to 5000 ). Returns `true` when the period is up:

- with `repeat` `true`, it then starts the next period from that moment and returns `false` until it is up;
- with `repeat` `false`, it keeps returning `true` on every call, until `reset ( )`.

**The first call fixes the period.** Later calls do not change it, whatever `time` they pass, until `reset ( )`.

**It is only as fast as you call it.** In `plutoLoop ( )`, every 100 ms by default, a period is rounded up to whole
ticks: 50 ms is true every tick ( 100 ms ), and 150 ms every second tick ( 200 ms ).

```cpp
Interval every1s;

void plutoLoop ( void ) {
  if ( every1s.set ( 1000, true ) ) {
    Monitor_Println ( "Batt mV:", ( int ) Bms_Get ( Voltage ) );
  }
}
```

### `void Interval.reset ( void )`

Forgets the period: the next `set ( )` starts a new one, with its `time`.

### `bool Interval.check ( )`

Like `set ( )` without starting or changing anything: `true` when the period started by `set ( )` is up, starting the
next one when it repeats. **On an `Interval` that `set ( )` never started, or after `reset ( )`, it is always `true`.**

## Scheduler

The scheduler calls functions of your own at a set rate, each time you call `Execute_Scheduled ( )`.

### `task_fn_t`, `ScheduledFn`, `Scheduler_Task`

<!-- wiki-check: skip -->
```cpp
typedef void ( *task_fn_t ) ( void );    // a task: no arguments, returns nothing

typedef struct { uint32_t _cookie; ScheduledFn *head; } Scheduler_Task;    // the list of tasks
```

Declare a `Scheduler_Task` at file level and pass its address to the functions below. `ScheduledFn` is one entry of
its list; do not use its fields.

### `bool Scheduler_Add ( Scheduler_Task *t, task_fn_t _task_function, uint32_t interval_ms, bool repeat )`

Adds `_task_function`, to run every `interval_ms` ms ( or once, with `repeat` `false` ). The first run is one interval
after the add, counted from the add itself: a task added in `plutoInit ( )` whose interval has passed since power-up
runs on the first `Execute_Scheduled ( )`. Returns `false` only if `t` or the function is `NULL`.

- **Use an `interval_ms` no shorter than your `plutoLoop ( )` period** ( 100 ms by default ). After a long pause
  ( Developer Mode off ), `Execute_Scheduled ( )` steps over every missed interval one by one: a 1 ms task after
  10 minutes is about 600 000 steps, tens of ms inside one flight loop. 0 is not allowed at all ( see below ).
- **Add each task once, in `plutoInit ( )`.** Every add takes about 24 bytes of RAM that is never checked against the
  stack, so a stream of adds silently overwrites memory. Every add also adds an entry, even for a function already in
  the list, so a task added twice runs twice. `onLoopStart ( )` runs again after every RC link stall, so an add there
  repeats.

> **Not available in FW 3.15 with `interval_ms` 0:** the first `Execute_Scheduled ( )` then never returns, and the
> flight loop stops. Use 1 or more.

### `void Execute_Scheduled ( Scheduler_Task *t )`

Runs every task whose interval is up, once each, and removes the one-shot tasks it ran. Call it in `plutoLoop ( )`;
tasks run only while it is called.

- A task runs at most once per call. If calls are slower than its interval, the missed runs are skipped, and it stays
  on its own rate: a 150 ms task called every 100 ms runs on 2 calls out of 3.
- Tasks run in the reverse of the order they were added.
- **A task must not call `Scheduler_Add ( )`, `Scheduler_Cancel ( )` or `Scheduler_Clear ( )`**: a cancel or clear
  makes the scheduler use memory it has just freed, and a task added by a one-shot task can be lost. Use `repeat`
  `false` for a task that runs once, and add every task in `plutoInit ( )`.

### `bool Scheduler_Cancel ( Scheduler_Task *t, task_fn_t _task_function )`

Removes `_task_function` ( the one added last, if it was added more than once ). Returns `false` if it was not in the
list.

### `void Scheduler_Clear ( Scheduler_Task *t )`

Removes every task.

```cpp
Scheduler_Task tasks;

void printAlt ( void ) {
  Monitor_Println ( "alt:", ( int ) Estimate_Get ( Position, Z ) );
}

void plutoInit ( void ) {
  Scheduler_Add ( &tasks, printAlt, 500, true );    // every 500 ms, once added
}

void plutoLoop ( void ) {
  Execute_Scheduled ( &tasks );
}
```

## Behaviour and limits

- `Interval` and the scheduler are checked only when your code calls them, so their timing is never finer than your
  `plutoLoop ( )` period ( `setUserLoopFrequency ( )` on [FC-Config.h](FC-Config) ).
- A task runs inside `plutoLoop ( )`: keep it short, with no waiting loops.

## Known limitations

- In FW 3.15, `Scheduler_Add ( )` with `interval_ms` 0 stops the flight loop at the next `Execute_Scheduled ( )`.
- In FW 3.15, `Scheduler_Cancel ( )` or `Scheduler_Clear ( )` called from inside a task is undefined, and a
  `Scheduler_Add ( )` from inside a one-shot task can be lost.
- In FW 3.15, `Scheduler_Add ( )` never reports that memory ran out.

## Usage Example

Each example is a complete `PlutoPilot.cpp`. To use two of them together, merge the bodies of the hooks that have
the same name.

### Two rates from one loop

The altitude every tick, the battery once a second.

```cpp
#include "PlutoPilot.h"

Interval battTick;

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
}

void onLoopStart ( void ) {
  battTick.reset ( );    // the first battery line one second after Developer Mode goes on
}

void plutoLoop ( void ) {
  Monitor_Println ( "alt:", ( int ) Estimate_Get ( Position, Z ) );

  if ( battTick.set ( 1000, true ) ) {
    Monitor_Println ( "mV:", ( int ) Bms_Get ( Voltage ) );
  }
}

void onLoopFinish ( void ) {
}
```

### A scheduled task and a one-shot message

```cpp
#include "PlutoPilot.h"

Scheduler_Task tasks;

void printAlt ( void ) {
  Monitor_Println ( "alt:", ( int ) Estimate_Get ( Position, Z ) );
}

void printReady ( void ) {
  Monitor_Println ( "ready" );
}

void plutoRxConfig ( void ) {
  Receiver_Mode ( Rx_ESP );
}

void plutoInit ( void ) {
  Scheduler_Add ( &tasks, printAlt, 300, true );       // every 300 ms
  Scheduler_Add ( &tasks, printReady, 2000, false );   // once, 2 s after power-up or at the first tick after
}

void onLoopStart ( void ) {
}

void plutoLoop ( void ) {
  Execute_Scheduled ( &tasks );
}

void onLoopFinish ( void ) {
}
```

---

*Verified against API 1.8.10 / FW 3.15.12.*
