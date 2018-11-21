All of these methods assume no NAT. This is not the real world, but it would add much more complexity otherwise

# Method 1

AddClient stores all its known peer addresses in the DHT

An alternative would be to ping each well-known peer (the ones we also use to bootstrap) and store the IPs on how they reach us in the DHT. Drawbacks:

* Performance. This takes ages
* If no local IPs are gathered from this, a peer that would have a local connection to us would only find the public way. This public IP may not work

# Method 2

We discover our public IP addresses and store all of them. In findClient, we check which ones we can reach.