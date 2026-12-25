# STM32G431 3-Phase BLDC Motor Driver (FOC)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![KiCad](https://img.shields.io/badge/EDA-KiCad-314CB0.svg)](https://www.kicad.org/)
[![MCU](https://img.shields.io/badge/MCU-STM32G431C8-03234B.svg)](https://www.st.com/en/microcontrollers-microprocessors/stm32g431c8.html)

A highly efficient Brushless DC (BLDC) motor driver with Field-Oriented Control (FOC) support. Designed to provide smooth and precise motor control for robotics and advanced automation applications.

![3D PCB Render](motor_driver.png)

---

## Key Features

- **FOC-Ready MCU**: Powered by the **STM32G431C8Ux** (ARM Cortex-M4F @ 170 MHz) featuring hardware CORDIC & FMAC math accelerators and three integrated operational amplifiers.
- **3-Phase Low-Side Current Sensing**: Independent `2 mΩ` (2512) shunt resistors per phase with RC anti-aliasing filters feeding the MCU's internal op-amps (`OPAMP1`–`OPAMP3`) for simultaneous 3-phase current reconstruction.
- **DC Bus Voltage Monitoring**: Scaled voltage divider (`47 kΩ / 2.2 kΩ`) with hardware 3.3 V Zener overvoltage clamping (`MMSZ3V3-HT`) on `PA0`.
- **Robust Gate Drive & Power Stage**: Three **IR2184** half-bridge gate drivers with built-in dead-time/shoot-through protection, bootstrap diodes (`US1M`), fast turn-off gate diodes (`1N4148W`), and six TO-220 N-channel MOSFETs protected by `SMAJ54A` TVS diodes and `3 × 470 µF` DC-bus bulk capacitance.
- **Multi-Stage Power Architecture**: Wide-input `XL7015` buck converter (`VBUS → +12V` for gate drivers), followed by `L7805` (`+5V` for sensors/interfaces) and `AMS1117-3.3` (`+3.3V` for MCU & analog rails) with ferrite-bead `VDDA` filtering.
- **Opto-Isolated Industrial Control I/O**:
  - High-speed **6N137** optocoupler for `PULSE+ / PULSE-` step/frequency commands.
  - **PC817** optocouplers for `DIR`, `EN`, and `BRK` inputs plus an isolated `ALM+ / ALM-` fault output.
- **Flexible Feedback & Interfaces**: 3-phase Hall-effect sensor header, analog potentiometer speed input (`0–3.3 V`), UART/TFT display port, and SWD debug header.

---

## System Architecture

```mermaid
flowchart LR
    VBUS["DC Bus Input (J5)"] --> BUCK["XL7015 Buck (+12V)"]
    VBUS --> INV["3-Phase Inverter (6x TO-220 NMOS)"]
    VBUS --> VSENSE["Voltage Divider + 3.3V Zener"]
    BUCK --> L7805["L7805 (+5V)"] --> LDO["AMS1117-3.3 (+3.3V)"]
    BUCK --> GDRV["3x IR2184 Gate Drivers"]

    MCU["STM32G431C8Ux"] -->|"PWM_U/V/W & EN_U/V/W"| GDRV --> INV --> MOTOR["BLDC Motor (J3)"]
    INV -->|"3x 2mΩ Shunts + RC Filter"| MCU
    VSENSE -->|"VBUS_SENSE"| MCU

    HALL["Hall Sensors (J6)"] --> MCU
    OPTO["Isolated I/O (J2: 6N137 + PC817)"] <--> MCU
    POT["Potentiometer (J1)"] --> MCU
    TFT["UART / TFT (J7)"] <--> MCU
    SWD["SWD Debug (J4)"] <--> MCU
```

---

## Hardware Subsystems

| Subsystem | Main Components | Notes |
| :--- | :--- | :--- |
| **Microcontroller** | `STM32G431C8Ux` (`U4`), External Crystal (`Y2`), `SW2` Reset | LQFP-48, filtered `VDDA`/`VREF+` via `120 Ω @ 100 MHz` ferrite bead (`L2`) |
| **Power Supply** | `XL7015` (`U1`), `L7805` (`U2`), `AMS1117-3.3` (`U3`) | `VBUS → +12V → +5V → +3.3V` cascade with `VBUS` & `+3.3V` status LEDs |
| **Gate Drivers** | 3× `IR2184` (`U5`–`U7`), `US1M` (`D2, D5, D8`), `10 µF` bootstrap caps | Complementary high/low-side drive with `10 Ω` gate resistors & `1N4148W` turn-off diodes |
| **Power Stage** | 6× TO-220 NMOS (`Q1`–`Q6`), 3× `SMAJ54A` (`D11`–`D13`), 3× `470 µF` (`C30`–`C32`) | 3-phase half-bridge with transient voltage suppression |
| **Current Sensing** | 3× `2 mΩ` 2512 Shunts (`R13`–`R15`), `100 Ω` + `1 nF` RC filters | Routed to internal `OPAMP1`, `OPAMP2`, `OPAMP3` on STM32G431 |
| **Voltage Sensing** | `47 kΩ` (`R43`), `2.2 kΩ` (`R44`), `100 nF` (`C34`), `MMSZ3V3-HT` (`D17`) | ~22.36:1 divider ratio with 3.3 V Zener protection |
| **Isolated I/O** | `6N137` (`U9`), 4× `PC817` (`U10`–`U13`) | Galvanically isolated `PULSE`, `DIR`, `EN`, `BRK` inputs and `ALM` output |

---

## Pinout & Connectors

### MCU Signal Mapping (`STM32G431C8Ux`)

| Function | Signals | STM32 Pins |
| :--- | :--- | :--- |
| **3-Phase PWM** | `PWM_U`, `PWM_V`, `PWM_W` | `PA8`, `PA9`, `PA10` |
| **Gate Driver Enable** | `EN_U`, `EN_V`, `EN_W` | `PB12`, `PB10`, `PB14` |
| **Current Sense (Internal Op-Amps)** | `OPAMP1`, `OPAMP2`, `OPAMP3` (`VINP` / `VOUT`) | `PA1/PA2`, `PA7/PA6`, `PB0/PB1` |
| **Bus Voltage & Speed ADC** | `VBUS_SENSE`, `ADC_SPEED` | `PA0`, `PA3` |
| **Hall Sensors** | `Hall_U`, `Hall_V`, `Hall_W` | `PB6`, `PB7`, `PB8` |
| **Isolated Control & Alarm** | `CMD_PULSE`, `CMD_DIR`, `CMD_EN`, `CMD_BRK`, `OUT_ALM` | `PA15`, `PB5`, `PB4`, `PB2`, `PB15` |
| **UART / TFT** | `TX`, `RX` | `PC10`, `PC11` |
| **SWD Debug** | `SWDIO`, `SWCLK` | `PA13`, `PA14` |

### Board Connectors

| Designator | Description | Pinout / Interface |
| :--- | :--- | :--- |
| `J1` (`POT_ADC`) | Analog Speed Input | 3-pin 2.54 mm header (`+3.3V`, `ADC_SPEED`, `GND`) |
| `J2` (`optokuplor`) | Isolated Control Terminal | 8-pin 5.08 mm terminal block (`Pulse+`, `Pulse-`, `DIR`, `EN`, `BRK`, `COM`, `ALM-`, `ALM+`) |
| `J3` (`MOTOR IN`) | 3-Phase Motor Output | 3-pin connector (`P_U`, `P_V`, `P_W`) |
| `J4` (`SWD`) | Programming / Debug | 4-pin 2.54 mm socket (`+3.3V`, `SWDIO`, `SWCLK`, `GND`) |
| `J5` (`DC INPUT`) | Main Power Input | 2-pin 5.08 mm terminal block (`VBUS`, `GND`) |
| `J6` (`HALL`) | Hall Effect Sensors | 5-pin 3.50 mm terminal block (`+5V`, `Hall_U`, `Hall_V`, `Hall_W`, `GND`) |
| `J7` (`TFT`) | Serial / Display Port | 4-pin 2.54 mm header (`+5V`, `TX`, `RX`, `GND`) |

---

## Repository Structure

```text
.
├── motor_driver.kicad_pro       # KiCad project file
├── motor_driver.kicad_sch       # KiCad schematic
├── motor_driver.kicad_pcb       # KiCad PCB layout
├── motor_driver.pdf             # Exported schematic (PDF)
├── motor_driver.png             # 3D PCB render
├── production/                  # Manufacturing outputs
│   ├── motor_driver.zip         # Gerber & drill files
│   ├── motor_driver_bom.csv     # Bill of Materials (BOM)
│   ├── motor_driver_positions.csv # Pick-and-place CPL file
│   └── netlist.ipc              # IPC-D-356 netlist
├── LICENSE                      # MIT License
└── README.md                    # Project documentation
```

---

## Documentation & Manufacturing

- **Schematic (PDF)**: [motor_driver.pdf](motor_driver.pdf)
- **Bill of Materials (BOM)**: [production/motor_driver_bom.csv](production/motor_driver_bom.csv)
- **Pick & Place (CPL)**: [production/motor_driver_positions.csv](production/motor_driver_positions.csv)
- **Gerbers**: [production/motor_driver.zip](production/motor_driver.zip)

> **Safety Notice**: This board is designed to switch high-current DC bus voltages. Always verify MOSFET ratings, gate-drive polarity, and bus capacitor voltage ratings before applying power, and use a current-limited bench power supply during initial bring-up.

---

## License

This project is open-source hardware released under the [MIT License](LICENSE).
