
## Delegate data plane to LXC

With this option it is possible to test the connectivity to an upstream from the lxc container inside the mux, making it easier the debugging of connectivity between client and mux. First we need withdraw the prefix that we want to delegate. ```./peering prefix withdraw -m <mux> <prefix>```
and then delegate the prefix ```./peering prefix lxc -m <mux> <prefix>```.

Inside container we must create the route from LXC to the `bird` network namespace.
```
ip addr add <An IP from prefix delegated> dev lo
ip route add <target-prefix> via <usrctx-interface>
ping -I <IP added in dev lo> <IP from target-prefix>
```

