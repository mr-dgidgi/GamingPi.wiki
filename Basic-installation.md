* Create a basic PiOS buster micro sd card with user named pi
* Connect on your raspberryPi an screen, keyboard, mouse and an ethernet port (or set wifi during the fist boot but steamlink will be better with wired network.
* After the first boot and the basic install reboot the pi
* launch lxterminal and enter the command ``raspi-config`` 
  * navigate to ``Performance Options > GPU Memory`` and set it to 256
  * If you want to enable 4k 60Hz navigate to ``Advanced Options > Pi 4 Video Output > enable 4Kp60 HDMI``
* reboot the RasPi
* Open again lxterminal an enter the following commands :
 ```
 cd /home/pi
 git clone https://github.com/mr-dgidgi/GamingPi.git
 cd GamingPi
 bash installer.sh
 ```
 * The installer will ask you few times to tip ``yes`` or press ``enter``
 * Once Steam Link installation is done it will automatically open, you can close it to continue the installation
 * When the RetroPie installation will start the installation menu will ope. You can choose basic install
 * Once the installation is done, reboot the RaspberryPi
   * The launcher will open after few seconds