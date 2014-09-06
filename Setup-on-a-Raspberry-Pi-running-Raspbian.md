***

**If you want to get OctoPrint up and running as fast as possible, it is highly recommended to take a look at [OctoPi](https://github.com/guysoft/OctoPi), which is an SD card image based on Raspbian already prepared with OctoPrint, Webcamsupport, HAProxy and SSL. Just download it, flash it to an SD card and you are good to go.**

**If on the other hand you want to run the latest versions of Raspbian, OctoPrint and all the other packages, and get a sense of how it all fits together, do follow the instructions below (warning: not for the faint of heart).**

***

**Important:** This guide expects you to have a more than basic grasp of the Linux command line. In order to follow it you'll need to know:

  * how to issue commands on the shell,
  * how to edit a text file from the command line,
  * what the difference is between your user account (e.g. `pi`) and the superuser account `root`,
  * how to SSH into your Pi (so you don't need to also attach keyboard and monitor),
  * how to use Git and
  * how to use the Internet to help you if you run into problems.

This is **not** a "Linux for Beginners guide", those can be found for example [here](http://elinux.org/RPi_Beginners) and [here](http://linuxcommand.org/learning_the_shell.php). For some Git basics please take a look [here](http://rogerdudler.github.io/git-guide/).

***

### Preliminary baudrate discussion

Arduino boards in general support a maximum baudrate of 250000 i.e. serial transfer rates of approximately 25 kilobytes per second. And as it happens, because of the way the serial clocks are generated on the AVR microprocessors, 250000 baud suffers from much less jitter than 115200 baud.

In other words it's faster and safer to use 250000 baud vs. 115200 baud. But _there is a catch_: the Raspberry Pi must also support 250000, and that depends on the Linux distribution you are using on your RPi.

Now, the latest Raspbian Wheezy image available from the Raspberry Foundation - dated 2014-06-20 - supports 250000 baud out-of-the-box. **So, _if you are using an up-to-date version of Raspbian_, just go ahead and use 250000 baud.**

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

### Basic setup

For the basic package you'll need Python 2.7 (should be installed by default) and pip. OctoPrint's dependencies will be installed by the `setup.py` script:  

    cd ~
    sudo apt-get install python-pip python-dev git
    git clone https://github.com/foosel/OctoPrint.git
    cd OctoPrint
    sudo python setup.py install

Alternatively you may of course also install OctoPrint into a [virtual environment](http://docs.python-guide.org/en/latest/dev/virtualenvs/).

You may need to add the pi user to the dialout group and tty so that the user can access the serial ports:

    sudo usermod -a -G tty pi
    sudo usermod -a -G dialout pi

You should then be able to start the OctoPrint server:

    pi@raspberrypi ~ $ octoprint
     * Running on http://0.0.0.0:5000/

or alternatively you can also start it directly from the source folder (interesting e.g. when developing):

    pi@raspberrypi ~ $ cd ~/OctoPrint
    pi@raspberrypi ~/OctoPrint $ ./run
     * Running on http://0.0.0.0:5000/


If you installed OctoPrint into a virtual environment your `octoprint` executable will be located in that virtual environment's `bin` folder, so you'll have to refer to it by that path.

### Updating & Switching Branches

***

**Note:** These instructions do **not** apply to OctoPi! Please take a look at the [FAQ](https://github.com/foosel/OctoPrint/wiki/FAQ) on how to [update](https://github.com/foosel/OctoPrint/wiki/FAQ#how-can-i-update-the-octoprint-installation-on-my-octopi-image)/[switch branches](https://github.com/foosel/OctoPrint/wiki/FAQ#how-can-i-switch-the-branch-of-the-octoprint-installation-on-my-octopi-image) on OctoPi.

***

In order to update your installation to the current status from the repository, perform the following steps:

    cd ~/OctoPrint/
    git pull
    sudo python setup.py install

If you want to switch to a different branch, e.g. `devel` or a feature branch, perform the following commands:

    cd ~/OctoPrint/
    git pull
    git checkout <branch>
    sudo python setup.py install

The stable branch is `master`, the development branch is `devel`, feature branches vary depending on the current development focus.

Webcam
------

If you also want webcam and timelapse support, you'll need to download and compile MJPG-Streamer:

    cd ~
    sudo apt-get install subversion libjpeg8-dev imagemagick libav-tools cmake
    git clone https://github.com/jacksonliam/mjpg-streamer.git
    cd mjpg-streamer/mjpg-streamer-experimental
    make
    make install

This should hopefully run through without any compilation errors. You should then be able to start the webcam server using:

    ./mjpg_streamer -i "./input_uvc.so" -o "./output_http.so"

This should give the following output:

    MJPG Streamer Version: svn rev:
     i: Using V4L2 device.: /dev/video0
     i: Desired Resolution: 640 x 480
     i: Frames Per Second.: 5
     i: Format............: MJPEG
    [...]
     o: www-folder-path...: disabled
     o: HTTP TCP port.....: 8080
     o: username:password.: disabled
     o: commands..........: enabled

If you're using a PS3 Eye you'll need to force the YUV mode by using the following start command:

    ./mjpg_streamer -i "./input_uvc.so -y" -o "./output_http.so" 

If you want to use the official RaspberryPi Camera Module you need to run

    ./mjpg_streamer -i "./input_raspicam.so -fps 5" -o "./output_http.so" 

If you now point your browser to `http://<your Raspi's IP>:8080/?action=stream`, you should see a moving picture at 5fps. (If you get an error message about missing files or directories calling the output plugin with -o "./output_http.so -w ./www" should help.)

Open `~/.octoprint/config.yaml` (just create it if it doesn't exist yet) and add the following lines to it:

    webcam:
      stream: http://<your Raspi's IP>:8080/?action=stream
      snapshot: http://127.0.0.1:8080/?action=snapshot
      ffmpeg: /usr/bin/avconv

Restart the OctoPrint server, _clear the cache on your browser_ and reload the OctoPrint page. You should now see the stream from the webcam in the "Control" tab, and a "Timelapse" tab with options.

***

If you want to be able to start and stop mjpeg-streamer from within OctoPrint, check out the solution here: [Start and Stop MJPG-streamer #441](https://github.com/foosel/OctoPrint/issues/441) (scroll down to the end of the page)

***

If you want to view the stream directly on your Pi, please be aware that Midori will not allow you to see the webcam picture. Chromium works although it is a bit slow, but it still might be useful for testing or aiming the camera: 

    sudo apt-get install chromium-browser

***

Automatic start up
------------------

Copy the script files to their respective folders and make the init script executable:

    sudo cp scripts/octoprint.init /etc/init.d/octoprint
    sudo chmod +x /etc/init.d/octoprint
    sudo cp scripts/octoprint.default /etc/default/octoprint

Then add the script to autostart using `sudo update-rc.d octoprint defaults`.

This will also allow you to start/stop/restart the OctoPrint daemon via

    sudo service octoprint {start|stop|restart}

System commands
---------------

If you want to be able to shutdown and restart your Pi via the webinterface, you'll first have to add a `sudo` rule
for the system user OctoPrint is running under (for me that's the default user `pi`):

    pi@raspberrypi ~ $ sudo -s
    root@raspberrypi:/home/pi# cat > /etc/sudoers.d/octoprint-shutdown
    pi ALL=NOPASSWD: /sbin/shutdown
    ^D
    root@raspberrypi:/home/pi# exit

Then add the following lines to your `~/.octoprint/config.yaml` (if it doesn't exist yet just create it):

    system:
      actions:
      - name: Shutdown
        command: sudo shutdown -h now
        action: shutdown
        confirm: You are about to shutdown the system.
      - name: Reboot
        command: sudo shutdown -r now
        action: reboot
        confirm: You are about to reboot the system

After restarting and reloading OctoPrint, this should add a System menu to the top right where you'll find the two commands. Both are configured to show you a confirmation message before being executed (the `confirm` part) so that you'll hopefully not shutdown or reboot your Pi accidentally.

Make everything accessible on port 80
-------------------------------------

If you want to have nicer URLs or simply need OctoPrint to run on port 80 (http's default port) due to some network restrictions, I recommend using [HAProxy](http://haproxy.1wt.eu/) as a reverse proxy instead of configuring OctoPrint to run on port 80. This has the following advantages:

  * OctoPrint does not need to run with root privileges, which it would need to to be able to bind to port 80 thanks to Linux privileged port restrictions
  * You can make `mjpg-streamer` accessible on port 80 as well
  * You can add authentication to OctoPrint
  * Depending on the HAProxy version you can also use SSL to access OctoPrint

Setup on Raspbian is as follows:

    pi@raspberrypi ~ $ sudo apt-get install haproxy

I'm using the following configuration in `/etc/haproxy/haproxy.cfg`, for further examples take a look [here](https://github.com/foosel/OctoPrint/wiki/Reverse-proxy-configuration-examples#haproxy):     

    global
            maxconn 4096
            user haproxy
            group haproxy
            daemon
            log 127.0.0.1 local0 debug

    defaults
            log     global
            mode    http
            option  httplog
            option  dontlognull
            retries 3
            option redispatch
            option http-server-close
            option forwardfor
            maxconn 2000
            timeout connect 5s
            timeout client  15min
            timeout server  15min

    frontend public
            bind *:80
            use_backend webcam if { path_beg /webcam/ }
            default_backend octoprint

    backend octoprint
            reqrep ^([^\ :]*)\ /octoprint/(.*)     \1\ /\2
            option forwardfor
            server octoprint1 127.0.0.1:5000

    backend webcam
            reqrep ^([^\ :]*)\ /webcam/(.*)     \1\ /\2
            server webcam1  127.0.0.1:8080

This will make OctoPrint accessible under `http://<your Raspi's IP>/` and make mjpg-streamer accessible under `http://<your Raspi's IP>/webcam/`. You'll also need to modify `/etc/default/haproxy` and enable HAProxy by setting `ENABLED` to `1`. After that you can start HAProxy by issuing the following command

   `sudo service haproxy start`

Pointing your browser to `http://<your Raspi's IP>` should greet you with OctoPrint's UI. Now open the settings and switch to the webcam tab or alternatively open `~/.octoprint/config.yaml`. Set the webcam's stream URL from `http://<your Raspi's IP>:8080/?action=stream` to `/webcam/?action=stream` (leave the `snapshotUrl` at `http://127.0.0.1:8080/?action=snapshot`!) and reload the page.

If everything works you can add the following lines to `~/.octoprint/config.yaml` (just create it if it doesn't exist yet) to make the server bind only to the loopback interface:

    server:
        host: 127.0.0.1

Restart the server. OctoPrint should still be available on port 80, including the webcam feed (if enabled).

User authentication
-------------------

In order to protect OctoPrint from unauthorized access, you have two options. For OctoPrint's built-in access control, please see [this guide](https://github.com/foosel/OctoPrint/wiki/Configuring-Access-Control).

If you only need password protection for your OctoPrint instance, not the full-fledged user management
that the access control feature gives you, you can also make HAProxy do the work for you. Just change the `frontend public` section of your `/etc/haproxy/haproxy.cfg` to look like this:

    frontend public
        bind *:80
        use_backend webcam if { path_beg /webcam/ }
        use_backend octoprint_socket if { path_beg /socket.io/ }
        default_backend octoprint

    backend octoprint
        reqrep ^([^\ :]*)\ /octoprint/(.*)     \1\ /\2
        server octoprint1 127.0.0.1:5000
        acl AuthOkay http_auth(L1)
        http-request auth realm octoprint if !AuthOkay

    backend octoprint_socket
        reqrep ^([^\ :]*)\ /octoprint/(.*)     \1\ /\2
        server octoprint1 127.0.0.1:5000

    backend webcam
        reqrep ^([^\ :]*)\ /webcam/(.*)     \1\ /\2
        server webcam1  127.0.0.1:8080

    userlist L1
        group G1

        user <your username> insecure-password <your password> groups G1

This will require you to first authenticate with username `your username` and password `your password` to access OctoPrint.

Additional Resources:

  * [Details regarding the HAProxy-user-authentification](http://cbonte.github.io/haproxy-dconv/configuration-1.4.html#3.4).

Reach your printer by typing its name in address bar of your browser - Avahi/zeroconf/bonjour-based
---------------------------------------------------------------------------------------------------

If you want to reach your printer by typing its name (the hostname of the RasPi running OctoPrint) instead of its IP into your browser's address bar, then you can use the [Raspberry Pi Avahi setup (See only section "The flexible way: set up avahi / zeroconf")](http://elinux.org/RPi_Advanced_Setup#Setting_up_for_remote_access_.2F_headless_operation). Note: "Avahi" is called "Zeroconf", "Rendezvous" or "Bonjour", too. 

Installation is simple, on your RasPi just type: 

   `sudo apt-get update && sudo apt-get install avahi-daemon` 

For a network of Linux computers you are done here with the avahi setup. Jump to the paragraph relating the  change of the hostname. If you want to enable Avahi support on Windows computers too you'll have to install [Bonjour](http://support.apple.com/kb/DL999), allow traffic on UDP port 5353 within your firewall and grant internet access to the `mDNSresponder.exe` on these machines. Have a look [here (search for "Get Bonjour for Windows")](http://elinux.org/RPi_Advanced_Setup#Setting_up_for_remote_access_.2F_headless_operation) for a detailed description of the Windows setup.

The next step is to change the hostname of your RasPi into something more printer specific (e.g. `<yourprinter>`) via editing the files etc/hostname and the etc/hosts on your RasPi. Change the default name into `<yourprinter>` in the hostname-file via

   `sudo nano /etc/hostname`

and do the same (here change the name behind the 127.0.1.1 into `<yourprinter>`) in the hosts-file via

   `sudo nano /etc/hosts`

Now restart your RasPi via

   `sudo reboot`.

You can now reach your RasPi running OctoPrint within your network by pointing your browser to

   `<yourprinter>.local` .

Note you can use this too, when you want to ssh into your RasPi:

   `ssh <username>@<yourprinter>.local`.

Additional Resources:

  * [Raspberry Pi Avahi Setup instructions on elinux.org](http://elinux.org/RPi_Advanced_Setup#Setting_up_for_remote_access_.2F_headless_operation)
  * [Bonjour Support for Windows from Apple](http://support.apple.com/kb/DL999) (Download)