# GPIO PCB

Custom microcontroller and peripheral interface board developed at TomiRobo, University of Toyama.

**Status: Hardware design available; functional validation not documented.**

## Hardware specifications

| Subsystem | Component / specification |
|---|---|
| MCU | STM32G474CBTx |
| External crystal | XRCGE25M000FBA1AR0 |
| IMU | ICM-45686 |
| CAN interfaces | 2 × ATA6561 |
| RS-485 | MAX3485 |
| DC-DC converter | M78AR05-0.5 |
| 3.3 V regulator | AZ1117CH-3.3TRG1 |
| MOSFET | AO3400A |
| Debug connector | FTSH-107-01-L-DV-K-A |
| PCB | 4 copper layers, 1.6 mm |
| CAD | KiCad 10 |

## Architecture

The design combines an STM32G4 microcontroller, inertial sensing, CAN and RS-485 physical interfaces, external GPIO connectors and onboard power conversion. The PCB includes four M3 mounting holes, status LEDs, a DIP switch, solder jumpers and test points.

## Design documentation

- [Hardware specifications and design notes](docs/hardware.md)
- [TomiRobo technical blog](https://sites.google.com/view/tomirobo/activity/tech-blog) — a dedicated article is planned.

## Validation

Measured performance, firmware and functional test results are not documented. The hardware design should not be treated as a validated production design.

## Acknowledgements

PCB manufacturing support was provided by JLCPCB. Developed as part of TomiRobo.

## License

No open-source license has been specified.
