# OPNsense monitoring checks

Small monitoring plugins for [OPNsense](https://opnsense.org/) firewalls. They run directly on the firewall and work with Nagios, Icinga and other systems that use the same plugin exit codes.

## Checks

| Check | What it monitors | Root required |
| --- | --- | --- |
| [check_opnsense_wireguard](check_opnsense_wireguard.md) | WireGuard handshakes and routes of all enabled peers | yes |
| [check_opnsense_carp](check_opnsense_carp.md) | State of all CARP addresses (`MASTER`, `BACKUP`) | no |
| [check_opnsense_pfstates](check_opnsense_pfstates.md) | Number of pf states, in total and per type, with performance data | yes |

Each check has its own page with all options, examples and notes.

## Quick start

Copy the checks to the firewall and make them executable:

```sh
install -m 755 check_opnsense_<...> /usr/local/libexec/
```

Run them once by hand as root:

```sh
/usr/local/libexec/check_opnsense_<...>
```

## Requirements
See the README of the corresponding monitoring check for more details. Usually it is one of the following ones:
- OPNsense with PHP 8
- Bash

## Exit codes

| Code | Status |
| --- | --- |
| 0 | OK |
| 1 | WARNING |
| 2 | CRITICAL |
| 3 | UNKNOWN |

## License

[BSD 2-Clause](https://opensource.org/license/bsd-2-clause), Copyright (c) 2024-2026 dsb IT-Services GmbH
