# HAB-2 Recovery System

**Leffell Space Program, high-altitude balloon flight 2 (HAB-2)**

An independent audible locator beacon for a high-altitude balloon payload. It has its own microcontroller and battery, so the payload can still be found by sound if the main flight computer fails. HAB-2 passed 100,000 ft and the payload was recovered.

## Why
HAB-1 was recovered with an active buzzer, an Apple AirTag, and an APRS antenna. For HAB-2 I wanted a beacon that shares no power or code with the main flight computer (an Arduino Mega), so one failure could not take out the ability to find the payload. The AirTag was flown again as a second locator.

## Design criteria
| Requirement | Target |
|---|---|
| Independence | Runs separately from the main flight program |
| Power | Own battery, separate from the Mega |
| Audibility | Can be heard from the ground |
| Timing | Silent during ascent; starts buzzing on descent (~1,000 ft) |
| Mass | 150-200 g total |

## Hardware
| Part | Notes |
|---|---|
| Seeed Studio XIAO ESP32S3 | Controller |
| MOSFET driver module | PWM input, 5-36 V load output; switches the buzzer |
| Piezo buzzer | 6 V DC |
| Push button | Arms the timer at launch |
| 3.7 V 2000 mAh single-cell LiPo | Sized well above the calculated 7-hour runtime to cover cold-temperature capacity loss |
| 3D-printed case and cover | Fusion 360 (`.f3d` files in this repo) |
| Soldered perfboard | |

## Software
- Arduino IDE, C++ (Arduino core for ESP32)
- [`HAB2RecoverySystem.ino`](HAB2RecoverySystem.ino)

| Pin | Function |
|---|---|
| D4 | Buzzer (via MOSFET module) |
| D6 | Arm button (`INPUT_PULLUP`) |

## How it works
1. Press the button before launch. The buzzer chirps four times to confirm it is armed.
2. A 145-minute timer starts: 10 minutes from arming to launch plus 135 minutes of flight. The 135-minute figure was set by the flight team.
3. When the timer ends, the buzzer beeps (0.5 s on, 0.5 s off) until the battery dies, so it keeps sounding until the payload is found.

The timer approximates the ~1,000 ft descent target without needing an altitude sensor.

## How to run
1. Open `HAB2RecoverySystem.ino` in the Arduino IDE with the XIAO ESP32S3 board package installed.
2. Set `minsBeforeLaunch` and `flightMins` for your flight profile.
3. Upload, connect the LiPo, and press the button about 10 minutes before launch.

## Results
- The balloon passed 100,000 ft. [Verify: exact peak altitude]
- The payload landed in a forest and was recovered. The AirTag started reporting once the team got close.

## Status
Flown and recovered. Possible next steps:
- Replace the push button with automatic launch detection
- Trigger buzzing from an altitude sensor instead of a timer
- Move from perfboard to a PCB
