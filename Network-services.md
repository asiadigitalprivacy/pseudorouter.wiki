There are network services which are always running on PseudoRouter - no matter what mode is enabled. So you can always use them.

* TCP port 9050 - Tor Socks. For example, you can direct your computer browser to **192.168.100.1:9050** as **Socks5** proxy and your web traffic will always be going over Tor.
* UDP port 9953 - Tor DNS. This is anonymous Tor DNS resolver. For example, you can setup your normal DNS resolver (like bind/named) to forward DNS queries to **192.168.100.1:9953** - and they will be going over Tor.
