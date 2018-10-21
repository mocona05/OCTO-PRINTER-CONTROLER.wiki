
**TOUCH GHI SETTING**

OCTO PRINTER IMAGE DOWN LOAD
https://octoprint.org/download/

OCTO PRINTER IMAGE to SD MEMORY WRITE

https://www.raspberrypi.org/forums/viewtopic.php?t=131489
https://www.raspberrypi.org/forums/viewtopic.php?p=890408#p890408

**RASPBERRY PI FIRMWARE UPDATE**

`sudo rpi-update`

**RASPBERRY PI UPDATE**

`sudo apt-get update`<br>
`sudo apt-get upgrade`<br>

**RASPBERRY PI XWINDOWS INSTALL**

`sudo apt-get install --no-install-recommends xserver-xorg`<br>
`sudo apt-get install --no-install-recommends xinit`<br>
`sudo apt-get install raspberrypi-ui-mods`<br>

**xwindos auto login & Pi camera setting**

`sudo raspi-config`<br>
3.Boot-option -> B1 Desktop /CLI -> B4 Desktop Autologin

![rpi-set01](https://user-images.githubusercontent.com/11598835/46899945-6f921280-ced5-11e8-8733-9a8a2dda06f3.png)

Pi CAMERA SETUP (Raspberry pi camera used)
5. Interfacing Optin -> Pi Camera -> Yes
![rpi-set02](https://user-images.githubusercontent.com/11598835/47189405-57a80c00-d377-11e8-9879-542c8fbfb29b.png)

7.Advanced Options -> A1 Expand Filesystem
![rpi-set03](https://user-images.githubusercontent.com/11598835/47197200-98b41680-d39f-11e8-8927-1acf6e96e2c9.png)


**TFT DRIVER INSTALL**

https://www.waveshare.com/wiki/3.5inch_RPi_LCD_(A)#Method_1._Driver_installation


`wget https://www.waveshare.com/w/upload/1/1e/LCD-show-180817.tar.gz`<br>

![consol1](https://user-images.githubusercontent.com/11598835/47189407-5971cf80-d377-11e8-8412-d9e97af0ed27.png)

**DRIVER extractor**

`tar xvf LCD-show-180817.tar.gz`<br>
`cd LCD-show/`<br>
`chmod 777 LCD35-show`<br>
`./LCD35-show`<br>


**HDMI & TOUCH DRIVER INSTALL**

https://www.raspberrypi.org/forums/viewtopic.php?t=175616

`sudo apt-get install xinput-calibrator`<br>



**CHROMIUM INSTALL**

`sudo apt-get install unclutter`<br>
`sudo apt-get install xdotool`<br>

https://raspberrypi.stackexchange.com/questions/374/how-do-i-install-google-chrome


`sudo apt-get install chromium-browser`<br>

**CHROMIUM AUTO START SETTING**

https://www.raspberrypi.org/forums/viewtopic.php?t=163316

`sudo nano ~/.config/lxsession/LXDE-pi/autostart`<br>
`sudo -u pi chromium-browser --kiosk --incognito http://127.0.0.1 &`<br>

![consol2](https://user-images.githubusercontent.com/11598835/47189410-5bd42980-d377-11e8-8e6b-21ce026a0bf3.png)


`sudo reboot`


connect at http://<your Raspberry pi's IP>

**PSU Control Plug In Setup**

![gui01](https://user-images.githubusercontent.com/11598835/47196493-c26b3e80-d39b-11e8-9354-e4c18304e3d4.png)

**LED Strip Control Plug in Setup**

![gui02](https://user-images.githubusercontent.com/11598835/47196492-c1d2a800-d39b-11e8-8d63-ec137b7fc0e1.png)

**TouchUI Plug in Setup**

![gui03](https://user-images.githubusercontent.com/11598835/47196491-c1d2a800-d39b-11e8-8739-58778fd0eef6.png)

![touchui](https://user-images.githubusercontent.com/11598835/47273632-bddc9b00-d5d2-11e8-8b71-1f2ad75d68a6.png)
