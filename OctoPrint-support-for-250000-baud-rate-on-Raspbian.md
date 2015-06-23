OctoPrint supports baud rates as high as 250000 - but it really depends on what Linux distribution you are using for your OctoPrint host.

### Preliminary baudrate discussion

Arduino boards in general support a maximum baudrate of 250000 i.e. maximum serial transfer rates of approximately 25 kilobytes per second. And as it happens, because of the way the serial clocks are generated in the Arduino circuitry, 250000 baud suffers from much less jitter than 115200 baud (see [this discussion](https://github.com/ErikZalm/Marlin/issues/205) and particularly pay attention to Erik Zalm's remarks).

In other words it's faster and safer to use 250000 baud vs. 115200 baud. But _there is a catch_: the Raspberry Pi must also support 250000, and that depends on the Linux distribution you are using on your RPi, or rather the version of pyserial it ships with.

### Installing a pyserial that supports 250000

----

**OctoPi already includes a working version of pyserial, so if you are running this, no need to update the pyserial version!**

----

First make sure the included version is removed -- there have been cases where although an updated version of pyserial was installed, python still decided to link OctoPrint to the old one occasionally:

    sudo apt-get remove python-pyserial

Then download and install the patched version:

    sudo apt-get install subversion
    svn checkout svn://svn.code.sf.net/p/pyserial/code/trunk pyserial-code
    cd pyserial-code
    wget -O pyserial.patch http://sourceforge.net/p/pyserial/patches/_discuss/thread/ed3fb0de/f4fd/attachment/pyserial.patch
    patch -p0 < pyserial.patch
    cd pyserial
    python setup.py build
    ~/OctoPrint/venv/bin/python setup.py install

**Note:** If you installed OctoPrint differently than described in the [Raspbian setup guide](https://github.com/foosel/OctoPrint/wiki/Setup-on-a-Raspberry-Pi-running-Raspbian) (or following an old version of that) please make absolutely sure you use the correct python version instead of `~/OctoPrint/venv/bin/python` above. For old versions of the guide, the correct way would be `sudo python setup.py install`. For **OctoPi** nothing needs to be installed!