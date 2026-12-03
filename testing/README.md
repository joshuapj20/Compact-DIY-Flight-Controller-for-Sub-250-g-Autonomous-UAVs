# AD620 practice PCB

The November logbook describes a two-resistor milling exercise. The later editable practice board supplied in the KiCad archive contains an AD620 (U1) and four resistors (R1–R4). The PCB file was saved on 2 December at 22:03, after the afternoon surface-mapping trial. The available records do not identify this layout as the exact geometry used in that trial.

| Feature | KiCad layout |
| --- | --- |
| Rectangular outline | 34 × 26 mm on Edge.Cuts |
| Copper | 20 front and 5 back track segments, all 0.50 mm wide |
| Layer changes | Two vias, each with a 0.30 mm drill |
| Resistor leads | Eight through-hole pads with 0.80 mm drills |

The 0.30 mm via holes are below the reported 0.60 mm minimum workshop drill. Using the larger drill would require checking pad diameter, remaining copper and clearance. The board check found zero unconnected items and zero schematic parity issues. Its 33 design-rule findings include 25 copper clearance violations, five footprint-library findings and three silkscreen overlaps. Electrical continuity and machining quality still need physical inspection.

[Open KiCad project](TestPCB.kicad_pro) · [Schematic PDF](test-schematic.pdf) · [Layout PDF](test-layout.pdf) · [Full board check](test-drc.txt) · [CAM revisions](../../cam-revisions.md) · [Measured surface map](../surface-map/README.md)
