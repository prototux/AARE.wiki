## When something's off

- **The car refuses AARE** (status -3, or "different dates and/or times"): download Android
  Auto's certificate ([AA key extraction](https://github.com/prototux/AARE/wiki/AA-key-extraction#aa-key-extraction)). AARE offers its certificates in
  turn: after a head unit rejects one, the next connection uses the next one.
- **The layout or the touch is off** (black bars, cut edges, taps landing beside the target):
  a per-car override can fix the density and margins without a new build, see
  [docs/vehicles.md](https://github.com/prototux/AARE/blob/main/docs/vehicles.md).
- **Black screen with some head units:** if the car shows the Android Auto icon but no picture
  until you touch the screen, a *Phone Bluetooth address* under *Connecting* helps some units;
  otherwise see [#96](https://github.com/prototux/AARE/issues/96).
- **Questions and help:** ask on the [Discord server](https://discord.gg/FHVPUWHU6E) or in
  [GitHub Discussions](https://github.com/prototux/AARE/discussions); bugs and car reports go to
  the [issues](https://github.com/prototux/AARE/issues), where they're tracked.
- **Reporting a problem:** AARE keeps a connection log under *Advanced*: turn on *Verbose
  protocol log*, reproduce, then copy or save it and attach it to the issue, with the car (make,
  model, year), USB or wireless.

## VPN

AARE works with a VPN app running on the phone (WireGuard, OpenVPN...), as long as the VPN's
address ranges don't overlap the head unit's network. Over wireless, the head unit's Wi-Fi has its
own addresses (often `192.168.x.x`): if the VPN claims the same range, the phone sends the car's
traffic into the VPN and the connection times out. Then change the VPN's range, or exclude the head
unit's network from the VPN (most VPN apps have a setting for local network access). USB isn't
affected.

Some VPN apps (WireGuard by default) don't let apps use any other network than the VPN at all.
Then Android refuses AARE the car's Wi-Fi, whatever the address ranges, and the connection log says
the phone's VPN doesn't let AARE use the car's Wi-Fi. Excluding the head unit's range doesn't help
there: exclude AARE itself in the VPN app instead (its excluded or split-tunnel apps; in WireGuard,
edit the tunnel and pick AARE under *Excluded applications*), or turn the VPN off.

## Coexisting with Google's Android Auto

- **USB:** both apps answer the same USB accessory, so Android asks which one to use. Choose
  AARE and *Always*, or disable Android Auto.
- **Permissions:** AARE never redeclares the permissions Android Auto defines, so both can be
  installed.
