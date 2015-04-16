**OctoPrint on BeagleBone Black Debian 2015-03-01**  
Assumes fresh Debian install and drivers for USB setup on host.  BBB must be connected to network to get correct time at startup.  

**Login as root and change password**  
_passwd_

**Setup BBB to run in performance mode**  
_cd /etc/init.d_
_nano cpufrequtils_
Change GOVERNOR to performance (_GOVERNOR="performance"_)

**Setup user octo** (use pi if you want to autostart without editing defaults later)    
_adduser octo_  
_adduser octo tty_  
_adduser octo sudo_  

**Logout and reconnect as octo**  
_reboot_

**Get OctoPrint**  
_sudo git clone https://github.com/fooselOctoPrint.git_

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

Note: If you later use the instructions to auto start OctoPrint you will need edit the octoprint file in defaults to change the user to octo or create a user pi (same as steps for octo above)