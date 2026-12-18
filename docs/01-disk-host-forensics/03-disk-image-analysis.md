# Disk Image Analysis (Sleuth Kit)

[← Back to Disk & Host Forensics index](./README.md) · [← Evidence Acquisition](./02-evidence-acquisition.md)

### Step 1 — View partitions

```bash
mmls disk.dd
```
Note the **Start** sector from the output (commonly `2048`).

### Step 2 — File system information

```bash
fsstat -o 2048 disk.dd
```

### Step 3 — List files (including deleted)

```bash
fls -r -o 2048 disk.dd | head -50
fls -r -d -o 2048 disk.dd          # deleted only
fls -r -p -o 2048 disk.dd | grep -i "flag\|secret\|password"
```

### Step 4 — Extract files

```bash
istat -o 2048 disk.dd 1234          # inode info, MACB timestamps
icat -o 2048 disk.dd 1234 > recovered.bin
tsk_recover -o 2048 -e disk.dd out/  # recover all files
```

### Step 5 — Unallocated space & slack

```bash
blkls -o 2048 disk.dd > unalloc.bin
blkls -s -o 2048 disk.dd > slack.bin
strings -a unalloc.bin | grep -i flag
```

### Step 6 — Mount for viewing (read-only)

```bash
sudo mount -o ro,loop,offset=$((2048*512)) disk.dd /mnt/disk
```

GUI: run `autopsy`, open a new case, add the image, and use the Keyword Search, Timeline, Deleted Files, and Web History modules.

### What to look for

Suspicious filename/extension mismatches, hidden files, ADS (NTFS Alternate Data Streams — marked with `:` in `fls`), unusual timestamps (MACB).

```bash
file -i suspicious.jpg           # true file type
find /mnt/disk -type f -newermt "2024-01-01" ! -newermt "2024-02-01"
find /mnt/disk -iname "*.zip" -o -iname "*.kdbx" -o -iname "*.pcap"
```

**Next:** [File Carving & Recovery →](./04-file-carving.md)
