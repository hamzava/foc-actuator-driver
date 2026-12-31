# ⚡ High Torque FOC Actuator Driver (work in progress)
### TMC6200 gate driver + STM32F411RE + magnetic encoder

A three-phase driver board for a high torque BLDC robotic actuator, designed for Field Oriented Control (FOC) with cascaded torque, speed and position loops. It is the successor to my [discrete BLDC driver](https://github.com/hamzava/stm32-bldc-drive), replacing the separate gate driver ICs with one integrated, SPI-configurable driver.

![PCB Layout](Docs/3dView.png)

## ◆ Hardware

| Part | Role |
|---|---|
| TMC6200-TA | Three-phase gate driver with SPI configuration and diagnostics |
| 6 × FQD13N06L (DPAK) | Three half-bridges |
| 3 × 10 mΩ shunts | Inline current sensing on each phase |
| AMS1117-3.3 | On-board 3.3 V supply |
| STM32F411RE (external) | Control, connected through pin headers |

- **PCB:** 2 layers, 65 × 60 mm, revision 2.1, designed in KiCad with power zones for the high-current paths.
- **Headers:** SPI, six PWM inputs with enable and fault, and three current-sense outputs.
- **Target motor:** GBM5010-150T gimbal motor.

## ◆ Status

✅ Schematic, 2-layer PCB and BOM  
✅ Open-loop motor operation  
🟡 In progress: FOC with SimpleFOC on the STM32F411RE  
🟡 Next: AS5047 magnetic encoder for closed-loop control  

Firmware will be added to `/Firmware` as it becomes stable.

## ◆ Repository structure

```
Docs/      Block diagram, BOM, 3D view
Hardware/  Schematic and copper layers (PDF)
Firmware/  To be added
```
