# ERC findings

Electrical Rules Check of `schema/xwo36fr4.kicad_sch`.

- **Date:** 2026-12-23
- **Tool:** KiCad 10.0.9 (`kicad-cli sch erc`)
- **Result:** 0 errors, 1 warning

To repeat the check from the project root:

```
kicad-cli sch erc --severity-all -o erc.rpt schema/xwo36fr4.kicad_sch
```

## Open

| Severity | Check | Finding | Action |
|---|---|---|---|
| Warning | `multiple_net_names` | Labels `GND` and `IN -` are on the same net. KiCad uses `GND` in the netlist. | Harmless. Delete the `IN -` label to clear it. |

## Resolved

| Severity | Check | Finding | Fix |
|---|---|---|---|
| Error | `power_pin_not_driven` | U4 pin 5 (VIN), net `IN +` | Added `PWR_FLAG` |
| Error | `power_pin_not_driven` | U1 pin 1 (VIN), net `27V` | Added `PWR_FLAG` |
| Error | `power_pin_not_driven` | U1 pin 3 (GND), net `GND` | Added `PWR_FLAG` |

These were not wiring faults. Connectors, inductors and diodes are passive in
KiCad, so ERC could not tell that these nets are powered.

## Checks disabled in the project

ERC did not run these:

- Global label only appears once in the schematic
- Four connection points are joined together
- SPICE model issue
- Assigned footprint doesn't match footprint filters

## Not covered by ERC

ERC checks connections, not part choice. Found by manual review.

Fixed:

- The current shunt was missing, so the current limit could not work. Added R9
  (0.015 Ω) between `GND` and `OUT -`.
- C7 (feedforward) ran from U1 feedback to `GND`. Moved across SW1.

Still open before PCB layout:

- [ ] **R9:** the 0603 footprint is too small. It dissipates about 0.135 W at
      3 A; a typical 0603 is rated for 0.1 W. Use 1206 or 2512, or a copper track.
- [ ] **U3:** confirm package and pinout. The schematic uses SOT-89; the part on
      the original board looks like SOT-23.
- [ ] **J1, J2:** no footprint assigned.
- [ ] **C3, C4:** no value. 100 nF suggested for C3; measure C4 if possible.
- [ ] **SW3:** at full travel the current limit is about 6 A, above the 3 A
      rating of U1 and D3.
- [ ] **Input voltage:** above about 27 V the input passes through to the `27V`
      net. U3's absolute maximum input is 30 V, so stay at or below about 25 V.
