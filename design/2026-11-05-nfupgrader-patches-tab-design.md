# nfupgrader — Patches tab (install netFLEX patch RPMs)

Date: 2026-11-05 · Repo: `~/Git/nfupgrader` · Status: draft for approval

## Intent

netFLEX patches ship as RPM files (file name contains `PATCH`). Support installs
them today by hand with `rpm` while the application keeps running. We want the
web tool to do this on the **local host**: list the patch RPMs in the depot
separately from the CORE RPMs, show which one may be installed next, and install
it — refusing anything that does not match the installed release or would go on
out of sequence. Mainly for support: a guarded, audited, logged way to apply a
patch, with the same kind of trace file installs and upgrades already produce.

## What a patch RPM does (inspected: `netFLEX-CORE-PATCH-5.4.1.32-1.rhel8.i686.rpm`)

- **Identity:** NAME `netFLEX-CORE-PATCH`, VERSION `5.4.1.32`, RELEASE `1`, ARCH
  `i686`. `PKGTYPE=FULL` (cumulative over the base). `Requires:
  netFLEX-CORE = 5.4.1.28` (the exact base release) and the RHEL major. Builds
  exist per OS/arch: `rhel8.i686`, `rhel8.x86_64`, `rhel9.x86_64`.
- **Files are packaged under `/usr/cnc_stage/...`** (plus `/usr/lib/.build-id`).
  The **preinstall** scriptlet, when `/usr/cnc/.UPGRADE_LOCK` is absent
  (standalone patch), refuses if `/usr/cnc_stage` exists (dir or link), else
  creates `/usr/cnc_stage -> /usr/cnc`; it backs up each file it will replace
  (`<file>.<HH:MM:SS>`). The **postinstall** removes the link, runs `cmmperm`,
  regenerates `TC_CODES`, **kills CORE processes so they restart** (and
  `idcm stop/start` for CORBA 529 processes), runs card files, `mkswag`,
  `ldconfig`, `rdb upgrade`. So `rpm -Uvh` alone is the whole job on a live box.
- **Reboot-required patches:** preinstall has a `REBOOT_LOADS` list (empty in
  `.32`); when the patch being installed (or one skipped over) is in it, the RPM
  refuses while netFLEX's `start` process is running ("netFLEX MUST BE STOPPED").
- `netFLEX-CORE-IPATCH` (`PKGTYPE=INCREMENTAL`, `Requires: netFLEX-CORE-PATCH =
  <previous load>`) also exists — **out of scope** (see Non-goals).
- Same directory also holds `INC-CORE-*` and `INC-ATTEXT-*` patches (INC product).

## Goals

- A new **Patches** tab listing every patch RPM in the depot directories, with
  its version and why it can / cannot be installed now.
- Install the one eligible `netFLEX-CORE-PATCH` with `rpm -Uvh`, netFLEX left
  running (its processes restart — the patch does that itself).
- Enforce **release match** and **strict sequence** both in the web service and
  in the script itself (so a hand run is equally safe).
- A severity-prefixed trace (`patch_inc_<host>.<pid>`) via `nf_log.ksh`, followed
  by the Log tab; audit records for every attempt.
- Patch RPMs no longer appear in the Config tab's CORE RPM list.

## Non-goals

- `netFLEX-CORE-IPATCH` (incremental) patches — listed as unsupported, never
  installed (decided: believed unused).
- INC product and ATTEXT patches — listed as unsupported.
- Patch notes / special instructions per patch (later).
- Removing or rolling back a patch.
- Patching peer hosts — local host only. The Overview site table already shows
  each host's PATCH version.
- Stopping netFLEX for reboot-required patches (the user does that from the Boot
  menu tab; the tool only tells them).
- Any change to `nf_upgrade` / `nf_upgrader`.

## Anti-goals (failure even if it "works")

- Installing a patch for another release, or skipping/repeating a patch number.
- The tool stopping netFLEX by itself.
- A patch install racing an install/upgrade/fix/snapshot/license save/boot menu.

## Constraints

- ksh88-safe script under `/usr/bin/ksh`; use `run_logged`, no pipelines for `$?`.
- Python 3.6.8 stdlib only, `.format()`, `subprocess.run(stdout=PIPE, ...)`.
- Runs as root on the host being patched.

## Eligibility rules (decided)

Versions use the netFLEX `<generic>.<load>` scheme (`cfg.derive_generic_load`:
`5.4.1.32` → generic `5.4.1`, load `32`).

- Identity comes from `rpm -qp --qf '%{NAME} %{VERSION} %{RELEASE} %{ARCH}'` on
  the file, not from the file name. The name is used only for discovery
  (`*PATCH*.rpm`, top level of each depot dir).
- **Supported:** NAME == `netFLEX-CORE-PATCH`. Anything else → `unsupported`.
- **Installed state:** `rpm -q --qf` of `netFLEX-CORE` (version + arch) and
  `netFLEX-CORE-PATCH`. If more than one version of a package is reported, use
  the highest *(my call)*.
- **Current load** = PATCH load if a PATCH on the CORE generic is installed,
  else CORE load.
- **Release match:** patch generic == CORE generic.
- **Arch match:** patch ARCH == installed `netFLEX-CORE` ARCH (RHEL 8 has both
  `i686` and `x86_64` builds). The RHEL major is checked by the RPM itself; the
  tool also flags a `.rhelN` release-suffix mismatch in the file name if present
  *(my call, cosmetic early warning)*.
- **Sequence (strict, by decision):**
  - PATCH installed: only load == current + 1.
  - None installed: only the **lowest** supported depot patch with load > CORE
    load. Accepted limitation: a missing first patch can't be detected.
  - Note: FULL patches are cumulative and rpm would accept a jump; strict
    ordering is deliberate policy.
- **Host preconditions** (whole tab, not per patch): netFLEX-CORE installed;
  `/usr/cnc_stage` absent (a staged upgrade blocks patching — the RPM itself
  would refuse); `/usr/cnc/.UPGRADE_LOCK` absent; **no `netFLEX-CORE-IPATCH`
  installed** (`-Uvh` of a FULL patch would break its dependency → "contact
  support") *(my call)*.
- **Reboot-required:** for the eligible patch, read `REBOOT_LOADS` from
  `rpm -qp --scripts`; if it applies (same test as the scriptlet: current <
  reboot load or install load == reboot load) and netFLEX is up
  (`/usr/cnc/.CNC_UP`), show "stop netFLEX first (Boot menu tab)" and disable
  Install *(my call)*. Parsing is best-effort; the RPM's own refusal is the
  backstop and its message is surfaced in the trace.

## Approaches considered

- **A. Python runs `rpm` directly** as a background job (like check fixes).
  Least code, but no trace in the install/upgrade format and no hand-run path.
- **B. New `nf_patch` ksh script launched by the tab — CHOSEN.** Built like
  `nf_install`: `nf_log.ksh`, trace in the log dir, does its own checks. Support
  gets a familiar trace and a command usable without the web tool.
- Reusing `nf_upgrader:doswspatchinstall` — rejected: it patches the staging
  tree during an upgrade, and the forks must not change.

Install command: **`rpm -Uvh <file>`** (decided).

## Design

### `nf_patch` (new script, repo root, sibling of `nf_install`)

```
nf_patch -f <patch rpm> [-l <log dir>]   # check then install
nf_patch -f <patch rpm> -n               # check only, exit 0 if eligible
nf_patch -h
```

- Log dir: `-l`, else `$INCLOGDIR`, else `/usr/cnc/logs`. Trace
  `${logdir}/patch_inc_${HOSTNAME}.<pid>`. Runs in the foreground (minutes at
  most); the service launches it detached.
- Steps, each logged: root → file readable → `rpm -qp` identity → supported name
  → arch → CORE installed → no IPATCH installed → `/usr/cnc_stage` and
  `.UPGRADE_LOCK` absent → release → sequence (for the none-installed case,
  "lowest" judged across `*PATCH*.rpm` in the **same directory** as the file) →
  no `nf_upgrader`/`nf_install`/other `nf_patch` running → reboot-required +
  netFLEX up → refuse → `run_logged rpm -Uvh <file>` (full rpm/scriptlet output
  into the trace) → verify `rpm -q netFLEX-CORE-PATCH` reports the new version →
  `loginfo "patch <ver> installed"`.
- Every refusal: `logerror` + exit 1 before `rpm` is touched. rpm failure:
  `logerror` with rpm's exit code, exit 2 *(my call: lets the UI say "refused"
  vs "rpm failed")*.
- Overridable `NFP_*` env (rpm command, `/usr/cnc`, `/usr/cnc_stage` paths) so
  `test/nf_patch_test.ksh` runs in a sandbox with a fake `rpm` on `PATH`.

### Python service

- `nfupgrader/patches.py` (new): scan + `rpm -qp` per file + installed state →
  per-patch `status`: `installable` | `installed` (load ≤ current) |
  `out_of_sequence` ("install X first") | `wrong_release` | `wrong_arch` |
  `unsupported` | `unreadable`, plus `needs_stop` on the installable one. The
  eligibility logic is a pure function, unit-tested with the same cases as the
  ksh test.
- `cfg.list_depots`: drop files whose name contains `PATCH` from the CORE list.
- `launcher`: `patcher_running(host)`; `anything_running` also covers `nf_patch`
  (install/upgrade launches, fixes, license edits and the boot menu are then
  refused while a patch runs).
- API:
  - `GET /api/patches` → installed versions, current load, host precondition
    result, and the patch list.
  - `POST /api/patches/install {path}` → re-validates server-side (path must be
    from the current scan and `installable`), same busy guards as other
    launches, audits, launches `nf_patch -f <path> -l <logdir>` detached, 202.
    409 busy, 400 not installable.
- Availability: tab greyed in install mode; Install refused in preview mode.
  Refused while install/upgrade/patch, a check fix, a report snapshot, a license
  save, or a boot menu session is running.
- Log tab: a `patch` phase so it follows the newest `patch_inc_<host>.*` during
  and after a patch launch. No progress strip.
- Audit: `patch_install_started` (client, file, version),
  `patch_install_refused` (reason), `patch_install_done` / `patch_install_failed`
  (exit code, trace path) — completion detected when the `nf_patch` process is
  gone, from the trace's last result line.

### Patches tab (UI)

```
Patches                                                     [Refresh]
Installed: CORE 5.4.1.28 (i686)   PATCH 5.4.1.30   (current load 30)

  File                                            Version    Status
  netFLEX-CORE-PATCH-5.4.1.30-1.rhel8.i686.rpm    5.4.1.30   installed
  netFLEX-CORE-PATCH-5.4.1.31-1.rhel8.i686.rpm    5.4.1.31   ► next  [Install]
  netFLEX-CORE-PATCH-5.4.1.32-1.rhel8.i686.rpm    5.4.1.32   install 5.4.1.31 first
  netFLEX-CORE-PATCH-5.4.1.32-1.rhel8.x86_64.rpm  5.4.1.32   wrong arch (box is i686)
  netFLEX-CORE-IPATCH-5.4.1.32-1.rhel8.i686.rpm   5.4.1.32   not supported (incremental)
  INC-CORE-PATCH-5.4.1.32-1.rhel8.i686.rpm        5.4.1.32   not supported
```

- A host-level problem (staged upgrade present, IPATCH installed, …) shows as a
  banner and no row is installable.
- Only the `installable` row has an Install button. Confirm dialog names the
  patch and says netFLEX stays up but its processes will be restarted.
- `needs_stop`: Install disabled with "This patch requires netFLEX to be stopped
  — use the Boot menu tab".
- While running: button disabled, "Installing… see Log tab". After: installed /
  refused / failed, with the trace path for support.
- Tab placed after Upgrade.

## Tests

- `tests/test_patches.py`: eligibility table (none installed → lowest above
  CORE; strict next; gap; wrong generic; wrong arch; IPATCH/INC rows
  unsupported; IPATCH installed blocks host; `/usr/cnc_stage` present blocks;
  reboot-required + app up), CORE list excludes PATCH files, API guards
  409/400/202, audit records.
- `tests/test_web_assets.py`: tab present.
- `test/nf_patch_test.ksh`: fake `rpm`; each refusal leaves rpm untouched;
  success runs `-Uvh` and verifies; rpm failure → exit 2.
- README section + Testing list updated.

## Left to the builder

- Exact JSON field names, CSS, polling while a patch runs.
- Whether the service's listing calls `nf_patch -n` or keeps its own Python
  check (both must agree; tests pin the same table).
