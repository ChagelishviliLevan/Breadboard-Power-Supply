# Breadboard Power Supply

A KiCad power-supply PCB for Arduino and breadboard experiments. Two independent selectors let each output rail use nominal 5 V or 3.3 V.

![3D render of the breadboard power supply with a DC barrel jack, two regulators and green screw terminals](https://github.com/user-attachments/assets/235ed22f-db85-49d6-a87d-37143c02d07f)

## Circuit

| Function | Design |
| --- | --- |
| Input | DC barrel jack with an EG1218 slide switch and a power indicator LED |
| Regulators | LM7805 for 5 V and LM317 for nominal 3.3 V |
| Rail selection | One three-pin selector per output, with a pin header and screw terminal for each rail |

## Design files

Open [2.kicad_pro](2.kicad_pro) in KiCad and use the schematic and PCB editors to inspect the circuit.

| File | Contents |
| --- | --- |
| [Schematic](2.kicad_sch) · [PCB layout](2.kicad_pcb) | Editable electrical and board design |
| [EG1218 symbol](EG1218.kicad_sym) · [EG1218 footprint](EG1218.kicad_mod) | Standalone library files for the slide switch |
| [Switch](EG1218.step) · [Barrel jack](DC%20Power%20Jack%205.5mm%20x%202.1mm.STEP) · [Terminal block](2er%20Terminal%20Block.step) | STEP models referenced by the PCB |

The switch library files include [SnapEDA model terms](License.txt). See the [vendor import guide](https://www.snapeda.com/about/import/) for adding library files in KiCad.
