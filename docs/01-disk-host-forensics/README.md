# 💽 Topic: Disk & Host Forensics

[↑ Back to main README](../../README.md)

Evidence handling through full host artifact analysis — Windows and Linux.

| # | Subtopic | What you'll find |
|---|---|---|
| 00 | [Core Workflow](./00-core-workflow.md) | The 6-stage process + first-5-commands for any file |
| 01 | [Tool Setup](./01-tool-setup.md) | Kali/SIFT install commands for the full toolchain |
| 02 | [Evidence Acquisition & Integrity](./02-evidence-acquisition.md) | Write-blocking, imaging (dd/E01), hashing, mounting |
| 03 | [Disk Image Analysis](./03-disk-image-analysis.md) | Sleuth Kit: partitions, file listing, extraction, unallocated space |
| 04 | [File Carving & Recovery](./04-file-carving.md) | `foremost`/`scalpel`/`photorec`/`binwalk`, manual header carving |
| 05 | [Timeline Analysis](./05-timeline-analysis.md) | `mactime` and Plaso super-timelines |
| 06 | [Windows Artifacts](./06-windows-artifacts.md) | Registry, event logs, prefetch, shellbags, SRUM, Amcache |
| 07 | [Linux Artifacts](./07-linux-artifacts.md) | Auth logs, bash history, cron, SSH keys, SUID binaries |

**Suggested path:** work top to bottom on a fresh case — each subtopic ends with a link to the next.
