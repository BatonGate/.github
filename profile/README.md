# BatonGate

A self-hosted server for RustDesk clients, written in Go. Unmodified
clients connect to it in place of an `hbbs`/`hbbr` pair.

- **Centre**: the ID and rendezvous service, the client HTTP API and the
  web console, and the single place configuration lives.
- **Relay nodes**: registered, configured and controlled by the centre;
  each node serves only the sessions the centre issued it a ticket for.
- **One relay per side**: distant peers in different countries each use
  the relay nearest to them, and the two relays carry the session between
  them over pooled, authenticated inter-relay connections.
- **Relay selection**: by GeoIP and measured round-trip times; a running
  session moves when a better route becomes available.
- **Rendezvous entry on relay nodes**: a relay node can also carry clients'
  rendezvous traffic to the centre.
- **Accounts and access**: roles and permissions, per-device access rules,
  address books, two-factor sign-in, OpenID Connect, LDAP and Active
  Directory, self-registration, and audit logs.
- **Operations**: SQLite or PostgreSQL with active-passive centres,
  upgrades of the centre and relay nodes from the console, and migration
  from an existing `hbbs`.

## Console

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/overview-dark.png">
  <img src="images/overview-light.png" alt="The overview: relays, inter-relay links, service areas and active sessions on the map.">
</picture>

The overview: relays, inter-relay links, service areas and active sessions on the map.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/session-dark.png">
  <img src="images/session-light.png" alt="A two-relay session: each leg's measured round-trip time, compared with the best single relay.">
</picture>

A two-relay session: each leg's measured round-trip time, compared with the best single relay.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/relay-dark.png">
  <img src="images/relay-light.png" alt="A relay node: its connections, settings and measured links to the other relays.">
</picture>

A relay node: its connections, settings and measured links to the other relays.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/routes-dark.png">
  <img src="images/routes-light.png" alt="Relay routes: how each relay reaches each other relay.">
</picture>

Relay routes: how each relay reaches each other relay.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/pairs-dark.png">
  <img src="images/pairs-light.png" alt="Peer-to-peer or relay only, by the countries of the two peers.">
</picture>

Peer-to-peer or relay only, by the countries of the two peers.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roles-dark.png">
  <img src="images/roles-light.png" alt="Roles and permissions.">
</picture>

Roles and permissions.

BatonGate is under active development; its source is not public yet.
