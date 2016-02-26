# Welcome to the AudioVisualLoopStation wiki!

##Raspberry commands

The external audio card needs to be set at least for the mic. The command to set that is:

    alsamixer 

The audio output is going to be the 3.5mm jack inside the raspberry. In order to set up that configuration, type the command:

    sudo raspi-config

and then search in advanced-audio and select the 3.5mm jack. 

Also, it is required to give all permissions to the app. The command is

    chmod 777 path_to_the_jar

 It is important to download and install VLC as a media player. 

    sudo apt-get install vlc

In this project, pi4j project is implemented, so it is required to install the library in order to identify the events in the gpio of the raspberry pi2. 
    
    curl -s get.pi4j.com | sudo bash

physically, it is important to note that GPIO 02(used for start and finish recordings) for wiring pi(pi4j is based on wiring pi) is in fact the 13 pin in the gpio pinoput of the raspberry and GPIO 03 is in fact the pin 15 of the conventional squeme as it is shown next: 
![Pinout used: GPIO02 and GPIO03](http://pi4j.com/images/j8header-b-plus.png) 