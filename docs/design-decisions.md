# Design decisions and prior work

## From a Linux carrier to a microcontroller

The brief proposed shrinking the original EDUCOPTER avionics around a Raspberry Pi Compute Module 5. Early work therefore concentrated on Ubuntu, ArduPilot’s Linux hardware abstraction layer and cross-compilation. A November comparison moved the design towards a Waveshare ESP32-S3 board on headers. This lets a locally milled carrier use replaceable modules and avoids soldering a bare radio module. It also removes the Linux runtime that the original design depended on.

The early comparison mixed chip, module and full-board dimensions and power figures. Its power ratio cannot be carried into the results. The comparison that matters is measured avionics input power with the same sensor and radio workload, alongside carrier mass, usable internal memory and loop timing. A UK or European purchasing route is recorded separately from manufacturing origin.

## Hardware decisions

| Decision | Reason and consequence |
| --- | --- |
| GY-91 combined sensor board | One breakout carries an MPU-9250 and BMP280. Its actual pinout, footprint and firmware bus support have to agree. |
| On-carrier regulation and voltage sensing | The November LiPo research motivated monitoring pack voltage. The regulator supplies avionics, while the ESC takes motor power from the battery branch. A filtered divider provides a candidate measurement circuit. The December schematic still needs corrections. |
| Purchased four-in-one motor controller | Consolidates four brushless motor controllers into one assembly. The HAKRC 15 A board was an early choice. The later sheet selects a Flywoo 45 A UK purchasing route. Confirm the revision and harness against the delivered part. |
| Double-sided milling and a practice circuit | KiCad replaced the early EasyEDA proposal. The November logbook records a two-resistor exercise. The later practice-board source uses an AD620 and four resistors. Both support development of the milling process. |

## References and how they were used

- George Kemkers, *EDUCOPTER* (2026). The reference design demonstrated Raspberry Pi ArduPilot flight. The report describes two flights of around 40 seconds, a loop rate around 168 Hz and an aircraft around 1.4 kg. Those figures belong to EDUCOPTER and provide comparison points for this project. [Repository](https://github.com/Georgekemk/Educopter) · [Author’s project discussion](https://discuss.ardupilot.org/t/educopter-a-minimal-raspberry-pi-based-ardupilot-linux-flight-controller-for-education-and-research/143384)
- Isabella B. A. Barr and Ethan Challinor, *Drone Swarm Communication & Management Experimental Setup* (April 2026). The VM and SITL sections informed the development workstation setup. The project log records a single-vehicle setup. [Authors’ deliverables](https://github.com/izzy-barr/WebTools-DroneSwarmManagement/tree/main/Deliverables)
- OBAL and Pi-Fly provide Raspberry Pi precedents for connecting sensors to ArduPilot and documenting installation. They informed the Linux design review. [OBAL](https://github.com/HefnySco/OBAL) · [Pi-Fly](https://github.com/PashMohandes/Pi-Fly)
- Palossi et al., *Fully Onboard AI-powered Human-Drone Pose Estimation on Ultra-low Power Autonomous Flying Nano-UAVs* (2021). The 27 g Crazyflie study illustrates why the processing workload and power budget must be stated together. Its processor and software differ from the proposed ESP32-S3. [Paper](https://arxiv.org/abs/2103.10873)
- The November LiPo review identified pack-voltage monitoring as a project requirement. Cell overdischarge research supplied background. The operating threshold for this aircraft still depends on the selected pack. [Research paper](https://www.nature.com/articles/srep30248)
- The October sourcing review considered UK supply-chain policy. The procurement records establish a seller and part number where available. Component origin remains an open field. [UK strategy cited in the project notes](https://www.gov.uk/government/publications/defence-drone-strategy-the-uks-approach-to-defence-uncrewed-systems)
