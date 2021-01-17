# Prerequisites

* Raspberry Pi Zero W
* Micro SD card (minimum 4GB)
* Suitable standalone 5V power supp or PC USB port and micro USB cable

# Setup 
## Prepare the micro SD card
* Download and install Raspberry Pi Imager software (https://www.raspberrypi.org/software/)
* Burn the latest image of Raspberry Pi OS Lite to the micro SD card
* Before inserting micro SD card into the Pi:
    - Follow the instructions in method 3 here to enable SSH - https://www.raspberrypi.org/documentation/remote-access/ssh/
    - Follow the instructions here to configure WiFi on the Pi - https://www.raspberrypi.org/documentation/configuration/wireless/headless.md

## Connect to the Pi
* If necessary download and install an SSH client application (Putty is a good one, https://putty.org) 
* SSH to the Pi using the address raspberrypi.local and login using the default credentials (change these ASAP)

## Prepare the system files
### Update existing packages
* Execute the following commands;

```
sudo apt update
sudo apt upgrade -y
```
### Install system dependencies
```
sudo apt install git pi-bluetooth python3-bluez python3-pip -y
```

## Install PGSparkLite
* Execute the following commands to download the latest version of PGSparkLite to /home/pi/PGSparkLite;

```
cd ~
git clone https://github.com/richtamblyn/PGSparkLite.git
```

* Install the application dependencies by executing the following commands;
```
cd PGSparkLite
pip3 install -r requirements.txt
```

### Allow PGSparkLite script to run
* Execute the following commands to enable and start PGSparkLite;

``` 
sudo chmod +x pgsparklite.sh
./pgsparklite.sh &
```