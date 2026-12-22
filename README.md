# AquaScan
*A low-cost portable optical screening prototype for investigating possible microplastic contamination in water.

##Project Overview
AquaScan is a low-cost, portable optical screening prototype designed to investigate possible microplastic contamination in water.

##Working Principle
The system uses a 650 nm red LED to illuminate a water sample. Two BPW34 photodiodes measure transmitted light at 0° and scattered light at 90°. The signals are amplified and processed using an ADS1115 ADC and ESP32. The readings are displayed on an OLED screen.

##Main Components

- ESP32
- ADS1115 ADC
- Two BPW34 photodiodes
- 650 nm red LED
- Two-channel TIA circuit
- OLED display
- Transparent cuvette
- Black optical enclosure

##Development Tool
- KiCad – PCB design
- LTspice – Circuit simulation
- Wokwi – ESP32 simulation

##Project Status
Currently in the concept development and design stage. Circuit development, prototyping and testing will follow.

##Limitations
The device provides preliminary optical screening only. It cannot independently confirm whether detected particles are plastic.

##Future Scope
Further calibration, experimental validation and possible fluorescence-based detection.
