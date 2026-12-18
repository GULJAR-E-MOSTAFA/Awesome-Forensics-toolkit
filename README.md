<div align="center">

# 🕵️‍♂️ CTF Forensics Toolkit

### Command-first reference for Digital Forensics & Media/Metadata CTF challenges

*Know exactly what to run next — from `file` to flag.*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#-contributing)
[![Maintained](https://img.shields.io/badge/Maintained-yes-success.svg)](#)
[![Scope](https://img.shields.io/badge/Scope-CTF%20%2F%20Authorized%20Use%20Only-blue)](#-legal--scope)
[![Awesome](https://img.shields.io/badge/Awesome-%F0%9F%94%A5-black)](#)

<p>
<a href="#-quick-start">Quick Start</a> •
<a href="#-topics">Topics</a> •
<a href="#-core-workflow">Workflow</a> •
<a href="#-tool-arsenal">Tools</a> •
<a href="#-contributing">Contributing</a>
</p>

</div>

---

> ⚠️ **Legal & Scope**: Everything here targets CTF competitions and evidence/systems you own or are explicitly authorized to analyze. Do not use these techniques against systems or data you don't have permission to access.

## ✨ Why This Repo

Most forensics cheatsheets are walls of commands with no order. This one is split into **topics and subtopics**, so you can jump straight to the one page that answers your current question instead of scrolling a 10,000-word file.

| | |
|---|---|
| 🧩 **Command-first** | Every technique comes with the exact CLI invocation, not just a tool name |
| 🗂️ **Topic ▸ Subtopic** | Each subtopic is its own short file with a "next step" link at the bottom |
| 🧭 **Workflow-ordered** | Structured around *Identify → Preserve → Acquire → Analyze → Timeline → Report* |
| 🖥️ **OS-complete** | Full Windows artifact map (registry, event logs, SRUM, shellbags) + Linux equivalents |
| 🎧 **Media-complete** | Image/audio/video/text steganography, EXIF/GPS, and GEOINT in one place |

## 🚀 Quick Start

The first five commands to run on **any** unidentified CTF file:

```bash
file target
exiftool target
strings -n 6 target | grep -iE "flag|ctf|\{"
binwalk target
xxd target | head
```

Then open the topic below that matches your file type.

## 📂 Topics

### 💽 Topic 1 — [Disk & Host Forensics](docs/01-disk-host-forensics/README.md)
Evidence handling through full host artifact analysis.

| # | Subtopic |
|---|---|
| 00 | [Core Workflow](docs/01-disk-host-forensics/00-core-workflow.md) |
| 01 | [Tool Setup](docs/01-disk-host-forensics/01-tool-setup.md) |
| 02 | [Evidence Acquisition & Integrity](docs/01-disk-host-forensics/02-evidence-acquisition.md) |
| 03 | [Disk Image Analysis](docs/01-disk-host-forensics/03-disk-image-analysis.md) |
| 04 | [File Carving & Recovery](docs/01-disk-host-forensics/04-file-carving.md) |
| 05 | [Timeline Analysis](docs/01-disk-host-forensics/05-timeline-analysis.md) |
| 06 | [Windows Artifacts](docs/01-disk-host-forensics/06-windows-artifacts.md) |
| 07 | [Linux Artifacts](docs/01-disk-host-forensics/07-linux-artifacts.md) |

### 🎧 Topic 2 — [Media & Metadata Forensics](docs/02-media-metadata-forensics/README.md)
Photo, audio, video, text steganography, document metadata, and geolocation.

| # | Subtopic |
|---|---|
| 01 | [Image Forensics](docs/02-media-metadata-forensics/01-image-forensics.md) |
| 02 | [Audio Forensics](docs/02-media-metadata-forensics/02-audio-forensics.md) |
| 03 | [Video Forensics](docs/02-media-metadata-forensics/03-video-forensics.md) |
| 04 | [Text & Plaintext Stego](docs/02-media-metadata-forensics/04-text-stego.md) |
| 05 | [Document & Generic Metadata](docs/02-media-metadata-forensics/05-document-metadata.md) |
| 06 | [Geolocation / GEOINT](docs/02-media-metadata-forensics/06-geolocation-osint.md) |
| 07 | [Decision Tree](docs/02-media-metadata-forensics/07-decision-tree.md) |

## 🧭 Core Workflow

```mermaid
flowchart LR
    A[Identify] --> B[Preserve]
    B --> C[Acquire]
    C --> D[Analyze]
    D --> E[Timeline]
    E --> F[Report]
```

1. **Identify** — what evidence exists (disk image, RAM dump, pcap, log, mobile backup, file)
2. **Preserve** — keep the original untouched, hash it, work only on a copy
3. **Acquire** — image/dump in a read-only manner
4. **Analyze** — file system, memory, network, logs, artifacts
5. **Timeline** — arrange events chronologically
6. **Report** — document findings, methods, commands, and hashes

## 🗂 Repository Structure

```
ctf-forensics-toolkit/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── .github/ISSUE_TEMPLATE/
└── docs/
    ├── 01-disk-host-forensics/
    │   ├── README.md
    │   ├── 00-core-workflow.md
    │   ├── 01-tool-setup.md
    │   ├── 02-evidence-acquisition.md
    │   ├── 03-disk-image-analysis.md
    │   ├── 04-file-carving.md
    │   ├── 05-timeline-analysis.md
    │   ├── 06-windows-artifacts.md
    │   └── 07-linux-artifacts.md
    └── 02-media-metadata-forensics/
        ├── README.md
        ├── 01-image-forensics.md
        ├── 02-audio-forensics.md
        ├── 03-video-forensics.md
        ├── 04-text-stego.md
        ├── 05-document-metadata.md
        ├── 06-geolocation-osint.md
        └── 07-decision-tree.md
```

## 🛠 Tool Arsenal

<details>
<summary><b>Disk & Memory Forensics</b></summary>
<br>

`sleuthkit` · `autopsy` · `volatility3` · `plaso` · `regripper` · `dc3dd`/`ewfacquire`/`ddrescue` · `hashdeep`

</details>

<details>
<summary><b>File Carving & Recovery</b></summary>
<br>

`foremost` · `scalpel` · `photorec` · `bulk_extractor` · `binwalk` · `testdisk`

</details>

<details>
<summary><b>Media & Steganography</b></summary>
<br>

`exiftool` · `zsteg` · `steghide` / `stegseek` · `outguess` · `StegSolve` · `Sonic Visualiser` · `sox` · `multimon-ng` · `qsstv`

</details>

<details>
<summary><b>Windows-Specific</b></summary>
<br>

Eric Zimmerman tools (`PECmd`, `MFTECmd`) · `chainsaw` · `hayabusa` · `samdump2` · `hashcat`

</details>

<details>
<summary><b>General Analysis</b></summary>
<br>

`yara` · `ffmpeg` · `sqlite3` · `CyberChef` · `oletools`

</details>

## 🏆 Use Cases

- **CTF competitions** — DFIR and forensics category challenges (picoCTF, HackTheBox, CyberDefenders-style)
- **Authorized incident response** — structured first steps for disk/host triage
- **Learning DFIR** — a sequenced path from "unknown file" to "documented finding"

## 🤝 Contributing

Contributions are welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md). In short:

1. Fork the repo
2. Add your command/technique to the right **topic → subtopic** file (keep it command-first and concise)
3. Open a PR with a short note on when/why to use it

## 📄 License

Released under the [MIT License](LICENSE) — use freely, attribute if you fork.

---

<div align="center">

If this saved you time in a CTF, consider ⭐ **starring the repo** — it helps others find it.

</div>
