# Q-Marauder user guide

[Hardware checklist and Windows setup on Valleytech](https://valleytechsolutions.tech/pages/q-marauder) · [Full bill of materials](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/BOM.md)

A Debian wireless lab and a 320 × 480 portrait touch console on Arduino UNO Q.
Choose the handheld TFT or an external monitor; both share one service and local
session archive. This is an alpha with a documented feature support matrix.

| Start here | Guide |
| --- | --- |
| See the UI and upstream acknowledgments | [Gallery and credits](https://github.com/valleytechsolutions/Q-Marauder/wiki/Gallery-and-credits) |
| Assemble and install | [Installation](https://github.com/valleytechsolutions/Q-Marauder/wiki/Installation) |
| Use the handheld | [Portrait touchscreen](https://github.com/valleytechsolutions/Q-Marauder/wiki/Portrait-touchscreen) |
| Scan, pair and inspect | [BLE Lab](https://github.com/valleytechsolutions/Q-Marauder/wiki/BLE-Lab) |
| Analyze saved Wi-Fi/BLE captures | [Wireshark and TShark](https://github.com/valleytechsolutions/Q-Marauder/wiki/Packet-analysis) |
| Run Nmap and network diagnostics | [Network tools](https://github.com/valleytechsolutions/Q-Marauder/wiki/Network-tools) |
| Build and launch saved assessments | [Saved workflows](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/WORKFLOWS.md) |
| Check Kali-style integration status | [Toolkit scope](https://github.com/valleytechsolutions/Q-Marauder/wiki/Kali-style-toolkit) |
| Use Raspyjack-inspired wireless tools | [Linux radio tools](https://github.com/valleytechsolutions/Q-Marauder/wiki/Linux-radio-tools) |
| Understand alerts | [Detection and capture](https://github.com/valleytechsolutions/Q-Marauder/wiki/Detection-and-capture) |
| Run scoped tests and check limits | [Active tests](https://github.com/valleytechsolutions/Q-Marauder/wiki/Active-tests) |
| Use an HDMI monitor | [Desktop lab](https://github.com/valleytechsolutions/Q-Marauder/wiki/Desktop-lab) |
| Choose a battery/UPS | [Power and BOM](https://github.com/valleytechsolutions/Q-Marauder/wiki/Power-and-BOM) |
| Fix common problems | [Troubleshooting](https://github.com/valleytechsolutions/Q-Marauder/wiki/Troubleshooting) |

<table>
  <tr><th>Portrait touchscreen</th><th>Desktop workspace</th></tr>
  <tr>
    <td><img src="https://github.com/valleytechsolutions/Q-Marauder/raw/branch/main/docs/images/tft/packet-tools.png" width="240" alt="Portrait packet-analysis menu rendered from the current firmware"></td>
    <td><img src="https://github.com/valleytechsolutions/Q-Marauder/raw/branch/main/docs/images/desktop-packet-analysis.png" width="680" alt="Running Q-Marauder browser workspace with TShark tools and a protocol report"></td>
  </tr>
</table>

The portrait image is rendered from the TFT firmware; the desktop image is an
actual browser screenshot. See the [UI gallery](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/GALLERY.md)
for more interface views and image provenance.

[Downloads](https://github.com/valleytechsolutions/Q-Marauder/releases) ·
[Feature support](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/BLE-PARITY.md) ·
[Source and issues](https://github.com/valleytechsolutions/Q-Marauder)

The MIT application uses independently implemented Linux backends. Upstream names
acknowledge inspiration; complete Marauder, ChimeraBLE and Unified Blue parity is
not claimed. Captures and device identifiers stay local unless you export/share them.
