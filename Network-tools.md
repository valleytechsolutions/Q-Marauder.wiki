# Native Nmap and network tools

Nmap runs on the UNO Q's Debian processor. The portrait TFT and **Q-Marauder Lab**
desktop application control the same jobs, saved target and report history. There
is no separate Nmap build running inside the display microcontroller.

## Install

The current **Install-QMarauder.cmd** checks and installs Nmap, iputils-ping,
iproute2, TShark/Wireshark and the GTK/WebKit bindings for the desktop app. Debian may ask for the
board password in the installer window. Internet access is needed for missing
packages. Existing installed packages are kept; this is not a distribution upgrade.

For an existing Q-Marauder installation, update the application and TFT, then run
**scripts/Enable-NetworkTools.cmd** once. On the board itself:

```sh
cd ~/q-marauder
sh scripts/install-network-tools.sh
```

Advanced Windows installation can use `scripts/Install-Windows.ps1 -SkipNetworkTools`
to defer these packages. Missing commands produce an explicit error in both UIs.
The package helper installs no capture permissions and changes no radio settings.

## Portrait TFT

1. Open **Home → Linux tools → Network tools**.
2. Tap **Network target**. Use **CLEAR**, type an IPv4 address, then **SAVE**.
   The saved target appears below the menu title. `127.0.0.1` tests the UNO Q itself.
3. Tap **Nmap host discovery**, **Nmap TCP ports** or **Nmap service versions**.
   The result page updates when the job finishes. Tap a row to read its details.
4. A host row offers **USE** to make that address the shared target. Port rows show
   state, service and detection evidence. Use Back to return to the network menu.
5. Use **NEXT** for Ping, routing table and neighbor cache. **Linux report** reopens
   the current report; **Saved Linux reports** reopens earlier jobs without rescanning.

<table><tr><th>Network menu</th><th>Finger-sized target keypad</th></tr><tr>
<td><img src="https://raw.githubusercontent.com/valleytechsolutions/Q-Marauder/main/docs/images/tft/network-tools.png" width="256" alt="Native portrait network tools menu"></td>
<td><img src="https://raw.githubusercontent.com/valleytechsolutions/Q-Marauder/main/docs/images/tft/network-target.png" width="256" alt="Portrait IPv4 target keypad"></td>
</tr></table>

These images are renders of the actual sketch drawing code, not photographs.

## Desktop application

Connect the supported display/hub arrangement, sign into Debian and open
**Applications → Q-Marauder Lab**. In **Lab → Linux security tools**, select
**Show tools → Network / Nmap**. Save a target, run a tool and inspect its report.
**Use host** selects an observed host. **Download JSON** exports the complete
structured report; saved report history is shared with the TFT.

The same workspace is available through the PC's USB-forwarded console. See the
[desktop guide](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/DESKTOP.md) for native app dependencies and hardware validation limits.

## Included profiles

| Tool | Behavior | Limits and interpretation |
| --- | --- | --- |
| Nmap host discovery | Unprivileged TCP host probes; one host or CIDR | IPv4 only, at most /24 (256 addresses). Unresponsive hosts can be missed. |
| Nmap TCP ports | TCP connect scan of the 100 most common ports | One IPv4 host. `-Pn` assumes the host is up; port responses are the evidence. |
| Nmap service versions | Same ports plus light service probes | A detected product/version is an estimate, not proof of a vulnerability. |
| Ping host | Three ICMP echo requests | One IPv4 host, eight-second window. No replies does not prove absence. |
| Routing table | Current IPv4 routes, interfaces and gateways | Read-only snapshot; no routes changed. |
| Neighbor cache | Cached IPv4 neighbors and link addresses | Read-only; entries may be stale and are not a fresh LAN scan. |

The Nmap jobs run as the regular board user with fixed argument lists, one retry,
45-second host timeout and 90-second overall deadline. A timeout is reported as
incomplete/error, not successful coverage. Host discovery uses Nmap's unprivileged
TCP probes on ports 80/443. No hostnames, IPv6, arbitrary options, NSE scripts,
UDP or privileged SYN scan profiles are exposed in this first release.

Use targets you own or have permission to test. Network tools use Debian's current
routing configuration; the onboard managed Wi-Fi connection is enough for these
TCP/IP jobs. They do not require monitor mode or the Alfa adapter. Wi-Fi frame
capture and injection have separate [hardware requirements](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/USB-RADIO.md).

## Verification

On October 18, 2026, Debian Nmap 7.95 completed all three profiles against the UNO Q's
loopback address and identified its open SSH port. Ping, route and neighbor reports,
JSON exports and saved-report reopen also passed. Protocol 12 restored the saved
display profile after an MCU reset. The owner confirmed Nmap results and the target
keypad on the physical portrait TFT. See [validation](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/VALIDATION.md) for remaining limits.

Sources: [Nmap installation](https://nmap.org/book/install.html),
[host discovery](https://nmap.org/book/man-host-discovery.html),
[TCP connect scanning](https://nmap.org/book/man-port-scanning-techniques.html).
