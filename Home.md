Welcome to the OctoPrint wiki!

[Frequently Asked Questions](https://github.com/foosel/OctoPrint/wiki/FAQ)
--------------------------------------------------------------------------

Configuring OctoPrint
---------------------

* [Configuration file](https://github.com/foosel/OctoPrint/wiki/Configuration)
* [Configuring Access Control](https://github.com/foosel/OctoPrint/wiki/Configuring-Access-Control)
* [Cookbook: Custom Controls](https://github.com/foosel/OctoPrint/wiki/Cookbook:-Custom-Controls)
* [Cookbook: System Commands](https://github.com/foosel/OctoPrint/wiki/Cookbook:-System-Commands)
* [Cookbook: Useful Eventhooks](https://github.com/foosel/OctoPrint/wiki/Cookbook:-Useful-Eventhooks)

Assorted Guides
---------------

* [How to use Github](http://opentechschool.github.io/social-coding/)
* [Setup on a Raspberry Pi running Raspbian](https://github.com/foosel/OctoPrint/wiki/Setup-on-a-Raspberry-Pi-running-Raspbian)
* [Setup on a Raspberry Pi running Minibian](https://github.com/foosel/OctoPrint/wiki/Setup-on-Raspberry-Pi-running-Minibian)
* [Setup on a BeagleBone Black running Ångström](https://github.com/foosel/OctoPrint/wiki/Setup-on-BeagleBone-Black-running-%C3%85ngstr%C3%B6m) **[WIP]**
* [Setup on a BeagleBone Black running Debian](https://github.com/foosel/OctoPrint/wiki/Setup-BeagleBone-Black-Rev-C-(Jessie))
* [Setup on a Cosino with Mega 2560 extension running Debian](https://github.com/foosel/OctoPrint/wiki/Setup-on-a-Cosino-with-Mega-2560-extension-running-Debian)
* [Setup on a PCDuino](http://foreglance.com/20150607/setup-3d-printer-server-octoprint-on-pcduino/) [external link]
* [Setup on Windows](https://github.com/foosel/OctoPrint/wiki/Setup-on-Windows)
* [Setup on Mac](https://github.com/foosel/OctoPrint/wiki/Setup-on-Mac)
* [Controlling a relay board from your RPi to turn the printer on/off](https://github.com/foosel/OctoPrint/wiki/Controlling-a-relay-board-from-your-RPi)
* [Setup OctoPrint with Smoothie](https://github.com/foosel/OctoPrint/wiki/Setup-OctoPrint-with-Smoothie)
* [Cura integration: adding Cura as a slicing engine to OctoPrint] (https://github.com/foosel/OctoPrint/wiki/Cura-Integration)
* [Reverse proxy configuration examples] (https://github.com/foosel/OctoPrint/wiki/Reverse-proxy-configuration-examples)
* [Translating OctoPrint](https://github.com/foosel/OctoPrint/wiki/Translating-OctoPrint)
* [Set up the system clock using raspi-config](https://github.com/Javierma/OctoPrint-TFG/wiki/Setup-the-system-clock-using-raspi-config)
* [Set up the system clock using a Real Time Clock](https://github.com/Javierma/OctoPrint-TFG/wiki/Set-up-the-system-clock-using-a-Real-Time-Clock-(RTC))

Addons
------

* [OctoPi](http://github.com/guysoft/OctoPi) by [Guy Sheffer](http://github.com/guysoft): A Raspbian-based Linux distribution for the Raspberry Pi that already includes OctoPrint and mjpg-streamer
* [OctoScript](https://github.com/algspd/OctoScript) by ["algspd"](https://github.com/algspd): A commandline client for various functions of OctoPrint ready to be used in a print farm setup to concurrently remote control multiple printers/OctoPrint instances
* [OctoPrint Raspberry Pi Case](http://www.thingiverse.com/thing:133856) by [Learn3DP](https://github.com/Learn3DP): A case for the Raspberry Pi with the OctoPrint logo
* [Octowatch](https://github.com/jjg/octowatch) by [Jason Gullickson](https://github.com/jjg): A [Pebble](https://getpebble.com/) app for monitoring your printing progress directly on your wrist.
* [OctoDroid](https://play.google.com/store/apps/details?id=de.moritz_zander.android.octoapp&hl=en) by Moritz Zander: An Android application remote control to monitor/control OctoPrint instances
* [OctoDroid](https://play.google.com/store/apps/details?id=com.mariogrip.octoprint) by [Marius Gripsgard](https://github.com/mariogrip): An Opensource Android application remote control to monitor/control OctoPrint instances. [Source code](https://github.com/mariogrip/octodroid)
* [Project LawnFig](https://github.com/quillford/LawnFig/tree/master/OctoPrint): Control your OctoPrint connected printer(s) with a joystick (tested with an Xbox controller)
* [OctoprintUpload](https://github.com/ad1217/OctoprintUpload): Plugin for new version of Cura for uploading gcode
* [OctoUpload](https://github.com/quillford/OctoUpload): Automatically upload gcode from Cura (<=15.04) to your OctoPrint server with this plugin
* [Print from Cura](https://github.com/scotthraban/octoprint-printer-connection-plugin-for-cura): Another plugin that allows you to print directly to an OctoPrint server from Cura (<=15.04)
* [OctoControl](https://github.com/quillford/OctoControl): iOS app for OctoPrint
* [PrinterView](https://github.com/quillford/PrinterView): a simple web app for viewing the status of multiple OctoPrint instances. Also works well on mobile.
* [OctoControl (Pebble)](https://github.com/quillford/OctoControl-Pebble): A Pebble smartwatch app for controlling your printer

Plugins
-------

Starting with OctoPrint 1.2.0 there's a plugin system in place that allows extending OctoPrint's functionality (see [the documentation](http://docs.octoprint.org/en/master/plugins/index.html) for some more details on this). 

**For a list of available plugins, please refer to the official [OctoPrint Plugin Repository](http://plugins.octoprint.org).**

There are **further plugins** available that are not yet registered with the plugin repository:

* [netconnectd](https://github.com/OctoPrint/OctoPrint-Netconnectd): Client for [netconnectd](https://github.com/foosel/netconnectd) that allows configuration of netconnectd through OctoPrint's settings dialog. It's only available for Linux right now.
* [MatterSlicer](https://github.com/dattas/OctoPrint-MatterSlice): Allows slicing uploaded STL files via MatterSlicer
* [AtCommands](https://github.com/dattas/OctoPrint-Atcommands): Allows @ commands to be read from gcode files. (Does not seem to be working with current versions of Octoprint - https://github.com/dattas/OctoPrint-Atcommands/issues/1).
* [Filetab](https://gist.github.com/foosel/86157172899666cc0658): Moves the "Files" component from the sidebar to the tab area (needs some manual fumbling around since it's mostly provided as a proof of concept, README is included)
* [Illuminatrix](https://github.com/docdawning/Illuminatrix): Grants Octoprint ability to control a printer lighting system, driven in response to print events.

Additionally, OctoPrint **bundles** the following plugins:

* [Cura (bundled with OctoPrint)](https://github.com/foosel/OctoPrint/wiki/Plugin:-Cura): Allows slicing uploaded STL files via Cura.
* [Discovery (bundled with OctoPrint)](https://github.com/foosel/OctoPrint/wiki/Plugin:-Discovery): Makes OctoPrint discoverable via SSDP/UPNP and - if [pybonjour](https://pypi.python.org/pypi/pybonjour) is installed - also via Zeroconf/Bonjour/Avahi. See [the wiki](https://github.com/foosel/OctoPrint/wiki/Plugin:-Discovery) for details on how to set this up so that you can enjoy *all* its functionality.
* [Plugin Manager (bundled with OctoPrint)](https://github.com/foosel/OctoPrint/wiki/Plugin:-Plugin-Manager): Allows installing and managing plugins.
* [Software Update (bundled with OctoPrint)](https://github.com/foosel/OctoPrint/wiki/Plugin:-Software-Update): Allows to receive and act on update notifications for OctoPrint and plugins.

Compatibility
-------------

* [Supported Printers](https://github.com/foosel/OctoPrint/wiki/Supported-Printers)
* [Webcams known to work](https://github.com/foosel/OctoPrint/wiki/Webcams-known-to-work)
* [Dependencies supported in Python 3](https://github.com/foosel/OctoPrint/wiki/Dependencies-supported-in-Python-3)

Development
-----------

* [Available Events](https://github.com/foosel/OctoPrint/wiki/Available-Events)
* [REST API](https://github.com/foosel/OctoPrint/wiki/REST-API)

Contributing
------------

* [How to file a bug report](https://github.com/foosel/OctoPrint/wiki/How-to-file-a-bug-report)
* [Translating OctoPrint](https://github.com/foosel/OctoPrint/wiki/Translating-OctoPrint)
* [Wanted: Help!](https://github.com/foosel/OctoPrint/wiki/Wanted:-Help!)