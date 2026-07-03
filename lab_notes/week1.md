## Day 1: FreeRTOS tasks + scope verification

- vTaskMotorControl (prio 5): 100ms period, GPIO2 toggle
- vTaskHeartbeat (prio 1): 1000ms period, esp_log output

- Scope results (GPIO2, 70MHz scope, 240MHz CPU):
  - Pulse width (back-to-back gpio_set_level HIGH/LOW): 250 ns measures GPIO toggle speed within a single task execution.
  - Period between pulses: 100 ms (stable, no visible jitter)

## Day 2: FreeRTOS Queue IPC

- Queues copy **by value** — pass the address of a real stack struct (`&cmd`).
- `portMAX_DELAY` = block forever, zero CPU. On receive: wait for data. On send: wait for a free slot.
- Consumer slower than producer → queue fills → producer blocks (**backpressure**). For motor commands consider newest-wins instead: `xQueueOverwrite` on a depth-1 queue.
- Higher number = higher priority. Data arriving unblocks the prio-5 consumer → it **preempts** the prio-3 sender immediately.
- A task that never blocks **starves** everything below it — every task loop must block somewhere (queue / delay / semaphore). Heartbeat at prio 1 = canary; ESP-IDF idle watchdog reboots after ~5 s.
- Stack HWM = min free ever, in **words** (×4 → bytes). Sizing: usage = alloc − HWM×4 → alloc ≈ usage ÷ 0.8, round up. Only trust after real code paths ran.
- `esp_timer_get_time()` returns **µs**, not ms.
