## Building:

    git clone https://github.com/asiadigitalprivacy/pseudorouter
    cd pseudorouter
    ./scripts/feeds update -a
    git checkout .config
    ./scripts/feeds install -a
    make defconfig

optionally (if you know what you are doing):

    make menuconfig


Compile:

    nice -n +20 make -j4


...and wait for 1..few hours...


## How to flash - see [Flashing](Flashing)