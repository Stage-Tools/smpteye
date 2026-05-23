SMPTEye
Multi-source SMPTE timecode monitor for live events.
SMPTEye is a lightweight Windows application that reads LTC (Linear Timecode via audio input) and MTC (MIDI Timecode via MIDI input) from one or more sources simultaneously and displays them in a browser-based interface accessible from any device on the local network.

Features

Simultaneous LTC and MTC monitoring — multiple sources at once
Browser-based UI — monitor from any device on the local network (laptop, tablet, phone)
Real-time audio level indicator for LTC sources — visual signal quality feedback
Automatic frame rate detection — 24, 25, 29.97 DF/NDF, 30 fps
Drop frame / non-drop frame detection
Signal lost indicator — display holds last received timecode value
Configurable network interface — choose which NIC the server listens on
Start with Windows — autostart option for always-on setups
Persistent configuration — sources and settings are saved across sessions

Use cases

Live show timecode monitoring at FOH or in the tech area
Multi-source verification — check LTC and MTC simultaneously
Remote monitoring from a tablet or phone without dedicated hardware
Timecode troubleshooting during rehearsals and load-in

How to use

Launch SMPTEye.exe
Click Open UI to open the interface in your browser
Go to the Sources tab and click + Add source
Select the source type (LTC or MTC), choose the input device, and click Save
Switch to the Monitor tab to view live timecode

From any other device on the same network, type the displayed IP address in a browser (e.g. http://192.168.1.50:3000).
System requirements

Windows 10 / 11 (64-bit)
Audio interface with line input (for LTC)
MIDI interface or virtual MIDI port (for MTC)
Any modern browser on any device in the same network

Technical notes

The web server runs on port 3000 by default. Configurable via config.json if the port is in use
LTC processing has an inherent ~42 ms latency due to audio buffer processing — 1–2 frames behind MTC on the same signal is normal
23.976 fps cannot be distinguished from 24 fps — this is a known limitation of the SMPTE standard, present in all professional hardware
29.97 NDF cannot be distinguished from 30 fps via LTC
Configuration is stored at %APPDATA%\SMPTEye\config.json

Version
See the Releases tab for the full version history.

Made by Riccardo Nessi — Stage Tools
