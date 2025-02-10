Welcome to the motiongw wiki!

This is an implementation of motiongw module for FHEM, using motion-blinds python library to interface with the motionblind 433 MHz gateway and fhempy to interface with fhem.

It is needed by the motionblinds module (perhaps in the future both will be merged into a single module).

# Installation

## fhem is supposed to be already installed and updated.

The motors are supposedly connected through a [BREL HUB](https://www.brel-home.nl/nl/pro/producten/smart-home/353/hub-03) (ethernet/RF) or a [CMD-01 or 03 from Coulisse](https://support.motionblinds.com/motionblinds-wi-fi-bridge-cmd-01) and a library already existing in python (the one used by homeassistant). In order to test the system, I purchased the CMD-01 which is available at DIY stores (at least in Belgium and the Netherlands), and a blind Kit CMD-02 P

The python [motion-blinds library](https://github.com/starkillerOG/motion-blinds) necessary to address the gateway.

In order to use python code in [fhem](https://fhem.de) the [fhempy](https://github.com/fhempy/fhempy/tree/master) module has to be installed:

Update the init.py of the library ...

            sudo nano /opt/fhem/.fhempy/fhempy_venv/lib/python3.11/site-packages/motionblinds/__init__.py

Add the followig line at the end of the imports

            from .motion_blinds import MotionBlind
This is to be able to use the sim mode, that needs to create a fake blind instance.

# Install fhempy

### Dependencies:

in a terminal, issue the following command:

    sudo apt install python3 python3-pip python3-dev python3-venv libffi-dev libssl-dev libjpeg-dev zlib1g-dev autoconf build-essential libglib2.0-dev libdbus-1-dev bluez libbluetooth-dev git libprotocol-websocket-perl
    
    sudo cpan Protocol::WebSocket

### Install and define fhempy

In fhem's command line do:

    update add https://raw.githubusercontent.com/fhempy/fhempy/master/controls_pythonbinding.txt

    update

    shutdown restart
    
    define fhempy_local BindingsIo fhempy

### Installation of motionblind library in fhem python environment

In orer to include the library do the following in a terminal, the first line defines the virtual python environement, the second installs the library into it.

    source /opt/fhem/.fhempy/fhempy_venv/bin/activate
    
    pip install motionblinds

### install the fhempy module

To install the module, 
### download motiongw [master.zip](https://github.com/jcoenencom/motiongw/archive/refs/heads/main.zip)
### download motionblinds [master.zip](https://github.com/jcoenencom/motionblinds/archive/refs/heads/main.zip)

from github (the green <> CODE button on the top right, select Download ZIP) and unzip it

Rename the directories to motiongw and motionblinds
`mv motiongw-main motiongw` and `mv motionblinds-main moionblinds`

and copy the directory to fhempy libs and update the access rights

    `sudo cp -r motiongw /opt/fhem/.fhempy/fhempy_venv/lib/python3.11/site-packages/fhempy/lib/motiongw`
    `sudo cp -r motionblinds /opt/fhem/.fhempy/fhempy_venv/lib/python3.11/site-packages/fhempy/lib/motionblinds`
    `sudo chown -R fhem /opt/fhem/.fhempy/fhempy_venv/lib/python3.11/site-packages/fhempy/lib/motion*`
    `sudo chgrp -R dialout /opt/fhem/.fhempy/fhempy_venv/lib/python3.11/site-packages/fhempy/lib/motion*`

Restart fhem via its command line `shutdown restart` or restarting the fhempy server

The module should normally be available.

# define a motion gateway instance within fhem

in fhem command line

define mgw fhempy motiongw `gateway IP address` `gateway key`

The gateway IP address is what it stands for.
The gateway key can be obtained using the IOS/Android APP used to setup the gateway

### Retrieving Key

The Motion Blinds API uses a 16 character key that can be retrieved from the official "Motion Blinds" app for [Ios](https://apps.apple.com/us/app/motion-blinds/id1437234324) or [Android](https://play.google.com/store/apps/details?id=com.coulisse.motion). Open the app, click the 3 dots in the top right corner, go to "settings", go to "Motion APP About", Please quickly tap this "Motion APP About" page 5 times, a popup will apear that gives you the key.

![App display](https://raw.githubusercontent.com/starkillerOG/motion-blinds/main/pictures/Motion_App__get_key_1.jpg)

Please note that "-" characters need to be included in the key when providing it to this library. The key needs to be similar to "12ab345c-d67e-8f" without this key no communication is possible with the gateway.


Once the device is ready, select set scan 
![Gateway Scan](https://github.com/jcoenencom/motiongw/blob/main/images/gw%20scan.png)

to interrogate the gateway and get its blinds, the blinds are automatically created and displayed in fhempy's room

![FHEMPY room](https://github.com/jcoenencom/motiongw/blob/main/images/fhempy%20room.png)

The device can now be controlled via the gateway.

![motionblind device](https://github.com/jcoenencom/motiongw/blob/main/images/motionblind.png)

