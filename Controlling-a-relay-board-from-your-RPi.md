----

**Note: You are playing around with mains voltage here. Errors can be fatal, so if you do not know exactly (!) what you are doing, you shouldn't be doing it!**

----

Nearly all printers come with no power switch included. In any case getting up from your desk just to turn your printer on is a hassle, so lets make a button on the webfrontend do the work for you:

## What you need:
* Raspberry Pi with Octoprint already installed
* a relay board ([Amazon](http://www.amazon.com/SainSmart-4-Channel-Relay-Module-Arduino/dp/B0057OC5O8) or  [DealExtreme](http://dx.com/s/relay+board) for example)
* a 3D-printer (of course...)

The rest of this tutorial assumes that you bought the one from Amazon, as this is the one I have...

## Wiring:
**Always double-check your wiring. Never do wiring with the machine plugged in.**

### To the RPI:

Lets first take a look at the GPIO-Pins:

![RPi GPIO](http://elinux.org/images/2/2a/GPIOs.png)

For this project we will need the 8 top pins.

Remove the jumper from the relay board, the two pins are connected as follows:
* connect JD-VDD to one of the 5V pins on the Pi 
* connect VDD to  3.3V (these two power the relays)

The 6-pin-header is to be connected as follows:
* connect GND to Ground (surprise ;D)
* connect VCC to the other 5V pin
* connect IN1-IN4 to the remaining pins

### To the printer:

Cut **one** of the two wires coming from your printers power supply. Bare the resulting ends a little, twist, solder and screw into the designated relay (look this up if it's not obvious).

(As an aside I would suggest to cut the live cable (normally Brown in the EU/UK) and switch that one. I was always told that would be saver and is how a wall switch works.)

## Configuring OctoPrint:

[This RPi-Wiki side](http://elinux.org/Rpi_Low-level_peripherals) describes all about using the GPIO. From my experience it is the easiest to install WiringPi ([instructions are here](https://projects.drogon.net/raspberry-pi/wiringpi/download-and-install/)) and use its commands.

In our case we only need "gpio -g mode xx out/in". For example (in your config.yaml):

    system:
     actions:
      - action: printer off
       command: gpio mode 7 in
       confirm: You are about to turn off the printer.
       name: Turn off printer

## Alternative solution

If you have a computer PSU. A cheaper solution (probably) is to have one of the GPIO pins pull PS_ON (green wire on the ATX connector) low. I do this with an NPN transistor: The base is connected to the GPIO pin on the Raspberry Pi in series with a resistor (in my case 5kΩ, but it of course depends on what kind of transistor you are using). The collector is connected to PS_ON, and the emitter is connected to ground on the ATX (any black wire). The RPI and PSU need to have a common ground reference. By having a USB cable connect to the printer electronics, in my case Printrboard, they automatically share ground (maybe not an optimal solution, but it works fine for me!).