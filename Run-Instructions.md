## Instructions to run Project

# Setting up ADB tools
* Download ADB tools in your system.
* For wireless operartion make sure that your PC and Android device are in the same network.
* Go to Settings->About device->Status->IP address and note the IP address.
* Open command prompt in the same folder and enter the following commands.<br>adb devices<br>adb connect 192.168.64.101<br>Replace the IP address with yours.
* Make a folder in your sdcard as screenshots are stored in that folder. Give the path of that folder in the startGamePlay.m file. Change the line below according to your destination folder.<br><br>system('adb shell screencap -p /sdcard/oneTouchImages/img.png');

# However there is one catch :(
Our image processing code considers the image size as 1200x1920 pixels. You have to tinker around with the values in OneTouchDraw.m to make it work according to resolution of your android device.

# The Cool part
If u have done all the above mentioned things correctly then you are ready to run the game.
* Open any stage(upto 60) in One touch Draw season 1.
* Make sure that PC and android device are connected.
* Make sure that folder in which screenshots are stored is empty.
* Run startGamePlay.m


###And see the magic!!