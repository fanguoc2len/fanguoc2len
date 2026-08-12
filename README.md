# Embedded Software & Digital Systems

I build embedded software and digital systems with an emphasis on clear
architecture, deterministic behavior, verification, and honest documentation.
My current direction is automotive embedded development with STM32 and CAN.

## Technical Focus

- Embedded C/C++ and modular firmware design
- STM32CubeIDE, GPIO, timers, PWM, ADC, UART, I2C, and SPI
- Non-blocking timing, state machines, signal decoding, and fail-safe behavior
- CAN fundamentals, UDS basics, and introductory AUTOSAR concepts
- ESP32 development with ESP-IDF and Apple HomeKit integration
- FPGA development with Verilog, PicoRV32, Vivado, and host-side verification

## Selected Projects

### [STM32 Automotive Lamp Controller](https://github.com/fanguoc2len/stm32-automotive-lamp-controller)

STM32F103 lamp-control firmware with CAN signal decoding, command priority,
non-blocking blink timing, communication timeout handling, and traceable
requirements. Hardware validation is still pending; host-side logic tests cover
the platform-independent modules.

### [Tank Controller Firmware](https://github.com/fanguoc2len/tank-controller-firmware)

Portable C controller using a finite-state machine, HAL callbacks, sensor
filtering, latched fault handling, simulation, unit tests, and GitHub Actions.

### [ESP32 HomeKit Bridge](https://github.com/fanguoc2len/esp32-homekit-bridge)

Modular ESP-IDF application with Apple HomeKit services, Wi-Fi provisioning,
GPIO and NeoPixel drivers, multiple build profiles, secret scanning, and CI.

### [RISC-V Mini Computer](https://github.com/fanguoc2len/RISC-V-computer)

PicoRV32 computer for Basys 3 with boot ROM, SRAM, UART, SPI, PS/2, VGA text
output, memory-mapped peripherals, NPU-style experiments, and Vivado testbenches.

## Engineering Practices

- Requirements and test cases are kept close to the implementation.
- Generated artifacts, credentials, and machine-local data stay out of Git.
- CI and host-side tests are used where hardware-independent validation is
  practical.
- Repository documentation distinguishes implemented, simulated, and
  hardware-validated behavior.

## Current Direction

I am strengthening my automotive embedded foundations through STM32 firmware,
CAN/UDS exercises, defensive C, testing, and requirement-driven development.

## Contact

- GitHub: [@fanguoc2len](https://github.com/fanguoc2len)
- Email: [joseevo155@gmail.com](mailto:joseevo155@gmail.com)
