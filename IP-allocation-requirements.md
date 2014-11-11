From the user's POV, the key requirement is the ability to join containers to a multi-host group without having to specify an IP address (and hence w/o having to think of an IP address, making sure it's unique, etc.).

The user should be able to fire up the system and add containers without any static configuration, i.e. it should ideally be as simple as:

    $ weave launch --dns --ips 10.1.0.1/16
    $ docker run -h shell.weave.local ubuntu /bin/bash

Other details:

1. There should be no conflict in IP address assignment, i.e., at any given instant of time there should not be two or more containers with the same IP address.
2. An IP address is assigned only for the duration the container stays in the network. When the container exits or departs the network, its IP address should become available for assignment to other containers. 
3. The protocol should handle network partitioning and merging. When two different partitions merge, there is a possibility that two or more nodes have the same IP address. Such duplicate addresses should be detected and resolved.
4. Main mode of use will be to claim IP addresses for new containers before they are running, i.e. we need to operate in a different way to that envisaged for DHCP-like protocols that are used by nodes already on the network
5. Subnet configuration: Administrator should be able to set up multiple subnets for isolation and join containers to specific subnets.

One from @yaronr in [issue #22](https://github.com/zettio/weave/issues/22): 
- "The ability to lease IPs, CIDR ranges, and maybe even Strings with regex (server names?) and reclaim them"
- "The specifications of this service also reflect on multi-tenancy capabilities, since I could envision multiple customers each with a different CIDR range, and these CIDR ranges are also an asset that needs proper administration"

Non-functionals:
- No centralised control
- Scalability: The protocol should avoid significant performance degradation as the size of the network increases.
- Robustness - need to recover from crash of the process managing IP addresses
- Balancing - one host should not run out of addresses if there are free addresses available somewhere else in the network