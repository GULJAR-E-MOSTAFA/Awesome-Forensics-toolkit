# Linux Artifacts

[← Back to Disk & Host Forensics index](./README.md) · [← Windows Artifacts](./06-windows-artifacts.md)

```bash
cat /mnt/disk/var/log/auth.log | grep -iE "failed|accepted|sudo"
last -f /mnt/disk/var/log/wtmp
lastb -f /mnt/disk/var/log/btmp
cat /mnt/disk/home/*/.bash_history
cat /mnt/disk/etc/passwd /mnt/disk/etc/shadow
ls -la /mnt/disk/etc/cron* /mnt/disk/var/spool/cron
cat /mnt/disk/home/*/.ssh/authorized_keys /mnt/disk/home/*/.ssh/known_hosts
journalctl --directory=/mnt/disk/var/log/journal --since "2024-03-15"
find /mnt/disk -perm -4000 -type f 2>/dev/null     # SUID
find /mnt/disk -newermt "2024-03-15" -type f 2>/dev/null
```

## Suspicious signs

Unusual cron jobs, new SSH keys, executables in `/tmp` or `/dev/shm`, empty/symlinked log files (`/dev/null`), mismatched log timestamps.

---
[↑ Back to Disk & Host Forensics index](./README.md) · [↑ Back to main README](../../README.md)
