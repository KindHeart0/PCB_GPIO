# GPIO PCB

![GPIO PCB 3D rendering](images/gpio_3d.webp)

## 1. Overview

The GPIO PCB is a microcontroller-based GPIO and communication interface board developed by TomiRobo at the University of Toyama.

## 2. PCB Overview

The illustration above is a 3D rendering of the PCB design. The board has four copper layers and a nominal thickness of 1.6 mm.

## 3. 3D Models

- [View interactive STL model](models/gpio.stl)
- [STEP model for mechanical CAD](models/gpio.step)

## 4. Hardware Specifications

| Subsystem | Component or interface |
|---|---|
| Microcontroller | STM32G474CBTx |
| External crystal | 25 MHz, XRCGE25M000FBA1AR0 |
| Inertial measurement unit | ICM-45686 |
| CAN | 2 × ATA6561 transceivers |
| RS-485 | MAX3485 transceiver |
| DC-DC converter | M78AR05-0.5 |
| 3.3 V regulator | AZ1117CH-3.3TRG1 |
| MOSFET | AO3400A |
| Heater | PWM-controlled resistive heater circuit |
| Debugging | SWD |
| External interfaces | GPIO and PWM |
| Input and supply rails | Nominal 24 V input; 5 V and 3.3 V rails |
| CAD | KiCad 10 |

## 5. Development Status

Hardware design is available. Functional validation results have not been documented.

## 6. Repository Structure

```text
.
├── README.md
├── .gitignore
├── hardware/
│   ├── GPIO.kicad_pro
│   ├── GPIO.kicad_sch
│   ├── GPIO.kicad_pcb
│   ├── RS485_MAX485E.kicad_sch
│   ├── PCU.kicad_sch
│   ├── CANFD.kicad_sch
│   └── IMU_ICM.kicad_sch
├── models/
│   ├── gpio.step
│   └── gpio.stl
├── docs/
│   ├── hardware.md
│   └── schematic.pdf
└── images/
    └── gpio_3d.webp
```

## 7. Schematic

- [KiCad project](hardware/GPIO.kicad_pro)
- [KiCad schematic](hardware/GPIO.kicad_sch)
- [KiCad PCB layout](hardware/GPIO.kicad_pcb)
- [Schematic PDF](docs/schematic.pdf)

## 8. Technical Documentation

- [Hardware documentation](docs/hardware.md)
- [TomiRobo technical blog](https://sites.google.com/view/tomirobo/activity/tech-blog) — a dedicated article about this board is planned and has not been published.

## 9. Acknowledgements

Component footprints were sourced from [Ultra Librarian](https://www.ultralibrarian.com/). PCB manufacturing support was provided by JLCPCB. This project was developed as part of TomiRobo at the University of Toyama.

## 10. License

No open-source license has been specified.
