Since this guide was originally written, traditional SD streaming commands were added to Smoothie, so it is no longer necessary to do this to use the SD card. However, it is much, much faster to transfer using the USB mass storage device functionality of Smoothie, so this suggests two methods.

# Safe Method
The premise of this method is to create a script that auto-mounts, transfers files from the upload folder, and unmounts Smoothie. This assumes you are using the default uploads folder: ~/.octoprint/uploads.

1. Install OctoPrint on your server. The devel branch has been tested and works, presumably the master branch will work as well.
2. Flash Smoothie with a new build of the edge branch--the master branch and older copies of edge will fail.
3. Create a folder for Smoothie to mount at.
```bash
sudo mkdir /media/Smoothie
```
3. Create an upload script. In this example, I created it in the folder ~/Scripts.
```bash
nano ~/Scripts/SmoothieUpload.sh
```
4. Copy and paste the following text into SmoothieUpload.sh. Note that I am assuming the name of the SD card is 'Smoothie'. Either rename your card, or change /dev/disk/by-label/Smoothie to /dev/disk/by-label/\<YOUR_CARD_NAME\>.
```bash
#!/bin/bash
# This will mount Smoothie, copy Octoprint's upload folder to the SD card, and then unmount.

sudo mount -tvfat -onoexec,nodev,noatime,nodiratime,gid=pi,uid=pi,dmask=0002,fmask=0113 /dev/disk/by-label/Smoothie /media/Smoothie

cp /home/pi/.octoprint/uploads/*.g* /media/Smoothie

sudo sync
sudo umount /media/Smoothie
```

Then save file ^X, Y (for yes), and then click enter to save under the name.

5. Make the file executable.
```bash
chmod +x ~/Scripts/SmoothieUpload.sh
```
5. Add the following to your config.yaml file by typing: sudo nano ~/.octoprint/config.yaml
```yaml
system:
  actions:
  - action: copy
    command: /home/pi/Scripts/SmoothieUpload.sh
    confirm: You are about to copy files to SD
    name: Copy to SD
```
6. Restart OctoPrint.
7. To upload files to Smoothie, first use the Upload button. NOTE: DO NOT use the "Upload to SD" button--it won't break anything, but it defeats the purpose of all this work.
8. Once the file or files are uploaded, press System -> Copy to SD.
9. You will be notified when the upload is complete. This usually takes a minute or two for large (>10Mb) files.
10. Refresh SD files, and you're ready to print! I recommend you delete the locally-stored copies of the files so later on you don't continually re-upload them.


If you get an error when you try to save that says "No such file exists", save the SmoothieUpload.sh to home/pi by typing:

nano ~/SmoothieUpload.sh

Then insert the text in #4 as mentioned above ^.

Then execute with chmod +x ~/SmoothieUpload.sh

When you config.yaml file... make the command: /home/pi/SmoothieUpload.sh

# Risky Method
This is the method I originally used, which mounts the SD card automatically and uploads files directly to it by using it as OctoPrint's uploads folder. Slightly faster, and eliminates a button click, but it has two downsides. First, it means your server and your microcontroller both have access to the card at the same time, which could be dangerous (don't edit files while you're printing!), and second, it makes Octoprint a bit sluggish.

1. Install OctoPrint on your server. The devel branch has been tested and works, presumably the master branch will work as well.

2. Flash Smoothie with a new build of the edge branch--the master branch and older copies of edge will fail.

3. Install usbmount on the server.
```bash
sudo apt-get install usbmount
```

4. Open /etc/usbmount/usbmount.conf as superuser.

5. In the MOUNTOPTIONS line, remove sync.
NOTE: this prevents extremely slow writes to the SD card, but can cause data loss if you do not perform a sync before removing or resetting your Smoothieboard.

6. replace the FS_MOUNTOPTIONS with the following line:
```bash
FS_MOUNTOPTIONS="-fstype=vfat,gid=<USER>,uid=<USER>,dmask=0002,fmask=0113"
```
Note that \<USER\> should be replaced with the groupid and userid of the user under whom OctoPrint runs. On a standard installation on Rasbian, \<USER\>=pi for both.

7. Attach your Smoothieboard to the server. Make sure that under /media/usb0 you see a config file, and it is owned and editable by you. If you have multiple USB devices attached, there may be issues if the numbering changes, I do not yet know a way to ensure that Smoothieboard is always usb0 if there are multiple mass storage devices.

8. Either through the Settings pop-up or through editing config.yaml, make sure OctoPrint has SD support enabled and set the Upload folder to /media/usb0.

9. Restart OctoPrint.

10. To upload a file, use the Upload button.
NOTE: DO NOT use the "Upload to SD" button--it won't break anything, but it defeats the purpose of mounting the card.

11. Once the file is uploaded, click on the SD card icon, and click "Refresh SD". If the newly-uploaded file does not appear, wait a few seconds and try again. If it still does not appear, confirm that the upload folder is set correctly. If it is, perform the command "sudo sync" on your server to force a sync.

12. You can now print the file. Each file will appear twice, since the local file system and the SD card are the same thing, so either set the file tab to only show files stored on SD, or be sure to select the copy of the file with "n/a" as the size.