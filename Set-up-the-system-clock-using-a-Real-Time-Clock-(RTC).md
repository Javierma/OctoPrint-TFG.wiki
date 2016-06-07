For the cases when an Internet connection is not available, it is possible to set up a Real Time Clock so as to still have a reliable system clock. For that purpose, you can follow this guide partially based on the tutorial found at [The Pi Hut](https://thepihut.com/blogs/raspberry-pi-tutorials/17209332-adding-a-real-time-clock-to-your-raspberry-pi). <b>Note: the steps will work for a Raspberry Pi 2 with Raspbian Jessie installed</b>

1. Firstly, enable i2c following these steps:

 a. Execute the command ‘sudo raspi-config’. In the menu, select the option 9 ‘Advanced Options’:

![Screenshot](http://i.imgur.com/5wC9315.png?1)

 b. In the options menu, select the option ‘A7 I2C’:

![Screenshot](http://imgur.com/nITh8ww.png?1)

 c. When asked about enabling the I2C interface, select the option ‘Yes’:

![Screenshot](http://imgur.com/7Vb7uAy.png?1)

 d. A message to indicate that I2C will be enabled after rebooting will be shown. To continue with the process, press ‘Ok’:

![Screenshot](http://imgur.com/pTe1H57.png?1)

 e. Next, an option about loading the I2C kernel module by default will appear. As it was necessary to make use of the RTC, select the option ‘Yes’.

![Screenshot](http://imgur.com/3FAWqc2.png?1)

 f. A message will be shown, confirming that the kernel module will be loaded by default from that moment.

![Screenshot](http://imgur.com/N9Zgr8p.png?1)

 g. For the last thing, a reboot is required in order to apply changes. To finish, first select 'Finish' in the configuration menu and then select ‘Yes’ when asked for reboot.

![Screenshot](http://imgur.com/2AkVYQd.png?1)

![Screenshot](http://imgur.com/yccODHd.png)

2. With the reboot completed, the Raspberry Pi must be shut down, connecting the wires before booting again:

 a. GND – GND

 b. VCC – 5V

 c. SDA – SDA

 d. SCL – SCL

![Screenshot](http://i.imgur.com/utroxvv.png)

3. To verify that the device is detected, execute the command ls /dev/i2c*. If no other device is connected, it must appear as /dev/i2c-1:

```
 ls /dev/i2c*
```
![Screenshot](http://i.imgur.com/zFQdzZ4.png?1)

4. Next, execute the command ‘sudo modprobe rtc-ds1307’ (the parameter included will vary depending on the model).

```
 sudo modprobe rtc-ds1307
```

5. To continue with the configuration, edit the file modules stored in etc folder using the command 'sudo nano /etc/modules'. With the editor opened, append the line ‘add rtc-ds1307’ to the file before saving changes.

```
 sudo nano /etc/modules
```

![Screenshot](http://i.imgur.com/rLDQQsS.png?1)

6. With the file saved, edit the file rc.local file by executing the command ‘sudo nano /etc/rc.local’, adding the three lines avobe ‘exit 0’ that adds the i2c device and gets the hardware date during the boot process. If the RTC used is not the same as in the example, it is possible for the device address (0x68 in this case) to be different.

```
 sudo nano /etc/rc.local
```

![Screenshot](http://i.imgur.com/YcqKNCK.png?1)