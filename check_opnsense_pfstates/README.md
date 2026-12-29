# check_opnsense_pfstates

A monitoring plugin for the pf state table on [OPNsense](https://opnsense.org/), compatible with Nagios, Icinga and other systems that use the same plugin exit codes.

It counts the entries reported by `pfctl -ss`, in total and per state type, and compares them with optional limits. The totals are also returned as performance data.

## Requirements

- OPNsense with PHP 8
- Root privileges, needed for `pfctl`

There are no further dependencies.

## Installation

Copy the script to the firewall and make it executable:

```sh
install -m 755 check_opnsense_pfstates /usr/local/libexec/
```

Then run it as root through your monitoring agent.

## Usage

```sh
check_opnsense_pfstates [-w[TYPE:][MIN:]MAX]... [-c[TYPE:][MIN:]MAX]...
```

| Option | Description |
| --- | --- |
| `-w[TYPE:][MIN:]MAX` | Warning if the number of states is below `MIN` or above `MAX` |
| `-c[TYPE:][MIN:]MAX` | The same for critical |
| `-h`, `--help` | Show the help message |

- `TYPE` is a state type as shown by `pfctl -ss`, for example `ESTABLISHED:ESTABLISHED`. Without it, the limit applies to the total number of states.
- `MIN` is 0 if omitted.
- Both options can be used several times, once per type. There must be no space between the option and its value.

Without any limits, the check only reports the numbers and returns `OK`.

## Example

Warning above 100 states in total, critical above one `SINGLE:MULTIPLE` state:

```console
# check_opnsense_pfstates -w100 -cSINGLE:MULTIPLE:1
CRITICAL pf states total=5 tcp=3 udp=2 icmp=0 esp=0 other=0 established=2 | total=5 tcp=3 udp=2 icmp=0 esp=0 other=0 established=2
    total=5
    ESTABLISHED:ESTABLISHED=2
    FIN_WAIT_2:FIN_WAIT_2=1
    SINGLE:MULTIPLE=2 CRITICAL
```

`other` counts all remaining protocols, including ICMPv6. `established` is the number of `ESTABLISHED:ESTABLISHED` states.

## Exit codes

| Code | Status | Meaning |
| --- | --- | --- |
| 0 | OK | All numbers are within their limits |
| 1 | WARNING | At least one warning limit is violated |
| 2 | CRITICAL | At least one critical limit is violated |
| 3 | UNKNOWN | An argument is invalid, or `pfctl` failed |

## Notes

- **Choosing limits:** Compare the total with the maximum size of the state table, which `pfctl -sm` shows as `states`.
- **Types without entries:** A type with a limit counts as 0 if there is no such state. A misspelled type therefore shows up as `=0` in the output.

## License

[BSD 2-Clause](https://opensource.org/license/bsd-2-clause), Copyright (c) 2024-2026 dsb IT-Services GmbH. The full text is in the header of the script.
