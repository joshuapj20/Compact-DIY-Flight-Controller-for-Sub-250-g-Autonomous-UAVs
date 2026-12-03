# Second-side surface mapping of a drilled PCB

**2 December 2026 · Makera Carvera · Test PCB V3**

After the practice board was flipped, some default levelling points fell over holes drilled from the first side. A probe entering a hole would give the controller a false copper height. A temporary rectangular contour in the bottom-side CAM setup allowed the probing area to be positioned independently of the copper paths.

The contour was centred at X32, Y29 mm in work coordinates. The machine placement offset was X40, Y0 mm. The nominal rectangle was recorded as 16 × 18 mm. The controller actually probed a **17.8 × 15.8 mm** rectangle from X23.1 to 40.9 and Y21.1 to 36.9 mm. The cause of the dimensional difference is unresolved. These coordinates describe this particular fixture.

| Work Y (mm) | Z at X23.1 (mm) | Z at X32.0 (mm) | Z at X40.9 (mm) |
| ---: | ---: | ---: | ---: |
| 36.9 | 0.120 | 0.130 | 0.160 |
| 29.0 | 0.070 | 0.080 | 0.110 |
| 21.1 | 0.005 | 0.030 | 0.060 |

The probe completed at 14:18:39. The displayed maximum minus minimum was **0.155 mm**. The controller separately reported a maximum deviation of **0.160 mm**. At 14:24:53 the controller returned the same nine values on readback. The rise is gradual across the grid, with no isolated low reading. This establishes the stored height map. Track isolation, registration error and electrical continuity require separate measurements on the cut piece.

Subsequent workshop notes record three changes for the next attempt. Use an outside contour for the perimeter, support the stock with double-sided tape to avoid clamp-induced bowing, and check that alignment holes engage the backing board. The 5 mm alignment-hole depth in those notes refers to that trial’s approximately 2.7 mm stock and backing arrangement. The 1.4 mm stock in the November planning log was a different recorded setup.

[Machine readings in CSV format](measurements.csv) · [Makera CAM guide](https://wiki.makera.com/en/software/MakeraCAM_userguide)
