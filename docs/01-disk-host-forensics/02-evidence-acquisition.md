# Evidence Collection & Integrity

[← Back to Disk & Host Forensics index](./README.md) · [← Tool Setup](./01-tool-setup.md)

### Step 1 — Identify the device

```bash
lsblk -f
sudo fdisk -l
```

### Step 2 — Write-block (concept)

Use a hardware write blocker; if unavailable, mount read-only.

```bash
sudo blockdev --setro /dev/sdb
```

### Step 3 — Take the image

```bash
sudo dc3dd if=/dev/sdb of=~/case01/evidence/disk.dd hash=sha256 \
  log=~/case01/notes/acq.log

# Or E01 format
sudo ewfacquire /dev/sdb -t ~/case01/evidence/disk -c best

# For a damaged disk
sudo ddrescue /dev/sdb disk.dd rescue.map
```

### Step 4 — Verify hash

```bash
sha256sum disk.dd > disk.dd.sha256
sha256sum -c disk.dd.sha256
md5sum disk.dd
hashdeep -c sha256 -r evidence/ > hashes.txt
```

### Step 5 — Make a working copy

Set the original to `chmod 444`.

**Mounting an E01:**

```bash
mkdir /mnt/ewf /mnt/disk
sudo ewfmount disk.E01 /mnt/ewf
sudo mount -o ro,loop,show_sys_files,streams_interface=windows /mnt/ewf/ewf1 /mnt/disk
```

**Next:** [Disk Image Analysis →](./03-disk-image-analysis.md)
