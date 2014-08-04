1. Install the current master branch of Octoprint on Raspbian using the instructions [here](https://github.com/foosel/OctoPrint/wiki/Setup-on-a-Raspberry-Pi-running-Raspbian)
2. Install Cura on your Raspberry Pi

*Hint: If you use a stable raspbian, you will have to update your gcc/g++ to a version from the testing repositories because CuraEngine uses -std=c++11.* **THIS IS ESSENTIAL!!** You will need to update it from the jessie repo, not the wheezy repo. You need gcc 4.8 as a minimum, although gcc 4.7 will also work if you manually remove the link-time optimization flag (-flto) from the CuraEngine Makefile.

3. Updating gcc/g++
```
sudo nano /etc/apt/sources.list
```
There should only be one line. "deb http://mirrordirector.raspbian.org/raspian/ wheezy main contrib non-free rpi", without quotes. Change wheezy to jessie. save and exit
```
sudo apt-get update
sudo apt-get install -y gcc g++
```
Change back to wheezy after the install. Now you can run make on CuraEngine.

```
cd  
sudo apt-get install python-wxgtk2.8  
git clone https://github.com/daid/Cura.git  
cd Cura  
git clone https://github.com/Ultimaker/CuraEngine.git  
cd CuraEngine  
make
cp build/* -r ./  
cd ..  
{ echo '#!/bin/sh'; echo 'PYTHONPATH=. python2 -m Cura.cura $@'; } >> cura.sh 
chmod +x cura.sh
```
3. On another computer with Cura installed, adjust the settings as needed and save them as CuraConfig.ini by going to File > Save Profile.  
4. Copy CuraConfig.ini to the Raspberry Pi and save it as /home/Pi/Cura/config/CuraConfig.ini
5. On another computer with Cura, set you machine settings as needed. Then copy the file preferences.ini (located under ~/.cura/[version]/ if using Linux) to /home/pi/.cura/dev/preferences.ini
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