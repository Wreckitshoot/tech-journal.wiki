RIPv2 is a dynamic version of RIP, which means rip only needs to know its neighbor, not every single network

1. go to the CLI section of a router
2. Input "router RIP"
3. Input "version 2"
4. Input "network " + network address of this routers neighbor networks Example: "network 192.168.20.1", do this for all neighbors
5. Should be it
