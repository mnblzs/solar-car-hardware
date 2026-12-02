# Solar Car Hardware Design (2024 Engineering Training)

[简体中文](README.md) | **English**

This project targets the 2024 Engineering Training new-energy car design. It consists of a boost charger board, a supercapacitor storage/protection board, and a control expansion board. The three PCBs handle charging, storage protection, regulated supply and motor drive respectively, and provide connectors for the MCU and peripheral modules.

## 1. Main Functions

| Function | Hardware Implementation |
| --- | --- |
| Boost charging | CN3305 charging circuit linking an external solar source to the supercapacitor bank |
| Storage and cell protection | Three supercapacitors in series, each with an overvoltage bleeder branch |
| Regulated supply | TPS63070 buck-boost converter feeding the on-board 5 V rail |
| Motor drive | DRV8837 single H-bridge between MCU signals and a brushed DC motor |
| MCU connection | Two 20-pin headers for an STM32F103 minimum-system board |
| Peripheral expansion | RFID, voice module, marker lamp, status LEDs and mode-select headers |

## 2. PCB Description

### 2.1 Boost Charger Board

The charger board is built around the CN3305, with an AO4468, SS34, inductor, current-sense resistor and input/output filtering capacitors forming the boost charging circuit. A status indicator circuit is provided; both input and output use XT30 connectors.

Charging is isolated on its own board: the input connects to the solar source and the output to the supercapacitor board, separating the charger from the storage and load sides.

| Item | Configuration |
| --- | --- |
| Charge controller | CN3305 |
| Power devices | AO4468, SS34 |
| Inductor | 6.8 µH |
| Power input | CN1, XT30 connector |
| Charge output | CN4, XT30 connector |

### 2.2 Supercapacitor Storage/Protection Board

The storage board uses three nominal 100 F, 2.7 V supercapacitors in series. Each cell has a BW6101 together with an AO4402-MS, power resistor and indicator circuit forming an overvoltage bleeder branch.

The capacitors and the per-cell protection circuits share one PCB. U37 connects directly to the capacitor bank for charging; CN1 is the load output, switched by an on-board switch before feeding the control expansion board.

| Item | Configuration |
| --- | --- |
| Storage devices | 3 × 100 F, 2.7 V supercapacitors in series |
| Cell protection | BW6101, AO4402-MS and external bleeder branches |
| Charge connector | U37 |
| Load output connector | CN1 |
| On-board control | Load output switch and indicator circuit |

### 2.3 Control Expansion Board

The control expansion board accepts an STM32F103 minimum-system board and concentrates power conversion, motor drive and peripheral connectors on a single carrier; the MCU plugs in via headers.

**Power section**: TPS63070RNMT buck-boost converter with a 1.5 µH inductor and input/output filtering capacitors; the output is designed for approximately 5 V to accommodate the voltage swing of a discharging supercapacitor bank. An AO3401A MOSFET branch is placed on the input side; CN3 brings in capacitor power and CN2 connects an external main power switch.

**Motor section**: DRV8837DSGR brushed DC motor driver. Inputs IN1 and IN2 connect to PA1 and PA0; outputs OUT1 and OUT2 reach the motor through the U6 terminal block.

**MCU and adjustment section**: U14 and U15 are two 20-pin headers for the STM32F103 minimum-system board. An on-board potentiometer connects to PB1; U13 provides three mode-select jumpers on PA5, PA4 and PB10.

**Peripheral section**: connectors for an RFID reader, voice module, top red marker lamp and auxiliary status LEDs. Card reading, voice announcement and indication are implemented through external modules together with MCU signals.

| Functional unit | Main device or connector | Connection |
| --- | --- | --- |
| Buck-boost supply | TPS63070RNMT | On-board 5 V rail |
| Input MOSFET branch | AO3401A | Power input side |
| Motor drive | DRV8837DSGR, U6 | IN1 to PA1, IN2 to PA0 |
| MCU headers | U14, U15 | 20 pins each, STM32F103 minimum-system board |
| On-board potentiometer | R4 | Adjustment signal to PB1 |
| Mode select | U13 | PA5, PA4, PB10 |
| Peripheral connectors | CN1, H6, U8, U9, U12 | Voice, RFID and indicator LEDs |

## 3. Connector Reference

Reference designators below are described per PCB. Pin numbering follows the schematic; identical designators on different boards do not imply the same interface.

### 3.1 Charger Board and Supercapacitor Board

| PCB | Ref. | Purpose | Pin definition |
| --- | --- | --- | --- |
| Charger board | CN1 | External power input | 1: GND; 2: VIN (+) |
| Charger board | CN4 | Charge output | 1: VOUT (+); 2: GND |
| Supercapacitor board | U37 | Charge connector | 1: VCC (+); 2: GND |
| Supercapacitor board | CN1 | Load output | 1: GND (−); 2: positive via on-board U1 switch (+) |

### 3.2 Control Expansion Board

| Ref. | Purpose | Pin / signal connection |
| --- | --- | --- |
| CN3 | Supercapacitor power input | 1: GND_BAT (−); 2: VCC_BAT (+) |
| CN2 | External main power switch | 1: on-board GND; 2: GND_BAT |
| U6 | DC motor output | 1: OUT1; 2: OUT2 |
| CN1 | Voice module | 1: 5V; 2: PA2; 3: PA3; 4: GND via U1 switch |
| H6 | RFID reader module | 1: NC; 2: PA10; 3: PA9; 4: GND; 5: 5V |
| U12 | Top red marker lamp | 1: 5V; 2: Q2 collector via R13; control signal PA6 |
| U8 | Auxiliary status LED | 1: PA8; 2: 3V3 via R5 |
| U9 | Auxiliary status LED | 1: PA7; 2: 3V3 via R7 |
| U13 | Mode-select jumpers | 1/2: PA5/3V3; 3/4: PA4/3V3; 5/6: PB10/3V3 |
| H7 | Common ground tap | 1–5: GND |
| U14, U15 | MCU headers | STM32F103 minimum-system board; full pinout in schematic |

CN2 switches the whole board through the negative return path. GND_BAT and on-board GND are separate nets; pin 4 of the voice connector CN1 is also controlled by the U1 switch and is not tied directly to a fixed GND. The on-board 3V3 net connects to the external MCU board interface.

## 4. Project Files

Designed in EasyEDA Pro (JLCEDA Professional). The project contains schematic and PCB files for the following three boards.

| Project block | Content |
| --- | --- |
| cap | Supercapacitor storage and per-cell protection circuits |
| CN3305充电板1.0.1 | Boost charging circuit |
| 扩展板1.1.1 | Power conversion, motor drive, MCU headers and peripheral interfaces |

## Repository Structure

```text
solar-car-hardware/
├── README.md                                  # Project documentation (Chinese)
├── README_EN.md                               # English README (this file)
├── LICENSE                                    # CC0-1.0 public domain dedication
├── NOTICE                                     # Copyright, license notice and sources
├── SHA256SUMS                                 # Checksums for design files
├── docs/
│   └── 嘉立创项目说明.md                        # Platform release notes
├── images/                                    # Photos / PCB previews of the three boards
└── hardware/
    └── 24年工训太阳能小车控制板.epro2           # EasyEDA Pro project (three boards)
```

`hardware/` holds a single EDA project (charger, supercapacitor and control expansion boards); `images/` is for previews only.

## 5. Open Source License

The original design files and documentation in this project that the author is entitled to license are released under the **CC0-1.0 (CC0 1.0 Universal) Public Domain Dedication**. To the fullest extent permitted by law, the author waives copyright and related rights in those materials; where part of the waiver is ineffective, the fallback license in CC0 applies.

Anyone may copy, modify, redistribute and use them commercially without further permission, without any requirement for attribution, license notice retention or disclosure of modifications. Voluntary attribution is welcome but is not a condition of use.

This license covers only content the author is entitled to license. Third-party device documentation, component libraries, footprints, models, markings and reference designs remain subject to their original licenses and are not affected by this project's choice of license. CC0 does not grant or waive trademark or patent rights.

## 6. Project Notes and Scope of Use

This is an early personal learning and practice project. This release primarily organizes the PCB design files and hardware functional documentation. Given the experience level at the time, the circuit design, component selection, file annotations and documentation may contain oversights; comments and corrections are welcome.

Functional descriptions here explain hardware structure and interface intent. They do not represent verification of whole-board performance, reliability or fitness for a particular application. Nominal device values and design settings are not measured board-level specifications, and the released files do not imply production readiness. Before replicating, modifying or using the design in a real product, verify it against the specific components, load and operating environment.

To the extent permitted by applicable law, the project is provided "as is" without warranty of performance, fitness for purpose or otherwise; warranty and liability limitations are governed by the CC0-1.0 dedication and applicable law.

## 7. Discussion and Acknowledgements

Some design ideas drew on publicly shared community solutions; sincere thanks to the authors for their work. If a reference is missing, a statement is inappropriate, or ownership is in question, please point to the specific file and source so it can be checked and corrected promptly.

Issues, suggestions and ideas for discussion are welcome.

## Related Repositories

Other hardware projects in the same series share the same structure, license and organization:

- [`gh125-cable-tester`](https://github.com/mnblzs/gh125-cable-tester) — GH125 harness continuity and pinout test fixture (TP4059 charging, GH125 connector matrix)
- [`stm32f4-dev-board`](https://github.com/mnblzs/stm32f4-dev-board) — 2025 season infantry robot STM32F407 development board (ME3121 / AMS1117 supply, SN65HVD232D CAN)
- [`mt6835-magnetic-encoder`](https://github.com/mnblzs/mt6835-magnetic-encoder) — RM25 engineering robot MT6835 magnetic encoder module (STM32F103 acquisition, CAN output)
- [`usb3-redriver-pi3eqx7502`](https://github.com/mnblzs/usb3-redriver-pi3eqx7502) — USB 3.0 long-cable repeater board (PI3EQX7502, DIP-switch EQ / DE)
