Supported Printers
==================

If you run OctoPrint with your 3D printer, please add an entry stating your printer model, preferably also the used firmware, baudrate and runtime environment, and if you want also some way to contact you.

Tested and works
----------------

* RAMPS electronics with Marlin firmware (regardless of printer model)
   * Works fine with Octoprint. Recommended 250000 baud (Marlin default) may be troublesome depending on OctoPrint host hardware and software combination, step down to 115200 baud if in doubt (see [this wiki page](https://github.com/foosel/OctoPrint/wiki/OctoPrint-support-for-250000-baud-rate-on-Raspbian)). Tested by [imitation](https://github.com/imitation), [AndrewBCN](https://github.com/AndrewBCN).
* Ultimaker
  * tested by [foosel](https://github.com/foosel), Raspberry Pi under Raspbian, Marlin firmware with baudrate of 115200.
* Ultimaker2
  * tested by [ram00n](http://www.89grad.ch/wir/team/), OctoPi, default firmware (Marlin?) with baudrate of 250000 and [RaspiCam](http://www.raspberrypi.org/camera) (Januar 12, 2014)
* Mondrian and Foldarap with marlin Software and Minitronics 
 * tested by urruck, Raspberry Pi 2, Marlin firmware with baudrate auto. Windows, Ubuntu, all works Fine with Raspicam
* Prusa i2
  * tested by [TopherMan](https://github.com/TopherMan) & [richardjm](https://github.com/richardjm), Raspberry Pi under Raspbian, Marlin firmware on RAMPS 1.4 with baudrate of 115200.
  * tested by [Majkl](https://github.com/majklovec), Raspberry Pi under Raspbian, Marlin firmware on Gen7 with baudrate of 230400 & 250000
* Prusa i3
  * tested by [KenKnapp](https://github.com/KenKnapp), Debian unstable accessing a RUMBA running Marlin v1.0 with baudrate of 115200.
  * tested by [xoan](https://github.com/xoan), Arch Linux accesing a Gen7 v1.5 running Teacup Firmware with baudrate of 115200
  * tested by [bambinz](https://github.com/bambinz), Raspberry pi under Raspian, Marlin Firmware with baudrate of 115200
  * tested by [rhbourbonnais](https://github.com/rhbourbonnais), Raspberry pi, Marlin Firmware with baudrate of 250000
  * tested by [koldoartola](https://github.com/koldoartola), Raspberry Pi under Octopi (2014-01-07-wheezy-octopi-0.8.0), Marlin Firmware with baudrate of 115200.
  * tested by [sanchosk](https://github.com/sanchosk), Nexx WT3020 under OpenWRT, Marlin Firmware with baudrate of 115200.
* RepRap Micro delta 
  * tested by [olivier](https://github.com/olivieretienne) with a raspberry pi model B (just need to add port: /dev/serial/by-id/usb-Teensyduino_USB_Serial_12345-if00 in the *serial* section of config.yaml)
* RepRapBCN 3d+
  * tested by [jbarberillo](https://github.com/jbarberillo), Raspberry Pi under Raspian, Marlin Firmware with baudrate of 250000
* RepRapPro Huxley
  * tested by [splitbrain](https://github.com/splitbrain), Raspberry Pi under Raspian, Sprinter Firmware with baudrate of 115200
  * tested by [syvic](https://github.com/syvic), Raspberry Pi under Raspian, Marlin Firmware with baudrate of 115200
* RepRapPro Mendel
  * tested by [plex3r](https://github.com/syvic), Raspberry Pi under Raspian, Marlin Firmware with baudrate of 115200, make sure reset jumper is not still in place on electronics ;)
* Printrbot LC
   * tested by [lthomas987](https://github.com/lthomas987), Raspberry Pi under Raspian, Marlin Firmware with baudrate of 56700
* Printrbot Jr
   * tested by [andrewdupuis](https://github.com/andrewdupuis), Raspberry Pi under Raspian w/Octopi, Marlin Firmware with baudrate of 250000
* Printrbot LCv2
   * tested by [bstag](https://github.com/bstag), BeagleBone Black under Ubuntu, Marlin Firmware with baudrate of 250000
* Printrbot Simple (Beta/Final)
   * tested by [the-kenny](https://github.com/the-kenny), Raspberry Pi under Raspbian, Marlin Firmware with baudrate of 250000
* Printrbot Simple Metal
   * tested by [bitli](https://github.com/bitli), Raspberry Pi under Octopi, Marlin Firmware with baudrate of 250000
   * tested by [Thidsa](https://github.com/thidsa), PC Windows7. Marlin, 250000 baud
   * tested by [rarkenin](https://github.com/rarkenin), Raspbian on rPI B+, 250000 baud. Printer has stock firmware.
* Bukobot
   * tested by [whosawhatsis](https://github.com/whosawhatsis), Raspberry Pi under Raspian, Marlin Firmware with baudrate of 250000
* MakerGear Prusa
   * tested by [jasongullickson](https://github.com/jjg), Raspberry Pi under Occidentalis v0.2, Marlin Firmware, RAMPS 1.4, 115200 baud.
* ORD Bot Hadron
   * tested by korpx, Raspberry Pi under Raspbian, Marlin firmware on RAMPS 1.4 with baudrate of 115200.
   * tested by [bwevans](https://github.com/bwevans), Raspberry Pi under [Occidentalis](http://learn.adafruit.com/adafruit-raspberry-pi-educational-linux-distro/occidentalis-v0-dot-2), [Brainwave 1.0](http://metrix.net/index.php?main_page=product_info&cPath=1&products_id=1) controller running Marlin firmware with baudrate of 115200
* Tantillus
   * tested by [pokey9000](https://github.com/pokey9000).  Tantillus (printed) with Sanguinololu running Marlin on 1284P, RasPi / Raspian (also tested w/ Allwinner A10 based "MK802" and Debian). 250000 baud works but only if autobaud is used.
* RostockMax
   * tested by [daftscience](https://github.com/daftscience). Raspberry Pi with Raspian, Repetier Firmare on a RAMBo 1.0 board. Used a baudrate of 57600.
   * tested my [mhackney](https://github.com/mhackney). Raspberry Pi with Raspian, Repetier Firmware on a RAMBo 1.1 board. Wifi setup on Raspberry Pi.Connect to printer at 230400 baud. 
* Spiderbot V1.x with Dual Head
   * Tested by [M-square](https://github.com/M-square), march-2015. Full Octoprint kit of 31-JAN-2015 on standard Raspberry Pi with cameramodule. Via USB (set to 250000 on port ttyUSB0) to Megatronics V3 running Reptier 0.92(sub version for Spiderbots special dual head). WiFi or cable both OK.
* Kossel 
   * tested by [mattschoenholz](https://github.com/mattschoenholz). 
   * [Delta fork of Marlin](https://github.com/jcrocholl/Marlin) running on Azteeg X3 @ 115200.
   * Homing commands dont work properly on Delta - requires homing X/Y first then Z
* LulzBot AO-101 (MendelMax 1.5)
   * tested by [orias](https://github.com/orias).
   * RAMBo, Marlin.
   * Raspberry Pi, Raspbian @ 115200
* LulzBot TAZ
   * tested by [adambyram](https://github.com/adambyram).
   * RAMBo board running Marlin
   * Raspberry Pi w/ Raspbian @ 115200 baud
* LulzBot TAZ 4
   * tested by [hippich](https://github.com/hippich).
   * RAMBo board running Marlin
   * Raspberry Pi B+ w/ Raspbian @ 115200 baud
   * Mounted inside case extension - http://www.thingiverse.com/thing:711491
* LulzBot Mini
   * tested by [gammy](https://github.com/gammy).
   * Raspberry Pi B+ running Octopi, all connection settings set to automatic. Stock firmware, whatever that is.
* Portabee
  * tested by [heri16](https://github.com/heri16), OUYA game console with stock Android 4.1 OS (3.1.10 kernel) running virtualized Ubuntu 12.04 (http://linuxonandroid.org), Marlin firmware with baudrate of 250000 (auto).
* [SmoothieBoard](http://smoothieware.org/smoothieboard) on [Aluminatus](http://trinitylabs.com/pages/aluminatus-overview)
   * tested by [arthurwolf](https://github.com/arthurwolf/)
   * Smoothieboard, Smoothie firmware
   * EEEPC, Lubuntu @ Doesn't matter, USB/ACM, USB is the limit
* PrismX
   * tested by [tenaciousRas](https://github.com/tenaciousRas)
   * RAMPS 1.4, Marlin/Atlantic (Terawatt fork of Marlin)
   * Raspberry Pi, Raspbian @ 115200
* Solidoodle 2
   * tested by [pesce](https://github.com/pesce) Raspberry Pi under Raspbian, Marlin firmware with baudrate of auto
   * tested by ymilord - UDOO Dual running Debian, Printrboard /w Marlin Firmware. In conjunction with Blink1 (to control the LEDs in the printer) and a SSR to provide a E-Stop and remote power-up & shutdown. Both controllable via Octoprint WebGUI.
   * didn't work for me if I selected the baudrate
* Solidoodle 3
   * Tested by [glenn](https://github.com/net127)
   * Stock marlin firmware. 
   * Lubuntu 14.04 on an old lapbook.
* Solidoodle 4
   * Tested by [veive](https://github.com/veive)
    * Stock marlin firmware. 
    * Debian Wheezy x32 on an old netbook.
* Solidoodle Press
   * Tested by ymilord - Marlin Firmware @ 250000 with Z-Offset/Bed leveling Enabled
* Mendel90
   * tested by [Learn3DP](https://github.com/Learn3DP), Raspberry Pi under Raspian, Marlin Firmware on a Melzi board with baudrate set to AUTO (250000), through the chrome web browser on an iPad Mini
* Makibox A6
   * running, but there is a problem with the "Motors off" button in OctoPrint when using a Makibox with firmware versions below [2013-06-21](https://bitbucket.org/makible/makibox-firmware/issue/1/m18-is-not-recognized) (Betas and Preproduction units): The "Motors off"-button in in OctoPrint sends the g-code command 'M18' which is not supported by the old versions of the Makiboxs firmware. Instead the old Makibox firmware accepts only the g-code command 'M84' - which is used for the 'Motors off' button in pronterface etc. - for doing the 'Motors off' stuff. Workaround: Update your MakiBox-[firmware](https://bitbucket.org/makible/makibox-firmware) or manually add an additional "Motors off" button (see description in section) and connect it with the g-code command 'M84'.  
   * tested by [hp-bioing](https://github.com/hp-bioing) and [justM4D](https://github.com/justM4D).
* PolyPrinter
   * Raspberry Pi under Raspian, Marlin Firmware (custom) with baudrate of 250000 (auto). Webcam is working after a bit of work. (Tested at [Dallas Makerspace](dallasmakerspace.org) by wpetefish and digitalw00t)
* MakerGear M2  
   * Raspberry Pi w/ Raspbian @ 115200 baud - tested by [ehegstrom](https://github.com/ehegstrom/) 2013-08-03
* Leapfrog Creatr  
   * Raspberry Pi w/ Raspbian @ 115200 baud - tested by [devcollectief](https://github.com/devcollectief/) 2013-12-08
* Felix 2.0/3.0
   * Cubieboard2 /w gentoo @ 250000 baud - tested by [chron0](https://github.com/chron0/) 2013-12-18 @ [Details of 3D printer setup](https://apollo.open-resource.org/mission:resources:picoprint)
* Velleman K8200
  * tested by [magu](https://github.com/magu), Raspberry Pi under Raspbian, stock Marlin firmware with baudrate of 250000 out of the box.
* 3DRAG
  * tested by [neurohide], works flawlessly using RPi,stock firmware. Baudrate 250000.
* [3DR Reprap] (http://richrap.blogspot.com/2013/07/3dr-reprap-delta-printer-part-1-release.html)
  * tested by [Sniglet](mike@millertwinracing.com), works great using RPi, reprapdiscount.com RUMBA, 250000 baud, Marlin.
* DiamondMind v2
   * tested by [RuralGeekNZ](https://github.com/RuralGeekNZ). Customized Repetier firmware (0.82.2) on RAMPS v1.4 electronics. Baudrate 115200. Works flawlessly using RPi and all defaults.  
* [RigidBot] (http://www.inventapart.com/)
   *  tested by [Wildvuur](https://github.com/Wildvuur), works on Raspberry Pi with Octopi, stock firmware is Marlin @ 115200 baudrate. [Here](http://rigidtalk.com/wiki/) is a nice wiki for RigidBot. RigidBot is funded on [kickstarter](https://www.kickstarter.com/projects/1650950769/rigidbot-3d-printer)
* [KLONER3D 240] (http://kloner3d.com/index-en.html)
   *  tested by [Cavelot](https://github.com/cavelot) with Octopi+PiTFT @ 115200 baudrate on Chrome, Explorer and Firefox web browsers.
* Custom milling platform w/Xylotex - XS-3525/8S-3 motor drivers
   * tested by [WayneBuckhanan](https://github.com/WayneBuckhanan), Raspberry Pi running Raspbian @ 115200 baud rate
   * [Teensylu](http://reprap.org/wiki/Teensylu) control board [loaded](http://www.geeetech.com/wiki/index.php/Teensylu#Building_and_Programming_the_Firmware_.28For_LUFA_CDC_bootloader_pre-installed.29) with Teacup or Sprinter firmwares (both confirmed to work with the OctoPrint jog buttons and loading appropriate gcode). 
   * Teensylu on-board USB serial was extremely slow to be detected so applied a [Teensy fix](https://www.pjrc.com/teensy/troubleshoot.html) by editing "/lib/udev/rules.d/77-nm-probe-modem-capabilities.rules" to add this line:
* MendelMax 3
   * Using RAMBO, MarlinKimbra firmware and Raspberry Pi 2 @250000. Dual extruders. No problems.
   * tested by [phizz166]

> SUBSYSTEMS=="usb", ATTRS{idVendor}=="16c0", ATTRS{idProduct}=="04[7-9]?", GOTO="nm_modem_probe_end"

* Smartrap
   * tested by [yuyuyak](https://github.com/yuyuyak)
   * RAMPS 1.4, Repetier firmware
   * Pogoplug Mobile/Funtoo, everything the cheapest Chinese, works great
   * I like pie after a movie, but the PP Mobile is $7, does it all, no issues w/setup

* [Series 1](http://www.typeamachines.com/products/series1-3dprinter)
   * tested by [matobago](https://github.com/matobago), BeagleBone Black on Ubuntu 12.04.2 LTS (GNU/Linux 3.12.1-bone8-00067-g87e8a8a armv7l), Marlin Firmware in RUMBA with baudrate of 230400

* [Renkforce RF1000] (http://www.conrad.de/ce/de/product/1007507/3D-Drucker-Bausatz-Renkforce-RF1000-Single-Extruder)
   *  tested by [r0oland](https://github.com/r0oland) with Octopi @250000 baudrate running on Model B+ and using Chrome

* [Tinkerine Ditto Pro] (http://store.tinkerine.com/products/ditto-pro)
   *  tested by [manticorp](https://github.com/manticorp) with all standard settings on a Raspberry Pi 2 Model B+ using Chrome

Needs a plugin to work
----------------------

* Makerbot up to Replicator 2 & Clones (e.g. Flashforge, ...): needs the [GPX Plugin](http://plugins.octoprint.org/plugins/gpx/)

Tested and definitely do not work
---------------------------------

* Tinkerine [Ditto+](http://www.tinkerine.com/store/3d-printers/ditto-plus/)
  * Octopi cannot connect over usb out of the box.
  * Should probably work just fine though by [configuring an additional port pattern](https://github.com/foosel/OctoPrint/wiki/Configuration#serial) `/dev/cu.usbmodem*` like described [here](http://www.tinkerine.com/forum/?page_id=5/pronterface/using-pronterface-for-ditto#p109), can anyone confirm this (@rillian?)
  * Tested with Tinkerine Ditto Pro - works fine out of the box, no extra configuration needed.
* Afinia H series: proprietary protocol and connection, nothing to be done, please complain to Afinia
* Makerbot
  * Makerbot Gen 5: proprietary protocol, nothing to be done, please complain to Makerbot
  * earlier versions: see the [GPX plugin](http://plugins.octoprint.org/plugins/gpx/)
* Flashforge Dreamer / Dremel: proprietary protocol and connection, nothing to be done, please complain to Flashforge or Dremel
