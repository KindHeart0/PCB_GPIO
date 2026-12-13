# Hardware Documentation

This document summarizes the supplied KiCad design and project information. It does not provide circuit analysis or establish measured performance.

## Project

- Application: Microcontroller-based GPIO and communication interface board
- Organization: TomiRobo, University of Toyama
- Status: Hardware designed; functional validation is not documented
- PCB manufacturing support: JLCPCB

## Hardware

| Subsystem | Component or interface |
|---|---|
| Microcontroller | STM32G474CBTx |
| External crystal | 25 MHz, XRCGE25M000FBA1AR0 |
| Inertial measurement unit | ICM-45686 |
| CAN | 2 × ATA6561 transceivers |
| RS-485 | MAX3485 transceiver |
| DC-DC converter | M78AR05-0.5 |
| 3.3 V regulator | AZ1117CH-3.3TRG1 |
| MOSFET and heater | AO3400A; PWM-controlled resistive heater circuit |
| Debugging | SWD |
| External interfaces | GPIO and PWM |
| Input and supply rails | Nominal 24 V input; 5 V and 3.3 V rails |

The PCB design specifies four copper layers and a nominal thickness of 1.6 mm. Existing project notes record four mounting holes, three 120-ohm resistors, status LEDs, switches, solder jumpers, and test points. The supplied files use the KiCad 10 file format.

## Schematic files

The top-level `GPIO.kicad_sch` retains its original absolute paths for the `PCU`, `CANFD`, and `IMU_ICM` sheets. Those sheet files are included in `hardware/` unchanged, but the absolute references may need relinking when the project is opened outside its original environment. The KiCad files have been preserved byte-for-byte.

## Verification

Functional validation results, firmware, and measured performance are not documented.
