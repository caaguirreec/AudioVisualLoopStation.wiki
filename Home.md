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

In this project, wiring pi project is implemented, so it is required to install the library in order to identify the events in the gpio of the raspberry pi2. 
    
    git clone git://git.drogon.net/wiringPi
    cd wiringPi
    ./build

physically, it is important to note that GPIO 02 for wiring pi is in fact the 13 pin in the gpio pinoput of the raspberry as is shown next: 
![Look at the pin 13 GPIO27 (in wiring pi is equivalent to the GPIO02)](http://data.designspark.info/uploads/images/53bc258dc6c0425cb44870b50ab30621) 