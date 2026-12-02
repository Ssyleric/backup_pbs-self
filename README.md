# 📄 README: Automatic backup of PBS to a remote PBS (`pbs-self`)

## 🎯 Objective

Set up a **regular backup of the root (`/`) of the PBS server** to a **remote repository** managed by another PBS server (`192.168.10.101`), using the `proxmox-backup-client` client and an authentication by **API Token**.

## 🗂️ Script file

**Path:** `/home/scripts/backup_pbs2pbs.sh`
**Purpose:** Back up `/` while excluding the irrelevant points (`/mnt/datastore`, `/sys`, etc.).

## 🔐 Authentication

Use of a secure token:

```bash
PBS_REPOSITORY="backup@pbs!pveclient2@192.168.10.101:marechal-pbs"
PBS_PASSWORD="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```

> The token `pveclient2` has rights on the repository `marechal-pbs`.

## ⚙️ Command executed

```bash
proxmox-backup-client backup root.pxar:/ \
  --exclude /mnt/datastore \
  --repository backup@pbs!pveclient2@192.168.10.101:marechal-pbs \
  --backup-id pbs-self
```

## 📝 Log

All the runs are logged here:

```
/var/log/backup-pbs-self.log
```

To see the state in real time:

```bash
tail -f /var/log/backup-pbs-self.log
```

## 📤 Notification

The script sends a Discord notification with the complete log at the end of the backup.

## ✅ Example of success

```
root.pxar: had to backup 2.65 GiB of 2.653 GiB (compressed 1021.971 MiB)
Duration: 47.01s
✅ Backup completed successfully.
```

## 🔁 Scheduling (optional)

You can automate the task through `cron`:

```bash
0 4 * * * /home/scripts/backup_pbs2pbs.sh
```

Or through a `systemd timer` (more reliable on PBS, recommended if you want a logged service).

## 🛑 Precautions

- Never include `/mnt/datastore` to avoid backing up the backups themselves.
- The first run asks for TLS confirmation (`Are you sure you want to continue connecting?`): do a manual run before automation.
