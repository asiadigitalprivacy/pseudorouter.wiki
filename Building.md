### Requirements

To build PseudoRouter there is the only one requirement - **Docker** (https://www.docker.com/)

Installing docker on Ubuntu:

    sudo apt-get install docker.io


Installing docker on Debian:

    sudo apt-get install docker


For other OSes - see the project site.


### Preparing

This step will download the docker building image (Dockerfile is in the project git repo) and run it. The builder will download the PR needed repositories and get them ready:

    BDIR="$HOME/pr"
    mkdir $BDIR
    sudo docker run --rm -it --name pr-builder -h host -v $BDIR/:/pr/ adpr/builder

### Configuring (optional)

Optionally, run OpenWRT configurator (if you know what you are doing):

    make menuconfig

### Building

    make -j8


...and wait for 1..few hours...

When building is done - you can log out from the builder (CTRL+D).

Resulting image will be:

    ls -l $BDIR/bin/brcm2708/openwrt-brcm2708-bcm2708-sdcard-vfat-ext4.img


### Now see [Flashing](Flashing) to write the ready image to SD card.
