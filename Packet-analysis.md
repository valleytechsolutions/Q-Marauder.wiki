# Analyze saved captures with TShark and Wireshark

The portrait TFT and Q-Marauder Lab desktop share three **offline TShark** tools:
**Capture summary**, **Protocol breakdown** and **Packet list**. They read an
existing PCAP and save an analysis report. They do not start a receiver, transmit
probes, decrypt encrypted payloads or modify the original capture.

## Install or update

1. Complete the normal [installation](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/GETTING-STARTED.md). The current full Windows
   installer checks and installs Debian's `tshark` and `wireshark` packages.
2. Existing users: update both the Linux app and TFT with **Install-QMarauder.cmd**.
   If you previously skipped packages, run **scripts/Enable-NetworkTools.cmd**.
   Enter the board's Debian password in the local window if asked.
3. On the UNO Q itself, the equivalent dependency command is:

   ```sh
   cd ~/q-marauder
   sh scripts/install-network-tools.sh
   ```

The tested package is **4.4.18-0+deb13u1 on Debian arm64**. Package downloads need
Internet access and storage for Wireshark's libraries. The helper installs no Kali
repository, adds no user to the Wireshark group and requests no new dumpcap capture
privileges. Offline analysis runs as the regular board user. An administrator's
existing capture configuration is preserved.

## Make or choose a capture

Use an existing saved PCAP, or record one with **BLE Sniff PCAP** or **Wi-Fi PCAP**.
Those recording functions retain their own [helper and radio requirements](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/DETECTION.md).
The saved-file analysis does not need the original radio still attached.

**Saved captures** lists the newest 100 available, completed capture sessions,
including their type, timestamp, size and short identifier. An interrupted session
without a saved file is not offered. Selection is shared and saved across app
restarts. With no explicit selection, each analysis resolves the latest saved file
when the job starts. Selecting an unavailable/removed file produces an error;
it does not silently analyze a different file.

## Portrait touchscreen

1. Open **Home → Linux tools → Packet analysis**.
2. Tap **Saved captures**, tap a capture row, then **USE**. The menu subtitle shows
   its short identifier. This selection alone does not run analysis.
3. Tap **Capture summary**, **Protocol breakdown** or **Packet list**.
4. After the job finishes, tap a row for details. Use **PREV/NEXT** to page through
   the results and **BACK** to return. The display shortens long strings; the full
   decoded summary is retained in the JSON report.
5. On the next menu page, **Linux report** reopens the current result and **Saved
   Linux reports** reopens earlier analyses without running TShark again.

<img src="https://raw.githubusercontent.com/valleytechsolutions/Q-Marauder/main/docs/images/tft/packet-tools.png" width="256" alt="Portrait Packet analysis menu rendered from the actual firmware">

This is a software render of the sketch, not a physical TFT photograph.

## Desktop and browser workspace

Open **Lab → Saved capture analysis**, choose **PCAP source**, then select
**Show tools → Packets / TShark**. Run one of the three tools. The selected source
and results are the same ones available on the TFT.

- **Capture summary**: packet/file counts, time span, truncated-frame count,
  frames with expert messages and up to 50 decoded endpoints.
- **Protocol breakdown**: frames containing each decoded layer. A single packet
  can count in several layers, so totals are not mutually exclusive percentages.
- **Packet list**: frame number, time, protocol, length, endpoints and decoded
  information. The UI shows the first 200 frames; JSON includes every frame in the
  supported capture. Expert messages are decoder observations, not confirmed attacks.

**Download JSON** saves the full structured report. **Download source PCAP** saves
the original file for further inspection. Each report records the source session,
capture type/time and SHA-256 digest so it can be matched to its evidence.
Reports remain in the same local history as the other Linux tools.

![TShark packet tools and completed protocol breakdown in the desktop console](https://raw.githubusercontent.com/valleytechsolutions/Q-Marauder/main/docs/images/desktop-packet-analysis.png)

Actual browser capture of the shared workspace; not an HDMI hardware photograph.

## Full Wireshark on the UNO Q desktop

In the native **Applications → Q-Marauder Lab** window, click **Wireshark…** in the
header. Choose a PCAP/PCAPNG file and click **Open**. When a capture is selected in
Q-Marauder, the chooser preselects its file. Wireshark opens in its own native
window with name resolution disabled and the file loaded for offline inspection.
Q-Marauder remains available alongside it.

The native chooser accepts files up to 64 MiB. It does not import them into
Q-Marauder's capture archive. The browser-only view cannot start a desktop program
on the PC: download the PCAP and open it in your PC's Wireshark instead.
See [desktop setup](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/DESKTOP.md) for the monitor and powered-hub arrangement.

## Limits and validation

The shared TShark workflow accepts Q-Marauder's saved classic PCAP files, bounded
to **512 KiB and 2,000 frames**. Arbitrary uploads, PCAPNG import, custom display
filters, raw packet-tree/hex views on the TFT and decryption-key entry are not
implemented. Use full Wireshark for those inspection workflows.

Analysis uses a private temporary copy, disabled name resolution, a separate
configuration directory, a 30-second deadline and bounded output. Parse errors,
timeouts, missing columns or packet-count mismatches are visible failures rather
than successful empty reports. Capture timestamps can be irregular; the span is
the maximum timestamp minus the minimum, not continuous receiver coverage.

On the development board, TShark decoded a **46-packet HCI advertising capture**
and a **321-packet radiotap Wi-Fi capture**, including protocol/information columns.
All three report jobs, JSON exports, saved-report reopening and preservation of
source bytes passed. Wireshark also launched with a saved capture using Qt's
offscreen platform. This does not establish physical HDMI or native file-picker
acceptance. The owner confirmed capture selection and packet details on the
physical portrait TFT. See [validation](https://github.com/valleytechsolutions/Q-Marauder/blob/main/docs/VALIDATION.md).

The BLE file contains received HCI advertising events, not complete over-the-air
BLE connections. Wi-Fi captures cover only their recorded channels/window.
Analysis cannot recover traffic that the original receiver did not capture.

Sources: [TShark manual](https://www.wireshark.org/docs/man-pages/tshark.html),
[Wireshark manual](https://www.wireshark.org/docs/man-pages/wireshark.html).
