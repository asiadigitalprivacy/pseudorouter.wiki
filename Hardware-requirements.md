### Raspberry Pi
Any version of Raspberry Pi can be used: 1st or 2nd, A/A+, B/B+, CM or later.

### WiFi dongle
A WiFi USB dongle required with **MultiSSID** and AP support so it could be possible to run both client and AP virtual wireless interfaces simultaneously.
Like "WiPi" USB dongle (all the work/tests are being done using it).

Theoretically, just two usual WiFi USB dongles in two Raspberry Pi USB ports would be ok. But there was much time spent attempting to run such a simple setup. Several different *supported* WiFi USB dongles were tried with the same negative result. The reason was: Raspberry Pi doesn't provide enough *power* to get 2 WiFi USB dongles work properly (tested on RPi B model with external PSU >= 500mA).

Anyway, if you can run 2 separate WiFi USB dongles - the setup should work (software is ok about this).

### SD card
The image size is 80Mb only. So you can use almost any SD card.