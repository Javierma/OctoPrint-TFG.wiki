### Preliminary doc (I'll improve it and include schematics/diagrams/pictures progressively)

## Introduction

Basically, if you are using the ubiquitous Mega 2560 + RAMPS 1.4 combo to interface with your printer hardware, and powering your setup with an ATX power supply, there is a simple way to switch on/off your printer with OctoPrint.

The ATX power supply has a PS_ON# input (Green) which must be driven low to switch on (soft-start) the power supply.

The RAMPS 1.4 board provides a PS-ON pin which is controlled by one of the Mega 2560 pins. Connecting this pin to your ATX power supply PS_ON# input will allow OctoPrint to switch on/off (soft-start) the power supply by sending the appropriate code to the firmware running on the Mega 2560 - as long as the installed firmware is properly configured, of course.

In this HOWTO, I'll provide the instructions to properly connect the ATX power supply to the RAMPS 1.4 board and configure the firmware and OctoPrint so that it's easy (and safe) to switch on/off your printer with OctoPrint.