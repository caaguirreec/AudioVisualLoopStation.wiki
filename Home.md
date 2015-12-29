# Welcome to the AudioVisualLoopStation wiki!

##Raspberry commands

The external audio card needs to be set at least for the mic. The command to set that is:

    alsamixer 

The audio output is going to be the 3.5mm jack inside the raspberry. In order to set up that configuration, type the command:

    sudo raspi-config

and then search in advanced-audio and select the 3.5mm jack. 

Also, it is required to give all permissions to the app. The command is

    chmod 777 path_to_the_jar

Last, but not least, it is important to download and install VLC as a media player. 

    sudo apt-get install vlc

