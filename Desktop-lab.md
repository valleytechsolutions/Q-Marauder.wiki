# Desktop lab

![Q-Marauder Lab workspace](https://raw.githubusercontent.com/valleytechsolutions/Q-Marauder/main/docs/images/desktop-lab.jpg)

The Debian installer adds **Q-Marauder Lab** to the Applications menu. Connect an
HDMI monitor through a powered USB-C hub supporting DisplayPort Alt Mode, attach a
keyboard/mouse, sign into XFCE, then open the app.

```sh
~/.local/bin/q-marauder desktop
```

It reuses the local service or starts it on demand and opens a Chromium application
window. The Lab workspace contains radio recon, BLE reverse engineering, lab radio
tests, detector modes and evidence exports. It shares settings and jobs with the
portrait display. Closing the window leaves the service running for the TFT.

The development board already has XFCE and Chromium. The launcher and workspace
are installed; physical HDMI/hub validation is still outstanding.

**Changing USB arrangements matters:** unplugging the PC cable removes ADB and
the PC-forwarded Alfa. A standalone desk setup needs the radio directly on the
powered hub and its interface/profile rechecked.

[Detailed desktop and hub guide](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/DESKTOP.md) ·
[Power choices](https://github.com/valleytechsolutions/Q-Marauder/wiki/Power-and-BOM)

## Native network tools

The current installer checks Nmap, Ping, iproute2 and GTK/WebKit desktop dependencies.
On the TFT, use **Linux tools → Network tools**; on the desktop, use **Lab → Linux security tools**.
The target keypad and Nmap results were confirmed on the physical TFT.
[Network how-to](https://github.com/valleytechsolutions/Q-Marauder/wiki/Network-tools) ·
[Current Kali-style scope](https://github.com/valleytechsolutions/Q-Marauder/wiki/Kali-style-toolkit).

## Saved capture analysis

The current installer includes Debian TShark and Wireshark. Update both the app
and TFT; existing installations can add missing packages using
**scripts/Enable-NetworkTools.cmd**.

On the TFT, open **Linux tools → Packet analysis → Saved captures**, choose a
capture and tap **USE**. Run Capture summary, Protocol breakdown or Packet list;
tap result rows for details. The owner confirmed selection/details on the physical
screen. On the desktop, choose **PCAP source** and **Show tools → Packets / TShark**.
The native Debian app's **Wireshark…** header button opens the full inspector.
Physical native file-picker/HDMI acceptance remains outstanding.

[Step-by-step how-to, limits and validation](https://github.com/valleytechsolutions/Q-Marauder/wiki/Packet-analysis) ·
[Updated UI gallery](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/GALLERY.md) · [Project credits](https://github.com/valleytechsolutions/Q-Marauder/blob/main/CREDITS.md).
