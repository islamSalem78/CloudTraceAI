CloudTrace AI 1.0.0 — Linux release (AppImage + DEB)
Build date: 2026-11-08 · Engine: Electron 33.4.11

Downloads: https://github.com/islamSalem78/CloudTraceAI/releases/latest

1) How to run on LINUX

Option A — AppImage (no install, any distribution):
  chmod +x "CloudTrace.AI-1.0.0.AppImage"
  ./"CloudTrace.AI-1.0.0.AppImage"
  (requires libfuse2; if your distribution lacks it:
   ./"CloudTrace.AI-1.0.0.AppImage" --appimage-extract-and-run)

Option B — Debian / Ubuntu:
  sudo apt install ./cloudtrace-ai_1.0.0_amd64.deb

2) What this app is

CloudTrace AI is a Cloud DFIR platform for Huawei Cloud ECS, RDS, and
ModelArts:
- cloud log forensics (Huawei Cloud CTS traces for ECS, RDS, ModelArts,
  and other services, plus OBS access logs)
- PCAP / PcapNG network forensics (beacons, scans, DNS tunneling,
  credentials, endpoints, IOCs)
- live host threat detection (processes, modules, network, persistence)
- static malware analysis lab (PE/ELF analysis, Heaven's Gate detection,
  strings/IOC extraction, optional VirusTotal hash intelligence)
- cross-layer correlation with an animated attack map
- tamper-evident case management, SHA-256 chain of custody, PDF reports
  and STIX/CSV IOC export

3) Privacy

Everything runs locally on your machine. Zero data leaves the device
unless YOU store a VirusTotal API key in Settings AND tick the
per-analysis consent box for a specific analysis.

4) Integrity

Electron 33.4.11 · No auto-updater, no telemetry, no background services.
See README.md for the full documentation.
