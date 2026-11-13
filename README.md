# Trinity Devices Controller

[日本語 (Japanese)](README_jp.md)

An STM32G431-based controller board for driving solenoid valves and peripheral devices over CAN using the `gn10_can` protocol. Both 12V and 24V hardware revisions are included in this repository.

![24V Board](docs/trinity-device-controller-24v-picture.jpg)

## Table of Contents

1. [Overview](#1-overview)
2. [Hardware Variants](#2-hardware-variants)
3. [LED Patterns](#3-led-patterns)
4. [System Architecture](#4-system-architecture)
5. [Build & Flash](#5-build--flash)
6. [Documents](#6-documents)
7. [License](#7-license)

## 1. Overview

- **MCU**: `STM32G431K8Tx` (128 MHz SYSCLK)
- **CAN Interface**: `FDCAN1` (Classic CAN, 1 Mbps) via `MCP2562` transceiver with selectable 120 Ω termination jumper (`JP1`)
- **Protocol**: `gn10_can` (`SolenoidDriverServer`, `dev_id = 0`)
- **Current Firmware Status**:
  - 8-channel solenoid output (`IN1`–`IN8` / `OUT1`–`OUT8`) controlled via CAN
  - Heartbeat blinking on `LED1`
  - `TIM2` PWM (`CH1`–`CH4`, 25 kHz) initialized with 0% duty cycle
  - `LED2`, `LED3`, `POWER_SW`, `UART`, servo control, and fan control are not yet implemented in `app/src/app.cpp`

## 2. Hardware Variants

### 12V Version (`trinity-devices-controller/`)

- **Power**: `LM25145RGYR` DC-DC converter (`VCC` to `+12V`), `NJM7805SDL1` (`VCC` to `+5P`), `NJM12888F33` (`+5V` to `+3.3V`)
- **Solenoid Outputs**: 8 channels (`OUT1`–`OUT8`, JST-XH 2-pin) via `TLP293-4` optocouplers and `IRFML8244TRPBFTR` MOSFETs with `SS2040FL` flyback diodes
- **Servo Outputs**: 4 channels (`PWM1`–`PWM4`, JST-XH 3-pin, `+12V` rail) isolated via `ISO6540FQDBQRQ1`
- **Fan Output**: 1 channel (XT30 2-pin, `+12V` rail) via `TLP293` and `TPN1R603PL`
- **Note**: Also used as a 12V DC-DC converter power supply for Jetson Orin Nano Super

| PCB | Schematic |
| :---: | :---: |
| ![12V PCB](docs/trinity-device-controller-12v-pcb.png) | ![12V Schematic](docs/trinity-devices-controller-12v-sch.png) |

### 24V Version (`trinity-devices-controller_24V/`)

- **Power**: Dual `NJW4132U2-B` DC-DC converters with fuses (`F1`, `F2`) generating `24V_1` (`OUT1`–`OUT4`) and `24V_2` (`OUT5`–`OUT8`), `NJM7812SDL1` (`VCC` to `+12V`), `NJM12888F33` (`+5V` to `+3.3V`)
- **Solenoid Outputs**: 8 channels (`OUT1`–`OUT8`, JST-XH 2-pin) via `TLP293-4` optocouplers and `SSM6K819R` MOSFETs with `SS2040FL` flyback diodes
- **Note**: Servo and fan circuits are omitted in the 24V version

| Photo | Schematic |
| :---: | :---: |
| ![24V Photo](docs/trinity-device-controller-24v-picture.jpg) | ![24V Schematic](docs/trinity-devices-controller-24v-sch.png) |

## 3. LED Patterns

| LED | Pin / Rail | Pattern | Description |
| :--- | :--- | :--- | :--- |
| `LED1` (`D18`) | `PB4` | 1 Hz blink (500 ms ON / 500 ms OFF) | Firmware heartbeat |
| `LED2` (`D19`) | `PA15` | OFF | Currently unused in firmware |
| `LED3` (`D20`) | `PB3` | OFF | Currently unused in firmware |
| `IN1`–`IN8` (`D5`–`D8`, `D21`, `D24`–`D26`) | `PA4`–`PA10`, `PB5` | ON when active / OFF when inactive | Mirrors solenoid output state (`OUT1`–`OUT8`) |
| Power LEDs | `+3.3V`, `+5V`, `+12V`, `VCC` (12V: `+5P`; 24V: `VCC_1`, `VCC_2`, `24V_1`, `24V_2`) | Solid ON | Lights up when each power rail is energized |

## 4. System Architecture

### Software & Hardware Overview

![Architecture](docs/architecture.png)

Source: [docs/architecture.pu](docs/architecture.pu)

### Runtime & CAN Sequence

![Sequence](docs/sequence.png)

Source: [docs/sequence.pu](docs/sequence.pu)

## 5. Build & Flash

### Prerequisites

- CMake (>= 3.22)
- Ninja
- `arm-none-eabi-gcc` toolchain (or STM32CubeCLT)
- ST-Link / OpenOCD / STM32CubeProgrammer for flashing

### Build

```bash
cmake --preset Debug
cmake --build --preset Debug
```

For Release build:

```bash
cmake --preset Release
cmake --build --preset Release
```

The output ELF is generated at `build/Debug/trinity-devices-controller.elf` (or `build/Release/trinity-devices-controller.elf`).

### Flash

Connect an ST-Link programmer and flash via VSCode or CLI:

- **VSCode**: `Tasks: Run Task` -> `Flash Firmware (ST-Link)`
- **CLI**:
  ```bash
  STM32_Programmer_CLI -c port=SWD -w build/Release/trinity-devices-controller.elf -v
  ```

## 6. Documents

| Document | Description |
| :--- | :--- |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | Development workflow, commit rules, and coding rules |
| [docs/coding-rules.md](./docs/coding-rules.md) | Detailed coding rules |
| [docs/architecture.pu](./docs/architecture.pu) | Architecture diagram (PlantUML) |
| [docs/sequence.pu](./docs/sequence.pu) | Sequence diagram (PlantUML) |

## 7. License

This repository is licensed under the [MIT License](./LICENSE).
