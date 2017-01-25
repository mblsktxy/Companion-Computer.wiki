## 2017-01-04 
### Flash Ubuntu 16.04 to emmc module of ODROID-XU4:

step by step instructions:
http://odroid.com/dokuwiki/doku.php?id=en:odroid_flashing_tools

image downloaded from here:
http://odroid.com/dokuwiki/doku.php?id=en:xu3_release_linux_ubuntu

MD5SUM:
https://help.ubuntu.com/community/HowToMD5SUM

df(disk filesystem) and dd(http://unix.stackexchange.com/questions/170768/what-does-dd-stand-for):
https://www.raspberrypi.org/documentation/installation/installing-images/linux.md

ODROID-XU4 startup:
username: odroid; password: odroid

![](https://github.com/mblsktxy/Companion-Computer/blob/master/Images/Odroid_XU4_Ubuntu.JPG)

## 2017-1-14
### Several Problems with the current Odroid:
Emmc module does not work consistantly. When plugging in power, most of the times, red light is on, while blue light is not on, which indicates that the OS does not boot up. Flashing Ubuntu 16.04 again does not solve this problem. Also, flashing Ubuntu 14.04 to the same EMMC, and using it on Odroid U3 in our lab does not help. So the EMMC module probably broke down.

The VGA to HDMI connecter heats up pretty quickly. And the old monitors in our lab does not have HDMI port.

I ended up buying a new EMMC and a monitor for Odroid.  

## 2017-1-24
The new EMMC and several Odroid accessories finally came in. Tested the new EMMC, works pretty well.

![](https://github.com/mblsktxy/Companion-Computer/blob/master/Images/Odroid_VU7_Monitor.JPG)

### Objective 1: SSH into Odroid

### Objective 2: Web Browsing using Ethernet
UMich media access control address (MAC address) registration:
http://caen.engin.umich.edu/network/connect-to-the-wired-network#find


