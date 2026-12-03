# TCP and UDP Port Analysis

I examined network sockets and their associated processes in Ubuntu to understand how network services use TCP and UDP ports.

## Check TCP ports

    ss -ltn

Identified listening TCP sockets on port 53, which is used for DNS.

## Check UDP ports

    ss -lun

Identified UDP sockets using ports 53 and 323.

## Identify associated processes

    sudo ss -tulnp

The command identified the following services:

- systemd-resolved: DNS resolution using TCP and UDP port 53.
- chronyd: Time synchronization service using UDP port 323 for local monitoring and control.

## Test HTTPS connectivity

    curl -I --connect-timeout 10 https://example.com

The server returned HTTP/2 200, confirming a successful HTTPS request.

## Result

Successfully identified network sockets, port numbers, transport protocols and associated services.

The HTTPS test confirmed application-level connectivity.

No system or network settings were changed.
