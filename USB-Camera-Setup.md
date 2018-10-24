**USB CAM Install(Option)**<br>
reference materials<br>
https://cafe.naver.com/makerfac/43657

https://github.com/jacksonliam/mjpg-streamer/<br>
`sudo apt-get install subversion libjpeg8-dev libav-tools libv4l-dev cmake`<br>
`git clone https://github.com/jacksonliam/mjpg-streamer.git`<br>
`cd mjpg-streamer/mjpg-streamer-experimental`<br>
`export LD_LIBRARY_PATH=.`<br>
`sudo make`<br>

Connecting camera repeat command.

`ls /dev/video*`<br> 
(If you see the / dev / video0, then everything should be fine, go ahead)

ttps://github.com/foosel/OctoPrint/wiki/MJPG-Streamer-configuration

`sudo ./mjpg_streamer –i "./input_uvc.so –f 2 -y" -o "./output_http.so"`

check at http://<your Raspberry pi's IP>:8080/?action=stream

![cam1](https://user-images.githubusercontent.com/11598835/47196489-c1d2a800-d39b-11e8-94b1-75423855fa21.png)

`sudo usermod -a -G video pi`<br>
(to allow user access to a device video, it is necessary to add it to the appropriate group)

`sudo make install`<br>
`cd ~`<br>
`sudo nano webcam-streamer`<br>

`#!/bin/bash`<br>
`Daemon=mjpg_streamer`<br>
`DaemonBase=/usr/local`<br>
`DaemonArgs="-i \"input_uvc.so –f 2 -y\" -o \"output_http.so\""`<br>
`case "" in`<br>
`start)`<br>
`eval LD_LIBRARY_PATH=${DaemonBase}/lib ${DaemonBase}/bin/${Daemon} ${DaemonArgs} >/dev/null 2>&1 &`<br>
`echo ": started"`<br>
`;;`<br>
`stop)`<br>
`pkill -x ${Daemon}`<br>
`echo ": stopped"`<br>
`;;`<br>
`*)`<br>
`echo "Usage:  {start|stop}" >&2`<br>
`;;`<br>
`Esac`<br>

![cam02](https://user-images.githubusercontent.com/11598835/47197110-0b70c200-d39f-11e8-9a6b-62b13bd3cda5.png)


`sudo chmod +x webcam-streamer`<br>
`sudo mv webcam-streamer /usr/local/bin/`<br>
`sudo nano ~/.octoprint/config.yaml`<br>

`system:`<br>
  `actions:`<br>
  `- action: streamon`<br>
    `command: sudo /usr/local/bin/webcam-streamer start`<br>
    `confirm: false`<br>
    `name: Start video stream`<br>
  `- action: streamoff`<br>
    `command: sudo /usr/local/bin/webcam-streamer stop`<br>
    `confirm: false`<br>
    `name: Stop video stream`<br>

    
![cam03](https://user-images.githubusercontent.com/11598835/47196496-c303d500-d39b-11e8-927a-436d0f93e258.png)

![cam04](https://user-images.githubusercontent.com/11598835/47196495-c26b3e80-d39b-11e8-9491-22dc55dee9ee.png)


**Auto start cam**

`sudo nano /etc/rc.local`<br>

`usr/local/bin/webcam-streamer start`<br>
(Just make sure to put it above the line that reads exit 0).

![cam05](https://user-images.githubusercontent.com/11598835/47196494-c26b3e80-d39b-11e8-9b17-26c75b5c6d32.png)
