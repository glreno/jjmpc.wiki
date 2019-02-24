# How to set up a Raspberry Pi for JJMPC
This is the detailed version, including Pi setup.
## Initial setup
1. Acquire a Raspberry Pi and an SD card
    * Any version of the Pi will do, original development was on a first generation Model B.
    * The SD card should be at least 4G; 2G for Raspbian, and anything else is for storing mp3 files.
    * The SD card should be class 6 or faster. Slower cards lead to staticy sound.
    * These days, there's no reason to not get a 32GB Class 10 or U1 card.
2. Download Raspbian Lite 
    * Download from a trusted mirror or [raspberrypi.org](https://www.raspberrypi.org/downloads/raspbian/)
    * Do not get the Full version! This application does not require a desktop. Memory and CPU wasted running the UI will lead to staticy sound.
2. Write the Raspbian image to the SD card
    * Full instructions at [raspberrypi.org](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)
    * Use [Etcher](https://etcher.io/) to write to the card
3. Enable ssh
    1. Mount the SD card on your PC
    2. Create a file named 'ssh' in the 'boot' partition
    3. Do not touch the other partitions, they will be repartitioned on the Pi's first boot
4. Enable WiFi networking if needed
    * [Setting up Wifi](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md)
5. Eject the SD card
6. Insert the SD card into the Raspberry Pi
7. Boot the raspberry pi
8. ssh in to the pi and change your password
    1. `ssh pi@raspberrypi` (default password is "raspberry")
    2. `passwd`
## Joypad setup
1. Acquire a USB joypad; anything with A B X Y buttons will probably do.
2. Plug it in to the Raspberry Pi
3. Verify that the driver `/dev/input/js0` is created
## Sound setup
1. If your pi has a headphone jack, you're all set
2. To set up USB audio....
## Build jjmpc and copy to the pi
1. Build jjmpc on your main machine, if you haven't already
    1. `git clone https://github.com/glreno/jjmpc`
    2. `cd jjmpc`
    3. `mvn install -DskipTests`
2. Copy the jjmpc files. From the jjmpc directory:
    * `scp target/jjmpc_0.01~SNAPSHOT_all.deb pi@raspberrypi:jjmpc`
## Install jjmpc and required packages
1. `sudo apt-get update`
2. `sudo apt-get install ./jjmpc_0.01~SNAPSHOT_all.deb`
4. When you hear the word "Greetings", everything is up and running.
## Deploy some mp3 files, in the correct directory structure
* `sudo chmod 777 /var/lib/mpd/music`
* Use scp or rsync to copy files there, thus:
* `/var/lib/mpd/music/Monty_Python/Holy_Grail/Track 01.mp3`
* See [[jjmpc directory structure|required directory structure]]
* To force a reread of the music directory, restart jjmpc by pressing double-shift-start-select.
## Shutting down
* Press double-shift-select-start twice to shut down the pi. See [[controls overview|controls]]
* Wait for all the lights to stop flashing! When the pi is cleanly shut down it will have just a steady red power LED.

