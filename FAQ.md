### Binding to port 80 I get "Permission denied" when starting OctoPrint

This is normal Unix/Linux behaviour. Only processes started by the user root are allowed to bind to ports below 1024.

----

### Starting OctoPrint with sudo/as root tells me "You should not run OctoPrint as root!" - why?

This is intentional. It is generally not a good idea to run servers as user root, unless you really know what you are doing. No software (and this statement also includes OctoPrint) should ever be considered secure (although of course I do my best) and applications running as root on your system are potential attack vectors to really break stuff. If you do need to run OctoPrint as root (e.g. because you want to bind it to port 80 -- see above -- and running it behind something like [HAProxy](https://github.com/foosel/OctoPrint/wiki/Setup-on-a-Raspberry-Pi-running-Raspbian#make-everything-accessible-on-port-80) is not an option for whatever reason), take a look at the super secret startup option `--iknowwhatimdoing`. Note: I'm looking into privilege dropping to make running OctoPrint as user root safe.

----

### I want to access my OctoPrint installation from the internet, how do I do that?

First of all: **Don't even think about doing that without enabling Access Control!** I can't stress enough how important it is to **SECURE YOUR PRINTER** when you want to make it accessible from the internet (or any public/untrusted network for that matter). So please, before doing that, make sure you have [Access Control configured and functioning](https://github.com/foosel/OctoPrint/wiki/Configuring-Access-Control).

Now with that being out of the way, you'll need to create a port forwarding on your router to the system (i.e. your Raspberry Pi) and the port you are running OctoPrint on. With a vanilla OctoPrint install that means you'll need to forward to port 5000. If you [configured HAProxy](https://github.com/foosel/OctoPrint/wiki/Setup-on-a-Raspberry-Pi-running-Raspbian#make-everything-accessible-on-port-80) to make OctoPrint accessible on port 80, you'll need to forward to port 80.

You'll also want to make sure you'll be able to reach your router/home network without having to know your current IP address. For this you'll want to use a Dynamic DNS service like http://www.noip.com/ or http://www.dnsdynamic.org. Those are services that will give you a named address like "yourName.no-ip.org". You'll need to get your router to update the address every time your IP changes (look for a "Dynamic DNS" setting in the router settings). If your router can't do it, you can also install ``ddclient`` on your RPi (see [here](http://www.ronnutter.com/raspberry-pi-ddns-client/)).

Another way of doing this is to use a service such as [ngrok](https://ngrok.com) or [Pagekite](https://pagekite.net). See each service's docs for specific instructions on tunneling ports.

----

### Does OctoPrint support Makerbot printers?

No, not out of the box. Makerbot talks s3g instead of Gcode, and while there do exist bindings for this, I do not have access to a Makerbot printer for working on an implementation, and thanks to the closed source firmware also do not have any means to otherwise determine how to talk to those printers.

My suggestion is, if you want to use OctoPrint with a Makerbot printer you either try to figure out how to put some open firmware like Marlin on it, switch to an opensource printer (I can highly recommend the Ultimaker) or -- if you are able to and have the time -- contribute a working alternative communication layer (I'd be happy to lend a helping hand in this).

----

### I can't get OctoPrint to connect to my printer

First of all make sure that you are trying to connect at the correct port and baudrate. You might also want to try another host software like Printrun to make sure it is really OctoPrint that is causing the issue and not e.g. your printer. If you see something like `Recv: ?+??Qj????)???Rj??Q??.V????????` when trying to connect, you probably are trying the wrong baudrate.

If you are running OctoPrint on a linux machine it is highly likely that you won't be able to connect at 250000 baud out of the box. The reason is that a lot of Linux distributions (including early versions of Raspbian) still provide a PySerial version (which is used by OctoPrint to connect to your printer) that doesn't support 250000 baud (which isn't a "standard" baudrate so to say). You have two options to solve this for yourself:

1. You can either reflash your printer to a firmware using a standard baudrate like 115200 (Hint: if you are running an Ultimaker and use Cura for slicing, such a firmware image can be found in `Cura/resources/firmware/` in your Cura installation folder).
2. You can patch the PySerial that is used by OctoPrint. For the latter please take a look at [this post to the Mailinglist](https://groups.google.com/forum/#!msg/ultimaker/yJ7np88PLQ8/E2N45CMYWrQJ).

Note that - as of August 2014 - the Raspbian Wheezy image available from the Raspberry Pi Foundation supports 250000 baud out-of-the-box.

----

### How can I update the OctoPrint installation on my OctoPi image?

You'll first need to ssh into your Pi or optionally connect it to an external keyboard and monitor and open a command line terminal.

For OctoPi >= 0.9.0:

1. `cd ~/OctoPrint`
2. `git pull`
3. `~/oprint/bin/python setup.py install`
4. `sudo service octoprint restart`

For OctoPi < 0.9.0:

1. `cd ~/OctoPrint`
2. `git pull`
3. `~/oprint/bin/pip -r requirements.txt`
4. `sudo reboot` (**This will reboot your Pi!**)

----

### How can I switch the branch of the OctoPrint installation on my OctoPi image?

You'll first need to ssh into your Pi or optionally connect it to an external keyboard and monitor and open a command line terminal.

For OctoPi >= 0.9.0:

1. `cd ~/OctoPrint`
2. `git checkout devel && git pull`
3. `~/oprint/bin/python setup.py install`
4. `sudo service octoprint restart`

For OctoPi < 0.9.0:

1. `cd ~/OctoPrint`
2. `git checkout devel && git pull`
3. `~/oprint/bin/pip -r requirements.txt`
4. `sudo reboot` (**This will reboot your Pi!**)

To revert back to the `master` branch (or switch to any other branch you might want to try), substitute `devel` in the `git checkout` statement with `master` (or the name of the other branch).

----

### How can I change the webcam resolution on OctoPi?

You can change that (and other options of the webcam server bundled with OctoPi) via the config file `octopi.txt`. You can access it in two ways:

* **directly from the Pi**: You can find the file at `/boot/octopi.txt`, just open it with your favorite text editor (e.g. `nano`)
* **from another computer**: You can plug the OctoPi SD card into a card reader of your choice and plug that into another computer and open the card there. The file can then be found directly in the root directory of the SD card drive.

The file will look something like this:

```
### Configure which camera to use
#
# Available options are:
# - auto: tries first usb webcam, if that's not available tries raspi cam
# - usb: only tries usb webcam
# - raspi: only tries raspi cam
#
# Defaults to auto
#
#camera="auto"

### Additional options to supply to MJPG Streamer for the USB camera
#
# See https://github.com/foosel/OctoPrint/wiki/MJPG-Streamer-configuration
# for available options
#
# Defaults to a resolution of 640x480 px and a framerate of 10 fps
#
#camera_usb_options="-r 640x480 -f 10"

### additional options to supply to MJPG Streamer for the RasPi Cam
#
# See https://github.com/foosel/OctoPrint/wiki/MJPG-Streamer-configuration
# for available options
#
# Defaults to 10fps
#
#camera_raspi_options="-fps 10"
```

You can edit your camera's resolution and the refresh rate either via `camera_usb_options` (if it's an USB webcam) or `camera_raspi_options` (if it's the Raspberry Pi camera module). Just change the `-r` parameter to something different supported by your camera and remove the `#` in front of the line. You can find the list of available options for USB webcams and the RaspiCam (they are different!) [on the `mjpg_streamer` configuration page in the wiki](https://github.com/foosel/OctoPrint/wiki/MJPG-Streamer-configuration).

An example for setting your USB webcam to 1280x720 px resolution and 20 frames per second would e.g. be this line:

    camera_usb_options="-r 1280x720 -f 20"

Take note of the missing `#` in front!

### OctoPrint does not behave well with Chrome/Chromium

For example, after adding actions under `system:` in the OctoPrint config file, the System menu does not show up in the upper right as expected. Another example: the webcam output does not show up in the Control tab after starting mjpeg-streamer.

The solution is simple: clear the Chrome cache and do a hard reload for the OctoPrint main page.

How to do it the hard way: enable Developer tools, then right click on Reload button and select "Hard reload and clear cache".

And the easy way: hold down Shift and click the Reload button.