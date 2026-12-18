# Core Workflow

[← Back to Disk & Host Forensics index](./README.md)

The sequence every disk/host investigation follows, in order:

1. **Identify** — What evidence exists? (disk image, RAM dump, pcap, log, mobile backup, file)
2. **Preserve** — Keep the original copy untouched; take a hash; work only on a copy.
3. **Acquire** — Take the image/dump in a read-only manner.
4. **Analyze** — File system, memory, network, logs, artifacts.
5. **Timeline** — Arrange all events in chronological order.
6. **Report** — Document what you found, how you found it, which commands you used, with hashes.

## First 5 commands for any CTF file

```bash
file target
exiftool target
strings -n 6 target | grep -iE "flag|ctf|\{"
binwalk target
xxd target | head
```

**Next:** [Tool Setup →](./01-tool-setup.md)
