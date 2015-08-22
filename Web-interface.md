### Web control interface
is based on Luci OpenWRT interface.

It's accessible over both Wifi and Ethernet:

    http://192.168.100.1

Password is not required by default, but it's recommended to set it up using "Admin -> Router password" menu entry once you are logged in.

### Controls
Web interface allows to:
* scan and connect to WiFi networks
* setup WiFi Access Point
* switch Pseudorouter modes
* change Admin password
* setup SSH access keys and settings
* reboot


### Expert mode
By default, PseudoRouter is running in normal mode when only user-friendly settings present in menu (listed above).

But if you feel brave to configure low-level OpenWRT things - you can enable Expert mode. In Expert mode all the hidden by default OpenWRT menus will appear.


For that, create a special file by this command via [[Telnet]] or [[SSH]]:

    # touch /etc/config/pseudorouter_expert

Removing the file - will turn things back to user-friendly options only:

    # rm /etc/config/pseudorouter_expert
