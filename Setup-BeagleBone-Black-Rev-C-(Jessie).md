**OctoPrint on BeagleBone Black Debian Jessie**  

This installs the testing Jessie Debian image from eLinux.org and then walks through setup of OctoPrint on that image.

**Download Jessie image and install**  
`http://elinux.org/Beagleboard:BeagleBoneBlack_Debian#Jessie_Snapshot_lxqt`  
Unpack (with Windows use 7zip)  
Write to SD Card (with Windows use Win32DiskImager)  
Insert SD Card into BBB  
Start BBB with Boot Switch pressed (hold until LEDS flash)  
When Cylon pattern is complete, remove SD Card and restart BBB  

**Login as root and change password**  
`passwd`

**Setup BBB to run in performance mode**  
`cd /etc/init.d`  
`nano cpufrequtils`  
Scroll down and change GOVERNOR to performance (_GOVERNOR="performance"_)  
`cd ~`  

**Setup user pi**    
`adduser pi`  
`adduser pi tty`  
`adduser pi sudo`  

**Logout and reconnect as pi**  
`reboot`

**Get OctoPrint**  
`sudo git clone https://github.com/foosel/OctoPrint.git OctoPrint`

**Switch to OctoPrint directory**  
`cd OctoPrint`

**Setup required python packages**  
`sudo pip install -r requirements-bbb.txt`

**Install OctoPrint**  
`sudo python setup.py install`

**Test OctoPrint install**  
`./run`
In your browser, navigate to `http://beaglebone.local:5000/`
On BBB Ctrl-C to stop OctoPrint server

**To setup OctoPrint to automatically start at boot**  
`cd ~`  
`sudo cp OctoPrint/scripts/octoprint.init /etc/init.d/octoprint`  
`sudo chmod +x /etc/init.d/octoprint`  
`sudo cp OctoPrint/scripts/octoprint.default /etc/default/octoprint`  
`sudo update-rc.d octoprint defaults`

**To test the startup**  
`sudo service octoprint start` or `reboot`   
In your browser, navigate to `http://beaglebone.local:5000/`  

**Credits**  
Dereck Malloy - setting performance mode on BBB  
Gina Häußge - Basic flow for setting up Raspberry PI and auto start instructions  

