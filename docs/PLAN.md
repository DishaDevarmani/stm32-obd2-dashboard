# Development Plan (simulation-first)

Vehicle access is not confirmed yet, so all CAN behavior is first verified against a PC-based
simulator (python-can + a virtual bus or a cheap USB-CAN adapter). Hardware milestones come later.

## Phase 0 — Learning and repo setup (current)
- Watch the core-concept videos listed in docs/RESOURCES.md.
- Set up STM32CubeIDE, blink an LED, get UART logs printing.

## Phase 1 — Bench simulation
- python-can virtual bus on PC that emulates an ECU answering OBD-II Mode 01 requests
  (RPM, speed, coolant temp, throttle).
- STM32 CAN peripheral in loopback mode first (no transceiver needed): send a request,
  receive our own frame, decode it, print over UART.
- Then connect a USB-CAN adapter (e.g., canable/cantact or MCP2515 module) between PC
  simulator and the real transceiver for end-to-end tests.

## Phase 2 — Firmware core (bare-metal first, RTOS later)
- OBD-II request builder + response parser (Mode 01 PIDs 0x0C, 0x0D, 0x05, 0x04).
- Stale-data detection: mark a PID unavailable if no response within 1 s.
- UART CLI for debugging: request PID, dump last frames, stats.

## Phase 3 — Peripherals
- SSD1306 OLED or ILI9341 TFT over SPI: live values + status line.
- microSD over SPI with FatFS: CSV trip logs (timestamp, PID, value).
- MPU6050 over I2C: motion capture for the event-recorder feature.

## Phase 4 — FreeRTOS conversion
- Tasks: can_rx (highest), obd_poll, display, logger, health/watchdog.
- Queues for frames; mutex for UART and SPI bus sharing.
- Watchdog with per-task check-in.

## Phase 5 — Fault handling and measurement
- Timeout/retry for each PID request, missing-card behavior, brownout note in CSV.
- Measure: request-response latency, poll jitter, worst-case logging latency.

## Phase 6 — Hardware deployment (only if vehicle access is approved)
- Enclosure, fused 12 V input, OBD-II pigtail. Supervised testing only.
