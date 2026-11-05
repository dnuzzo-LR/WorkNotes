# nfupgrader Patches Tab Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A Patches tab that lists netFLEX patch RPMs in the depot dirs and installs the one eligible `netFLEX-CORE-PATCH` on the local host via a new `nf_patch` ksh script (`rpm -Uvh`), enforcing release, arch and strict sequence.

**Architecture:** Eligibility is a pure Python function (`patches.evaluate`) fed by a gatherer that runs `rpm` through the Host seam; `nf_patch` re-implements the same rules in ksh so a hand run is equally safe. The API launches `nf_patch` detached through the existing httpd side-effect pattern (202 from the dispatcher, spawn in `safe_dispatch` under `api._FIX_LOCK`); `nf_patch` joins `launcher.anything_running` so every other action is refused while it runs.

**Tech Stack:** Python 3.6.8 stdlib, ksh88, vanilla JS/HTML/CSS (no build).

**Spec:** `~/WorkNotes/design/2026-11-05-nfupgrader-patches-tab-design.md` — read it first; its "What a patch RPM does" and "Eligibility rules" sections are normative.

## Global Constraints

- ksh88-safe: no arrays, no `PIPESTATUS`, no `set -o pipefail`; wrap commands with `run_logged <tag> cmd…`; `#! /usr/bin/ksh`.
- Python 3.6.8 stdlib only; `.format()` not f-strings; `subprocess` with `stdout=PIPE, stderr=PIPE, universal_newlines=True`.
- Every command the service runs goes through `ctx.host.run(argv)` (tests use `FakeHost`, which returns rc 1 "unmocked" for unknown argv).
- Supported package NAME: exactly `netFLEX-CORE-PATCH`. Install command: exactly `rpm -Uvh <file>`.
- Do not modify `nf_upgrade`, `nf_upgrader`, or `ref/`. `sh test/nf_fork_verify.sh` must still print `VERIFY OK`.
- Branch per change; do not commit to `main` directly; final merge only on the user's "commit and merge" (ff-merge locally, no remote).
- Full suite at the end of every task: `python3 -m unittest discover -s tests -p 'test_*.py'`, `ksh test/nf_patch_test.ksh` (once it exists), `sh test/nf_fork_verify.sh`.

## Review Focus

1. **Several installed versions of `netFLEX-CORE-PATCH`** (rpm -q prints more than one line) — use the highest; a stale lower line must not make an older patch look "next".
2. **Leading-zero loads** (`5.5.0.08` vs `5.5.0.9`) — compare loads as integers in Python and in ksh (`test -gt` is decimal; never use `$(( ))` on `08`).
3. **A depot file whose name contains `PATCH` but `rpm -qp` fails** (truncated copy, permission) — status `unreadable`, never installable, never breaks the listing.
4. **Two files with the same version/arch in different depot dirs** — both listed; only the first in depot-dir order is `installable` (no duplicate Install buttons).
5. **Service restarted while `nf_patch` runs** — the job handle is lost; the tab must still show "a patch is running" (via `launcher.patcher_running`) and, afterwards, the result from the newest `patch_inc_<host>.*` trace's `RESULT:` line.

Each item has a named test in the owning task below.

---

### Task 1: Pure eligibility (`nfupgrader/patches.py`)

**Files:**
- Create: `nfupgrader/patches.py`
- Test: `tests/test_patches.py`

**Interfaces:**
- Produces:
  - `split_version(version: str) -> (str, int) | None` — `"5.4.1.32"` → `("5.4.1", 32)`; `None` if fewer than 4 dotted parts or the last isn't digits.
  - `parse_reboot_loads(scripts_out: str) -> list[int]` — from `rpm -qp --scripts` output, the ints in the first `REBOOT_LOADS="…"` line; `[]` if absent/empty.
  - `reboot_required(reboot_loads, current_load, install_load) -> bool` — True iff any `rl` has `current_load < rl or install_load == rl` (verbatim scriptlet rule).
  - `evaluate(installed: dict, files: list[dict], host_block: str|None, app_up: bool) -> list[dict]`
    - `installed = {"core": "5.4.1.28"|None, "core_arch": "i686"|None, "patch": "5.4.1.30"|None}`
    - each file in: `{"path", "name": file basename, "pkg": NAME|None, "version": VERSION|None, "arch": ARCH|None, "reboot_loads": [int]}` (`pkg None` = rpm -qp failed)
    - each row out: the input dict plus `"status"` ∈ `installable | installed | out_of_sequence | wrong_release | wrong_arch | unsupported | unreadable`, `"reason"` (human text), `"needs_stop"` (bool, only ever True on the installable row).
  - `current_load(installed) -> int|None` — PATCH load if its generic == CORE generic, else CORE load; `None` if no CORE.

- [ ] **Step 1: Write the failing tests** in `tests/test_patches.py` (`class TestEvaluate(unittest.TestCase)`), using a helper `f(name, pkg, ver, arch="i686")`. With `CORE = {"core": "5.4.1.28", "core_arch": "i686", "patch": None}`:
  - `test_none_installed_lowest_above_core_is_next`: files `.30, .29, .31` → `.29 installable`, `.30`/`.31 out_of_sequence` with reason `"install 5.4.1.29 first"`.
  - `test_core_load_or_below_is_installed`: file `.28` with no patch → `installed`.
  - `test_patch_installed_strict_next`: `patch "5.4.1.30"`, files `.30 .31 .32` → `installed, installable, out_of_sequence ("install 5.4.1.31 first")`.
  - `test_gap_nothing_installable`: `patch .30`, files `.32` only → `.32 out_of_sequence`, no installable row.
  - `test_wrong_release`: file `5.5.0.02` → `wrong_release`, reason contains `"5.4.1"`.
  - `test_wrong_arch`: x86_64 file on i686 core → `wrong_arch`.
  - `test_unsupported_names`: pkgs `netFLEX-CORE-IPATCH`, `INC-CORE-PATCH`, `INC-ATTEXT-PATCH` → `unsupported`.
  - `test_unreadable` (Review Focus 3): `pkg None` → `unreadable`, others still evaluated.
  - `test_leading_zero_loads` (RF 2): core `5.5.0.07`, files `5.5.0.08`, `5.5.0.9` → `.08 installable`, `.9 out_of_sequence`.
  - `test_duplicate_version_only_first_installable` (RF 4): two `.29` rows → first `installable`, second `out_of_sequence` reason `"duplicate of <first name>"`.
  - `test_host_block_blocks_all`: `host_block="a staged upgrade is present (/usr/cnc_stage)"` → no row `installable`; the row that would have been installable gets status `blocked` with `reason == host_block`; other rows keep their statuses.
  - `test_needs_stop`: installable `.29` with `reboot_loads [29]`, `app_up True` → `needs_stop True`; `app_up False` → `False`.
  - `test_no_core`: `core None` → every supported row `blocked`, reason `"netFLEX-CORE is not installed"`.
  - `TestHelpers`: `split_version("5.4.1")` is `None`; `parse_reboot_loads('x\nREBOOT_LOADS="29 31"\n')` == `[29, 31]`; `parse_reboot_loads('REBOOT_LOADS=""')` == `[]`; `reboot_required([31], 30, 31)` True, `([29], 30, 31)` False.

- [ ] **Step 2:** `python3 -m unittest tests.test_patches -v` → FAIL (`ImportError`).
- [ ] **Step 3: Implement** the four functions. Order of evaluation per row: unreadable → unsupported → wrong_release → wrong_arch → installed (load ≤ current) → candidate. The single "next" load is `current+1` if a patch is installed, else the minimum candidate load > core load; first candidate with that load is `installable` (then `blocked` if `host_block`), all other candidates `out_of_sequence`. Status set: add `blocked`.
- [ ] **Step 4:** tests PASS.
- [ ] **Step 5: Commit** `feat(patches): pure patch eligibility rules`.

### Task 2: Gathering + CORE depot list excludes patches

**Files:**
- Modify: `nfupgrader/patches.py`, `nfupgrader/cfg.py:94-107` (`list_depots`)
- Test: `tests/test_patches.py`, `tests/test_cfg.py`

**Interfaces:**
- Consumes: Task 1 `evaluate`, `parse_reboot_loads`, `current_load`.
- Produces: `gather(host, dirs, stage_root="/usr/cnc_stage", incroot="/usr/cnc") -> dict`:
  `{"installed": {...core, core_arch, patch, current_load}, "host_block": str|None, "app_up": bool, "patches": [rows from evaluate]}`.
  Commands it issues (exact argv, mock these):
  - `["find", d, "-maxdepth", "1", "-name", "*PATCH*.rpm"]` per dir (rc≠0 → skip dir); sort paths by name within a dir.
  - `["rpm", "-qp", "--qf", "%{NAME} %{VERSION} %{ARCH}\\n", path]` (literal backslash-n in the argv string, as rpm expects).
  - `["rpm", "-qp", "--scripts", path]` — only for the row that ends up `installable` (evaluate once without reboot loads, then fetch scripts for that one row and re-evaluate).
  - `["rpm", "-q", "--qf", "%{VERSION} %{ARCH}\\n", "netFLEX-CORE"]`, `["rpm", "-q", "--qf", "%{VERSION}\\n", "netFLEX-CORE-PATCH"]`, `["rpm", "-q", "netFLEX-CORE-IPATCH"]`.
  - `["test", "-e", stage_root]`, `["test", "-L", stage_root]`, `["test", "-f", incroot + "/.UPGRADE_LOCK"]`, `["test", "-f", incroot + "/.CNC_UP"]`.
  - `host_block` text, first that applies: CORE missing → `"netFLEX-CORE is not installed"`; IPATCH rc 0 → `"an incremental patch (netFLEX-CORE-IPATCH) is installed — contact support"`; `.UPGRADE_LOCK` → `"an upgrade is in progress (/usr/cnc/.UPGRADE_LOCK)"`; stage exists or is a link → `"a staged upgrade is present (/usr/cnc_stage) — finish or back out the upgrade first"`.

- [ ] **Step 1: Failing tests** `TestGather` with a `FakeHost`:
  - `test_gather_lists_and_evaluates`: one dir, two files (`.29`, `.30`), core `.28 i686`, no patch → rows `installable`, `out_of_sequence`; scripts fetched only for `.29` (assert on `host.calls`).
  - `test_multiple_installed_patch_versions_use_highest` (RF 1): `rpm -q` PATCH prints `"5.4.1.29\n5.4.1.30\n"` → `installed["patch"] == "5.4.1.30"`, `.31` installable.
  - `test_missing_dir_skipped`, `test_ipatch_blocks`, `test_stage_link_blocks`, `test_upgrade_lock_blocks` (exact `host_block` strings above).
  - `tests/test_cfg.py::test_list_depots_excludes_patch_files`: find output includes `netFLEX-CORE-PATCH-5.4.1.32-1.rhel8.i686.rpm` and `netFLEX-CORE-5.4.1.28-1.rhel8.i686.rpm` → only the CORE file returned.
- [ ] **Step 2:** run → FAIL.
- [ ] **Step 3: Implement** `gather`; in `cfg.list_depots` skip names containing `"PATCH"`.
- [ ] **Step 4:** PASS (full Python suite).
- [ ] **Step 5: Commit** `feat(patches): gather installed state and depot patches; CORE list drops PATCH files`.

### Task 3: `nf_patch` script

**Files:**
- Create: `nf_patch` (mode 755), `test/nf_patch_test.ksh`
- Modify: `tools/make_release.sh` / `tools/install.sh` only if they list shipped files explicitly (check; add `nf_patch` beside `nf_install`).

**Interfaces:**
- Produces (CLI, used by Task 4):
  `nf_patch -f <rpm> [-l <logdir>] [-n] [-h]`. Exit 0 installed (or eligible with `-n`), 1 refused (rpm never invoked), 2 `rpm -Uvh` failed or post-verify failed.
  Trace: `${logdir}/patch_inc_${HOSTNAME}.$$`, all output via `nf_log.ksh`. The **last line** is always one of:
  `INFO  RESULT: installed <version>` · `INFO  RESULT: eligible <version>` (`-n`) · `ERROR RESULT: refused: <reason>` · `ERROR RESULT: failed: <reason>`.
  Log dir: `-l`, else `$INCLOGDIR`, else `/usr/cnc/logs`; export `INCLOGDIR=<logdir>` (run_logged needs it). Foreground only (no self-backgrounding).
  Overrides for tests: `NFP_INCROOT` (default `/usr/cnc`), `NFP_STAGEROOT` (default `/usr/cnc_stage`), `NFP_SKIP_ROOT=YES` (skip the uid-0 check).

- [ ] **Step 1: Failing tests** in `test/nf_patch_test.ksh`, built like `test/nf_install_test.ksh` (sandbox `$SB`, `mkstub`, `assert_eq/assert_rc/assert_match`, `nf_test_summary`). Stub `rpm` driven by files in `$SB`: `rpmdb_core` (`"5.4.1.28 i686"`), `rpmdb_patch` (one version per line), `rpmdb_ipatch` (exists = installed), and `-qp` answering from a `$SB/meta/<basename>` file (`"NAME VERSION ARCH"`; missing → exit 1); `-qp --scripts` cats `$SB/scripts/<basename>` if present; `-Uvh` appends to `calls`, writes the new version to `rpmdb_patch`, exits `${FAIL_RPM:-0}`. Stub `ps` printing `$SB/ps` (default empty). Tests (each asserts rc, the trace's last line, and for refusals that `calls` has no `-Uvh`):
  - `t_install_first_patch`: depot `.29 .30`, install `.29` → rc 0, `RESULT: installed 5.4.1.29`, `rpm -Uvh <path>` in calls.
  - `t_refuse_not_lowest`: install `.30` with `.29` in same dir → rc 1, `refused: install 5.4.1.29 first`.
  - `t_strict_next`: patch `.30` installed, install `.32` → rc 1.
  - `t_refuse_wrong_release`, `t_refuse_wrong_arch`, `t_refuse_unsupported_ipatch_file`, `t_refuse_unreadable`.
  - `t_refuse_ipatch_installed`, `t_refuse_stage_exists` (dir and link), `t_refuse_upgrade_lock`.
  - `t_refuse_other_running`: `$SB/ps` contains `/usr/bin/ksh /opt/nfupgrader/nf_upgrader -u` → rc 1.
  - `t_refuse_needs_stop`: scripts file has `REBOOT_LOADS="29"`, `$NFP_INCROOT/.CNC_UP` exists → rc 1 `refused: … netFLEX must be stopped`.
  - `t_dry_run`: `-n` on eligible → rc 0 `RESULT: eligible`, no `-Uvh`.
  - `t_rpm_fails`: `FAIL_RPM=1` → rc 2 `RESULT: failed: rpm -Uvh exited 1`.
  - `t_multiple_patch_versions` (RF 1): `rpmdb_patch` has `.29` and `.30` → `.31` accepted.
  - `t_leading_zero` (RF 2): core `5.5.0.07`, install `5.5.0.08` → rc 0.
- [ ] **Step 2:** `ksh test/nf_patch_test.ksh` → FAIL (no script).
- [ ] **Step 3: Implement `nf_patch`.** Same header/trap/`umask`/`nf_log.ksh` sourcing as `nf_install`; `refuse <msg>` = `logerror "RESULT: refused: <msg>"; exit 1`. Steps in the spec's order (root → readable → identity → name → CORE installed → arch → IPATCH → `.UPGRADE_LOCK` → stage → release → sequence → other running → reboot/app-up). Same-directory "lowest" scan: every `*PATCH*.rpm` in `dirname <rpm>` whose `-qp` NAME is `netFLEX-CORE-PATCH`, same generic, same arch, load > core load. "Other running": a `ps -eo pid,args` line (pid ≠ `$$`) whose first or second word's basename is `nf_upgrader`, `nf_install` or `nf_patch`. Then `run_logged rpm rpm -Uvh "${FILE}"` (rc≠0 → `failed: rpm -Uvh exited <rc>`, exit 2); verify highest `rpm -q --qf '%{VERSION}\n' netFLEX-CORE-PATCH` equals the file's VERSION (else `failed: rpm reports <v> after install`, exit 2). Usage text and a header comment in the `nf_install` style.
- [ ] **Step 4:** `ksh test/nf_patch_test.ksh` all pass; `sh test/nf_fork_verify.sh` → `VERIFY OK`.
- [ ] **Step 5: Commit** `feat(nf_patch): guarded rpm -Uvh install of a netFLEX-CORE-PATCH`.

### Task 4: Launch plumbing (launcher, Context, httpd, Log follow)

**Files:**
- Modify: `nfupgrader/launcher.py`, `nfupgrader/api.py:17-28` (Context + defaults), `nfupgrader/api.py:225-251` (`_active_tracefile`), `nfupgrader/httpd.py` (path wiring, `safe_dispatch`, new side effect)
- Test: `tests/test_launcher.py`, `tests/test_httpd.py`, `tests/test_api.py`

**Interfaces:**
- Produces:
  - `launcher.patcher_running(host) -> bool` (= `script_running(host, "nf_patch")`); `anything_running` now `upgrader or installer or patcher`.
  - `launcher.build_patch_argv(nf_patch_path, rpm_path, logdir) -> list` = `[nf_patch_path, "-f", rpm_path, "-l", logdir]`; `launcher.launch_patch(nf_patch_path, rpm_path, logdir) -> Popen` (detached like `launch_install`, `cwd=None`).
  - `Context` gains trailing field `nf_patch_path`; defaults tuple becomes `(None,) * 15`. httpd main: `NFU_PATCH_PATH` env, default `os.path.join(here, "..", "nf_patch")`.
  - `httpd.patch_side_effect(ctx, ip, rpm_path, perform=None) -> (status, dict)`: holds `api._FIX_LOCK` (non-blocking acquire; busy → 409 `"another action is running"`), re-checks `launcher.anything_running` (→ 409), spawns via `perform` (default `launcher.launch_patch(ctx.nf_patch_path, rpm_path, api.upgrade_logdir(ctx))`), sets `ctx.state["patch_job"] = {"popen": p, "path": rpm_path, "version": <from dispatcher body>, "client": ip}` and `ctx.state["log_follow"] = "patch"`, returns `202 {"accepted": True, "path": rpm_path}`. Spawn exception → audit `launch_error`, 500.
  - `safe_dispatch`: on `/api/patches/install` + 202, read `path`/`version` from the dispatcher's response and call `patch_side_effect`.
  - Any other accepted launch/reset sets `ctx.state["log_follow"] = None`.
  - `api._active_tracefile`: if `ctx.state.get("log_follow") == "patch"` (and no `ctx.tracefile`) → `logtail.latest_trace(upgrade_logdir(ctx), "patch", ctx.hostname)`. Progress (`ctx.state["phase"]`) is never set to `"patch"`.

- [ ] **Step 1: Failing tests:** `test_launcher`: `patcher_running` true for `ksh …/nf_patch -f x`, false for `vi nf_patch`; `anything_running` true when only `nf_patch` runs; `build_patch_argv` exact list. `test_httpd`: `patch_side_effect` with a stub `perform` sets `patch_job` and `log_follow`, returns 202; returns 409 when `_FIX_LOCK` is held; `safe_dispatch` routes a 202 from a stub dispatcher to it; a stage launch clears `log_follow`. `test_api`: `/api/log` follows the newest `patch_inc_<host>.N` when `log_follow == "patch"`; `/api/progress` is unchanged by it.
- [ ] **Step 2:** FAIL. **Step 3:** implement. **Step 4:** full suite PASS.
- [ ] **Step 5: Commit** `feat(patches): launch nf_patch detached; log tab follows patch trace`.

### Task 5: API endpoints, guards and audit

**Files:**
- Modify: `nfupgrader/api.py` (new block before the final 404)
- Test: `tests/test_patches_api.py` (new)

**Interfaces:**
- Consumes: `patches.gather` (Task 2), `launcher.patcher_running` (Task 4), `ctx.state["patch_job"]`.
- Produces:
  - `GET /api/patches` → `gather(...)` result plus `"running": bool` (`patcher_running`), `"available": bool`, `"reason": str|None`, `"last": {"trace": path|None, "result": "<RESULT line text>"|None}` (from `logtail.latest_trace(upgrade_logdir, "patch", hostname)`, last line if it contains `RESULT:`). Unavailable reasons (checked in order): preview → `"preview mode"`; `host_mode == "install"` → `"netFLEX is not installed"`.
  - Completion: on each GET, if `ctx.state["patch_job"]` exists and its `popen.poll()` is not None → audit `patch_install_done` (rc 0) or `patch_install_failed` (rc≠0; with `rc`, `trace`, `path`, `version`, `client`), then delete `patch_job`.
  - `POST /api/patches/install {"path": str}` → 400 bad json/missing path; 409 in preview (`"preview mode"`), boot menu open, `fix_in_progress()`, `_snapshot_busy`, `anything_running`; then `gather`; path must equal a row's `path` with status `installable` and `needs_stop False`, else audit `patch_install_refused` (`path`, `reason`, `client`) and 400 `{"error": <row reason or "not in the depot list">}`. On success audit `patch_install_started` (`path`, `version`, `client`) and return 202 `{"accepted": True, "path": …, "version": …}`.
  - Also: wherever reason text says "an install or upgrade is running" (`api.py:207`, `:292`), make it "an install, upgrade or patch is running".

- [ ] **Step 1: Failing tests** (reuse `tests/test_api.py`'s `make_ctx` pattern with `FakeHost` mocks for Task 2's argv): GET lists rows; GET in install mode → `available False`; POST happy path → 202 + `patch_install_started`; POST non-installable path → 400 + `patch_install_refused`; POST `needs_stop` row → 400; POST while `nf_upgrader` running → 409; POST in preview → 409; completion: fake popen with `poll()` → 2 audits `patch_install_failed` once and clears the job; **RF 5** `test_running_without_job_handle`: no `patch_job`, `nf_patch` process mocked as running → `"running": True`; and `last.result` read from a trace file whose last line is `… ERROR RESULT: refused: x`.
- [ ] **Step 2:** FAIL. **Step 3:** implement. **Step 4:** full suite PASS.
- [ ] **Step 5: Commit** `feat(patches): /api/patches list and install with guards and audit`.

### Task 6: Patches tab UI + README

**Files:**
- Modify: `nfupgrader/web/index.html` (tab button after Upgrade: `<button class="tab" data-tab="patches" id="tab-btn-patches">Patches</button>`; `<section class="panel" id="tab-patches">`), `nfupgrader/web/app.js`, `nfupgrader/web/style.css`, `README.md`, `tests/test_web_assets.py`
- Test: `tests/test_web_assets.py`

**Interfaces:**
- Consumes: Task 5 endpoints.
- Element ids (add to `REQUIRED_IDS`): `tab-btn-patches`, `tab-patches`, `patch-installed`, `patch-banner`, `patch-table`, `btn-patch-refresh`, `patch-msg`, `patch-last`.
- JS: `function refreshPatches()` (called from `initTabs` `show()` when `name === "patches"`, and by Refresh); while `running`, poll every 3 s until false, then refresh once more. Tab button greyed (`disabled` class, like Boot menu) when `available` is false, with `reason` as title.

- [ ] **Step 1: Failing tests** in `tests/test_web_assets.py`: ids present; `data-tab="patches"` appears right after `data-tab="upgrade"`; `app.js` contains `function refreshPatches(` and `"/api/patches/install"`; the confirm copy contains `"netFLEX stays up, but its processes will be restarted"`; the needs-stop copy contains `"This patch requires netFLEX to be stopped — use the Boot menu tab"`.
- [ ] **Step 2:** FAIL.
- [ ] **Step 3: Implement.** Layout as the spec's mock-up: installed line (`CORE <v> (<arch>)  PATCH <v|—>  (current load N)`); `host_block` in `#patch-banner`; table File / Version / Status, only the `installable` row gets an Install button (disabled with the needs-stop copy when `needs_stop`). Install → `showConfirm({title: "Install patch <version> on <host>?", ok: "Install patch", body: "netFLEX stays up, but its processes will be restarted. …"})` → POST; on 202 show "Installing… see Log tab" with a link calling `showTab("log")`. `#patch-last` shows `last.result` and `last.trace` path ("send this file to support" on refused/failed).
- [ ] **Step 4:** full suite PASS.
- [ ] **Step 5: README:** new "## Patches tab" section (what's listed, the eligibility rules in one list, `nf_patch` usage/exit codes/trace, refusals, audit events, "IPATCH/INC/ATTEXT not supported"); add `ksh test/nf_patch_test.ksh` to Testing; update the `NFU_DEPOT_DIRS` row (CORE list excludes `*PATCH*`; Patches tab scans the same dirs); add `nf_patch` to the Layout table; add a "Testing" line to `CLAUDE.md` for `nf_patch_test.ksh`.
- [ ] **Step 6: Commit** `feat(ui): Patches tab`.

### Task 7: Manual check on holmvm32 (user-run)

- [ ] Copy a real `netFLEX-CORE-PATCH-*.rpm` matching the box's CORE into `/opt/nfupgrader`; open the tab; confirm rows/statuses and the installed line.
- [ ] `nf_patch -f <rpm> -n` from a shell → `RESULT: eligible …`.
- [ ] Install from the tab; Log tab follows `patch_inc_*`; the RPM scriptlet output appears as `EXEC [rpm]` lines; Overview PATCH version updates; audit has started/done.
