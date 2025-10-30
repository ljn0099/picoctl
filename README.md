# picoctl

**picoctl** is a simple Bash script to automate common tasks with RP2040, RP2350, and RP2350-RISC-V microcontrollers using OpenOCD. It also allows connecting to a serial port for debugging.

> This is an independent project and is not affiliated with or endorsed by Raspberry Pi Ltd.

---

## Features

- Flash firmware (`load`) to supported targets.
- Microcontroller control: `reboot`, `halt`, `reset-halt`, `resume`.
- Start an OpenOCD debug server (`debug-server`).
- Connect to a serial port (`serial`) for debugging.
- Configurable parameters: target, OpenOCD speed, serial port, and baud rate.

---

## Requirements

- **Bash**
- **OpenOCD** with support for your target (e.g., `rpi-openocd`)
- **tio** for serial connections

---

## Usage
```bash
./picoctl [OPTIONS]
