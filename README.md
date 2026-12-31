<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/header-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/header-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header.svg" width="100%" alt="High Torque FOC based Robotic Actuator Driver. A TMC6200 motor driver board, designed, soldered and running a motor.">
</picture>

## Running on the bench

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/demo-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/demo-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/demo-dark.svg">
  <img src="assets/demo.svg" width="100%" alt="Left: the motor running in open loop. Right: the driver board wired to an STM32 Nucleo board and the motor.">
</picture>

The motor turning in open loop, and the full setup: driver board, STM32 Nucleo and gimbal motor. The bench supply showed 12.0 V and 0.06 A during this run, with nothing attached to the shaft.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/stats-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/stats-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img src="assets/stats.svg" width="100%" alt="Power MOSFETs in three half-bridges: 6. Phases with inline current sensing: 3. Board size in mm, two layers: 65 × 60. 0.06 A in open loop, no load: 12 V.">
</picture>

## Status

- [x] Schematic, two-layer PCB and parts list (revision 2.1)
- [x] Board soldered and brought up
- [x] Motor running in open loop
- [ ] Field-oriented control with SimpleFOC on the STM32F411RE
- [ ] AS5047 magnetic encoder for closed-loop torque, speed and position

## Design decisions

- **One integrated gate driver.** My [earlier BLDC driver](https://github.com/hamzava/stm32-bldc-drive) used three separate gate driver chips. The TMC6200 replaces them with one part that is set up over SPI and reports its own faults.
- **Current sensing on every phase.** Each phase has its own shunt resistor in line with the motor, because field-oriented control needs to know the phase currents.
- **Two layers, wide power areas.** Copper zones carry the high-current paths on a 65 × 60 mm board.

## Building it

<p>
<img src="assets/foc-bench-43.jpg" width="49%" alt="The board on the bench with a power supply, soldering iron and multimeter">
<img src="assets/foc-bringup-43.jpg" width="49%" alt="The assembled board with jumper wires added during bring-up">
</p>

The board on my bench during soldering and testing. The jumper wires in the second photo were added during bring-up.

## What I'd change on the next board

- **Tantalum capacitor footprints.** The ones I used were the wrong size for the parts. I'll check each footprint against the real part before ordering.
- **Test points for power.** There are none on this board. The next one needs them on the supply rails, so they are easy to measure.
- **Status LEDs.** There are none, so you can't see at a glance whether the board has power.

## Main parts

| Part | Job |
|---|---|
| TMC6200-TA | Three-phase gate driver with SPI setup and diagnostics |
| 6 × FQD13N06L | Power MOSFETs |
| AMS1117-3.3 | 3.3 V supply on the board |
| STM32F411RE Nucleo | Runs the control code, connected through headers |
| GBM5010-150T | Gimbal motor used for testing |

## Files

- [Hardware](Hardware): schematic and copper layers as PDFs
- [Docs](Docs): block diagram, parts list and 3D view
- [Firmware](Firmware): to be added once it is stable
