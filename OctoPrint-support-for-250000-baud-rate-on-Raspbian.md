OctoPrint supports baud rates as high as 250000 - but it really depends on what Linux distribution you are using for your OctoPrint host.

### Preliminary baudrate discussion

Arduino boards in general support a maximum baudrate of 250000 i.e. maximum serial transfer rates of approximately 25 kilobytes per second. And as it happens, because of the way the serial clocks are generated in the Arduino circuitry, 250000 baud suffers from much less jitter than 115200 baud (see [this discussion](https://github.com/ErikZalm/Marlin/issues/205) and particularly pay attention to Erik Zalm's remarks).

In other words it's faster and safer to use 250000 baud vs. 115200 baud. But _there is a catch_: the Raspberry Pi must also support 250000, and that depends on the Linux distribution you are using on your RPi.

Now, the latest (as of September 2014) Raspbian Wheezy image available from the Raspberry Foundation - dated 2014-06-20 - supports 250000 baud out-of-the-box. **So, _if you are using an up-to-date version of Raspbian_, just go ahead and use 250000 baud.** It's as simple as that!

### Older versions of Raspbian

If you happen to be using an older version of Raspbian and can't update for some reason, then by all means you must use a maximum baudrate of 115200 baud in your printer firmware, as the used Python serial module does not support 250000 baud. Or you can manually patch PySerial to get 250000 baud:

    sudo apt-get install subversion
    svn checkout svn://svn.code.sf.net/p/pyserial/code/trunk pyserial-code
    cd pyserial-code
    wget -O pyserial.patch http://sourceforge.net/p/pyserial/patches/_discuss/thread/ed3fb0de/f4fd/attachment/pyserial.patch
    patch -p0 < pyserial.patch
    cd pyserial
    python setup.py build
    sudo python setup.py install

Just to be clear: _this patching procedure is not required for any version of Raspbian later than 2014-06-20 (June 2014)_.