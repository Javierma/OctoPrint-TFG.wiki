[//]: # (This is a comment that will not be included in the HTML output)
[//]: # (If you add another Quick Tip please don't forget to add a link to it in the index)
[//]: # (Try to keep the quick tips short)

Please add any quick tips for Octoprint that you can think of in this Wiki page!

****

## Index

[How to use SSH/SFTP on the Raspberry Pi - a small tutorial](https://github.com/foosel/OctoPrint/wiki/Assorted-OctoPrint-Quick-Tips#how-to-use-sshsftp-on-the-raspberry-pi---a-small-tutorial)

[Shellinabox - SSH using your Web browser](https://github.com/foosel/OctoPrint/wiki/Assorted-OctoPrint-Quick-Tips#shellinabox---ssh-using-your-web-browser)

[Flashing a new Arduino firmware directly from your OctoPrint host](https://github.com/foosel/OctoPrint/wiki/Assorted-OctoPrint-Quick-Tips#flashing-a-new-arduino-firmware-directly-from-your-octoprint-host)

****

### How to use SSH/SFTP on the Raspberry Pi - a small tutorial

Eventually you'll need direct access to your Raspberry Pi OctoPrint host, by which I mean direct access to the RPi's command line and file system. Check this small tutorial if you are not yet familiar with SSH and SFTP:

http://www.rkblog.rk.edu.pl/w/p/remote-programming-mini-pc-raspberry-pi-or-beaglebone-black/

***

### Shellinabox - SSH using your Web browser

On your e.g. Raspberry Pi hosting OctoPrint:

`apt-get install shellinabox`

and on your PC/notebook/tablet/whatever point your Web browser to _address-of-OctoPrint-host_:4200

Now you have secure access to a shell on your OctoPrint host using a Web browser (the first time you'll get a warning about a self-signed certificate).

***

### Flashing a new Arduino firmware directly from your OctoPrint host

First, Compile/Verify the Arduino sketch on your PC. The resulting hex file can be found in /tmp/build..., for example, Marlin.cpp.hex

Transfer the Marlin.cpp.hex file to your e.g. Raspberry Pi hosting OctoPrint using SFTP or some other means. In the following it is assumed the file was copied to /home/pi

Now on your Raspberry Pi:

`pi@localhost:~$ sudo apt-get install avrdude`

`pi@localhost:~$ sudo service octoprint stop`

`pi@localhost:~$ /usr/bin/avrdude -C/etc/avrdude.conf -v -v -v -v \`

`-patmega2560 -cwiring -P/dev/ttyUSB0 -b115200 -D \`

`-Uflash:w:./Marlin.cpp.hex:i`

`pi@localhost:~$ sudo service octoprint start`

That's it!

A further tip by CptJack: you may want to use just three -v instead of four, to get less verbose output from avrdude and speed up the flashing of the firmware on the Arduino. And depending on the Linux distribution running on the RPi, you will have to use -P/dev/ttyACM0 instead of -P/dev/ttyUSB0 (these are two different kernel devices that in fact correspond to the same physical USB serial port).

***