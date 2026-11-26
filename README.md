# DARWIN Power Distribution Board

Power distribution board (PDB) for DARWIN, CMU MRSD Team D. It powers and protects the robot from three 12 V LiFePO4 batteries (B1, B2, B3). B1 and B2 in series form the 24 V arm stack.

The board:

- monitors each battery (INA228: voltage and current for B1, B3 and the stack; B2 = stack − B1);
- gives the B1 and B3 inputs reverse-polarity and overvoltage protection (LM74900-Q1 ideal diode with back-to-back BSC014N04LSI FETs, TVS clamps);
- switches the two Jetsons, the accessory outputs and the drive and arm contactors on command, each through its own protected switch (LM74900-Q1 for the Thor, TPS259470A eFuses for the Xavier and accessories);
- runs the soft-power latch, the hardware e-stop and contactor precharge;
- is controlled by a socketed Teensy 4.1 with an MCP23017 I/O expander.

## Repository layout

| Folder | Contents |
|---|---|
| `hardware/` | Schematic (`.sch`), board (`.brd`) and part library (`team_d.lbr`), Fusion 360 Electronics / EAGLE format |
| `manufacturing/` | Gerbers, Excellon drill file and FreeDFM results |
| `bom/` | Bill of materials |
| `docs/` | Milestone 2 analysis and schematic printout, Milestone 3 layout review |

Gerber files:

| File | Layer |
|---|---|
| `TeamD_PDSfinal_m.cmp` | Top copper |
| `TeamD_PDSfinal_m.sol` | Bottom copper |
| `TeamD_PDSfinal_m.plc` / `.pls` | Top / bottom silkscreen |
| `TeamD_PDSfinal_m.stc` / `.sts` | Top / bottom solder mask |
| `TeamD_PDSfinal_m.drd` | Excellon drill |
| `TeamD_PDSfinal_m.dim` | Board outline |

Board: 2 layers, FR4, 1.6 mm (0.062"), 1 oz copper, 200 × 100 mm, solder mask and silkscreen on both sides.

## Status

- Final design submitted for the course PCB assignment (Milestone 4).
- ERC 0 errors, DRC 0 errors, 0 unrouted connections.
- FreeDFM: no spacing, annular-ring or drill violations (see `manufacturing/TeamD_PDSfinal_FreeDFM.txt`).
- Not yet fabricated or tested.

## Open items (need hardware)

- **Contactor coil current.** F1 (coil supply) is a 5 A fast fuse sized for an estimated inrush; measure the real coil current on a 12 V bench supply. Firmware must close the two contactors one at a time.
- **Load capacitance on the drive and arm buses.** Sets the off-board precharge resistor values and the precharge time-out.
- **Thermal check.** Measure the input-stage FETs with a thermal camera at load. The board has less copper per FET than the M2 analysis assumed (1 oz, under 1 cm² per FET instead of 6 cm² of 2 oz).
- **xArm control-box e-stop terminals.** Confirm type and voltage before wiring the second e-stop channel.

## Opening the design

Open `hardware/TeamD_PDSfinal.sch` and `hardware/TeamD_PDSfinal.brd` in Fusion 360 Electronics (or EAGLE 9). Keep `team_d.lbr` alongside them.
