# DHCP Configuration Analysis

I examined the network configuration on Windows to understand automatic IP address assignment and DHCP lease information.

## Check network configuration

    ipconfig /all

The Ethernet adapter was connected and had DHCP enabled.

The following information was identified:

- Private IPv4 address
- Subnet mask: 255.255.255.0
- Default gateway
- DHCP server
- DHCP lease duration: 10 days

The default gateway and DHCP server used the same IP address.

## Check interface configuration

    netsh interface ipv4 show config

The command confirmed the following:

- Ethernet: DHCP enabled
- WiFi: DHCP enabled but disconnected
- WSL virtual Ethernet adapter: DHCP disabled
- Loopback interface: DHCP disabled

## DNS configuration

The Ethernet adapter used manually configured Cloudflare DNS servers instead of DNS servers assigned through DHCP.

This demonstrates that automatic IP address assignment and manual DNS configuration can be used together.

## Result

Successfully identified DHCP settings, lease information, subnet configuration and differences between physical and virtual network interfaces.

No network settings were changed.
