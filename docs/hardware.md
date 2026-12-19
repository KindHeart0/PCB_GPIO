# Hardware Documentation

## Project

- Application: Microcontroller-based GPIO and communication interface board
- Organization: TomiRobo, University of Toyama
- Status: Design under review
- PCB manufacturing support: JLCPCB

## Hardware

| Subsystem | Component or interface |
|---|---|
| Microcontroller | STM32G474CBTx |
| External crystal | 25 MHz, XRCGE25M000FBA1AR0 |
| Inertial measurement unit | ICM-45686 |
| CAN | 2 × ATA6561, four-pin JST XA connectors (J9 and J10), switchable 120 Ω termination |
| RS-485 | MAX3485, four-pin JST XA connector (J11), fixed 120 Ω termination |
| DC-DC converter | M78AR05-0.5 |
| 3.3 V regulator | AZ1117CH-3.3TRG1 |
| MOSFET | AO3400A |
| Heater | PWM-controlled resistive heater circuit |
| Debugging | SWD (J6 and J7) |
| External interfaces | GPIO and timer outputs (J1–J5), PB11 and PB10 (J8) |
| Input and supply rails | Nominal 24 V input (J12), 5 V and 3.3 V rails |
| CAD | KiCad 10 |

The four-layer PCB measures approximately 74.75 × 58.5 mm. Nominal thickness is 1.6 mm. The four M3 mounting holes have a diameter of 3.2 mm. TP1 and TP2 expose 5 V and 3.3 V, respectively.

### Connector pin assignments

Pins are listed in numerical order, starting at pin 1.

| Connector | Signals |
|---|---|
| J1 | GND, PC13, PA8 (HRTIM_CHA1), PC14, PA9 (HRTIM_CHA2) |
| J2 | GND, PA4, PB14 (HRTIM_CHD1), PB2, PB15 (HRTIM_CHD2) |
| J3 | GND, PB7, PA0 (TIM5_CH1), PB9, PA1 (TIM5_CH2) |
| J4 | GND, 5 V, PA6 (TIM3_CH1) |
| J5 | GND, 5 V, PB6 (TIM4_CH1) |
| J6 | NC, NC, 3.3 V, SWDIO, GND, SWCLK, GND, SWO, NC, T_JTDI / NC, GND via R5, NRST, VCP_RX, VCP_TX |
| J7 | 3.3 V, SWCLK, GND, SWDIO, NRST |
| J8 | PB11, PB10, 5 V, GND |
| J9, J10 | 5 V, GND, CANH, CANL |
| J11 | 5 V, GND, A, B |
| J12 | GND, 24 V (PCB only) |

J9 and J10 replace the previous two-pin CAN connectors (CANL, CANH). SW2 selects termination through R13 on J9 and R12 on J10. J11 uses R15 for termination.

## Schematic files

Open `GPIO.kicad_pro` in `hardware/`. The root schematic `GPIO.kicad_sch` references `PCU.kicad_sch`, `RS485_MAX485E.kicad_sch`, `GPIO_CAN.kicad_sch` (CANFD) and `IMU_ICM.kicad_sch` by relative filename.

## Verification

KiCad 10.0.6 loaded all five sheets. ERC flagged a missing CAN2_RX label on the CANFD sheet and unmatched 5 V and 3.3 V sheet labels. The root assigns CAN2_RX to PB12, but U3 pin 4 is on a separate net. DRC also flagged shorts, clearance violations and eight unrouted connections. Resolve these issues before fabrication.

Functional validation results, firmware and measured performance are undocumented.
