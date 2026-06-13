# 18650 Cell Charger

A single-cell **18650 Li-ion charging board** designed in **KiCad**, fabricated,
and bench brought-up. Built as a proving ground for the power-path ICs feeding
into the IEEE Concordia Ebike **BMS** project.

## Design

- **Charger:** TP4056 linear Li-ion charge controller (USB input)
- **Protection:** DW01A protection IC paired with an FS8205A dual MOSFET
  (over-charge / over-discharge / over-current cut-off)
- **Cell:** single 18650 cell holder

## Status

Complete — designed, fabricated, and brought up on the bench (charge
termination and protection behaviour verified). Used to de-risk power-path
component choices ahead of the 40 A BMS design.

## Repository contents

| Path | Description |
|------|-------------|
| `18650_charger_v1.kicad_pro` | KiCad project file |
| `18650_charger_v1.kicad_sch` | Schematic |
| `18650_charger_v1.kicad_pcb` | PCB layout |
| `18650_charger_v1.kicad_dru` | Design rules |
| `production/` | Fabrication outputs (Gerbers / drill) |

---

*Kelvin Zigah — Electrical Engineering, Concordia University*
