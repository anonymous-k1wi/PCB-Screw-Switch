# PCB-Screw-Switch
A tiny PCB screw switch for combat robots.

<img width="1767" height="1767" alt="IMG_4959c" src="https://github.com/user-attachments/assets/0c9c9fad-6680-4556-be07-c54a35599195" />

### This documentation is a placeholder and currently getting active updates, so this page is subject to change.

## Disclaimer and Liability
Combat robots have the potential to be dangerous.  It is your responsibility to follow best safety practices and take the proper steps to protect yourself and the people and property around you.

The manufacturers and distributors of this product are not responsible for your safety and not liable for any damage or harm caused by the use, proper or improper, of this device.  By using this device, you acknowledge this and accept the full responsibilities for the setup, use, and operation of this device.

## Table of Contents
- [Overview](https://github.com/anonymous-k1wi/PCB-Screw-Switch/tree/main#overview)
- [Assembly](https://github.com/anonymous-k1wi/PCB-Screw-Switch/tree/main#assembly)
- [Thermal Testing](https://github.com/anonymous-k1wi/PCB-Screw-Switch/tree/main#thermal-testing)

## Overview
The PCB Screw Switch is a tiny power switch solution intended for lower weight-class combat robots (fairy, ant).  It uses M3 hardware for the main power switch and M2 self-tapping hardware for mounting.  It has been tested capable of handling at least 40A continuously for an entire match duration.

### Specifications
- Weight: 1.2 grams
- Size: 16mm x 7.4mm x ~6mm
- 
## Assembly
(Pictures and a full guide will be added later)

1. Place M3 screw through PCB main hole, tighten M3 brass nut onto backside (ensure centered in hole)
2. Solder M3 brass nut to backside of PCB
3. Remove M3 main screw from switch, cover remaining contact pad underneath with thin solder layer
4. Replace M3 main screw, solder connecting power wires, install in robot

## Thermal Testing
The PCB Screw Switch has undergone constant current testing to help characterize thermal performance and limits under high current loads.

For testing, a constant current was drawn through the PCB Screw Switch for a duration of 4.5 minutes (270 seconds), or 150% of an average-length combat robotics match.  This test was performed for several difference current draws, including a no-draw control trial.  A thermal camera was used to captured the temperature of the switch for this duration, which is plotted below.

<img width="750" height="421" alt="thermal_graph4" src="https://github.com/user-attachments/assets/de3f45d9-8e96-4f93-9e92-7a07bba17c0d" />

While the switch did get hot (especially under higher loads), it did not cause a failure of any kind during these tests.  This includes PCB delamination, melting copper, seized screws, or any other failure mode.  For the intended weight class usage (fairy, ant), it is highly unlikely that the average robot would exceed the tested currents.  Higher current testing/repeated trials will be performed in the near future.
