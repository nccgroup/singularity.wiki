Use TLS on all services including localhost.

For services exposed on the network (and for any services in general),
authentication should be required to prevent unauthorized access.

DNS rebinding attacks can also be prevented by validating the "Host" HTTP header on
the server-side to only allow a set of whitelisted values.  For services
listening on the loopback interface, this set of whitelisted host values should
only contain localhost and all reserved numeric addresses for the loopback
interface, including 127.0.0.1.

For instance, let's say that a service is listening on address 127.0.0.1, TCP
port 3000. Then, the service should check that all HTTP request "Host" header
values strictly contain "127.0.0.1:3000" and/or "localhost:3000". If the host
header contains anything else, then the request should be denied.

Depending on the application deployment model, you may have to whitelist other or
additional addresses such as 127.0.0.2, another reserved numeric address for the
loopback interface.

Filtering DNS responses containing private, link-local or loopback addresses,
both for IPv4 and IPv6, should not be relied upon as a primary defense mechanism
against DNS rebinding attacks. Singularity can bypass some filters in certain
conditions, such as responding with a localhost CNAME record when targeting an
application via the Google Chrome browser for instance.
