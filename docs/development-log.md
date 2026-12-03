# Development log

Dates refer to the work where an entry records it. Meeting numbers refer to Joshua Pringuer-James’s project logbooks. The three saved versions of meeting 4 describe the same period.

| Period | Work and outcome | Evidence |
| --- | --- | --- |
| Early October | Defined the sub-250 g system target and started reviewing EDUCOPTER and literature on size, mass and power. The 13 October group assembly session was missed. | Meetings 1–3, project description and October literature notes |
| 20–26 October | Started the miniature reference quadcopter, then completed mechanical assembly in the lab on 26 October. The 27 October entry records the preceding day’s build. | Meetings 4–6 and [assembly photograph](../media/reference-aircraft.jpg) |
| 29 October | Installed Ubuntu in VirtualBox, fetched ArduPilot and compiled the ArduCopter simulation target. The AArch64 toolchain was installed while the CM5 was under consideration. | Meeting 7 and [original repository entry](Ubuntu%20Setup) |
| 1–5 November | Reviewed setup guidance and OBAL. Paired the commercial receiver and transmitter, calibrated the radio and acquired a GPS signal outdoors. Battery installation was still outstanding in the 3 November entry. Reviewed LiPo discharge monitoring and compared the CM5 with an ESP32. | Meetings 8–9, November research notes and microcontroller comparison |
| 10–17 November | Selected a header-mounted development board, drafted the component list, progressed procurement and drew the first carrier schematic. Sensor-breakout dimensions and footprint assignment needed checking. | Meetings 10–12, component lists and [November schematic](../hardware/revisions/november-v2.pdf) |
| 19–24 November | Started PCB layout, reviewed the GY-91 documentation and prepared a simple CAD/CAM test piece to learn the Makera workflow. | Meetings 13–14 and the footprint sizing notes |
| 25–27 November | Documented connector purchasing and the carrier CAM project. Prepared a separate two-resistor PCB for double-sided milling and updated the tool and stock settings. | Meetings 15–16, November connector confirmation and CSV |
| 2 December | Flipped a drilled practice PCB and probed a second-side grid positioned clear of the holes. Read back all nine values from the controller. | [Surface-map results](../testing/surface-map/README.md) |
| 3 December | Reviewed the editable schematic against the earlier component choices. The source now names a Flywoo ESC. An independent KiCad export and ERC run identified pin, net and footprint discrepancies. | [Review with ERC output](../hardware/schematic-review.md) |

The KiCad archive also provides a 25 November routed carrier revision, the smaller 3 December placement and a separate AD620 practice layout. The December schematic connects the battery divider to GPIO18. The current carrier still has unresolved ground and pin-number issues. [Board revision comparison](../hardware/pcb-revisions.md)

The dated records support commercial radio calibration, a host simulation build and a CNC measurement. An ESP32 firmware image, a successful full-carrier power-up, a measured all-up mass and a custom-controller flight log are still outstanding.
