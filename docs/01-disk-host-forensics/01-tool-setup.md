# Tool Setup (Kali / SIFT)

[← Back to Disk & Host Forensics index](./README.md) · [← Core Workflow](./00-core-workflow.md)

```bash
sudo apt update
sudo apt install -y sleuthkit autopsy foremost scalpel testdisk bulk-extractor \
  binwalk exiftool volatility3 wireshark tshark zeek ewf-tools libewf-dev \
  dc3dd dcfldd regripper libpff-dev pff-tools chntpw yara hashdeep \
  ffmpeg sqlite3 python3-pip git

pip install plaso volatility3 oletools evtx pefile yara-python --break-system-packages

mkdir -p ~/case01/{evidence,work,output,notes}
```

**Additional tools (from GitHub):** Eric Zimmerman tools (Windows, via Wine/VM), Chainsaw, Hayabusa, KAPE, Velociraptor, CyberChef.

**Next:** [Evidence Acquisition & Integrity →](./02-evidence-acquisition.md)
