# check_opnsense_wireguard

A monitoring plugin for WireGuard on [OPNsense](https://opnsense.org/), compatible with Nagios, Icinga and other systems that use the same plugin exit codes.

It reads the WireGuard configuration from `/conf/config.xml` and compares it with the running system. For each enabled instance it checks that:

- every enabled peer is known to `wg` and had a recent handshake
- every route to the peers' allowed IPs is set, unless *Disable Routes* is active for the instance

On a CARP cluster, only the master is checked. A node that is not master for all of its CARP addresses returns `OK`.

## Requirements

- OPNsense with PHP 8.0 or later
- Root privileges, needed for `wg show` and to read `/conf/config.xml`

There are no further dependencies.

## Installation

Copy the script to the firewall and make it executable:

```sh
install -m 755 check_opnsense_wireguard /usr/local/libexec/
```

Then run it as root through your monitoring agent.

## Usage

```sh
check_opnsense_wireguard [--handshake=<seconds>] [--matches=<string>] [--short]
```

| Option | Description |
| --- | --- |
| `--handshake=<seconds>` | Critical if the last handshake is this many seconds old or older (default: `600`) |
| `--matches=<string>` | Only check instances whose name begins with this string |
| `--short` | Leave out the handshake and route details |
| `-h`, `--help` | Show the help message |

## Example

```console
# check_opnsense_wireguard --matches=siteA
OK instances=1 peers=1 routes=2 missing=0 toolate=0
name=siteA instance=wg0 enabled=1 peers=1 disableroutes=0
    peer=branch-office, enabled=1 tunneladdresses=2
        latest handshake=2026-12-29 19:56:17, delay=30;600 status=OK
        route=10.0.0.2/32 exists=1
        route=192.168.5.0/24 exists=1
```

In the first line, `missing` is the number of missing routes and `toolate` the number of peers without a recent handshake.

## Exit codes

| Code | Status | Meaning |
| --- | --- | --- |
| 0 | OK | Everything is fine, or the node is not CARP master |
| 2 | CRITICAL | At least one route is missing or one handshake is too old |
| 3 | UNKNOWN | The check could not run, for example because WireGuard is disabled, the configuration is not readable, or `--matches` has no hit |

## Notes

- **Idle peers:** WireGuard only renews handshakes while there is traffic. Set a keepalive interval for peers that may be idle, otherwise they are reported as critical.
- **Road warriors:** Peers that are not always connected are also reported as critical. Use `--matches` to check only your site-to-site instances.
- **Default routes:** OPNsense splits `0.0.0.0/0` and `::/0` into two `/1` routes each. The check expects both of them.

## License

[BSD 2-Clause](https://opensource.org/license/bsd-2-clause). The full text is in the header of the script.
