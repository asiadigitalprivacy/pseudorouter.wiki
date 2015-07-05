PseudoRouter - is an Open Source OpenWRT-based firmware for Raspberry Pi.
It implements wireless routering (both AP and client) with Tor-based anonymizing features:
* transparent TCP connections anonymizing (done)
* torchat (TODO)
* Tor Hidden Services handy setup (TODO)
* Audio/Video calls over Tor network (TODO)
* OpenVPN tunnelling via a 3rd party server (TODO)

Current state: PR can setup (via OpenWRT Luci web interface) AP and connect to another wireless network as client. And it's possible to switch between 2 modes: direct route to the other network and forward transparently to Tor.