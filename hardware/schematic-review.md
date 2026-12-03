# Carrier schematic review

**Revision inspected:** schematic in the KiCad project saved on 3 December 2026 at 15:31, with U3 labelled `FlyWoo_4IN1`. The November PDF exports show the earlier HAKRC design. Keep the December revision as a design snapshot until its physical pad numbering and power nets are reconciled.

[Editable schematic](kicad/Flight%20Controller%20Schematic.kicad_sch) · [PDF from the same source](kicad/carrier-schematic.pdf) · [November drawing](revisions/november-v2.pdf) · [Second November export](revisions/november-v2-annotated.pdf)

## What KiCad connects

| Item | Evidence from the December revision | Required design check |
| --- | --- | --- |
| ESP32 header numbering | ERC finds four U1 pad numbers assigned to different nets. Pad 21 represents both 5 V and GPIO19. Pad 23 represents ground and GPIO36. Pad 24 represents ground and GPIO35. Pad 31 represents GPIO0 and GPIO11. | Map each physical header contact on the purchased board to exactly one schematic pin and footprint pad. Re-export the netlist before routing or powering the board. |
| Battery and logic grounds | The XML netlist groups J3.1, U2 ground, U3 ground and J5 ground together. J1 ground, M1 ground and several U1 grounds appear on a separate net. | Inspect the intended common ground on the sheet after repairing U1. Check both groups point-to-point in the next netlist. |
| Battery monitor | The project netlist joins C1.1, R1.2 and R2.1 to U1.26 (GPIO18/ADC2_CH7). C1.2 and R2.2 return to the J3.1 battery-negative net. This revises the earlier standalone schematic, where the sense node had no ADC connection. The logic ground still forms a separate net. | Reconcile the grounds, assign R1/R2/C1 values and verify the measured divider voltage against the configured ADC channel. |
| Gyroscope/accelerometer | The GY-91 is drawn with SDA/SCL on U1 GPIO46/47. Upstream ArduPilot’s generic S3 board definition selects SPI for the MPU-9250. | Reconcile the chosen bus, bidirectional pin capabilities and driver support. Confirm the exact Waveshare variant before fixing the layout. |
| Motor-control interface | U3 S1 appears on GPIO35. Waveshare lists GPIO35–37 as NC on the N16R8 header. The U3 symbol includes battery and motor-phase pins but its assigned footprint has only five positions. | Verify signal availability and separate the carrier-side header from the external ESC wiring in the CAD representation. |
| Receiver connector | J1 is a four-signal RP1 interface. Its footprint is assigned to a six-way JST socket, the same part used on the Foxeer connector J5. The purchasing records include a four-way socket. | Match J1 to the intended connector and verify contact order at both ends of the cable. |
| Buzzer and indicators | The source connects BZ1’s two symbol pins to GPIO43/44, assigns it a three-position footprint and contains two LEDs labelled D?. The exported LED branches show no series resistors. | Identify the actual buzzer module pins, verify the drive arrangement, annotate the LEDs and check current limiting for each fitted indicator. |
| Module footprints | M1 uses a project-specific GY-91 footprint. U1 names the PCM Espressif DevKit footprint. U2’s 1 A regulator symbol names a footprint labelled R-78E-0.5. | Compare dimensions and pad numbers with the purchased parts. The GY-91 footprint is included. Final routing and verification against the physical parts remain outstanding. |

## Reproducing the review

Run these commands from the repository root with KiCad 10.0.8. The XML netlist can be inspected by component reference and pin even when signal labels are absent.

```sh
kicad-cli sch erc -o carrier-erc.txt "hardware/kicad/Flight Controller Schematic.kicad_sch"
kicad-cli sch export netlist --format kicadxml -o carrier-netlist.xml "hardware/kicad/Flight Controller Schematic.kicad_sch"
```

The [saved ERC report](../testing/carrier-erc.txt) contains **17 errors and 34 warnings**. Some warnings reflect missing libraries in the review environment. Others concern pins flagged as unconnected despite being wired. The total counts depend on library configuration. The conflicting pad assignments and updated ADC connection can be inspected directly in this revision. The export also raised an annotation warning for the schematic. No electrical measurements were taken in this review.

[Waveshare board variants and header table](https://docs.waveshare.com/ESP32-S3-DEV-KIT-N8R8) · [Upstream ESP32-S3 board definition](https://github.com/ArduPilot/ardupilot/blob/master/libraries/AP_HAL_ESP32/hwdef/esp32s3devkit/hwdef.dat)
