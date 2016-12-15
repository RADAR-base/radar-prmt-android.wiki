## Downloading Android image
- [Raspberry Pi 3](http://geektillithertz.com/wordpress/index.php/2016/06/26/androidpi3cpugpu-update/)
- [UDOO](http://www.udoo.org/downloads/)

## Installing Android image on Mac OS
### Formatting SD card
We need a SD card formatted with FAT32 file system.
* Open Disk Utility
* Select the device. In my case **Apple SDXC Reader Media**
* Click Erase
* Select **MS-DOS (FAT)** as format and **GUID Partition Map** as scheme
* Click **Erase**

[[/images/diskutility.png|alt=Disk Utility image|align=center]]

### Installation
* Open a terminal and run `df -h`
* Connect the SD card reader with the SD card inside
* Run `df -h` and look for the new device that was not listed before. In my case the device is `/dev/disk2s2`
* Unmount the partition `sudo diskutil unmount <partition>`. In my case `sudo diskutil unmount /dev/disk2s2`
* Infer the device name raw from the partition, removing the final **s1** and adding a **r**. Therefore `/dev/disk2s2` becomes `/dev/rdisk2`
* Write the image to the card `sudo dd bs=1m if=<img-path> of=<raw-name>`. In my case `sudo dd bs=1m if=Desktop/andrpi3-20160626.img of=/dev/rdisk2`. This command does not provide any information until the end.
* When `dd` command terminates, eject the device running `sudo diskutil eject <raw-name>`. In my case `sudo diskutil eject /dev/rdisk2`

[[/images/terminalresult.png|alt=Terminal result|align=center]]

### Setting up the single-board computer
* Connect at least the mouse by USB. If possible connect also a keyboard
* Connect the HDMI cable
* Insert the SD card containing the OS
* Connect the power adaptor
* Android will automatically boot
### Setting up Android
* Go to Settings > Wi-Fi
* Sign in on your Wi-Fi connection
* Go to Settings > Developer options
* Enable **USB debugging**
* Go to About tablet > Status > IP address and note down device's IP
* Connect your laptop to the same network of Pi
* Open a terminal and run `./adb connect <DEVICE-IP>:5555`. You are now ready run and debug your Android application on the board
* Alternatively, on your terminal run `./adb shell ip -f inet addr show wlan0`. This command automatically finds the IP of your device
* For shutting down your device open a terminal and run `./adb shell reboot -p`

## Installing Android image on Windows
See the [video](https://www.youtube.com/watch?v=ddVY6OEpZlU) until 5:10 minute

## Installing Android image on Ubuntu
See the [video](https://www.youtube.com/watch?v=aSgQDhM84Ko)

## Sources
* [Android 6.0.1 iso Pi3](http://geektillithertz.com/wordpress/index.php/2016/06/26/androidpi3cpugpu-update/) 
* [Android 7.0 iso Pi3](http://geektillithertz.com/wordpress/index.php/2016/08/26/android7-raspberry-pi-3/) (does not have a stable Settings screen)
* [Android 6.0.1 iso UDOO](http://www.udoo.org/downloads/) 
* [Android developer repository](https://github.com/peyo-hd)
* [Set up SD card](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)