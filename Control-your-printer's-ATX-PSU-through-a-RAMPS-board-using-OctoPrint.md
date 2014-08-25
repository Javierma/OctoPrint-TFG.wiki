### Preliminary doc (I'll improve it and include schematics/diagrams/pictures progressively)

## Introduction

Basically, if you are using the ubiquitous Arduino Mega 2560 + RAMPS 1.4 combo to interface with your printer hardware, and powering your setup with an ATX power supply, there is a simple way to switch on/off your printer with OctoPrint, without the need for any extra relays or electronic circuits.

One of the motherboard connector pins of the ATX power supply is a power-on input (PS_ON#, green wire) which must be driven low to switch on (soft-start) the power supply. When this signal is returned high (it is pulled high internally in the ATX power supply itself) or left open the power supply switches off, except for the +5V standby (+5 VSB, purple wire) line which always supplies +5V to the motherboard as long as the power supply is electrically connected to a mains power source. BTW you can use this +5 VSB line to power a Raspberry Pi, which will in turn power the Arduino Mega 2560 through the USB interface (there are some caveats, see note at the bottom of this page).

The RAMPS 1.4 board provides a PS-ON pin which is controlled by one of the Arduino Mega 2560 pins. Connecting this pin to your ATX power supply PS_ON# input will allow OctoPrint to switch on/off (soft-start) the power supply by sending the appropriate code to the firmware running on the Arduino Mega 2560 - if the installed firmware is properly configured, of course.

In this HOWTO, I'll provide the instructions to properly connect the ATX power supply to the RAMPS 1.4 board and configure the Arduino firmware and OctoPrint so that it's easy (and safe) to switch on/off your printer with OctoPrint.

Note that for all this to work it is NOT necessary to make any internal changes to either the ATX power supply, your RAMPS board or your Raspberry Pi. All you need to do is to connect the proper wires and enable the correct options in the Arduino firmware and OctoPrint. In other words, the probability of smoke is low and you don't have to take out your soldering iron. But as always, the proper precautions must be taken, so ALWAYS SWITCH OFF ALL THE EQUIPMENT INVOLVED before working on it and, to be safe, physically disconnect your ATX power supply from the mains power outlet.