# Hardware — as-built schematic

- `schematic.pdf` — as-built schematic of the STM32F446RE 2WD robot, drawn in KiCad 10 from the assembled breadboard prototype and checked against the physical robot (2026-09-22). ERC: 0 errors / 0 warnings.
- `kicad/thesis_robot.kicad_sch` — KiCad schematic source (A4, single sheet).
- `kicad/robot_modules.kicad_sym` — project symbol library (LM2596 module, TB6612 JMOD, HC-06, VL53L0X, HC-SR04, FIT0450 motor).
- `power_tree.png` / `.svg` — power tree diagram (same net names as the schematic).

Net names: `VBAT` (2S LiPo), `+5V` (Buck #1), `+3V3` (NUCLEO 3V3, I2C pull-ups only), `+6V_PACK` / `+5V_BT` (4×AA → Buck #2 → HC-06), `GND` (single star point).
Notes 1–10 on the sheet record what was verified on the physical robot, including where the build differs from earlier test records (VL53L0X on +5V, left motor = TB6612 B channel with swapped leads, PA4 unconnected).
