PseudoRouter is just a building over OpenWRT, so its software installing way is just the same.

But as PseudoRouter's kernel is built separately from the official OpenWRT software repositories - only user-level applications will work. Official kernel modules are not compatible and likely, you will have to [[recompile|Building]] PseudoRouter to customize your kernel modules set.

It's needed to modify version in /etc/opkg.conf to current:

    sed -e 's/15.05/15.05-rc3/' -i /etc/opkg.conf

And install anything you need:

    opkg update
    opkg install strace