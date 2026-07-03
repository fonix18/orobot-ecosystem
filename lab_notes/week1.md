## Day 1: FreeRTOS tasks + scope verification

- vTaskMotorControl (prio 5): 100ms period, GPIO2 toggle
- vTaskHeartbeat (prio 1): 1000ms period, esp_log output

- Scope results (GPIO2, 70MHz scope, 240MHz CPU):
  - Pulse width (back-to-back gpio_set_level HIGH/LOW): 250 ns measures GPIO toggle speed within a single task execution.
  - Period between pulses: 100 ms (stable, no visible jitter)
