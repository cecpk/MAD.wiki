# Using ADB for MAD (MADmin Phonecontrol)

## Why?

ADB connect your phones to MAD and let you control them even if they lost the websocket connection.
Follow features are available:
* Making Screenshots
* Interact with phone (clicking and swiping)
* send texts
* sending commands (pogo restart and others)

**Not working: set GPS coords**

## Setting up the ADB feature

You need a local installed Server (like a raspi) or you could use your existing instance from MAD. Install the adb package and activate it.

Installation for raspi:

`sudo apt-get update`

`sudo apt-get install -y android-tools-adb android-tools-fastboot`

> ToDo: installation and configuration howto

### Installation: VPS with MAD - local Server

You need a port forwarding at your local router to get a ADB connection from the MAD VPS.
Default Port: 5037

![MAD_ADB_VPS-localServer](images/MAD_ADB_VPS-localServer.png)

**config.ini**

`use_adb                                     # Use ADB for phonecontrol (Default: False)`

`adb_server_ip: xy.dyndns.org    # IP address of ADB server (Default: 127.0.0.1)`

`#adb_server_port:                      # Port of ADB server (Default: 5037)`


### Installation: local Server with MAD


![MAD_ADB-localServer](images/MAD_ADB-localServer.png)

**config.ini**

`use_adb                                     # Use ADB for phonecontrol (Default: False)`

`#adb_server_ip: xy.dyndns.org    # IP address of ADB server (Default: 127.0.0.1)`

`#adb_server_port:                      # Port of ADB server (Default: 5037)`
