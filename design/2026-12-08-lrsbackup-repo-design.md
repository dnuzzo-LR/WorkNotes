# lrsbackup — backup documentation & tracking repo

**Date:** 2026-12-08
**Author:** dan (with Claude)
**Status:** awaiting approval

## Intent / why

The organization's backups run as rsync/ksh scripts in `/home/backup/bin` on
**unique4**, driven by **root's crontab**. Today that setup is undocumented and
unversioned — if the scripts, their config, or the schedule are lost or changed,
there is no record of what was backed up, from where, to where, or how. This repo
makes that setup **documented** and **version-tracked**, and doubles as a
**drop-in restore source** for `/home/backup`.

This is documentation + tracking only. **Nothing about the live backup system is
changed.** Scripts and config are tracked verbatim.

## Goals

- A single git repo (`~/Git/lrsbackup` on r8dev65) that:
  - **Documents** what is backed up: each job, its schedule, source, destination.
  - **Tracks** the real `/home/backup` scripts and config files, verbatim.
  - Captures **root's crontab** (the scheduling source of truth, which lives
    outside `/home/backup`).
- Is a **drop-in replacement for `/home/backup`**: the tracked tree maps 1:1 onto
  `/home/backup`, so restore is a straight `rsync -a backup/ /home/backup/`.
- Can be **refreshed** from unique4 by re-running a sync script and committing the
  diff, so the repo tracks change over time.

## Non-goals

- Not changing, sanitizing, or "improving" any backup script or config.
- Not building a new backup system or migrating to restic (the commented-out
  restic jobs stay documented-as-inactive only).
- Not backing up the backup *data* (NAS contents, archives, DB tarballs).

## Anti-goals (would make this a failure)

- Editing live scripts, or anything that alters what cron actually runs.
- Pushing this repo anywhere public — the scripts contain **plaintext passwords**
  (`Flex.2015`, `UCS!NFlex.2015`). The repo is **private/internal only**.
- A layout where restoring the repo dumps our own docs/tooling into `/home/backup`.

## Constraints

- Scripts live on **unique4**; the repo lives on **r8dev65**. Sync is over SSH.
- Four active scripts and root's crontab are **root-owned** and need a privileged
  (sudo) read on unique4: `u3nas_builds.sh`, `u3nas_sable_home.sh`,
  `backup_incgit_dirs.sh`, `incremental-backup.sh`, and `crontab -l` for root.
- Verbatim tracking means the committed passwords are accepted as-is; mitigated
  only by keeping the repo private.

## Approaches considered

- **A — Repo on r8dev65, pulled from unique4 (CHOSEN).** A `sync.sh` in the repo
  rsyncs the tracked files (and sudo-reads the root-owned ones) from
  `unique4:/home/backup` + root's crontab into the repo; dan commits the diff.
  Fits the existing `~/Git/lrsbackup` dir, dan-owned, git works natively here.
- **B — `git init` in place inside `/home/backup` on unique4.** Rejected: must run
  as backup/root, needs a large `.gitignore` over live data, commits happen on a
  shared server. More friction, shared ownership.

Within A, the drop-in requirement forced one structural call (mine, flag if wrong):
the verbatim mirror sits under a `backup/` subdirectory, and our own additions
(README, sync.sh, root.crontab) sit at repo root *outside* it — so a restore of
`backup/` never carries our tooling into `/home/backup`. Alternative (mirror at
repo root, meta files mixed in) was rejected as it pollutes the restore.

## Repo layout

```
lrsbackup/                 ← repo root (on r8dev65)
├── README.md              ← documentation: inventory + how it all works
├── sync.sh                ← refreshes repo from unique4:/home/backup (+ root crontab)
├── root.crontab           ← captured copy of root's schedule (documentation)
├── .gitignore             ← excludes binaries, logs, data dirs, the 2.2G tarball
└── backup/                ← EXACT mirror of /home/backup — the drop-in payload
    ├── bin/               ← ksh/bash scripts
    ├── etc/               ← backup_dirs*, olbackup.rc*, nas3owner
    ├── docs/              ← existing /home/backup/docs content
    ├── .profile .kshrc .bashrc .rhosts
```

**Restore:** `rsync -a backup/ /home/backup/` on unique4. Root's crontab is
reinstalled separately: `crontab root.crontab` as root.

## What is tracked vs. excluded

**Tracked (verbatim):**
- `backup/bin/` — all shell scripts (active and legacy).
- `backup/etc/` — `backup_dirs`, `backup_dirs.holmdel`, `backup_dirs.manalapan`,
  `olbackup.rc`, `olbackup.rc.bak`, `nas3owner`.
- `backup/docs/` — existing `/home/backup/docs` (28K).
- backup-account dotfiles: `.profile`, `.kshrc`, `.bashrc`, `.rhosts`.
- `root.crontab` — captured root schedule.

**Excluded** (not scripts/config — via `.gitignore` and sync filters):
- Compiled binaries in `bin/`: `gzip_5_8`, `gzip_5_9`, `chat_ftp`, `chat_ftp1`,
  `chat_ftp2`, `chat_sftp` (~220K of blobs) — documented in README, not committed.
- `linc07n_inc5.1.125db.tar.gz` (2.2G stray DB artifact).
- `var/logs/` (22M), `local_backup/` runtime state.
- Data dirs: `Archive/`, `mvcsq_backup/`, `mvcsq_transfer/`, `navis_backup/`,
  `online_backup/`, `scratch/`, `transfer/`, `SCCS/`, `.sunstudio/`.
- Account noise: `.sh_history`.

## Documentation content (README.md)

- Overview: backups run from root's crontab on unique4, all feeding two QNAP NAS
  units (`10.18.0.2`, `10.18.1.105`) and local `/export/archive`.
- **Inventory table** of active jobs: job → schedule → source → destination.
- Per-job notes (what each script does, config it reads, where output lands).
- Legacy/inactive scripts documented as such (lbackup.sh, full-backup.sh, restic).
- The excluded binaries noted (what they are, why not tracked).
- How to refresh the repo (`sync.sh`) and how to restore (`rsync` + crontab).

### Active jobs inventory (confirmed from root crontab)

| Job | Schedule | Source → Destination |
|---|---|---|
| `olbackup.sh` | every 12 min, 07–18h | `~/online_backup` (<24h files) → local `/export/home/ONLINE_BACKUP/<user>/<Mon-DD>` |
| `olbackup.sh clean` | 19:00 daily | prune ONLINE_BACKUP files >200 days |
| `u3nas_builds.sh` | daily | inc builds → QNAP `10.18.0.2:/share/builds/inc/` |
| `backup_incgit_dirs.sh` | 02:00 daily | inc git dirs → (confirm on read) |
| `u3nas_oldbuilds.sh` | monthly | `/export/archive/inc/inc*` → QNAP `10.18.0.2:/share/archives/inc` |
| `u3nas_sable_home.sh` | 03:00 daily | `/export/sable` + `/export/home` → QNAP (confirm on read) |
| `u3nas_local.sh` | weekly | `/export/common` → QNAP `10.18.1.105` |
| `u3nas_simdata` | Fri 00:00 | `/export/home2/common/simdata` → QNAP `10.18.1.105` |
| `database-backup.sh` | weekly | netFLEX DB (`rdb_export_db`+tar `/usr/cnc/*`) from linc05/06/07n/08/09, r7dev10, r8dev65… → local `/export/archive/app-backup/` |
| `db-to-qnap.sh` | Mon 01:00 | `/export/archive/app-backup/*` → QNAP `10.18.1.105` |
| `incremental-backup.sh` | Mon–Sat 20:00 | home-dir incremental → (confirm on read) |

## sync.sh behavior

- rsync the readable tracked files from `unique4:/home/backup/{bin,etc,docs}` and
  dotfiles into `backup/`, applying the exclude list.
- For the 4 root-owned scripts + root crontab: `ssh unique4 sudo cat ...` (prompts
  for sudo password once) → write into `backup/bin/` and `root.crontab`.
- Idempotent: safe to re-run; dan reviews `git diff` and commits.

## Left to the builder

- Final wording/structure of README prose.
- Exact rsync include/exclude flags in `sync.sh`.
- Whether to capture the 3 currently-unreadable job destinations into the inventory
  once the root-owned scripts are read (fill the "confirm on read" cells).
- Git init, first commit; the user initiates any remote (none assumed).
