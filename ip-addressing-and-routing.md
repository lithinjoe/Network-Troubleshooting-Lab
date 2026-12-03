# IP Addressing and Routing

I used Ubuntu running on WSL2 to examine IPv4 addressing, subnetting, routing and network connectivity.

## IP address information

    ip -4 addr show

The eth0 interface was active and had a private IPv4 address with a /20 subnet prefix.

A /20 subnet has a subnet mask of 255.255.240.0 and contains 4096 addresses.

## Routing table

    ip route

The routing table showed a directly connected subnet and a default gateway through eth0.

The default gateway is used to reach destinations outside the local subnet when no more specific route exists.

## Route selection

    ip route get 8.8.8.8

Confirmed that traffic to the external IP address was routed through the default gateway using eth0.

## Connectivity test

    ping -c 4 8.8.8.8

Results:

- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%
- Average latency: 12.838 ms

## Result

Successfully identified the network interface, subnet configuration, default gateway and routing path.

The connectivity test confirmed that the external IP address was reachable.

No network settings were changed.
