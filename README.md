# STM32 OBD-II Automotive Diagnostic Dashboard & Trip Logger

A single-board automotive diagnostics device: an STM32 microcontroller reads live engine data
through the vehicle's OBD-II port over CAN, displays it locally, and logs trips to a microSD
card. This is a student/learning project — not a certified automotive product.

## Status

- [x] Repository and architecture plan
- [ ] Bench CAN simulation (PC-based simulator, no car needed)
- [ ] Firmware: CAN receive task + OBD-II PID decoding
- [ ] Firmware: display task (SSD1306/ILI9341)
- [ ] Firmware: microSD logging (FatFS)
- [ ] Firmware: accelerometer sensor driver
- [ ] FreeRTOS conversion (tasks, queues, mutexes)
- [ ] Fault handling (timeouts, stale data, missing SD)
- [ ] Bench validation & measured results
- [ ] Enclosure + supervised vehicle trial

## Architecture

```
Vehicle OBD-II port
        | CAN (500 kbit/s)
        v
CAN transceiver (SN65HVD230 / TJA1050)
        |
        v
STM32 Black Pill (STM32F411CEU6)
   |      |      |
   SPI    I2C    UART
   |      |      |
  TFT +  MPU6050  Debug/telemetry
  microSD
```

## Getting started

- Firmware: open `firmware/` in STM32CubeIDE (coming soon).
- Simulation-first development: see `docs/PLAN.md` for the phase where everything is tested
  on a PC CAN simulator before touching hardware.

## License & credits

Firmware design inspired by and planned to build on
[leonardoilinovic/stm32-obd2-can-dashboard](https://github.com/leonardoilinovic/stm32-obd2-can-dashboard)
(MIT). Full attribution and license will be added with the first firmware commit.
