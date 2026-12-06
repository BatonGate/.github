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

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="images/overview-light.png"><picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/overview-dark.png">
        <img src="images/overview-light.png" alt="Relays, inter-relay links and active sessions on the map" width="100%">
      </picture></a>
      <br><sub>Relays, inter-relay links and active sessions on the map</sub>
    </td>
    <td width="33%" valign="top">
      <a href="images/session-light.png"><picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/session-dark.png">
        <img src="images/session-light.png" alt="A two-relay session against the best single relay" width="100%">
      </picture></a>
      <br><sub>A two-relay session against the best single relay</sub>
    </td>
    <td width="33%" valign="top">
      <a href="images/relay-light.png"><picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/relay-dark.png">
        <img src="images/relay-light.png" alt="A relay node and its measured links" width="100%">
      </picture></a>
      <br><sub>A relay node and its measured links</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="images/routes-light.png"><picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/routes-dark.png">
        <img src="images/routes-light.png" alt="How each relay reaches each other relay" width="100%">
      </picture></a>
      <br><sub>How each relay reaches each other relay</sub>
    </td>
    <td width="33%" valign="top">
      <a href="images/pairs-light.png"><picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/pairs-dark.png">
        <img src="images/pairs-light.png" alt="Peer-to-peer or relay only, by country" width="100%">
      </picture></a>
      <br><sub>Peer-to-peer or relay only, by country</sub>
    </td>
    <td width="33%" valign="top">
      <a href="images/roles-light.png"><picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/roles-dark.png">
        <img src="images/roles-light.png" alt="Roles and permissions" width="100%">
      </picture></a>
      <br><sub>Roles and permissions</sub>
    </td>
  </tr>
</table>

BatonGate is under active development; its source is not public yet.
