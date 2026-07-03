# orobot
 
An autonomous mobile robot (AMR) built across three platforms — Raspberry Pi 4,
ESP32, and STM32 —. Built on a salvaged Edison V2
chassis, with its own real-time actuator control, ROS2 Jazzy navigation stack,
vision-based localization, and independent hardware safety layer. Basically, overengineering for the sake of learning.
 
## Architecture (6 nodes)
 
| Node | Platform | Role | Repo |
|---|---|---|---|
| A — Brain | Raspberry Pi 4 · Ubuntu 24.04 · ROS2 Jazzy | Nav2, localization, mission engine, HMI | `orobot-ros2-brain` |
| B — Actuator | ESP32-Wroom · FreeRTOS | Motor PID, encoders, obstacle IR | `orobot-esp32-actuator-node` |
| C — Sensor/Comms | STM32F103 · bare-metal C | GPS, SD logging, TFT,| `orobot-stm32-sensor-node` |
| D — Vision | ESP32-Cam | MJPEG stream to Pi | `orobot-esp32cam-vision-node` |
| E — Dashboard | Laptop · PyQt6 | Telemetry + steering override | `orobot-operator-dashboard` |
| F — Safety | Arduino | Independent hardware watchdog / e-stop | (standalone, in this repo) |
 
## Structure
 
```
orobot-ecosystem/
  README.md          ← you are here
  lab_notes/          ← dated engineering journal, one entry per working day
```
 
Each node lives in its own repo (linked as a submodule here once it's tested).
`lab_notes/` is a daily log of the progress.
 
## Links
 
- LinkedIn: _to be added_