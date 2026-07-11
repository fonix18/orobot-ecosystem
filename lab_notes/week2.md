## Day 1: Encoder & wheels characterization

**Code:** commit `463675d` on orobot-esp32-actuator-node — UART console drives motors manually; GPIO ISR
counts encoder pulses.

**Method:** 8 runs × 10 revolutions per wheel, counts logged to spreadsheet,
averaged. Duty varied 35–40% to confirm speed independence.

### Results

| Property | Value |
|---|---|
| CPR (counts per wheel revolution) | **196** (single-channel, ANYEDGE) |
| Wheel circumference | 120 mm |
| Resolution | 120 / 196 = **0.612 mm per pulse** |
| Wheelbase | 70 mm |
| Dead zone (AAA pack) | left 35% duty, right 30% |
| CPR vs speed | no dependence observed (35–40% duty) |

### Notes for future reference

- Single optical channel per wheel → **no direction from hardware**;
  odometry sign taken from commanded direction.
- Dead zone is a *voltage* threshold: duty % shifts as the battery drains.
  Values above valid at test-day pack voltage. A noticable hysteresis also observed we need PID absorbs the drift.
