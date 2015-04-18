**OctoPrint on BeagleBone Black Debian 2015-03-01**  
Assumes fresh Debian install and drivers for USB setup on host.  BBB must be connected to network to get correct time at startup.  

**Login as root and change password**  
_passwd_

**Setup BBB to run in performance mode**  
_cd /etc/init.d_  
_nano cpufrequtils_  
Scroll down and change GOVERNOR to performance (_GOVERNOR="performance"_)  
_cd ~_  

**Setup user pi**    
_adduser pi_  
_adduser pi tty_  
_adduser pi sudo_  

**Logout and reconnect as pi**  
_reboot_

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

