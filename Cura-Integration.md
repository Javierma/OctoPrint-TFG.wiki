----

**Note**: The Cura Integration has changed massively with OctoPrint 1.2.0. It now directly calls CuraEngine instead of the full Cura installation and runs as a plugin. Please see [the documentation of the Cura plugin](https://github.com/foosel/OctoPrint/wiki/Plugin:-Cura) for information on how to setup slicing via Cura if you are running OctoPrint 1.2.0 or later. This page here is only for older versions.

----

1. Install the current master branch of Octoprint on Raspbian using the instructions [here](https://github.com/foosel/OctoPrint/wiki/Setup-on-a-Raspberry-Pi-running-Raspbian)

2. Install Cura on your Raspberry Pi

    ---
    
    **Note:** A binary of CuraEngine precompiled on Raspbian 2015-01-31 is available [here](http://bit.ly/octopi_cura_engine_1412). This should be compatible to current OctoPi releases (0.11.0 and higher).
    
    If you want to use this instead of compiling on your own, do the following instead of steps a) and b):
    
    ```
    cd  
    sudo apt-get install python-wxgtk2.8 python-numpy 
    git clone https://github.com/daid/Cura.git  
    cd Cura
    mkdir CuraEngine
    cd CuraEngine  
    wget -OCuraEngine http://octoprint.org/files/octopi/cura_engine_14.12/cura_engine
    chmod +x CuraEngine
    cd ..  
    { echo '#!/bin/sh'; echo 'PYTHONPATH=. python2 -m Cura.cura "$@"'; } > cura.sh 
    chmod +x cura.sh
    ```
    
    Use at your own risk.
    
    ---

    a. If you use a stable raspbian, you will have to update your gcc/g++ to a version from the testing repositories    because CuraEngine uses -std=c++11.* **THIS IS ESSENTIAL!!** You will need to update it from the jessie repo, not   the wheezy repo. You need gcc 4.8 as a minimum, although gcc 4.7 will also work if you manually remove the link-  time optimization flag (-flto) from the CuraEngine Makefile.

    ```
    sudo nano /etc/apt/sources.list
    ```
    It should look this this:
    
    ```
    deb http://mirrordirector.raspbian.org/raspbian/ wheezy main contrib non-free rpi
    ```
    
    Add another line for jessie so it looks like this: 
    
    ```
    deb http://mirrordirector.raspbian.org/raspbian/ wheezy main contrib non-free rpi
    deb http://mirrordirector.raspbian.org/raspbian/ jessie main contrib non-free rpi
    ```
    Next,

    ```
    sudo nano /etc/apt/preferences
    ```

    This file should be empty. Add the following:

    ```
    Package: *
    Pin: release n=wheezy
    Pin-Priority: 900
    
    Package: *
    Pin: release n=jessie
    Pin-Priority: 300
    
    Package: *
    Pin: release o=Raspbian
    Pin-Priority: -10
    ```

    Next,

    ```
    sudo apt-get update
    sudo apt-get install -t jessie gcc g++
    ```

    Now you can run `make` on CuraEngine.
    
    b. Install Cura and compile CuraEngine:
    
    ```
    cd  
    sudo apt-get install python-wxgtk2.8 python-numpy 
    git clone https://github.com/daid/Cura.git  
    cd Cura  
    git clone https://github.com/Ultimaker/CuraEngine.git  
    cd CuraEngine  
    make
    cp build/* -r ./  
    cd ..  
    { echo '#!/bin/sh'; echo 'PYTHONPATH=. python2 -m Cura.cura "$@"'; } > cura.sh 
    chmod +x cura.sh
    ```
    
3. On another computer with Cura installed, adjust the settings as needed and save them as `CuraConfig.ini` by going to File > Save Profile.  
4. Copy `CuraConfig.ini` to the Raspberry Pi and save it as `/home/pi/Cura/config/CuraConfig.ini`
5. On another computer with Cura, set you machine settings as needed. Then copy the file preferences.ini (located under `~/.cura/[version]/` if using Linux) to `/home/pi/.cura/dev/preferences.ini`
6. Start Octoprint as normal
7. Open the Settings
8. Under "Features" there is now a "Cura" tab
9. You should see two settings that need to change  
    a. the location of Cura  
    b. the Cura configuration file you want to use when printing  
10. Set those to  
    a. `/home/pi/Cura/cura.sh`  
    b. `/home/pi/Cura/config/CuraConfig.ini`  
11.  Fire up Octoprint and upload an STL instead of GCODE and wait. It is still fairly slow compared to a faster machine (700MHz stock) but it will eventually complete. You'll get a popup in OctoPrint when it does.

There's also a YouTube video created by Ross Hendrickson explaining the steps above: http://www.youtube.com/watch?v=wDj19lJqJnY