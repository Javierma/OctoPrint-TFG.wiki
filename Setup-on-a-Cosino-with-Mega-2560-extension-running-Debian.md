**Important:** This guide expects you to have a basic grasp of the Linux command line. In order to follow it you'll need to know:

* how to issue commands on the shell,
* how to edit a text file from the command line,
* what the difference is between your user account (e.g. `cosino`) and the superuser account `root` and
* how to use the Internet to help you if you run into problems.

Ideally you'll also know:

* how to SSH into your cosino or
* how to get access to the serial console by using `minicom` (or similar programs) and
* how to use Git.

This is **not** a "Linux for Beginners guide", those can be found for example [here](http://www.cosino.io/learning) and [here](http://linuxcommand.org/learning_the_shell.php). For some Git basics please take a look [here](http://rogerdudler.github.io/git-guide/).

***

I currently run OctoPrint on a [Cosino board with Mega 2560 extension](http://www.cosino.io/product/cosino-mega-2560-developer-kit) running Debian (see [here](http://www.cosino.io/booting-debian-from-a-microsd-352) if you still haven't it).

I use a maximum baudrate of 115200 baud in my printer firmware (maybe you can use 250000 baud too, but **this featured is not tested yet!** So you are warned).

***

# Basic setup

First of all you should add an normal user (default Cosino distributions just have the `root` user) and add it into `dialout` group and `tty` so that the user can access the serial ports:

    adduser cosino
    usermod -a -G tty cosino
    usermod -a -G dialout cosino

then install `sudo` program and add user `cosino` into _sudoers_:

    aptitude install sudo
    echo 'cosino ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers

Now logout and then login again as user `cosino`.

For the basic package you'll need Python 2.7 (should be installed by default), pip and a couple of dependencies listed in `requirements.txt`:

    sudo aptitude install python-pip python-dev git
    git clone https://github.com/foosel/OctoPrint.git
    cd OctoPrint
    sudo pip install -r requirements.txt

Now, before running OctoPrint server you should build a fake `/dev/ttyUSB0` device since the Mega 2560 CPU is connected with Cosino through a normal serial line:

    sudo ln -s /dev/ttyS3 /dev/ttyUSB0

Now you should be able to start the OctoPrint server:

    cosino@cosino:~$ ./run
    * Running on http://0.0.0.0:5000/

Of course, on the OctoPrint web page you should select serial port `/dev/ttyUSB0` in order to get access to the Mega 2560 CPU.

***

Note: after power up the Mega 2560 CPU is kept in reset by Cosino's CPU so you may experience that Mega 2560 will not respond to Octoprint. In this case my should add a reset before launching Octoprint by using command:

    mega2560.sh reset

***

## Updating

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

# Setting up the Mega 2560

if you are using the [Cosino's preformatted micro SD card](http://www.cosino.io/product/preconfigured-microsd) you can skip this part, otherwise you need to install the `avrdude` program and `mega2560.sh` script into your running distribution. See this [page](http://www.cosino.io/cosino-mega-2560-644#Accessing_to_Mega_25608242s_CPU) at section  _Accessing to Mega 2560's CPU_.

By running command:

    ./mega2560.sh prog firmware.hex

you can upload code `firmware.hex` into Mega 2560 CPU, then by using the command:

    ./mega2560.sh reset

you can hard reset it.

**Note:** during system boot the Mega 2560 CPU is kept in reset state by Cosino's CPU, so you can reset it by issuing `./mega2560.sh reset` as first command.