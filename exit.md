# exit

Category: system

Summary: Close the terminal (USB detaches); the device and background tasks keep running

Usage:

```
exit
```

Manual:

```
DESCRIPTION
    Closes your terminal without touching the device: nothing is stopped
    or powered down, so background tasks (arpspoof, responder, pcap,
    wireguard, socks5) keep running. Unlike 'reboot', it does not restart
    anything.

    The device cannot close a program on your PC, so it makes the host
    see the USB cable being pulled: the serial port disappears, your
    terminal (miniterm, PuTTY, ...) ends and you are back at your shell.
    Power is not cut. About two seconds later the port comes back on its
    own; open the terminal again to start a new session (banner and
    prompt).

    'exit' is refused while the SD card is exported to the host ('mount'),
    because detaching then would be an unplug without eject. Run
    'unmount' first.

    In a script ('run <file>' or /autorun.txt), 'exit' also stops the
    script, so an autorun can start its tasks and then release the
    terminal.

EXAMPLE
    root@espjack# exit
    logout
    USB console detached. The device keeps running, including background tasks.
    Reconnect your terminal to start a new session.
    (the terminal closes; reopen it to get the banner and a fresh prompt)
```
