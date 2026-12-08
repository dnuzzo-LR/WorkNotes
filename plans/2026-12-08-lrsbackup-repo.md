# lrsbackup Repo Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a private git repo at `~/Git/lrsbackup` (on r8dev65) that documents the unique4 backup system and version-tracks `/home/backup`'s scripts and config as a drop-in restore source.

**Architecture:** Repo lives on r8dev65 and is populated from `unique4:/home/backup` over SSH by a committed `sync.sh`. The verbatim mirror lives under `backup/` (exact 1:1 copy of `/home/backup`, so restore = `rsync -a backup/ /home/backup/`); our own docs/tooling (`README.md`, `sync.sh`, `root.crontab`, `.gitignore`) sit at repo root, outside the mirror. Nothing on the live system is modified.

**Tech Stack:** bash/ksh, rsync, ssh, git. No build system, no test framework — verification is file-tree and content assertions.

**Spec:** `~/WorkNotes/design/2026-12-08-lrsbackup-repo-design.md`

## Global Constraints

- The repo is **private/internal only** — scripts contain plaintext passwords (`Flex.2015`, `UCS!NFlex.2015`). **No remote is added** in this plan; never push to a public host.
- Tracked files are **verbatim** — no edits, sanitizing, or reformatting of any script or config pulled from unique4.
- The `backup/` subtree must map **1:1 onto `/home/backup`** — no extra nesting, no extra files inside it.
- Source of truth is **unique4** (`fd00::80` / `unique4.lrsdev.local`); repo host is **r8dev65** (cwd `/home/dan/Git/lrsbackup`).
- Excluded from the repo (never committed): compiled binaries `gzip_5_8 gzip_5_9 chat_ftp chat_ftp1 chat_ftp2 chat_sftp`; `linc07n_inc5.1.125db.tar.gz` (2.2G); `var/logs/`; `local_backup/`; data dirs `Archive mvcsq_backup mvcsq_transfer navis_backup online_backup scratch transfer SCCS .sunstudio`; `.sh_history`.
- Four scripts + root's crontab are root-owned on unique4 and require a privileged read: `u3nas_builds.sh`, `u3nas_sable_home.sh`, `backup_incgit_dirs.sh`, `incremental-backup.sh`, and `crontab -l` for root.

## Review Focus

- **Secret leakage via remote:** repo must have no configured remote after build (`git remote -v` empty); README states private-only. — Task 1.
- **Excluded data actually excluded:** after sync, none of the excluded binaries/dirs/tarball appear in `git status`/working tree (esp. the 2.2G tarball and 22M logs). — Task 3.
- **Drop-in fidelity:** `rsync -an --delete backup/ unique4:/home/backup/` dry-run shows only expected deletions (our excludes), proving `backup/` mirrors the real tree without extra nesting. — Task 3.
- **Root-owned files captured, not silently skipped:** the 4 root-owned scripts + `root.crontab` are present and non-empty after sync; sync reports if any could not be read. — Task 3.
- **Sync idempotency:** running `sync.sh` twice with no upstream change yields an empty `git diff`. — Task 2.

---

### Task 1: Repo scaffold (init, .gitignore, root crontab)

**Files:**
- Create: `/home/dan/Git/lrsbackup/.gitignore`
- Create: `/home/dan/Git/lrsbackup/root.crontab` (content already captured from the user)
- Git: `git init` in `/home/dan/Git/lrsbackup`

**Interfaces:**
- Produces: the repo root, a `.gitignore` enforcing the exclude list, and `root.crontab` (verbatim copy of `crontab -l` for root on unique4) consumed as documentation by Task 4.

- [ ] **Step 1:** `git init` in `/home/dan/Git/lrsbackup`; confirm `git remote -v` is empty (stays empty — private repo).

- [ ] **Step 2:** Write `.gitignore` excluding, under `backup/`, the binary blobs and data/state paths from Global Constraints. Include patterns:
  ```gitignore
  backup/bin/gzip_5_8
  backup/bin/gzip_5_9
  backup/bin/chat_ftp
  backup/bin/chat_ftp1
  backup/bin/chat_ftp2
  backup/bin/chat_sftp
  backup/linc07n_*.tar.gz
  backup/var/
  backup/local_backup/
  backup/Archive/
  backup/mvcsq_backup/
  backup/mvcsq_transfer/
  backup/navis_backup/
  backup/online_backup/
  backup/scratch/
  backup/transfer/
  backup/SCCS/
  backup/.sunstudio/
  backup/.sh_history
  ```

- [ ] **Step 3:** Write `root.crontab` with the verbatim root crontab content (already provided by the user).

- [ ] **Step 4: Verify:** `git status` shows `.gitignore` and `root.crontab` untracked; `git remote -v` prints nothing.

- [ ] **Step 5: Commit**
  ```bash
  git add .gitignore root.crontab
  git commit -m "Scaffold lrsbackup repo: gitignore + root crontab"
  ```

---

### Task 2: `sync.sh` — refresh the mirror from unique4

**Files:**
- Create: `/home/dan/Git/lrsbackup/sync.sh`

**Interfaces:**
- Produces: an idempotent, re-runnable script that populates `backup/` and refreshes `root.crontab` from unique4. Consumed by Task 3 (run) and documented in Task 4.

- [ ] **Step 1:** Write `sync.sh` (bash, `set -euo pipefail`). Behavior:
  - `HOST=unique4`, `SRC=/home/backup`, `DEST=backup` (relative to repo root).
  - `rsync -a --delete` the readable tracked content into `backup/`, pulling only `bin/ etc/ docs/` and the dotfiles `.profile .kshrc .bashrc .rhosts`, with `--exclude` filters for every excluded path in Global Constraints (so excluded items never land even if permissions change).
  - For the root-owned items, run `ssh -t "$HOST" sudo cat <path>` for each of `bin/u3nas_builds.sh bin/u3nas_sable_home.sh bin/backup_incgit_dirs.sh bin/incremental-backup.sh`, writing each into `backup/bin/`; and `ssh -t "$HOST" sudo crontab -l` into `root.crontab`. If a privileged read fails, print a clear warning naming the file and continue (don't overwrite an existing good copy with empty).
  - Print a one-line summary of what was refreshed.
- One line on approach: prefer a single `rsync` with an `--include`/`--exclude` ruleset for the readable files; a short loop for the sudo-read files.

- [ ] **Step 2: Verify it runs** (readable files only path): `bash sync.sh` exits 0 and populates `backup/bin`, `backup/etc`, `backup/docs`, and the dotfiles. (Root-owned files may warn if sudo not supplied in this run — acceptable here; Task 3 captures them for real.)

- [ ] **Step 3: Verify idempotency:** run `bash sync.sh` a second time; `git status --porcelain backup/` shows no change from the first run (modulo any first-time additions).

- [ ] **Step 4: Commit**
  ```bash
  git add sync.sh
  git commit -m "Add sync.sh to refresh repo from unique4:/home/backup"
  ```

---

### Task 3: Populate and verify the drop-in mirror

**Files:**
- Populate: `/home/dan/Git/lrsbackup/backup/**` (via `sync.sh`)
- Update: `/home/dan/Git/lrsbackup/root.crontab` (privileged refresh)

**Interfaces:**
- Consumes: `sync.sh` (Task 2), `.gitignore` (Task 1).
- Produces: the committed `backup/` tree that Task 4 documents. The 3 "confirm on read" destinations (`backup_incgit_dirs.sh`, `u3nas_sable_home.sh`, `incremental-backup.sh`) become readable here — their real source→dest feed Task 4's inventory.

- [ ] **Step 1:** Run `sync.sh` with privileged reads available (user supplies sudo on unique4, or pastes the 4 root-owned scripts; `root.crontab` already captured). Confirm all 4 root-owned scripts land in `backup/bin/` non-empty.

- [ ] **Step 2: Verify excludes** (Review Focus): assert none of the excluded paths are present in the working tree:
  Run: `git status --porcelain backup/ | grep -E 'gzip_5_|chat_|\.tar\.gz|/var/|/local_backup/|/Archive/|/navis_backup/|/SCCS/' ; test $? -ne 0`
  Expected: no matches (the 2.2G tarball and logs are absent).

- [ ] **Step 3: Verify drop-in fidelity** (Review Focus): `rsync -an --delete --exclude-from=<the sync excludes> backup/ unique4:/home/backup/ 2>&1 | head`
  Expected: dry-run shows no *content* differences for tracked files — only (optionally) deletions corresponding to our excluded items, proving `backup/` maps 1:1 onto `/home/backup`.

- [ ] **Step 4: Verify root-owned capture** (Review Focus): each of the 4 scripts is non-empty and `root.crontab` matches the captured schedule. Record the real destinations of the 3 "confirm on read" scripts for Task 4.

- [ ] **Step 5: Commit**
  ```bash
  git add backup root.crontab
  git commit -m "Populate backup/ drop-in mirror from unique4"
  ```

---

### Task 4: `README.md` — the documentation

**Files:**
- Create: `/home/dan/Git/lrsbackup/README.md`

**Interfaces:**
- Consumes: the populated `backup/` and `root.crontab` (Task 3), including the now-confirmed destinations of the 3 previously-unreadable scripts.

- [ ] **Step 1:** Write `README.md` covering:
  - What this repo is; **private-only** warning (plaintext passwords).
  - Overview: backups run from **root's crontab on unique4**, feeding QNAP NAS `10.18.0.2` and `10.18.1.105` and local `/export/archive`.
  - **Active jobs inventory table** (job → schedule → source → destination), from the design doc, with the 3 "confirm on read" cells now filled from Task 3.
  - Per-job notes: what each active script does and the config it reads (`etc/backup_dirs*`, `etc/olbackup.rc`, `etc/nas3owner`).
  - **Legacy/inactive** scripts noted as such (`lbackup.sh` + variants, `full-backup.sh`, `backup.sh`, `home-backup.sh` commented, the commented-out restic jobs).
  - **Excluded binaries** noted (`gzip_5_*`, `chat_*`) — what they are, why not tracked.
  - **Refresh** procedure (`./sync.sh`) and **restore** procedure (`rsync -a backup/ /home/backup/` on unique4; `crontab root.crontab` as root).

- [ ] **Step 2: Verify:** README inventory table row count matches the active jobs in `root.crontab`; every active script named in the table exists in `backup/bin/`.
  Run: for each script name in the table, `test -f backup/bin/<name>`.

- [ ] **Step 3: Commit**
  ```bash
  git add README.md
  git commit -m "Document backup system: inventory, per-job notes, refresh/restore"
  ```

---

## Notes for the executor

- Task 3 Step 1 needs the user: either sudo access on unique4 (the script will prompt via `ssh -t`), or the user pastes the 4 root-owned scripts. Pause and request this if not available.
- Do not add a git remote. If the user later wants one, it must be a private/internal host.
