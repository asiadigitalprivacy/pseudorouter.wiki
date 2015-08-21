Tor mode means higher anonymity. So, only traffic from Tor service is allowed to get out to Internet.

User's traffic (both Ethernet and Wifi):
* TCP: transparently redirected to Tor
* UDP:
 * DNS (53 port) destinated traffic is redirected to Tor anonymous resolving service
 * other ports - REJECTED with ICMP error "Port unreachable" as it's impossible to pass generic UDP traffic over Tor
* ICMP and other protocols: REJECTED too due to the same reason

Tor mode is enabled by default.