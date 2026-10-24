# Installation

[Hardware checklist and Windows setup on Valleytech](https://valleytechsolutions.tech/pages/q-marauder) · [Full bill of materials](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/BOM.md)

Q-Marauder installs on Arduino's existing Debian system and uploads a separate
MCU sketch for the TFT. It does **not** erase the OS or use ESP32 flash offsets.

1. With power off, fit the supported parallel dual-header 3.5-inch UNO shield.
2. Complete Arduino App Lab's initial UNO Q setup and Wi-Fi configuration.
3. Download the latest [release ZIP](https://github.com/valleytechsolutions/Q-Marauder/releases) and Extract All.
4. Put Google's Platform-Tools in `.tools/platform-tools`, or use an installed `adb`.
5. Connect the board directly to the Windows PC with a data-capable USB cable.
6. Double-click `Install-QMarauder.cmd`. Keep power connected through the build and upload.
7. Hold USB at the bottom. The BWM logo and animated loader open the menu without
   setup taps. Saved touch settings restore silently; manual adjustment is in Settings.
8. Core/BLE/network dependencies, BLE capture helper and boot startup are included.
   The combined installer uses one administrator stage; no password per tool or boot.
9. For Wi-Fi monitor jobs, attach a supported radio and choose **2** in `scripts/Enable-LabRadio.cmd`
    launcher to select your adapter and authorized AP; enter the Debian password locally.

The display uploader accepts the tested **Zephyr 0.11.0-rc5** core. It stops if the
core differs; do not force a runtime downgrade. The installer saves a full MCU
recovery backup on the board and retains prior Linux application revisions.

For an application-only update from PowerShell in the extracted source folder:

```powershell
.\scripts\Install-Windows.ps1 -AppOnly
```

The Windows installer enables standalone boot. After power-up, wait for the green
connection dot and use the touchscreen; `Start-QMarauder.cmd` is only needed to
reopen the PC browser. Older installations can run `Repair-Startup.cmd` once to
update the Linux app and enable its boot service, without reflashing the display.
BACK from a results screen stops its job; another task starts after radio cleanup.

**Home → Saved workflows** launches editable Radio, Host and Bluetooth recipes.
Configure the ordered steps in **Lab → Saved workflows** in the browser, then run
them from either UI. Completed steps survive cancellation and service restarts.
[Workflow guide](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/WORKFLOWS.md).

When installed packages and service definitions are already current, an app update
reuses the existing boot service without administrator authentication. New system
packages or service changes can still require one password at setup time.

The OUI database downloads once if absent. Offline installation still runs scans
without vendor lookup; see [OUI instructions](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/OUI.md).

[Illustrated full guide and recovery](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/GETTING-STARTED.md) ·
[Browser installer assessment](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/WEB-INSTALLER.md)

A WebUSB/ADB installer is technically a possible future frontend after first-board
setup. No browser-only UNO Q OS flasher is shipped in this release.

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
