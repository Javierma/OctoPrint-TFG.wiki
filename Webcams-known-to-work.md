While OctoPrint doesn't directly support webcams, using a webcam together with [`mjpg-streamer`](http://sourceforge.net/apps/mediawiki/mjpg-streamer/index.php?title=Main_Page) is the recommended procedure to get visual feedback.

If you have a webcam in use with `mjpg-streamer` that is not listed here already, please add it to help people get a grasp of what works.

You might have to play around with mjpg-streamer's [configuration parameters](https://github.com/foosel/OctoPrint/wiki/MJPG-Streamer-configuration) to get a cam to work. If so, please document the options you used here as well.

# Tested and works


| Camera | Command to Start | Testers | Notes |
|--------|------------------|---------|-------|
| IP Camera | | [LocalSpice](https://github.com/LocalSpice) | (adding your external ip address and port into the stream url (e.g http://224.127.1323.151:82/nphMotionJpeg?Resolution=640x480) |
| Creative Live Cam Optia AF | | [daprice](https://github.com/daprice) | Tested on Raspberry Pi; only seems to work at 10-30fps and may not work with certain USB hubs |
| Creative Live! Cam Vista IM (VF0420) | | [imrahil](https://github.com/imrahil) | Tested on BeagleBone Black |
| Creative Live! Cam Sync HD (VF0770) | | [sanchosk](https://github.com/sanchosk) | Tested on Nexx WT3020 running OpenWRT |
| Digitech 720p (Jaycar QC3203) | `./mjpg_streamer -i "./input_uvc.so -y -d /dev/video0 -f 30 -r 640x480" -o "./output_http.so -w ./www"` | [Flirtle](https://github.com/Flirtle) | needed to disable webcamd and autorun script to get working. |
 GEMBIRD (cheap chinese cam id via lsusb) | `./mjpg_streamer -i "./input_uvc.so -f 15 -r 320x200 -y" -o "./output_http.so -w ./www"` | [Carsten3P](http://github.com/Carsten3P) | change /scripts/webcamdaemon to `camera_usb_options="-r 640x480 -f 15"` and `LD_LIBRARY_PATH=. ./mjpg_streamer -o "output_http.so -w ./www" -i "$input -y"`|
|
 GEMBIRD (cheap chinese cam id via lsusb) |  camera_usb_options="-f 15 -r 320x200 -y" | [Paco](http://github.com/JupaCreations) | 19-2-2016 do not change any other setting except for /boot/octopi.txt|
|
 GEMBIRD (cheap chinese cam id via lsusb) |camera_usb_options="-y -r 640x480 -f 15"| [gzcwnk]| 13-may-2016 do not change any other setting except for /boot/octopi.txt|
| Hercules Twist webcam | | nwalkner | Tested on Raspberry Pi standard settings |
| Kodak S101 Webcam (Jeilin Technology Corp)| "./mjpg_streamer -i "./input_uvc.so -d /dev/video0 -y f 15 -r 320x240" -o "./output_http.so -n -w /usr/local/www"."|[morriscode](https://github.com/morriscode)| Tested on Raspberry Pi|
| Logitech Quickcam E3500 | "-r 320x240 -f 35" | [foosel](https://github.com/foosel) | Tested on Raspberry Pi |
| Logitech Quickcam for Notebooks Pro (model V-UAR38) | | OneEyeLeft | Tested on Raspberry Pi |
| Logitech Quickcam Pro 9000 on a Raspberry Pi | | [voxSchurman](http://github.com/voxSchurman) & [jbarberillo](http://github.com/jbarberillo) | default settings 640x480 pretty good.  First Video: http://youtu.be/32B-ezaCKe8 |
| Logitech QuickCam Ultra Vision SE | | [fractalclockwork] (https://github.com/fractalclockwork) | Tested on Raspberry Pi |
| Logitech Webcam C110 on a Raspberry Pi | `./mjpg_streamer -i "./input_uvc.so **-q 75**" -o "./output_http.so"` | [rocket59](https://github.com/rocket59) | Using same start option as for the Playstation Eye: , thanks to [gluetolf] |
| Logitech Webcam C160 | | [AndrewBCN] (https://github.com/AndrewBCN) | Tested on Raspberry Pi |
| Logitech Webcam C170 | | [Joske447] (https://github.com/Joske447) | Tested on Raspberry Pi | Add to /boot/octopi.txt: `camera_usb_options="-r 1024x760 -f 30"` |
| Logitech Webcam C210 | | [Wabba2] (https://github.com/Wabba2) |
| Logitech Webcam C270 | | [stoneburner](https://github.com/stoneburner) & [foosel](https://github.com/foosel) | Tested on Raspberry Pi
| Logitech Webcam C310 | | [benhowes](https://github.com/benhowes), confirmed by [ryanturner](http://github.com/ryanturner), and [quixotic120](https://github.com/quixotic120) | Tested on Raspberry Pi. Also works on raspberry pi zero with default octopi settings (~15% cpu with no print but camera on and octoprint running) as well as 1280x720 25fps (~35% cpu same scenario, ~50% if you bump it to 30fps)
| Logitech Webcam C500 | ` ./mjpg_streamer -b -i "/usr/lib/input_uvc.so -d /dev/video0 -y -r 320x240 -f 30" -o "/usr/lib/output_http.so -p 8080 -w /tmp"` | [mattgolt](https://github.com/mattgolt) | Tested on Raspberry Pi |
| Logitech Webcam C525 | | [R1p2u] (https://github.com/R1p2u) | Tested on Raspberry Pi | 
| Logitech Webcam C615 | ` ./mjpg_streamer -b -i "/usr/lib/input_uvc.so -d /dev/video0 -y -r 320x240 -f 30" -o "/usr/lib/output_http.so -p 8080 -w /tmp"` | [gmit2](https://github.com/gmit2) | Tested on Raspberry Pi |
| Logitech 1080p Webcam Pro C910 | | [alexncus] (https://github.com/alexncus) | Tested on Raspberry Pi |
| Logitech 720p Webcam C209 on a Raspberry Pi | | [eovnu87435ds] (https://github.com/eovnu87435ds) | Tested on Raspberry Pi; works, but the camera cannot be focused. Focus stuck at ~ 300mm |
| Logitech Webcam C920 | | [ryanturner](http://github.com/ryanturner) | Tested on Raspberry Pi |
| Microsoft Lifecam Cinema | | [foosel](https://github.com/foosel) | sometimes doesn't startup nicely on Linux/Raspbian, switched to a Logitech C270 |
| Microsoft LifeCam Cinema | `./mjpg_streamer -i "input_uvc.so -d /dev/video0 -r 1280x720 -f 20" -o "output_http.so -p 8080"` | [chron0](https://github.com/chron0) | Tested on CubieBoard2 1280x720 @ 10-15fps |
| Microsoft Lifecam HD-3000 | `./mjpg_streamer -i "./input_uvc.so -d /dev/video0 -r 1280x720 -f 20" -o "./output_http.so -p 8080"` | Wade Hovind | (Wade, please post your parameters, [byteborg](https://github.com/byteborg) can't get it to work)  tested by [neurohide] and restart the Rpi.
| Microsoft Lifecam Show | `./mjpeg_streamer -i "input_uvc.so -r 800x600 -f 40" -o "output_http.so -p 8080"` | [gregington](http://github.com/gregington) |Tested on Raspberry Pi 3 |
| Microsoft Lifecam VX-2000 ||[jianC](https://github.com/jianC)| Need to add device to additional_brokenfps_usb_devices=("046d:082b" "045e:0761") in /boot/octopi.txt  |
| Microsoft Lifecam VX-3000 | `"$MJPEG_STREAMER_HOME/input_uvc.so -r VGA -f 10" -o "$MJPEG_STREAMER_HOME/output_http.so" &` | [cjmarzano](https://github.com/cjmarzano) | | @cjmarzano, please share your settings. VX-3000 does not work by default for me. [I-AM-EXFOLIATING] (https://github.com/I-AM-EXFOLIATING) (use  to start) |
| Microsoft Lifecam VX-5000 ||| Tested on RasPi2 - Needed to remove -f parameter to get it working. |
| Mobius ActionCam 0603:1002| | [gweber] (https://github.com/gweber) | Just add the USB ID in /boot/octopi.txt additional_brokenfps_usb_devices=("046d:082b" "0603:1002"), and remove -f in camera_usb_options="-r 640x480 " |
| Philips SPC300NC on Ubuntu 13.10 | `mjpg_streamer -i "/usr/local/lib/input_uvc.so -d /dev/video0 -r 352x288" -o "/usr/local/lib/output_http.so -w ./www"` | [superzerg](https://github.com/gluetolf) |
| PlayStation Eye | `./mjpg_streamer -i "./input_uvc.so **-q 75**" -o "./output_http.so"` | [gluetolf](https://github.com/gluetolf) | Tested on Raspberry Pi; See talk below | 
| Rocketfish 720p HD | | [jwygralak67](https://github.com/jwygralak67) | Tested on Raspberry Pi with Occidentalis (only tested at 640x480 resolution, so far) |
| Gigaware - 25-496 (1.3MP) |  `./mjpg_streamer -i "./input_uvc.so -y -r 640x480 -f 10" -o "./output_http.so -w www"` | [engunneer](https://github.com/engunneer) |
| Hama PC-Webcam "AC-150" on Raspberry Pi | `./mjpg_streamer -o output_http.so -w ./www -i input_uvc.so -y -r 640x480 -f 10` | [StefanBurger](https://github.com/StefanBurger) |
| eBbay Generic Endoscope type (1908:2311) | `./mjpg_streamer -r 640x480 -y -n` | [(Johnny Lindén)  |
| Sweex WC066 | | [Stefan73] (https://github.com/Stefan73) | Tested on Octopi (octopi.txt: camera_usb_options="-r 800x600 -f 15") |
| Trust Spotlight | | | Tested on Octopi (octopi.txt: camera_usb_options="-r 640x480 -f 1 -y") |
| Trust Trino 720P | | [LangBalthazar] (https://github.com/LangBalthazar) | Tested on OctoPi; standard settings/no change) |
| Xbox360 Vision Camera | | | Tested on OctoPi; (Standard settings/no changes needed) |
| Raspberry Pi Camera | | | Tested on OctoPi |
| LG AN-VC500 (043e:3012) | | [tapiau] (https://github.com/tapiau) | OctoPi, standard settings
| SuperEyes Handheld Microscope Model:B005 | octopi.txt: camera_usb_options="-r 640x480 -y" | [mirage335] (https://github.com/mirage335) | Adjustable zoom/focus, can be used as basic webcam (long distance/focus) or <3um resolution precise microscope for X/Y positioning (short distance/focus). |


## Unbranded Webcams
* Inexpensive (can be found for <$5) Made in China webcam (USB device 1e4e:0110 Cubeternet), marked "zoom f=3.85mm Megapixel" around the lens, use same parameters as Hama PC-Webcam above to start.
  * Try omitting the framerate parameter `-f ...` if USB device 1e4e:0110 doesn't seem to work with these settings - [tkoester](https://github.com/tkoester)

* Inexpensive webcam with a clamp and 6 LED lights around the lens (recognized as Z-Star Microelectronics Corp. ZC0301 Webcam by `lsusb`), works. Simply add the line `camera_usb_options="-r 640x480 -f 30"` to `/boot/octopi.txt`

*![Gsou Webcam](http://www.dhresource.com/albu_201686569_00-1.0x0/gsou-t21-pc-webcam-built-in-microphone-pc.jpg)
Similar to the inexpensive webcam above.  Recognizes as 0ac8:3420 Z-Star Microelectronics Corp. Venus USB2.0 Camera
Had to add the '"camera_usb_options="-r 640x480 -f 30 -y"' to the config file here: /boot/octopi.txt

* GEMBIRD $6USD camera, http://www.aliexpress.com/item/Newest-12MP-Pixels-3-LED-HD-USB-Webcam-Camera-Web-Cam-Digital-Video-Webcamera-with-Microphone/32615701842.html (gzcwnk 13th May 2016)
* The Raspberry Pi Camera 

## Playstation Eye
* NOTE: (Added by OCybress)for the PlayStation Eye you may need to run a few commands to get it running.
`sudo -s`
`rpi-update`
`reboot`
* NOTE:  (Added by triestelaporte) - For PS3 Playstation Eye I used camera_usb_options="-y -q 75 -f 1", nothing else seemed to work.  The -y made the big difference.

* NOTE: (Added by gzcwnk 13th May 2016) Confirm settings camera_usb_options="-y -q 75 -f 1" with PS/3 eye and Pi 3.  Octoprint Version 1.2.11 (master branch) 

# Troubleshooting
* Use input_testpicture if you can't get the streamer to run with your webcam. If you are able to get two alternating jpg frames with the following arguments then the output is working correctly and your input_uvc settings may be incorrect.
` ./mjpg_streamer -i "./input_testpicture.so -r 640x480" -o "./output_http.so -p 8080"`

(Added frankv: input_testpicture.so doesn't exist for me. And it seems that http output now also requires a -w=./www parameter. Try this instead:
`./mjpg_streamer -i "./input_file.so -f plugins/input_testpicture/pictures/ -e" -o "./output_http.so -w ./www -p 8080"`)