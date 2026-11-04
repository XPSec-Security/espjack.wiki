# help

Category: system

Summary: List all commands, or show one command's usage and options

Usage:

```
help [command]
```

Manual:

```
DESCRIPTION
    With no argument, lists every command grouped by category. With a
    command name, prints that command's usage and its options or
    subcommands - the same as '<command> -h'. The description and example
    output of every command are on this wiki.

EXAMPLES
    root@espjack# help

    Available commands (use '<command> -h' for details):

    network:
      wifi         WiFi scanning and connection
      download     HTTP(S) GET a file straight to the SD card

    recon:
      portscan     TCP port scan (connect/banner/version)
      ...

    root@espjack# help arpscan
    (prints the arpscan usage and options)
```
