If running OctoPrint in a Raspberry Pi, it is required to set up the system clock so as to use the feature that lets schedule your prints. For that purpose, follow the next steps if running Raspbian (not sure if other distributions have it) in order to configure it:

1. Execute sudo raspi-config,select the option 'Internationalisation options' and press 'Ok'
![Screenshot](http://i.imgur.com/CsD3GX5.png)

2. Select now 'Change Timezone' and press 'Ok'
![Screenshot](http://imgur.com/cYUGrnL.png)

3. Select your geographic area (i.e. Europe) and press 'Ok'
![Screenshot](http://imgur.com/fdV7O9V.png)

4. Select the time zone and press 'Ok':
![Screenshot](http://imgur.com/XnlMDBS.png)

5. Execute the command date and make sure that date and time are correct