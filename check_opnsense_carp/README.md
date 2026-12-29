# check_opnsense_carp

A monitoring plugin for CARP on [OPNsense](https://opnsense.org/), compatible with Nagios, Icinga and other systems that use the same plugin exit codes.

It reads the state of all CARP addresses from `ifconfig` and checks that each of them is in the expected state.

## Requirements

- OPNsense
- Bash 4 or later at `/usr/local/bin/bash`

## Installation

Copy the script to the firewall and make it executable:

```sh
install -m 755 check_opnsense_carp /usr/local/libexec/
```

Then run it through your monitoring agent.

## Usage

```sh
check_opnsense_carp [MASTER|BACKUP|INIT|AUTO]
```

| Argument | Description |
| --- | --- |
| `MASTER` | All CARP addresses must be in state `MASTER` (default) |
| `BACKUP` | All CARP addresses must be in state `BACKUP` |
| `INIT` | All CARP addresses must be in state `INIT` |
| `AUTO` | Detect the expected state from the `advskew` values |

With `AUTO`, a node is expected to be `MASTER` if `advskew` is 0 for all of its CARP addresses, and `BACKUP` otherwise. This lets you use the same command on both nodes of a cluster.

## Example

```console
# check_opnsense_carp AUTO
OK all interfaces are in state MASTER
[ OK ] igb0: carp: MASTER vhid 1 advbase 1 advskew 0
[ OK ] vlan01: carp: MASTER vhid 3 advbase 1 advskew 0
```

## Exit codes

| Code | Status | Meaning |
| --- | --- | --- |
| 0 | OK | All CARP addresses are in the expected state |
| 2 | CRITICAL | At least one CARP address is in a different state |
| 3 | UNKNOWN | No CARP address was found, the argument is invalid, or `ifconfig` failed |

## Notes

- **Active/active setups:** The check expects the same state for all CARP addresses of a node. It is not suitable if the master role is split between the nodes.
- **Failover:** After a failover, both nodes report `CRITICAL` when `AUTO` is used, because neither is in its regular state.

## License

[BSD 2-Clause](https://opensource.org/license/bsd-2-clause), Copyright (c) 2024-2026 dsb IT-Services GmbH. The full text is in the header of the script.
