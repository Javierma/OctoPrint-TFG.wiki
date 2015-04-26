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
_sudo git clone https://github.com/foosel/OctoPrint.git OctoPrint_

**Switch to OctoPrint directory**  
_cd OctoPrint_

**Setup required python packages**  
_sudo pip install -r requirements-bbb.txt_

**Install OctoPrint**  
_sudo python setup.py install_

**Start OctoPrint**  
_./run_

**To see the OctoPrint web interface on the host (via USB)**  
_http://192.168.7.2:5000_

**To see the OctoPrint web interface on the host (via Network)**
_ifconfig_
Lookup IP for BBB eth0

_http://(BBB eth0 IP):5000_

**To setup OctoPrint to automatically start at boot**  
_cd ~_  
_sudo cp OctoPrint/scripts/octoprint.init /etc/init.d/octoprint_  
_sudo chmod +x /etc/init.d/octoprint_  
_sudo cp OctoPrint/scripts/octoprint.default /etc/default/octoprint_  
_sudo update-rc.d octoprint defaults_

**To test**
_sudo service octoprint start_ or _reboot_ 

**Credits**  
Dereck Malloy - setting performance mode on BBB  
Gina Häußge - Basic flow for setting up Raspberry PI and auto start instructions  

