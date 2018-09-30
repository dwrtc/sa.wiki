We have the following building blocks

* Client A, Client B: user computers, want to make calls together
* Server A, Server B: servers that those users connect to
* DHT: a DHT between all those servers (for exchanging information)

**Note that this architecture differs slightly from what we originally planned (everything goes over the DHT), since direct connections between servers are now used.