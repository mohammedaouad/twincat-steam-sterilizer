# TwinCAT steam sterilizer

A PLC-based control system for a simulated 134 °C prevacuum steam sterilizer, developed using Beckhoff TwinCAT 3 and Structured Text (IEC 61131-3).

The project implements automated cycle sequencing, PI temperature control, equipment interlocks, fault handling and operator visualization.

An integrated plant simulation enables execution and testing of the complete sterilization cycle without physical hardware.



![Main screen](docs/hmi_main.png)

## What it does

The cycle follows what a real prevacuum autoclave does:

1. Lock the door and, if enabled, run a vacuum leak test.
2. Pull three vacuum pulses (down to 100 mbar, steam up to 1500 mbar) to get the air out of the chamber.
3. Heat up with steam until both temperature sensors read at least 134 °C.
4. Hold between 134 and 137 °C for the set time. If either sensor drops below 134 °C once, the batch fails.
5. Exhaust the steam, dry under vacuum, let air back in through the sterile filter.
6. Mark the batch PASSED and release the door.

Setpoints, times and timeouts are in a recipe struct (`ST_Recipe`), so they can be changed without touching the code.

If something goes wrong, the cycle jumps to ABORT. The chamber is vented in whichever direction it needs (exhaust above atmosphere, air inlet below), the door stays locked until the pressure is back near 1013 mbar, and the batch is marked FAILED. Reset only works once the cause is gone.

## Screens

The HMI is built with the TwinCAT PLC visualization and has three screens.

The main screen (above) shows the measurements, the current phase, door status, batch result, the AUTO/MANUAL switch and Start/Stop/Reset. The screenshot is from the hold phase, at 134.8 °C on both sensors.

The chamber screen is a simple P&ID. Valves and the pump turn green when they are open or running. In this shot the vacuum valve Y03 is open during a prevacuum pulse:

![Chamber overview](docs/hmi_chamber.png)

The trend screen shows the last 10 minutes of pressure and temperature. Here you can see the three vacuum pulses and the heat-up towards 134 °C:

![Trends](docs/hmi_trend.png)

## Cycle states

| # | State | Leaves when | Timeout |
| --- | --- | --- | --- |
| 0 | IDLE | Start pressed, door closed, steam ready | - |
| 1 | DOOR_LOCK | Door locked | 5 s |
| 2 | LEAK_TEST (optional) | Pressure rise at most 1.3 mbar/min | 15 min |
| 3 | PREVAC_EVACUATE | Pressure at most 100 mbar | 3 min |
| 4 | PREVAC_STEAM | Pressure at least 1500 mbar (3 pulses) | 3 min |
| 5 | HEAT_UP | Both sensors at least 134 °C | 10 min |
| 6 | STERILIZE | Hold time over | hold + 1 min |
| 7 | EXHAUST | Pressure at most 1100 mbar | 5 min |
| 8 | DRYING | Drying time over, under vacuum | 15 min |
| 9 | AIR_INLET | Back near atmosphere | 3 min |
| 10 | COMPLETE | Door opened | - |
| 99 | ABORT | Vented to atmosphere | - |
| 100 | ABORTED | Reset, no active fault | - |

Abort reasons: E-stop, stop button, door, phase timeout, temperature below 134 °C in the hold, overtemperature (138 °C), overpressure (3300 mbar), sensor wire break, TT01/TT02 mismatch above 1 K for 10 s, failed leak test, vacuum pump without running feedback.

## Code structure

```
DUTs   E_CycleState, E_AbortReason, ST_Recipe
GVLs   GVL_IO (I/O, AT %I* / %Q*), GVL_HMI, GVL_Sim
POUs   FB_SterilizerCycle   step chain and abort handling
       FB_TempControl       PI controller with anti-windup
       FB_Valve, FB_ControlValve, FB_VacuumPump, FB_DoorLock
       FB_AnalogIn          scaling and wire break detection
       FB_PlantSim          chamber model
       FB_TrendBuffer       10 min buffer for the trend screen
       F_SatSteamTemp, F_IsRunning
       MAIN
VISUs  VISU_Sterilizer, VISU_Chamber, VISU_Trend
```

MAIN runs the simulation first (it writes the inputs), then scales the inputs, runs the cycle, calls the devices and writes the outputs. In manual mode every device follows its manual command from `GVL_HMI` instead of the cycle.

There are 21 I/O signals: 8 digital in, 3 analog in (pressure PT01, chamber temperature TT01, reference temperature TT02), 9 digital out and 1 analog out for the steam control valve. The second temperature sensor is there because one faulty probe should never be able to pass an unsterile load.

## The simulation

`FB_PlantSim` models the chamber pressure from the steam valve, condensation losses, the vacuum pump, exhaust and air inlet. Above 1100 mbar the temperature follows the saturated steam temperature for that pressure (Antoine equation) with an 8 s lag, which behaves a lot like a real probe. Door and pump feedbacks are delayed like real devices.

`GVL_Sim` has switches for fault injection: E-stop, door, steam supply, pump fault, wire breaks, a sensor offset and the leak rate. That's how I tested every abort path.


## Tests

All run with a short test recipe (1 min hold, 30 s drying).

| Test | What I did | Result |
| --- | --- | --- |
| Normal cycle | Start | COMPLETE, batch PASSED |
| E-stop | E-stop during HEAT_UP | Vented through exhaust, door stayed locked, ABORTED (ESTOP), reset blocked until E-stop released |
| Stop under vacuum | Stop during PREVAC_EVACUATE | Vented through air inlet, ABORTED (STOP_BUTTON) |
| Sensor mismatch | TT02 +2 K during STERILIZE | ABORTED after 10 s (SENSOR_DISCREPANCY) |
| Wire break | TT01 wire break during HEAT_UP | ABORTED immediately (SENSOR_FAULT) |
| Pump fault | No pump feedback | ABORTED after 3 s (PUMP_FAULT) |
| Door | Door signal lost during HEAT_UP | ABORTED immediately (DOOR) |
| Leak test pass | Leak 0.5 mbar/min | Measured about 0.5, cycle continued |
| Leak test fail | Leak 5 mbar/min | ABORTED (LEAK_TEST) |
| Timeout | Steam supply lost before PREVAC_STEAM | ABORTED after 20 s (TIMEOUT) |
| Start blocked | Steam not ready in IDLE | Start ignored |

One open problem I found while testing: if the pressure sensor PT01 fails, its value freezes, so ABORT can never confirm that the chamber is at atmosphere. The machine stays in ABORT with the door locked. That's the safe side, but it should vent by time instead. It's on the list.

## Running it

## Running the project

**Requirements:** TwinCAT 3.1 Build 4026 with User Mode Runtime.

1. Open `Sterilyser.sln`.
2. Build the project, activate the configuration and start the PLC.
3. Open `VISU_Sterilizer` and switch to AUTO mode.
4. Press Start to run the sterilization cycle.

For a shorter test cycle, set the hold time to 1 minute and the drying time to 30 seconds.

No physical hardware is required. Keep the physical I/O unlinked while simulation mode is enabled.

## Still to do

## Future Improvements

- Improved pressure sensor failure handling.
- Alarm history with timestamps and acknowledgment.
- Automated PLC unit testing with TcUnit.
- Migration to Siemens TIA Portal (S7-1500, PLCSIM and WinCC).
