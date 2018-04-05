# Notes on getting Raspbian set up

## Setting Locale and Keyboard for US

* Run `sudo dpkg-reconfigure locales`
* Enable the `en_US.UTF-8` locale
* Run `sudo locale-gen en_US.UTF-8`
* Run `sudo dpkg-reconfigure keyboard-layouts` to configure the keyboard.

## Add to wireless network via commandline

* Run `sudo vi /etc/wpa_supplicant/wpa_supplicant.conf`
* Add the following to the file:

      network={
        ssid="testing"
        psk="testingPassword"
      }

* Reboot

