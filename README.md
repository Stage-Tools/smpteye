# SMPTEye

**Multi-source SMPTE timecode monitor for live events.**

SMPTEye is a lightweight Windows application that reads SMPTE timecode from one or more sources simultaneously and displays them in a browser-based interface accessible from any device on the local network.

Supported inputs:

- **LTC**: Linear Timecode via audio input
- **MTC**: MIDI Timecode via a MIDI input port
- **Art-Net Timecode**: ArtTimeCode over the network, multiple streams at once
- **RTP-MIDI**: MTC over the network from an RTP-MIDI (AppleMIDI / Apple Network MIDI) session

## Download

Get the latest Windows installer and the user manual (PDF) from the [Releases](https://github.com/Stage-Tools/smpteye/releases/latest) page.

## Features

- **Multiple sources at once**: mix LTC, MTC, Art-Net and RTP-MIDI sources freely
- **Browser-based UI**: monitor from any device on the local network (laptop, tablet, phone)
- **Real-time audio level indicator** for LTC sources: visual signal quality feedback
- **Automatic frame rate detection**: 24, 25, 29.97 DF, 30 fps
- **Drop frame / non-drop frame detection**
- **Signal lost indicator**: the display holds the last received timecode value
- **Art-Net multi-stream**: several Art-Net sources at once, told apart by Stream ID, with per-source network interface and optional sender IP filter
- **RTP-MIDI**: connects to a remote session (host and port), receive only, several sessions in parallel, automatic reconnect
- **Configurable network interface and port** for the web server
- **Start with Windows**: autostart option for always-on setups
- **Persistent configuration**: sources and settings are saved across sessions

## Use cases

- Live show timecode monitoring at FOH or in the tech area
- Multi-source verification: check LTC, MTC, Art-Net and network MTC side by side
- Remote monitoring from a tablet or phone without dedicated hardware
- Timecode troubleshooting during rehearsals and load-in

## How to use

1. Run the installer (`SMPTEye_vX.Y.Z_Setup.exe`) and launch SMPTEye
2. Click **Open UI** in the launcher to open the interface in your browser
3. Click **+ Add source**, choose the source type and its settings, and click **Save**:
   - LTC / MTC: select the input device (and the channel, for LTC)
   - Art-Net: set the Stream ID, the network interface and, optionally, the sender IP
   - RTP-MIDI: enter the host and port (default 5004) of the remote RTP-MIDI session
4. Switch to the **Monitor** tab to view live timecode

From any other device on the same network, type the displayed IP address in a browser (e.g. `http://192.168.1.50:3000`).

See the user manual (PDF, attached to each release) for details and troubleshooting.

## System requirements

- Windows 10 / 11 (64-bit)
- Audio interface with line input (for LTC)
- MIDI interface or virtual MIDI port (for MTC)
- Network connection to the source (for Art-Net and RTP-MIDI)
- Any modern browser on any device in the same network

## Technical notes

- The web server runs on port 3000 by default; it can be changed from the PORT field in the launcher
- Art-Net Timecode is received on UDP port 6454; RTP-MIDI uses the session port and the one above it (e.g. 5004 and 5005)
- LTC processing has an inherent ~42 ms latency due to audio buffer processing: 1–2 frames behind MTC on the same signal is normal
- MTC quarter-frame timecode is compensated by two frames, so it shows the current frame
- 23.976 fps cannot be distinguished from 24 fps: this is a known limitation of the SMPTE standard, present in all professional hardware
- 29.97 NDF cannot be distinguished from 30 fps via LTC; 29.97 DF is shown as 30 fps DF
- Configuration is stored at `%APPDATA%\SMPTEye\config.json`

## Version

See the [Releases](https://github.com/Stage-Tools/smpteye/releases) page for the full version history.

---

Made by Riccardo Nessi · [Stage Tools](https://stage-tools.github.io/stagetools/)
