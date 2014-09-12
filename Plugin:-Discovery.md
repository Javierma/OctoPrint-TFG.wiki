The OctoPrint Discovery Plugin comes bundled with OctoPrint (starting with the current `devel` branch, which adds plugin support).

It allows discovery of the OctoPrint instances via SSDP/UPNP and optionally (if [pybonjour](https://pypi.python.org/pypi/pybonjour) is installed, see below for instructions on how to do that) also via ZeroConf/Bonjour/Avahi.

The SSDP/UPNP support allows OctoPrint to announce itself to machines on the same network running Microsoft Windows (you will be able to just double click on the OctoPrint instance icon in "Networks > Other Devices" in your Windows Explorer, which will take you directly to the web frontend) while the ZeroConf/Bonjour/Avahi support allows OctoPrint to announce itself to [Macs (Safari)](http://support.apple.com/kb/PH11848) on the same network. Linux users should install [Avahi](http://avahi.org) and can then use one of the various Avahi browsers (e.g. `avahi-browse` for the command line) to scan for available instances.

![Windows Explorer showing locally discovered OctoPrint instances](https://i.imgur.com/cTSEqGq.png)

# Installing pybonjour

In order for the Zeroconf/Bonjour/Avahi discovery to work, the [pybonjour](https://pypi.python.org/pypi/pybonjour) needs to be available to the Python installation running OctoPrint.

It can be installed via `pip`. Let's assume you installed OctoPrint manually into some folder `~/OctoPrint`. You executed `setup.py install` within a virtualenv in the same folder called `env`. In order to install `pybonjour` so it will be available to OctoPrint you'll need to do the following:

    env/bin/pip install pybonjour

If that complains about not being able to find any fitting downloads but that externally hosted files are available, try:

    env/bin/pip install pybonjour --allow-external pybonjour --allow-unverified pybonjour

**Linux users:** You'll need to install an additional dependency for this to work, the libdnssd compatibility layer for libavahi. On Debian/Ubuntu that can be achieved with

    sudo apt-get install libavahi-compat-libdnssd-dev

----

**OctoPi users:** For you, the commands (after [switching OctoPrint to the current `devel`](https://github.com/foosel/OctoPrint/wiki/FAQ#how-can-i-switch-the-branch-of-the-octoprint-installation-on-my-octopi-image)) will be

    sudo apt-get install python-dev libavahi-compat-libdnssd-dev
    ~/oprint/bin/pip install pybonjour --allow-external pybonjour --allow-unverified pybonjour

Afterwards restart OctoPrint. For OctoPi >= 0.9.0:

    sudo service octoprint restart

For OctoPi < 0.9.0 please reboot the Pi.

----