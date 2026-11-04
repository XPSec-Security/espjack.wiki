# portscan

Category: recon

Summary: TCP port scan (connect/banner/version, or SYN with -s)

Usage:

```
portscan <target>[/prefix] [-p a-b] [-top] [-s] [-m 0|1|2] [-t ms]
```

Manual:

```
DESCRIPTION
    By default a TCP connect scan: the port list is split across 6
    parallel workers, and open ports can also be probed for a banner and a
    service version. With -s it runs a SYN (half-open) scan instead: it
    sends one SYN per port and classifies the reply, never completing the
    handshake. With a /prefix, every host in the range is scanned, one
    host after another.

    SYN scan results: SYN/ACK = open, RST = closed, no reply = filtered.
    A host firewall that silently drops probes to closed ports (Windows
    Firewall does) makes those ports read as filtered, not closed. SYN
    mode lists the open ports and the SERVICE guessed from the port
    number; it grabs no banner and detects no version. In a range sweep,
    on-link hosts that never answer ARP are skipped.

OPTIONS
    <target>[/prefix]  One host (192.168.1.10) or a range
                       (192.168.1.0/24). Prefix /20 to /32.
    -p <start-end>     Port range. Default 1-1024. One port: -p 80-80.
    -top               Scan a built-in list of 54 common ports instead.
    -s, --syn          SYN scan (half-open): sends a SYN and reads the
                       reply, never completing the handshake. Lists open
                       ports and counts closed (RST) and filtered (no
                       reply). No banner or version; -m is ignored.
    -m <0|1|2>         Connect scan: 0 = open/closed only, 1 = also grab
                       the banner, 2 = banner + version (default).
    -t <ms>            Connect scan: timeout per port. SYN scan: how long
                       to wait for late replies. Default 400.

EXAMPLES
    root@espjack# portscan 192.168.1.10 -top
    Scanning... (Ctrl+C to stop)
      [########################] 100%

    3 open port(s):
    IP               PORT     SERVICE          VERSION/BANNER
    192.168.1.10     22       ssh              SSH-2.0-OpenSSH_8.9p1 Ubuntu-3ubuntu0.6
    192.168.1.10     80       http             nginx/1.18.0 (Ubuntu)
    192.168.1.10     445      smb              

    root@espjack# portscan 192.168.1.0/28 -p 80-80 -m 0
    Scanning range... (Ctrl+C to stop)
      [########################] 100%

    2 open port(s):
    IP               PORT     SERVICE          VERSION/BANNER
    192.168.1.1      80       http             
    192.168.1.10     80       http             

    root@espjack# portscan 192.168.1.105 -p 1-1024 -s
    SYN scan... (Ctrl+C to stop)
      [########################] 100%

    2 open port(s):
    IP               PORT     SERVICE          VERSION/BANNER
    192.168.1.105    135      msrpc
    192.168.1.105    445      smb

    2 open, 0 closed (RST), 1022 filtered (no reply)
```
