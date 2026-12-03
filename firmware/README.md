# ArduPilot development status

## Recorded build

On 29 October an Ubuntu VM under VirtualBox was used to install the ArduPilot dependencies and compile ArduCopter using `sim_vehicle.py -v ArduCopter -j 2`. That command targets software-in-the-loop on the host. The AArch64 cross-compiler installed during the same session was for the original Raspberry Pi option. The repository’s first-hand account remains available in [Ubuntu Setup](../docs/Ubuntu%20Setup).

## ESP32-S3 target

A target-specific build and verified pin map are outstanding. The generic upstream board definition selects an MPU-9250 on SPI and a BMP280 on I²C at address 0x77. This carrier’s schematic routes the combined GY-91 breakout over I²C. The stock SPI mapping also uses pins unavailable on the proposed N16R8 header. Peripheral names appearing in both designs do not establish that the board definition works unchanged.

The next reproducible firmware record should identify the board marking, ArduPilot commit, ESP-IDF version, board definition, enabled features and resulting image size. Bench evidence should include the sensor identities, receiver-channel changes, configured output protocol, minimum free internal heap and measured loop period under the chosen load. A recorded host build alone establishes none of those results.

[Carrier review](../hardware/schematic-review.md) · [ESP32 ArduPilot port](https://ardupilot.org/dev/docs/esp32-autopilot.html) · [Upstream board definition](https://github.com/ArduPilot/ardupilot/blob/master/libraries/AP_HAL_ESP32/hwdef/esp32s3devkit/hwdef.dat)
