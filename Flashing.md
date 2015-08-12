[[Download|Download]] a released binary image or [[Build|Building]] your own first.

Then put your SD card in a Linux computer cardreader and run these commands (replace "0.1" with the actual version you have downloaded):

    sudo dd if=pseudorouter-0.1.img of=/dev/mmcblk0
    sync

Now pull the SD card, place it to your RPi and boot.

Check [[Usage|Usage]] for how to use info.