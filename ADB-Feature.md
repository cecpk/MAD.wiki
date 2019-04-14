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
`sudo apt-get update
sudo apt-get install -y android-tools-adb android-tools-fastboot`

> ToDo: installation and configuration howto

![ADB-MAD-local_Server]([[/wiki/MAD_ADB-localServer.png]])

