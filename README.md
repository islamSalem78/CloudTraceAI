![CloudTrace AI — Offline-first Cloud DFIR platform](assets/cover.png)

# CloudTrace AI

**Offline-first Cloud DFIR platform for Windows and Linux.** CloudTrace AI brings cloud log forensics, PCAP/network analysis, live host threat detection, static malware analysis, and tamper-evident chain of custody into one desktop workspace.

[![Release](https://img.shields.io/badge/release-v1.0.0-0ea5e9?style=flat-square)](https://github.com/islamSalem78/CloudTraceAI/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-22c55e?style=flat-square)](#download--installation)
[![Electron](https://img.shields.io/badge/Electron-33.4.11-47848f?style=flat-square&logo=electron&logoColor=white)](https://www.electronjs.org/)
[![React](https://img.shields.io/badge/React-18-61dafb?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Offline First](https://img.shields.io/badge/offline--first-no%20telemetry-8b5cf6?style=flat-square)](#privacy--security-design)

---

## Demo

[![CloudTrace AI demo — animated attack map preview](assets/demo.gif)](github.mp4)

▶ **[Watch the full walkthrough — github.mp4](github.mp4)** (2 min 33 s · 1080p30 · H.264/AAC)

The preview above plays automatically; click it to open the full narrated demo. The video walks through the built-in demo case **"Demo — leaked key — OBS exfiltration"**: an end-to-end investigation that correlates cloud audit logs, OBS access logs, and a suspicious executable into an animated, evidence-cited attack map (1,249 normalized events · 8 nodes · 7 links across six MITRE ATT&CK stages), followed by file analysis, PCAP forensics, reporting, and chain-of-custody verification.

---

## Why CloudTrace AI

Cloud and host incidents rarely live in a single data source. An attacker may use a leaked access key to escalate IAM privileges, upload a tool, collect data from object storage, and exfiltrate it — while the supporting network evidence sits in a PCAP and the binary sits on an endpoint.

CloudTrace AI was built to bring those layers together **on the analyst's machine**:

- **Offline by design** — no telemetry, no auto-updater, no background services, and no outbound connections unless the analyst explicitly opts in.
- **Evidence-first** — every finding is tied back to a raw event, file artifact, or network observation, and every evidence item is sealed with SHA-256.
- **No black boxes** — detections come from deterministic, inspectable rules with confidence levels and clear reasoning.
- **One workspace** — cases, evidence, analysis, attack map, timeline, reports, and custody trail in a single desktop app.

---

## Key Features

### Cloud Log Forensics
- Parses **Huawei Cloud CTS audit traces** and **OBS access logs** (JSON and JSONL, tolerant of field-name variations).
- Normalizes records into a unified event model and runs deterministic anomaly detectors:
  - first-seen actor on sensitive API
  - new source IP
  - off-hours activity
  - IAM permission changes
  - new resource outside baseline
  - object writes, object reads, and bulk reads
  - outbound data transfers
- Severity escalates when a rule fires repeatedly.

### PCAP / PcapNG Network Forensics
- **Streaming, bounded-memory parser** (4 MB high-water mark) designed for large captures; supports classic PCAP (LE/BE, µs/ns) and PcapNG.
- Ethernet II, 802.1Q VLAN, IPv4, and IPv6 flows.
- **Threat analytics:** C2 beacon detection (jitter/periodicity), SYN port-scan detection, DNS tunneling detection, suspicious-port and admin-exposure scoring, data-exfiltration transfer detection.
- **Protocol visibility:** DNS queries and A-record answers, HTTP Host/URI/User-Agent, TLS ClientHello SNI, ARP, DHCP, NBNS, NTLM (Type 3), and cleartext credentials from FTP/POP3/SMTP.
- **Asset discovery:** endpoint inventory with OUI vendor lookup, hostname discovery, user identification, talker profiling, and per-second traffic histogram.
- Malicious-IP scoring with confidence levels and IOC export (IPv4, domains, URLs).

### Live Host Threat Detection
- Enumerates processes on **Windows** (CIM/PowerShell) and **Linux** (`/proc`), including interactive process trees.
- Behavioral risk scoring based on suspicious names, paths, extensions, LOLBins, and command lines.
- **Module inspection (v2):** DLL side-loading candidates, Authenticode signature checks (Windows), writable-path modules, and selective SHA-256 hashing of flagged modules.
- Live network connection scoring and beacon-pattern detection on Windows and Linux.
- Process ↔ network ↔ file correlation, with an analyst trust allowlist to calibrate findings.
- Host verdict thresholds: **MALICIOUS ≥ 66**, **SUSPICIOUS ≥ 30**, **BENIGN < 30**.

### Persistence Hunter
- Scans 11 autostart/persistence artifact types:
  - **Windows:** Run/RunOnce registry keys, startup folders, auto-start services, scheduled tasks, WMI event subscriptions
  - **Linux:** cron, systemd units, XDG autostart entries, shell rc files, `rc.local`, init.d scripts
- Scores entries by location, writability, command-line indicators, and suspicious paths.
- Cross-checks persistence artifacts against live processes and network activity.

### Malware Analysis Lab (Static Only)
- Imports samples (EXE/DLL/ELF, up to 128 MB) into a **byte-exact, hash-sealed case vault** — samples are parsed, **never executed**.
- Signature-based identification (magic bytes/structure) with SHA-256, SHA-1, and MD5 hashes.
- Deep **PE static analysis:** sections and permissions, imports/exports, overlay, TLS callbacks, resources, certificate table presence, packer indicators, embedded-PE carving, and suspicious API combinations.
- **Heaven's Gate detection** (32-bit PE): direct-transition artifacts (W1–W3) and supporting indicators, with byte-level offsets and optional Capstone/objdump disassembly of candidate regions.
- Typed string/IOC extraction (IPv4, domains, URLs, paths, registry keys, mutexes, user agents, PowerShell/command-line patterns, base64 candidates).
- Versioned analysis reports bound into the custody chain; archive integrity verification.
- **VirusTotal hash intelligence (optional):** disabled by default; a lookup happens only when the analyst saves an API key **and** explicitly authorizes that specific analysis. Hashes only — sample content is never uploaded.
- Optional external tool probing (YARA, capa, FLOSS, Detect It Easy, Ghidra, binwalk, binutils); unavailable tools are reported honestly and results are never fabricated.

### Cross-Layer Correlation & Attack Map
- Joins PCAP findings, file analysis results, live processes, network connections, persistence artifacts, and cloud events into a unified timeline.
- Correlation rules include SHA-256 match, IP match, domain match, DNS resolution, PID match, name match, beacon match, HTTP Host, TLS SNI, and persistence links, each mapped to MITRE ATT&CK techniques.
- Produces an interactive **attack graph** (`@xyflow/react`) with replay, MITRE stage filters, confidence scoring, PNG export, and an investigation terminal where each narrative claim cites its source evidence (uncited claims are explicitly marked "Unconfirmed").

### Case Management, Chain of Custody & Reporting
- Create cases with targets and objectives; add file, log, and PCAP evidence.
- **SHA-256 integrity verification** on import and on every later access.
- **Hash-chained custody log** — every action is cryptographically bound to the previous record; tampering with evidence or reports is detectable.
- **PDF reports** (A4) covering findings, threats, persistence, and cross-layer correlation, with an optional live-scan section.
- **IOC export** in STIX (JSON) and CSV formats.

### Interface
Dedicated workspaces for Cases, Attack Map, Timeline, File Report, Evidence Log, Report & Custody, Overview, Processes, Network, Threat Detection, PCAP Forensics, Persistence Hunter, Malware Lab, Cross-Layer Correlator, and Settings. Localized interface with right-to-left (RTL) layout support.

---

## How It Works

| Stage | What happens |
|-------|--------------|
| **1. Intake** | Analyst creates a case and adds files, cloud logs, or captures through the native file dialog. |
| **2. Seal** | Each evidence item is copied into the case store, hashed with SHA-256, and recorded in the custody chain. |
| **3. Parse** | Cloud logs are normalized; PCAP/PcapNG is streamed and dissected; files are identified by structure and statically analyzed. |
| **4. Detect** | Anomaly detectors, YARA-style rules, capability inference, process/connection scoring, and persistence scoring produce ranked findings. |
| **5. Correlate** | The correlation engine links events, files, hosts, network indicators, and persistence into six MITRE ATT&CK stages with citations and confidence. |
| **6. Report & Verify** | The analyst reviews the attack map and timeline, exports a PDF report and STIX/CSV IOCs, and can re-verify hashes and the custody chain at any time. |

---

## Architecture

| Layer | Technology |
|-------|------------|
| Shell | Electron 33.4.11 |
| UI | React 18, Tailwind CSS, framer-motion, lucide-react |
| Attack graph | `@xyflow/react` |
| Analysis engine | Node.js (CommonJS), Python 3 adapter for optional Capstone disassembly |
| Storage | Local per-case store under the app's user-data directory, JSON + derived artifacts |
| Platforms | Windows x64 (portable ZIP), Linux x64 (AppImage, DEB) |

### Process model
- **Main process** (`electron/main.cjs`) hosts the entire DFIR engine: filesystem, process/network enumeration, PCAP parsing, cloud forensics, malware lab, custody, and reporting. It is exposed to the UI only through a fixed set of IPC handlers.
- **Renderer process** (React) renders the interface and has no direct Node.js access.
- **Preload** (`electron/preload.cjs`) exposes a narrow `window.api` bridge via `contextBridge`.
- Sandbox jobs use an opaque, engine-owned job handle; the renderer cannot select or name a provider.

### Engine modules

| Module | Responsibility |
|--------|----------------|
| `cloudForensics.cjs` | CTS/OBS parsing, event normalization, anomaly detection |
| `pcapForensics.cjs` | Streaming PCAP/PcapNG parser, protocol extraction, beacon/scan/tunnel/exfil detection, IP scoring |
| `fileForensics.cjs` | File type detection, PE parsing, entropy, strings, YARA-style rules, capabilities, IOC extraction |
| `processMonitor.cjs` / `networkMonitor.cjs` / `threatDetector.cjs` | Live host process/module/connection scoring and verdicts |
| `persistenceHunter.cjs` | Windows and Linux autostart enumeration and scoring |
| `correlation.cjs` / `crossLayer.cjs` | Incident reconstruction, MITRE ATT&CK mapping, cross-layer links and timeline |
| `malware/*` | Sample vault, identification, deep PE analysis, Heaven's Gate, string/IOC classification, optional VirusTotal, tool adapters |
| `malware/sandbox/*` | Sandbox policy, lifecycle, isolation checks, and VirtualBox capability provider (live detonation remains on the roadmap) |
| `custodyChain.cjs` / `store.cjs` / `validators.cjs` | Hash-chained custody, atomic case persistence, input validation, path containment |
| `reporting.cjs` | PDF report generation and STIX/CSV IOC export |
| `pipeline.cjs` / `scenario.cjs` / `selftest.cjs` | Case pipeline orchestration, built-in demo case, headless engine self-test |

---

## Privacy & Security Design

- **Offline-first:** all analysis runs locally. There is no telemetry, no auto-updater, and no background service.
- **Strict renderer boundary:** `contextIsolation: true`, `nodeIntegration: false`, a narrowly scoped preload bridge, and a Content-Security-Policy with `connect-src 'none'` for the UI.
- **External navigation locked down:** only VirusTotal report pages may be opened in the system browser; all other `window.open` requests are denied.
- **VirusTotal is opt-in twice:** the API key must be saved in Settings, and each analysis needs explicit per-analysis consent. Without both, no hash ever leaves the machine. The key is masked when read back to the renderer and never included in errors or results.
- **Input validation:** case and evidence identifiers are validated at the IPC boundary and again in the store; path joins are containment-checked.
- **Tamper-evident vault:** the sample vault rejects symlinks, writes atomically (temp file + rename), binds each analysis report hash into the custody chain, and verifies archive integrity on demand.
- **Honest capability reporting:** absent external tools (YARA, capa, FLOSS, VirtualBox, Python/Capstone) are reported as unavailable rather than simulated.

---

## Download & Installation

All binaries are attached to **[GitHub Releases](https://github.com/islamSalem78/CloudTraceAI/releases/latest)** (not stored in Git).

| Platform | File | Size |
|----------|------|------|
| Windows x64 (portable) | [`CloudTrace.AI-1.0.0-win.zip`](https://github.com/islamSalem78/CloudTraceAI/releases/download/v1.0.0/CloudTrace.AI-1.0.0-win.zip) | 106 MB |
| Linux x64 (AppImage) | [`CloudTrace.AI-1.0.0.AppImage`](https://github.com/islamSalem78/CloudTraceAI/releases/download/v1.0.0/CloudTrace.AI-1.0.0.AppImage) | 103 MB |
| Debian / Ubuntu (amd64) | [`cloudtrace-ai_1.0.0_amd64.deb`](https://github.com/islamSalem78/CloudTraceAI/releases/download/v1.0.0/cloudtrace-ai_1.0.0_amd64.deb) | 72 MB |

### Windows
1. Download and extract `CloudTrace.AI-1.0.0-win.zip` to a local drive.
2. Run `CloudTrace AI.exe`. First launch may take 15–40 seconds while Chromium unpacks.
3. The build is unsigned, so SmartScreen may prompt: **More info → Run anyway**.

No installation is required — everything runs from the extracted folder.

### Linux (AppImage)
```bash
chmod +x "CloudTrace.AI-1.0.0.AppImage"
./"CloudTrace.AI-1.0.0.AppImage"
```
Requires `libfuse2`. If your distribution does not provide it:
```bash
./"CloudTrace.AI-1.0.0.AppImage" --appimage-extract-and-run
```

### Linux (DEB)
```bash
sudo apt install ./cloudtrace-ai_1.0.0_amd64.deb
```

### Requirements
- 64-bit Windows 10/11 or a 64-bit Linux desktop.
- Linux AppImage needs FUSE 2 (`libfuse2`); the DEB pulls its runtime dependencies automatically.
- Optional: Python 3 + Capstone (or `objdump`) for disassembling Heaven's Gate candidate regions; VirtualBox (`VBoxManage`) is detected by the sandbox capability probe.

### Verify downloads
`SHA256SUMS.txt` is published with each release.

| File | SHA-256 |
|------|---------|
| `CloudTrace.AI-1.0.0-win.zip` | `f418be0101921b7df57f0c36b51f9aeb2ccffa9843ad3934ce9290d8965a8bb5` |
| `CloudTrace.AI-1.0.0.AppImage` | `45a3e35b4f717f50dc85042b81816140462aa1f680c52f83cf1881598de8d966` |
| `cloudtrace-ai_1.0.0_amd64.deb` | `329ec4bfd58884eec3218dd419cff56da7cef52a94f5f295780cd166bd58bff9` |

---

## Repository Layout

```
CloudTraceAI/
├── README.md               # Documentation (this file)
├── README.txt              # Plain-text quick start
├── github.mp4              # Full demo walkthrough (2:33, 1080p)
├── assets/
│   ├── cover.png           # Repository cover banner (1600×800)
│   ├── demo.gif            # Autoplaying attack-map preview (6.6 s)
│   └── social-preview.png  # Social preview card (1280×640)
└── .gitignore
```

Release builds (`Windows/`, `Linux/`) and local tooling configuration are excluded from version control; installers are distributed through GitHub Releases.

---

## Roadmap

- [x] Cloud log forensics (Huawei Cloud CTS + OBS)
- [x] PCAP/PcapNG network forensics
- [x] Live host threat detection (Windows + Linux)
- [x] Persistence hunter
- [x] Static malware analysis lab
- [x] Cross-layer correlation and attack map
- [x] Chain of custody, tamper detection, PDF reporting, STIX/CSV IOC export
- [ ] Live cloud API connectors (AWS / Azure / GCP)
- [ ] Isolated dynamic sandbox detonation (framework and VirtualBox probe exist; guest execution is intentionally blocked in 1.0.0)
- [ ] Multi-case collaboration

---

## Responsible Use

CloudTrace AI is intended for **authorized digital forensics, incident response, and defensive security work**. Only analyze systems, logs, captures, and samples you own or are explicitly permitted to investigate. Never execute untrusted samples outside an approved, isolated environment.

---

## Credits & Notices

- **Developed by:** CloudTrace AI Team — Huawei Academy, Delta University.
- **Bundled components:** Electron and Chromium are distributed under their own licenses; see `LICENSE.electron.txt` and `LICENSES.chromium.html` inside the Windows release package.
- **License:** CloudTrace AI v1.0.0 is distributed as compiled release builds. This repository does not grant an open-source license to the application; third-party components remain under their respective licenses.
