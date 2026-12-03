# Network Service Troubleshooting

This exercise simulates a connection failure caused by an unavailable network service.

## Identify the problem

    curl --connect-timeout 5 http://127.0.0.1:8085

The connection failed because no service was listening on port 8085.

## Start a local web server

    mkdir -p ~/network-lab
    cd ~/network-lab
    echo "Network service test successful" > index.html
    python3 -m http.server 8085 --bind 127.0.0.1 &

Started a temporary HTTP server bound to the local loopback address.

## Verify the listening port

    ss -ltn 'sport = :8085'

Confirmed that TCP port 8085 was listening on 127.0.0.1.

## Test the connection

    curl http://127.0.0.1:8085

Output:

    Network service test successful

The server returned HTTP status code 200, confirming successful communication.

## Stop the service and verify

    kill $!
    curl --connect-timeout 5 http://127.0.0.1:8085

The connection failed again, confirming that the temporary service was no longer available.

## Result

Successfully reproduced, investigated and resolved a simulated network service connection failure.

The exercise demonstrated the relationship between running services, listening ports and application connectivity.

No firewall or system network settings were changed.
