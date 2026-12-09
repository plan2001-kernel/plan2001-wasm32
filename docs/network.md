# The machine's network

A machine in a browser served from loopback has an Ethernet card
(`#l0`, `etherwasm32.c`) whose wire is a WebSocket to `/ether` on the
next port (`docs/kernel.md`).  A frame is one binary WebSocket message
each way.  The link connects at boot: there is no passkey, no ticket and
no network prompt.  A page served from anywhere else, the public live
image included, has no Ethernet card (`kernel.html` gives `boot()` no
gateway, and without one `platform.js` makes no `ether0`).

## Local

`tools/serve` relays the page's `/ether` (the next port on loopback) to
`tools/gateway`, the other end of the wire.  `tools/gateway` is a switch
and DHCP server:

    tools/gateway            # the Internet through passt, no root
    tools/gateway -n         # a network of its own, 10.0.2.0/24, no way out (tests)
    tools/gateway -t tap0    # a TAP made by root, bridged or NATed to the LAN

Its DHCP hands out 10.0.2.15 and up by MAC, router 10.0.2.2, and DNS
(`GATEWAY_DNS`, default 1.1.1.1 and 8.8.8.8).

## Beyond loopback

The project provides no public network for browser machines.  Exposing
a gateway on a network is the user's own change and responsibility: a
page of their own that gives `boot()` a `ws` (as Room's does for its own
origin), a reverse proxy that forwards WebSocket upgrades and the
browser's `Origin` to `tools/gateway`, started with `-o https://HOSTNAME`
to restrict that origin.  The gateway has no authentication.

## Trust

The machine's page is its firmware; an installed machine's firmware comes
from its own disk (`index.html` and `platform.js` on its 9fat), which its
owner can change.  Any of it runs with the page's origin's rights.  So
the origin holds nothing that is not the machine's own: its disk (OPFS)
and its BIOS settings.  It no longer holds a network ticket: there is
none.

## Tests

`tools/test/run net` tests the switch, DHCP, ARP, ping and NAT on
loopback.  `aux/ethernetd`'s session sign-in (Room's server side) has no
test in this repository yet; the core's `tools/test/accounts` tested it
until the split.
