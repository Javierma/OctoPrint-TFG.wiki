If running OctoPrint in a Raspberry Pi, it is required to set up the system clock so as to use the feature that lets schedule your prints. For that purpose, follow the next steps if running Raspbian (not sure if other distributions have it) in order to configure it:

1. Execute sudo raspi-config,select the option 'Internationalisation options' and press 'Ok'

![Screenshot](http://i.imgur.com/SgQvGqh.png)

2. Select now 'Change Timezone' and press 'Ok'

![Screenshot](http://i.imgur.com/apM0uZm.png)

3. Select your geographic area (i.e. Europe) and press 'Ok'

![Screenshot](http://i.imgur.com/INsOZ5U.png?2)

4. Select the time zone (i.e. Madrid) and press 'Ok'

![Screenshot](http://i.imgur.com/xTOoSfv.png)

5. Select finish. If the configuration is correct, you will see that local time has changed and is the current date and time.

![Screenshot](http://imgur.com/2AkVYQd.png?1)

![Screenshot](http://imgur.com/ZmZFDOf.png)