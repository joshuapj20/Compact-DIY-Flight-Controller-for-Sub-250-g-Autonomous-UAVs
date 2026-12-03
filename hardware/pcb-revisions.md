# Flight-controller board revisions

| Board file | Outline (mm) | Footprints | Front / back copper track segments | Track width |
| --- | ---: | ---: | ---: | ---: |
| [25 November V1](revisions/Flight%20Controller%20Schematic%20V1.kicad_pcb) | 118 × 95 | 12 | 88 / 28 | 0.30 mm |
| [3 December carrier](kicad/Flight%20Controller%20Schematic.kicad_pcb) | 67 × 88 | 11 | 0 / 0 | No tracks |

Dimensions come from the rectangle on Edge.Cuts, measured on the outline centreline. The smaller outline reduces nominal board area from 11,210 to 5,896 mm². This is a layout change. The resulting PCB mass still requires a measurement. J2, the separate ESC control header in V1, is absent from the newer layout.

Open the [December project](kicad/Flight%20Controller%20Schematic.kicad_pro) for the schematic and board together, or view the [layout PDF](kicad/carrier-layout.pdf). The package includes the DroneParts and GY-91 symbols and the custom GY-91 footprint. The project library tables use relative paths. The source archive references external Motors and Espressif libraries; the schematic includes embedded symbol definitions for inspection. Footprint editing may also require the Espressif footprint library.

The December board check with KiCad 10.0.8 and schematic parity enabled reports 11 design-rule violations, 32 unconnected items and 22 parity issues. This revision records placement; it is not a fabrication release. Resolve the [schematic findings](schematic-review.md), update footprints from the corrected schematic and route the board before generating new CAM files. [Full board check](../testing/carrier-drc.txt)

The carrier CAM V1 and V2 files are earlier snapshots. The December 1 CAM save cannot establish toolpaths for the December 3 board. [CAM revision table](../cam-revisions.md)
