
OctoPrint on BeagleBone Black Debian 2015-03-01
Assumes fresh Debian install and drivers for USB setup on host.  BBB must be connected to network to get correct time at startup.  

Login as root and change password
passwd

Setup BBB to run in performance mode
cd /etc/init.d
nano cpufrequtils
Change GOVERNOR to performance (GOVERNOR="performance")

Setup user octo 
adduser octo
adduser octo tty
adduser octo sudo

Logout and reconnect as octo
reboot

Get OctoPrint
sudo git clone https://github.com/fooselOctoPrint.git

Switch to OctoPrint directory
cd OctoPrint

Setup required python packages
sudo pip install -r requirements-bbb.txt

Install OctoPrint
sudo python setup.py install

Start OctoPrint
./run

To see the OctoPrint web interface on the host (via USB)
http://192.168.7.2:5000

To see the OctoPrint web interface on the host (via Network)
ifconfig
Lookup IP for BBB eth0

http://(BBB eth0 IP):5000


