# GPIO PCB

![GPIO PCB 3D rendering](images/gpio_3d.webp)

## 1. Overview

The GPIO PCB is a microcontroller-based GPIO and communication interface board developed by TomiRobo at the University of Toyama.

## 2. PCB Overview

The board measures approximately 74.75 × 58.5 mm, with four copper layers, a nominal thickness of 1.6 mm and four M3 mounting holes.

## 3. 3D Models

- [View interactive STL model](models/gpio.stl)
- [STEP model for mechanical CAD](models/gpio.step)

The rendering and both models show the current layout. Some component bodies, including the connectors and DC-DC converter, are missing. Use the PCB footprints to check placement.

## 4. Hardware Specifications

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

## 5. Development Status

This revision is under review. Electrical and layout checks flag CAN signal and supply mismatches, shorts and unrouted connections. Resolve these issues before fabrication. Functional validation is undocumented.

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
│   ├── GPIO_CAN.kicad_sch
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
- [TomiRobo technical blog](https://sites.google.com/view/tomirobo/activity/tech-blog)

## 9. Acknowledgements

Component footprints were sourced from [Ultra Librarian](https://www.ultralibrarian.com/). PCB manufacturing support was provided by JLCPCB. This project was developed as part of TomiRobo at the University of Toyama.

## 10. License

No open-source license has been specified.
