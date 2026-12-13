# Hardware design notes

## Scope
This document records the hardware implementation; it does not establish measured performance.

## Processing and sensing
The STM32G474CBTx is paired with an XRCGE25M000FBA1AR0 crystal. The ICM-45686 provides inertial sensing. The board includes an SWD connector and SPI-related nets.

## Communication
Two ATA6561 CAN transceivers and one MAX3485 RS-485 transceiver are present. Three 120-ohm resistors are included in the layout. Actual bus configuration and termination requirements depend on the installation.

## Power
The layout includes M78AR05-0.5 and AZ1117CH-3.3TRG1 power conversion components, with nets labeled +24V and +5V. The AO3400A MOSFET is also present. Supply limits and thermal performance have not been validated here.

## PCB
Four copper layers, nominal thickness 1.6 mm, four M3 mounting holes. Designed in KiCad 10. The board includes LEDs, DIP and push switches, solder jumpers and test points.

## Verification plan
Check supply rails and current consumption, SWD access, IMU communication, CAN and RS-485 communication, and GPIO operation. These are proposed checks, not completed tests.
