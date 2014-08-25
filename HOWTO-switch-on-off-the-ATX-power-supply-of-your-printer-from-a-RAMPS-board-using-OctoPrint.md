### Preliminary doc (I'll improve it and include schematics/diagrams/pictures progressively)

## Introduction

Basically, if you are using the ubiquitous Mega 2560 + RAMPS 1.4 combo to interface with your printer hardware, and powering your setup with an ATX power supply, there is a simple way to switch on/off your printer with OctoPrint.

The ATX power supply has a PS_ON# input (Green) which must be driven low to switch on (soft-start) the power supply. When this signal is returned high or left open the power supply switches off, except for the +5 VSB (+5V StandBy) line which always supplies +5V as long as the power supply is connected to a mains outlet. BTW you can use this +5 VSB line to power a Raspberry Pi, which will in turn power the Mega 2560 through the USB interface (there are some caveats, see note at the bottom of this page).

The RAMPS 1.4 board provides a PS-ON pin which is controlled by one of the Mega 2560 pins. Connecting this pin to your ATX power supply PS_ON# input will allow OctoPrint to switch on/off (soft-start) the power supply by sending the appropriate code to the firmware running on the Mega 2560 - if the installed firmware is properly configured, of course.

In this HOWTO, I'll provide the instructions to properly connect the ATX power supply to the RAMPS 1.4 board and configure the firmware and OctoPrint so that it's easy (and safe) to switch on/off your printer with OctoPrint.

Note that for all this to work it is NOT necessary to make any changes to either the ATX power supply, your RAMPS board or your Raspberry Pi. All you need is to connect the proper wires and enable the correct options in the firmware and OctoPrint. In other words, the probability of smoke is low and you don't have to take out your soldering iron. But as always, the proper precautions must be taken, so ALWAYS SWITCH OFF ALL THE EQUIPMENT INVOLVED before working on it and unplug your ATX power supply from the mains plug.