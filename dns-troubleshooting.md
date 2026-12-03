# DNS Troubleshooting

This exercise demonstrates how to investigate domain name resolution problems and distinguish them from network connectivity issues.

## Check DNS configuration

    cat /etc/resolv.conf

Confirmed that WSL automatically generated the DNS configuration and assigned a nameserver.

## Test a valid domain

    getent ahostsv4 google.com

The domain successfully resolved to an IPv4 address.

## Test an invalid domain

    getent ahostsv4 test.invalid
    echo $?

The lookup returned no addresses and an exit code of 2, indicating that the requested name could not be resolved.

## Check network connectivity

    ping -c 4 1.1.1.1

Results:

- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%
- Average latency: 5.787 ms

## Result

The valid domain resolved successfully, while the invalid domain failed as expected. The direct IP connectivity test was also successful.

This exercise demonstrated how to distinguish a name resolution failure from a network connectivity problem.

No DNS or network settings were changed.
