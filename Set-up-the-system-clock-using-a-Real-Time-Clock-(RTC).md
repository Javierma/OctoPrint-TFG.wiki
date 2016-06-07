For the cases when an Internet connection is not available, it is possible to set up a Real Time Clock so as to still have a reliable system clock. For that purpose, you can follow this guide partially based on the tutorial found at [The Pi Hut](https://thepihut.com/blogs/raspberry-pi-tutorials/17209332-adding-a-real-time-clock-to-your-raspberry-pi)

1) Firstly, i2c was enabled following these steps:

a. Command ‘sudo raspi-config’ was executed. In the menu, the option 9 ‘Advanced Options’ was selected:

Figure 22: Main menu of Raspberry Pi settings

b. In the options menu, option ‘A7 I2C’ was selected:

Figure 23: Advanced options menu

c. When asked about enabling the I2C interface, the ‘Yes’ option was selected:

Figure 24: Habilitation of I2C interface

d. A message to indicate that I2C will be enabled after rebooting was shown. To continue with the process, ‘Ok’ was pressed:

Figure 25: Confirmation message for I2C habilitation

e. Next, an option about loading the I2C kernel module by default appeared. As it was necessary to make use of the RTC, the ‘Yes’ option was selected.

Figure 26: I2C kernel modules load confirmation menu

f. A message was shown, confirming that the kernel module would be loaded by default from that moment.

Figure 27: I2C kernel modules load confirmation

g. For the last thing, a reboot was required in order to apply changes. To finish, the ‘Yes’ option was selected.

Figure 28: Reboot menu

2) With the reboot completed, the Raspberry Pi was shut down and wires were connected as in the following image before booting again:

a. –GND – GND

b. VCC – 5V

c. SDA – SDA

d. SCL – SCL

Figure 29: RTC connection with a Raspberry Pi

3) To verify that the device is detected. the command ls /dev/i2c* was executed, confirming the detection:

Figure 30: I2C detection

4) Next, the command ‘sudo modprobe rtc-ds1307’ was executed (the parameter included will vary depending on the model).

Figure 31: Modprobe command

5) To continue with the configuration, the file modules stored in etc folder was edited using the command sudo nano /etc/modules. With the editor opened, the line ‘add rtc-ds1307’ was appended to the file before saving changes.

Figure 32: Addition of the RTC module to modules file

6) With the file saved, rc.local file was edited by executing the command ‘sudo nano /etc/rc.local’, adding the lines indicated above the last line (the one containing ‘exit 0’) that adds the i2c device and gets the hardware date during the boot process. If the RTC used is not the same as in the example, it is possible for the device address (0x68 in this case) to be different.

Figure 33: Addition of the RTC modulein rc.local file