# Kali-style tools on Q-Marauder

The release scope is **network, Wi-Fi and Bluetooth**, shared between the portrait
touchscreen and native Debian desktop app. Tools run on Arduino's supported Debian
image. We install individual compatible Debian packages; we do not add Kali package
repositories, replace the board kernel or claim to ship Kali Linux.

Kali's official [Top 10 metapackage](https://www.kali.org/tools/kali-meta/#kali-tools-top10)
is our reference for widely recognized tools, not measured usage statistics. On
October 18, 2026 it lists Aircrack-ng, Burp Suite, Hydra, John, Metasploit, NetExec,
Nmap, Responder, SQLmap and Wireshark. Tool inclusion there does not establish
UNO Q compatibility or Q-Marauder integration.

## Shared handheld and desktop workflows

| Project / tool | Current Q-Marauder support | Remaining work |
| --- | --- | --- |
| [Nmap](https://nmap.org/) | **Integrated and board-tested:** IPv4 discovery, top-100 TCP connect scan and light service detection. Target keypad, host selection, report history and JSON export. | IPv6, DNS targets, custom port profiles and additional scan types. See [how-to](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/NETWORK-TOOLS.md). |
| [BlueZ](https://www.bluez.org/) | **Integrated:** BLE discovery, pairing, GATT workflows, controller/cache reports and BR/EDR discovery. Existing device tests include the owner's Flipper. | Positive Classic discovery/SDP tests, emulation/proxy and wider device coverage. [BLE status](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/BLE-PARITY.md). |
| [NetworkManager](https://networkmanager.dev/) / [iw](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html) | **Integrated:** AP surveys, security/channel summaries, changes between surveys and radio diagnostics. | These are managed-radio observations; they do not supply full monitor/injection capability. |
| [iputils](https://github.com/iputils/iputils) / [iproute2](https://www.kernel.org/pub/linux/utils/net/iproute2/) | **Integrated and board-tested:** Ping, IPv4 routing table and neighbor cache. | DNS, route tracing and socket inventory are sensible next additions. |
| [Wireshark / TShark](https://www.wireshark.org/) | **Integrated:** three shared offline TShark profiles, saved-capture selection, protocol/packet reports, history and exports. Native app includes a Wireshark file launcher. | Board-tested with BLE HCI and Wi-Fi radiotap captures; TFT capture selection/details confirmed. Physical native file-picker/HDMI acceptance remains. Shared custom filters and PCAPNG import are not implemented. [How-to](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/PACKET-ANALYSIS.md). |
| [tcpdump](https://www.tcpdump.org/) | **Not integrated as a command backend.** Existing bounded capture uses Q-Marauder's own helper. | Managed-interface capture profiles and shared packet summaries, with explicit interface selection. |
| [Aircrack-ng](https://www.aircrack-ng.org/) | **Research/validation dependency only.** Its toolkit is not exposed as a complete app workflow. | Capture preparation, offline analysis and any active-radio workflows need separate integration and adapter tests. Injection is unverified on this build. |
| [Kismet](https://www.kismetwireless.net/) | **Planned.** | Data-source support, package/build validation, local event integration, resource limits and TFT summaries. |
| [Bettercap](https://www.bettercap.org/) | **Planned.** | Module selection, target/interface controls, cleanup and report adapters; no arbitrary caplet execution is currently exposed. |
| [arp-scan](https://github.com/royhills/arp-scan) | **Planned.** | Local-segment discovery with explicit interface and appropriate privileges; the current neighbor cache does not replace it. |

Burp Suite, Hydra, John, Metasploit, NetExec, Responder and SQLmap are **not included**
in this first scope. Web/password-auditing workflows and broad exploitation or
credential-testing modules need their own integration and validation. RFID, NFC,
sub-GHz and SDR are also outside this release's selected scope.

## What “available on both screens” means

Each integrated job has one backend, a selected target/adapter, a bounded run,
structured results and local history. The desktop provides richer detail and export
controls. The 320 × 480 TFT provides direct-touch menus, target input, paginated
results and saved-report access. It does not try to display a full terminal or a
desktop packet inspector at unreadable scale.

The existing **Q-Marauder Lab** launcher is installed automatically. It opens the
complete shared workspace in a native GTK/WebKit window and starts the local
service on demand. [Desktop setup](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/DESKTOP.md) covers the monitor/hub arrangement;
physical HDMI testing is still outstanding. Closing the window leaves the backend
available to the handheld.

## Rollout order

1. **Delivered:** native Nmap/network profiles alongside the existing Wi-Fi/BLE workflows.
2. **Delivered:** saved-PCAP analysis with TShark and a native Wireshark launcher. Complete physical desktop acceptance next.
3. Add DNS, route tracing and selected-interface LAN discovery.
4. Add further Wi-Fi backends only after monitor reception, injection and cleanup
   are demonstrated on supported adapters. Keep their evidence separate.

Status labels must describe implemented behavior and tested hardware. Installing a
package, adding a menu label or naming an upstream project is not a completed port.
Kali's [metapackage guide](https://www.kali.org/docs/general-use/metapackages/) and
[tool registry](https://www.kali.org/tools/all-tools/) are discovery references;
each dependency retains its own license and upstream credit.
