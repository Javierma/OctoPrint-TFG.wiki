***

### If you want to get OctoPrint up and running as fast as possible, it is highly recommended to take a look at [OctoPi](https://github.com/guysoft/OctoPi), which is an SD card image based on Raspbian already prepared with OctoPrint, Webcamsupport, HAProxy and SSL. Just download it, flash it to an SD card and you are good to go.

***

**Important:** This guide expects you to have a basic grasp of the Linux command line. In order to follow it you'll need to know

  * how to issue commands on the shell,
  * how to edit a text file from the command line,
  * what the difference is between your user account (e.g. `pi`) and the superuser account `root` and
  * how to use the Internet to help you if you run into problems.

Ideally you'll also know

  * how to SSH into your Pi (so you don't need to also attach keyboard and monitor) and
  * how to use Git.

This is **not** a "Linux for Beginners guide", those can be found for example [here](http://elinux.org/RPi_Beginners) and [here](http://linuxcommand.org/learning_the_shell.php). For some Git basics please take a look [here](http://rogerdudler.github.io/git-guide/).

***

I currently run OctoPrint on a Raspberry Pi running Raspbian (http://www.raspbian.org/). I recommend to use a maximum baudrate of 115200 baud in your printer firmware, as the used Python serial module does not support 250000 baud in all Linux distributions yet (Raspbian being not one of them, at least according to my experience). You can patch Pyserial to make OctoPrint work at 250000 baud:

    sudo apt-get install subversion
    svn checkout svn://svn.code.sf.net/p/pyserial/code/trunk pyserial-code
    cd pyserial-code
    wget -O pyserial.patch http://sourceforge.net/p/pyserial/patches/_discuss/thread/ed3fb0de/f4fd/attachment/pyserial.patch
    patch -p0 < pyserial.patch
    cd pyserial
    python setup.py build
    sudo python setup.py install

Basic setup
-----------

For the basic package you'll need Python 2.7 (should be installed by default), pip and a couple of dependencies listed in `requirements.txt`:  

    cd ~
    sudo apt-get install python-pip python-dev git
    git clone https://github.com/foosel/OctoPrint.git
    cd OctoPrint
    sudo pip install -r requirements.txt

You may need to add the pi user to the dialout group and tty so that the user can access the serial ports:

    sudo usermod -a -G tty pi
    sudo usermod -a -G dialout pi

You should then be able to start the OctoPrint server:

    pi@raspberrypi ~/OctoPrint $ ./run
     * Running on http://0.0.0.0:5000/

----

If you happen to encounter an error like the following:

    2013-06-15 08:23:17,211 - octoprint.server - INFO - Listening on http://0.0.0.0:5000
    2013-06-15 08:23:58,542 - octoprint - ERROR - Exception on / [GET]
    Traceback (most recent call last):
      File "/usr/local/lib/python2.7/dist-packages/flask/app.py", line 1817, in wsgi_app
        response = self.full_dispatch_request()
      [...]
      File "/usr/local/lib/python2.7/dist-packages/flask_login.py", line 133, in _create_identifier
        request.headers.get("User-Agent")), 'utf8', errors='replace')
    TypeError: decoding Unicode is not supported

when accessing your OctoPrint server from the browser, you are most likely running into a current compatibility mismatch between two Python modules OctoPrint is using (see also [this ticket](https://github.com/foosel/OctoPrint/issues/149)). There is a workaround though (already added to the current branches in the repository). Execute the following statements:

    sudo pip uninstall flask werkzeug
    sudo pip install flask==0.9 werkzeug==0.8.3

And the versions of the modules without issues should get installed instead.

----

### Updating

In order to update your installation to the current status from the repository, perform the following steps:

    cd ~/OctoPrint/
    git pull
    sudo pip install -r requirements.txt

If you want to switch to a different branch, e.g. `devel` or a feature branch, perform the following commands:

    cd ~/OctoPrint/
    git pull
    git checkout <branch>
    sudo pip install -r requirements.txt

The stable branch is `master`, the development branch is `devel`, feature branches vary depending on the current development focus.

Webcam
------

If you also want webcam and timelapse support, you'll need to download and compile MJPG-Streamer:

    cd ~
    sudo apt-get install subversion libjpeg8-dev imagemagick libav-tools cmake
    git clone https://github.com/jacksonliam/mjpg-streamer.git
    cd mjpg-streamer/mjpg-streamer-experimental
    make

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

When your using a PS3 Eye you need to force the YUV mode, by using the following start command:

    ./mjpg_streamer -i "./input_uvc.so -y" -o "./output_http.so" 

If you want to use the official RaspberryPi Camera Module you need to run

    ./mjpg_streamer -i "./input_raspicam.so -y" -o "./output_http.so" 

If you now point your browser to `http://<your Raspi's IP>:8080/?action=stream`, you should see a moving picture at 5fps. (If you get an error message about missing files or directories calling the output plugin with -o "./output_http.so -w ./www" should help.)

Open `~/.octoprint/config.yaml` (just create it if it doesn't exist yet) and add the following lines to it:

    webcam:
      stream: http://<your Raspi's IP>:8080/?action=stream
      snapshot: http://127.0.0.1:8080/?action=snapshot
      ffmpeg: /usr/bin/avconv

Restart the OctoPrint server and reload its frontend. You should now see the stream from the webcam in the "Control" tab, and a "Timelapse" tab with options.

Note: Midori will not allow you to see the webcam picture. Chromium works although it is a bit slow. If you want to view the stream on the PI install chrome. It is slow but might be useful for testing or aiming the camera. 

    sudo apt-get install chromium-browser

Automatic start up
------------------

----

**Documentation needs update**: There now exists an official init script for OctoPrint (`scripts/octoprint.init` and `scripts/octoprint.default`). The same is available for `mjpg-streamer` at [this gist](https://gist.github.com/foosel/8185988). Those scripts should be copied to `/etc/init.d/` respectively `/etc/default/` and the service(s) then added to autostart using `sudo update-rc.d <service> defaults`. The instructions below have to be adjusted with a full list of commands.

----

Until I (or someone else) come around to creating a initscript, you'll have to add the startup commands to `/etc/rc.local` in order to make OctoPrint start up on boot. Create a script `/home/pi/bin/octoprint` with the following contents: 

    #!/bin/sh
    OCTOPRINT_HOME=/home/pi/OctoPrint
    MJPEG_STREAMER_HOME=/home/pi/mjpg-streamer/mjpg-streamer-experimental
    
    # start mjpeg streamer
    $MJPEG_STREAMER_HOME/mjpg_streamer -i "$MJPEG_STREAMER_HOME/input_uvc.so -r SXGA -f 15" -o "$MJPEG_STREAMER_HOME/output_http.so" &
     
    # start the webui
    $OCTOPRINT_HOME/run --daemon start

make it executable (`sudo chmod +x /home/pi/bin/octoprint`) and then add

    sudo -u pi /home/pi/bin/octoprint

to `/etc/rc.local`.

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

After restarting and reloading OctoPrint, this should add a System menu to the top right where you'll find the two
commands. Both are configured to show you a confirmation message before being executed (the `confirm` part) so that
you'll hopefully not shutdown or reboot your Pi accidentally.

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

This will require you to first authenticate with username `your username` and password `your password` to access OctoPrint. [Details regarding the HAProxy-user-authenification](http://cbonte.github.io/haproxy-dconv/configuration-1.4.html#3.4).

Reach your printer by typing its name in address bar of your browser - Avahi/zeroconf/bonjour-based
---------------------------------------------------------------------------------------------------

When you want to reach your printer by typing its name (the hostname of the RasPi running _Octoprint_) instead of its IP into your browsers address bar, then you can use the [Raspberry Pi Avahi setup (See only section "The flexible way: set up avahi / zeroconf")](http://elinux.org/RPi_Advanced_Setup#Setting_up_for_remote_access_.2F_headless_operation). Note: _Avahi_ is called _zeroconf_, _rendezvous_ or _bonjour_, too. 

Installation is simple, on your RasPi just type: 

   `sudo apt-get update && sudo apt-get install avahi-daemon` 

For a network of Linux computers you are done here with the _avahi_-setup. Jump to the paragraph relating the  change of the hostname. When you want to _avahi_-enable __Windows__ computers too, then you have to install [ _bonjour_ ](http://support.apple.com/kb/DL999 ), allow traffic on the _5353 udp-port_ within your firewall and grant internet access to the _mDNSresponder.exe_ on these machines. Have a look [here (search for "Get Bonjour for Windows")](http://elinux.org/RPi_Advanced_Setup#Setting_up_for_remote_access_.2F_headless_operation) for a detailed description of the _Windows_ setup.

Next step is to change the hostname of your RasPi into something more printer specific (e.g. `<yourprinter>`) via editing the files etc/hostname and the etc/hosts on your RasPi. Change the default name into `<yourprinter>` in the hostname-file via

   `sudo nano /etc/hostname`

and do the same (here change the name behind the 127.0.1.1 into `<yourprinter>`) in the hosts-file via

   `sudo nano /etc/hosts`

Now restart your RasPi via

   `sudo reboot`.

You can now reach your RasPi running Octoprint within your network by pointing your browser to

   `<yourprinter>.local` .

Note you can use this too, when you want to ssh into your Raspi:

   `ssh <username>@<yourprinter>.local`.