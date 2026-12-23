# r2r-dac-kicad

KiCad 10 hardware files, Gerber/drill outputs, ERC/DRC reports, schematic/PCB PDFs, and 3D renders for an 8-bit (`D7-D0`) resistor-ladder DAC stage with an `LM358` buffer, `L7805` regulator, and `IRF9540N` MOSFET stage.

## Contents
- **KiCad Source:** `miniprjct.kicad_pro`, `miniprjct.kicad_sch`, `miniprjct.kicad_pcb`
- **Fabrication (Gerbers & Drills):** `*-Edge_Cuts.gbr`, `*-F_Cu.gbr`, `*-B_Cu.gbr`, `*-F_Mask.gbr`, `*-B_Mask.gbr`, `*-F_Paste.gbr`, `*-B_Paste.gbr`, `*-F_Silkscreen.gbr`, `*-B_Silkscreen.gbr`, `*-NPTH.drl`, `*-PTH.drl`, `*-job.gbrjob`
- **Reports:** `ERC.rpt` (add `DRC.rpt` if generated separately)
- **Visuals & Exports:** `SCHEMATIC.pdf`, `PCB.pdf`, and 3D renders

## Preview

### 3D PCB Renders
![3D PCB Top View](miniprjct/top_view.jpeg)
![3D PCB Isometric View](miniprjct/isometric_view.jpeg)

### Schematic & PCB Exports
- [View Schematic (PDF)](miniprjct/SCHEMATIC.pdf)
- [View PCB Layout (PDF)](miniprjct/PCB.pdf)

## Verification & Pre-Fab Checks
- Confirm `Q1` (`IRF9540N`) pinout, polarity, and gate drive match the intended switching path.
- Confirm `U1` (`LM358`) and `U2` (`L7805`) power rails and `PWR_FLAG` placement pass ERC/DRC with no unintended shorts.
- Add `BOM.csv` if ordering assembled boards.
