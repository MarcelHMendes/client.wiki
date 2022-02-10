# PEERING client controller

## Enabling LXC dataplane

To help debug a connection error, we introduced the possibility to test the communication between a mux and its upstreams using the lxc container. First, it is necessary to create a route in the lxc container that directs the traffic sent to the upstream to the correspondent user veth interface.

```
ip route <prefix-announced by upstream> via <veth-iface>
ex: ip route add 187.16.209.0/24 via 100.125.8.5   
```

We also need to add an IP of a client announced prefix to the loopback interface.

```
ip addr add <announced-prefix>.1 dev lo
ex: ip addr add 138.185.228.1 dev lo
```

On PEERING client, configure `-M` option changing the downstream nexthop to the container.

```
peering prefix announce -M -m mux prefix
ex: peering prefix announce -M -m amsterdam01 138.185.228.0/24
```

Finally, send a ping from the lxc container to an upstream announced IP using the `-I` option.

```
ping -I 138.185.228.1 187.16.209.1
```

