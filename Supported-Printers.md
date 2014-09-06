Supported Printers
==================

If you run OctoPrint with your 3D printer, please add an entry stating your printer model, preferably also the used firmware, baudrate and runtime environment, and if you want also some way to contact you.

Tested and works
----------------

* RAMPS electronics with Marlin firmware
   * Will work with Octoprint regardless of the specific printer model. Recommended 250000 baud may be troublesome depending on OctoPrint host hardware and software combination, step down to 115200 baud if in doubt (see [this wiki page](https://github.com/foosel/OctoPrint/wiki/OctoPrint-support-for-250000-baud-rate-on-Raspbian)). Tested by [imitation](https://github.com/imitation), [AndrewBCN](https://github.com/AndrewBCN).
* Ultimaker
  * tested by [foosel](https://github.com/foosel), Raspberry Pi under Raspbian, Marlin firmware with baudrate of 115200.
* Ultimaker2
  * tested by [ram00n](http://www.89grad.ch/wir/team/), OctoPi, default firmware (Marlin?) with baudrate of 250000 and [RaspiCam](http://www.raspberrypi.org/camera) (Januar 12, 2014)
* Portabee (http://portabee3dprinter.com)
  * tested by [heri16](https://github.com/heri16), OUYA game console with stock Android 4.1 OS (3.1.10 kernel) running virtualized Ubuntu 12.04 (http://linuxonandroid.org), Marlin firmware with baudrate of 250000 (auto). 
     1. [Root OUYA Android in minutes](http://forum.xda-developers.com/showpost.php?p=41412675&postcount=8)
     2. [Pair Bluetooth Keyboard, or Install a Terminal On-screen Keyboard](http://d-h.st/iOK)
     3. [Download special Ubuntu-ARM 12.04 virtual-jail image (small), and extract ubuntu.img to /sdcard/ubuntu](http://sourceforge.net/projects/linuxonandroid/files/Ubuntu/12.04/small/)
     4. [Install Complete-Linux-Installer APK, and click Launch Ubuntu button](http://linuxonandroid.org/downloads/) 
     5. [Further Instructions for OctoPrint Installation, click here](http://pastebin.com/PH3Wzv7a)
     6. Enjoy great OUYA games, and 3D-print in the background at the same time!
  * suggested by [heri16](https://github.com/heri16) for other Android Devices
     * Use [BotBrew Python](http://www.hackcommunity.com/Thread-Run-Python-On-Your-Android) or [Scriptset](http://forum.xda-developers.com/showthread.php?t=1444792)
* Prusa i2
  * tested by [TopherMan](https://github.com/TopherMan) & [richardjm](https://github.com/richardjm), Raspberry Pi under Raspbian, Marlin firmware on RAMPS 1.4 with baudrate of 115200.
  * tested by [Majkl](https://github.com/majklovec), Raspberry Pi under Raspbian, Marlin firmware on Gen7 with baudrate of 230400 & 250000
* Prusa i3
  * tested by [KenKnapp](https://github.com/KenKnapp), Debian unstable accessing a RUMBA running Marlin v1.0 with baudrate of 115200.
  * tested by [xoan](https://github.com/xoan), Arch Linux accesing a Gen7 v1.5 running Teacup Firmware with baudrate of 115200
  * tested by [bambinz](https://github.com/bambinz), Raspberry pi under Raspian, Marlin Firmware with baudrate of 115200
  * tested AOK by [rhbourbonnais](https://github.com/rhbourbonnais), Raspberry pi, Marlin Firmware with baudrate of 250000 using Blue Translucent PLA hotend 205 degrees C and bed of 65 degrees C
  * tested by [koldoartola](https://github.com/koldoartola), Raspberry Pi under Octopi (2014-01-07-wheezy-octopi-0.8.0), Marlin Firmware with baudrate of 115200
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
* Bukobot
   * tested by [whosawhatsis](https://github.com/whosawhatsis), Raspberry Pi under Raspian, Marlin Firmware with baudrate of 250000
* MakerGear Prusa
   * tested by [jasongullickson](https://github.com/jjg), Raspberry Pi under Occidentalis v0.2, Marlin Firmware, RAMPS 1.4, 115200 baud.
* ORD Bot Hadron
   * tested by korpx, Raspberry Pi under Raspbian, Marlin firmware on RAMPS 1.4 with baudrate of 115200.
   * tested by [bwevans](https://github.com/bwevans), Raspberry Pi under [Occidentalis](http://learn.adafruit.com/adafruit-raspberry-pi-educational-linux-distro/occidentalis-v0-dot-2), [Brainwave 1.0](http://metrix.net/index.php?main_page=product_info&cPath=1&products_id=1) controller running Marlin firmware with baudrate of 115200
* Tantillus
   * tested by [pokey9000](https://github.com/pokey9000).  Tantillus (printed) with Sanguinololu running Marlin on 1284P, RasPi / Raspian (also tested w/ Allwinner A10 based "MK802" and Debian).  250k works but only if autobaud is used.
* RostockMax
   * tested by [daftscience](https://github.com/daftscience). Raspberry Pi with Raspian, Repetier Firmare on a RAMBo 1.0 board. Used a baudrate of 57600.
   * tested my [mhackney](https://github.com/mhackney). Raspberry Pi with Raspian, Repetier Firmware on a RAMBo 1.1 board. Wifi setup on Raspberry Pi.Connect to printer at 230400 baud. 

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
* Solidoodle 4
   * Tested by [veive](https://github.com/veive)
    * Stock marlin firmware. 
    * Debian Wheezy x32 on an old netbook.
* Mendel90
   * tested by [Learn3DP](https://github.com/Learn3DP), Raspberry Pi under Raspian, Marlin Firmware on a Melzi board with baudrate set to AUTO (250000), through the chrome web browser on an iPad Mini
* [Makibox A6](http://makibox.com/)
   * running, 
   * but there is a problem relating the "Motors off" button in OctoPrint when using a Makibox with a firmware versions below [2013-06-21](https://bitbucket.org/makible/makibox-firmware/issue/1/m18-is-not-recognized) (Betas and Preproduction units): The "Motors off"-button in in OctoPrint sends the g-code command 'M18' which is not supported by the old versions of the Makiboxs firmware. Instead the old Makibox firmware accepts only the g-code command 'M84' - which is used for the 'Motors off' button in pronterface etc. - for doing the 'Motors off' stuff. Workaround: Update your MakiBox-[firmware](https://bitbucket.org/makible/makibox-firmware) or manually add an additional "Motors off" button (see description in section) and connect it with the g-code command 'M84'.  
   * tested by [hp-bioing](https://github.com/hp-bioing) and [justM4D](https://github.com/justM4D).
* [PolyPrinter](http://www.polyprinter.com/) 
   * Raspberry Pi under Raspian, Marlin Firmware (custom) with baudrate of 250000 (auto). Webcam is working after a bit of work. (Tested at [Dallas Makerspace](dallasmakerspace.org) by wpetefish and digitalw00t)
* MakerGear M2  
   * Raspberry Pi w/ Raspbian @ 115200 baud - tested by [ehegstrom](https://github.com/ehegstrom/) 2013-08-03
* Leapfrog Creatr  
   * Raspberry Pi w/ Raspbian @ 115200 baud - tested by [devcollectief](https://github.com/devcollectief/) 2013-12-08
* [Felix 2.0/3.0](http://shop.felixprinters.com/printer-kits/3d-printer-felix-3-0-diy-kit.html)
   * Cubieboard2 /w gentoo @ 250000 baud - tested by [chron0](https://github.com/chron0/) 2013-12-18 @ [Details of 3D printer setup](https://apollo.open-resource.org/mission:resources:picoprint)
* Velleman [K8200](http://k8200.eu)
  * tested by [magu](https://github.com/magu), Raspberry Pi under Raspbian, Stock (Marlin) firmware with baudrate of 250000 out of the box.
* [3DRAG] (http://3dprint.elettronicain.it/)
  * tested by [neurohide], works flawlessly using RPi,stock firmware.Config baudrate:250000, movement speed  x,y,z:4800,4800,200,90,extruder:90.
* [3DR Reprap] (http://richrap.blogspot.com/2013/07/3dr-reprap-delta-printer-part-1-release.html)
  * tested by [Sniglet](mike@millertwinracing.com), works great using RPi, reprapdiscount.com RUMBA, 250000 baud, Marlin - ErikZalm fork, esteps (51.34,51.34,51.34,800) ZHome 185.0, Delta Smooth Rod Offset 114.8
* [DiamondMind v2](http://www.mindkits.co.nz/store/3d-printing/diamondmind-3d-printer)
   * tested by [RuralGeekNZ](https://github.com/RuralGeekNZ). Customized Repetier firmware (0.82.2) on RAMPS v1.4 electronics. Config baudrate:115200. Works flawlessly using RPi and all defaults.  

Tested and definitely works not
-------------------------------

* Tinkerine [Ditto+](http://www.tinkerine.com/store/3d-printers/ditto-plus/)
  * Octopi cannot connect over usb out of the box.