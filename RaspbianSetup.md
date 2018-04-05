# Notes on getting Raspbian set up

## Setting Locale

* Run `sudo raspi-config`
* Select **Localisation Options**
* Select **Change Locale**
* Enable **en-US.UTF-8**
* On the next screen, select **en-US.UTF-8** as the default locale for the system.

## Setting Keyboard

* Run `sudo raspi-config`
* Select **Localisation Options**
* Select **Change Keyboard Layout**
* Select **Generic 104-key PC**
* Select **Other**
* Select **English (US)**
* Select **English (US)** again.
* Choose remaining defaults.

## Add to wireless network

* Run `sudo raspi-config`
* Select **Network Options**
* Select **Wi-Fi**

## Enable OpenSSH

* Run `sudo raspi-config`
* Select `Interfacing Options`
* Select `SSH`



