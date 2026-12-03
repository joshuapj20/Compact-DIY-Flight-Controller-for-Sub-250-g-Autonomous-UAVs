# Components, mass and purchasing

The [component register](bom.csv) follows the November selection sheet, with corrections where the December schematic or a supplier specification identifies a better choice. Costs are historical estimates in GBP. A zero means the sheet assumed department stock. An empty field means the document supplies no price.

## Mass budget

| Assembly | Planning mass (g) | Basis |
| --- | ---: | --- |
| Electronics | 42.7 | Printed 41.6 g subtotal, with the HAKRC allowance of 5.3 g replaced by the Flywoo listing of 6.4 g |
| Four motors and propellers | 44 | Combined estimate in the component sheet |
| 4S, 450 mAh battery | 50 | Planning assumption |
| Airframe | 30 | Planning assumption |
| **Accounted for** | **166.7** | **83.3 g remains to the 250 g boundary** |

The remaining allowance has to cover the carrier PCB, harnesses, connectors, mounting hardware, solder, indicators and other omitted items. Some module masses are upper estimates. Weigh the assembled aircraft with its actual battery to establish the result. [Flywoo G45M product specification](https://yourfpv.co.uk/product/flywoo-goku-g45m-32bit-128k-2-6s-45a-esc-20x20/)

## Procurement reconciliation

The nonzero selection-sheet estimates are £10 for the ESP32-S3, £6 for the GY-91, £4 for the regulator and £38 for the ESC. They sum to **£58**. The sheet prints £50. Its alternate allowances for a GNSS unit (£15), receiver (£23) and buzzer (£15) bring the estimate to **£111** if all three are purchased.

The later connector and accessory confirmation lists **£23.83 including VAT and transport**. It covers distinct purchasing lines and also includes a buzzer, so simply adding it to every alternative subtotal would double-count some items. A confirmation establishes the order, while delivery and as-built quantities require separate records.

| Ordering record | Items supported |
| --- | --- |
| Listed in both the CSV and confirmation PDF | AMASS XT30PW-M and XT30U-F, JST SM04B-SRSS-TB and SM06B-SRSS-TB sockets, SHR-04V-S-B housing, CONNFLY 40-position header strips and eight-position socket strips, KAMAMI jumper set |
| Appears in the CSV, absent from the supplied confirmation’s line items | Pololu 4762 six-way cable. Check fulfilment separately. |
| Appears in the confirmation, absent from the supplied CSV | Kingbright L-934GD, L-53ID and L-934YD indicators, DFRobot DFR0032 buzzer module, transport |

The sizing notes specify a nominal 20 × 14 mm GY-91 breakout with a 2.54 mm header. They also consider both a fine-pitch JST harness and a 2.54 mm header for external interfaces. Source documents disagree on the ESC connector, and the current J1 footprint differs from the four-way receiver plan. The dimensions and cable pin order need checking against the parts in hand. [Schematic findings](schematic-review.md)
