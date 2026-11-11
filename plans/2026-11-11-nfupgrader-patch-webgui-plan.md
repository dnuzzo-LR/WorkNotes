# Install the web GUI with a patch (#1 part B) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** One Install click on the Patches tab installs the patch RPM and, when "Also install the web GUI" is ticked, the matching `LINUXWEB64…rhel<N>.tar` from the RPM's directory, with one `nf_patch` run, one trace and one result.

**Architecture:** A new tiny ksh helper `nf_webbuild <tar>` is the single implementation of "what build is inside this web tar" (tar → `lwebdata.Z` → cpio → run the bundled `webinfo -j`). The service (Python, `patches.py`) calls it through `host.run` to decide the checkbox; `nf_patch -w <tar>` calls it again before touching rpm, then installs the tar itself (`lwebsetup -r`, `cmmperm`) and judges the result from `lwebsetup`'s output plus `webinfo -j`.

**Tech Stack:** ksh88-safe shell (`nf_patch`, `nf_webbuild`), Python 3.6.8 stdlib service, vanilla JS UI.

**Spec:** `~/WorkNotes/design/2026-11-11-nfupgrader-patch-webgui-design.md` (approved 2026-11-11).

## Global Constraints

- Shipped shell is ksh88-safe: no `PIPESTATUS`, no `set -o pipefail`, no arrays, no `if !` (use `||`); capture sub-commands with `run_logged` / temp files, never `cmd | x` where `cmd`'s status matters.
- Python 3.6.8 stdlib only; no f-strings; `subprocess.run(..., stdout=PIPE, stderr=PIPE, universal_newlines=True)`.
- A web tar is a candidate only if: in the **same directory as the patch RPM**, name matches `LINUXWEB*.tar`, name has no `ATT`, name contains `.rhel<M>.` with `<M>` = major of `VERSION_ID` in `/etc/os-release`.
- A tar's build is **only** what its own `webinfo -j` says; never parsed from the name. Match = same release (generic) and numerically equal build to the patch version (`036` == `36`).
- Mismatched or unreadable tar: never installable — UI greys the checkbox; `nf_patch -w` refuses (exit 1) before rpm.
- Temp dirs for reading a tar's build: under the netFLEX root (`${NFP_INCROOT:-/usr/cnc}`), never `/tmp` (STIG `noexec`).
- Web install steps, in order: `${INCROOT}/webfloppy` (cleared), `tar xf`, `./lwebsetup -r ${INCROOT}` with stdin `y\nn\n`, `su cmm -c ${INCROOT}/bin/cmmperm`, remove `webfloppy`, then `webinfo -j` must equal the patch.
- Web step failed iff: tar fails, OR lwebsetup output lacks `Installation Complete!`, OR has a line starting `ERROR:`, OR cmmperm fails, OR post-check build ≠ patch. No timeout.
- Results (last trace line) / exit codes: `INFO  RESULT: installed <v> (web GUI <v>)` exit 0 (with `-w`); `INFO  RESULT: installed <v>` exit 0 (without `-w`, unchanged); `WARN  RESULT: installed <v>; web GUI not updated: <reason>` **exit 3**; refused 1 / failed 2 unchanged.
- Checkbox ticked by default when a matching tar exists. Confirmation adds: "Web users are disconnected while the web GUI is reinstalled (lwebsetup restarts the web processes). The web step can take several minutes."
- Greyed-out notes: `no web GUI tar for <v> found (found: <b1>, <b2>)`, `no web GUI tar for <v> found`, `could not read the web GUI build from <name>` (when it is the only candidate).
- When several tars match: prefer a name with a number between `LINUXWEB64.` and `.rhel` (numbered), else first by name.

## Review Focus

1. **The extracted `webinfo` cannot run** (noexec mount, wrong arch) → treated as unreadable (greyed / refused), never as a match. Test in Task 1 (`webinfo` not executable).
2. **A tar for the other RHEL major beside the RPM** (`.rhel9.` on RHEL 8) → ignored, not offered; `-w` refuses. Tests in Tasks 2 and 4.
3. **The real `lwebsetup` prints `ERROR: …` then exits 0** → exit 3 with that ERROR line as the reason, not success. Test in Task 4.
4. **The UI posts a tar path that is not the scan's matching tar** (stale page, hand-made request) → 409, nf_patch never started. Test in Task 3.
5. **nf_patch exits 3** → service audits `patch_install_web_failed`, tab shows a warning (not "bad", not success) with the trace. Tests in Tasks 3 and 5.

---

### Task 1: `nf_webbuild` — read the build inside a web tar

**Files:**
- Create: `nf_webbuild` (repo root, executable, sibling of `nf_patch`)
- Create: `test/nf_webbuild_test.ksh`
- Modify: `CLAUDE.md` (Testing list), `README.md` (Layout table: one row)

**Interfaces:**
- Produces: `nf_webbuild <tar>` → stdout = the tar's `webinfo -j` output verbatim, exit 0; on any failure exit 1 and one line on stderr `nf_webbuild: <reason>` (reasons: `cannot read <tar>`, `no lwebdata.Z in <tar>`, `cannot unpack lwebdata.Z`, `no web/bin/webinfo in lwebdata`, `webinfo did not run`). Temp dir `mktemp -d "${NFP_INCROOT:-/usr/cnc}/.nfweb.XXXXXX"`, always removed (trap).
- Produces (test helper, reused by Task 4): `mkwebtar <path> <release> <build> [lwebsetup-body]` in `test/nf_webbuild_test.ksh`'s style — copy it into `nf_patch_test.ksh` in Task 4 rather than sourcing across files.

- [ ] **Step 1: Write the failing tests** (`test/nf_webbuild_test.ksh`, same assert helpers/style as `test/nf_log_test.ksh`). `mkwebtar` builds a real tar: dir with `web/bin/webinfo` (a `#!/bin/sh` printing `{ "release" : "$2", "build" : "$3"}`, chmod +x), `find web | cpio -o > lwebdata`, `gzip -c lwebdata > lwebdata.Z` (gzip -dc reads it), a `lwebsetup` stub, then `tar cf <path> lwebdata.Z lwebsetup`. Cases:
  - `good`: rc 0, stdout `{ "release" : "5.4.0", "build" : "36"}`.
  - `no lwebdata.Z` (tar with only `lwebsetup`): rc 1, stderr matches `no lwebdata.Z in`.
  - `not a tar` (text file): rc 1, `cannot read`.
  - `webinfo not executable` (chmod -x before cpio): rc 1, `webinfo did not run`.
  - `no temp left`: after each case, `ls -A ${NFP_INCROOT}` shows no `.nfweb.*`.
- [ ] **Step 2: Run, verify it fails** — `ksh test/nf_webbuild_test.ksh` → fails (`nf_webbuild` not found).
- [ ] **Step 3: Implement `nf_webbuild`** — `tar xf <tar> -C <tmp> lwebdata.Z`, `gzip -dc <tmp>/lwebdata.Z > <tmp>/lwebdata`, `(cd <tmp> && cpio -id web/bin/webinfo < lwebdata)`, `[ -x <tmp>/web/bin/webinfo ]`, `<tmp>/web/bin/webinfo -j`; each step checked via `||`. Header comment states why (`webinfo` is self-contained; build compiled in; name never trusted).
- [ ] **Step 4: Run, verify it passes** — `ksh test/nf_webbuild_test.ksh` → `---- N passed, 0 failed ----`.
- [ ] **Step 5: Checkpoint** — leave changes uncommitted on the branch (repo workflow: commit only on the user's \"commit and merge\"); intended commit message for the squash: `feat(nf_webbuild): read the build inside a LINUXWEB64 tar`.

### Task 2: Service — find the matching web tar for the eligible patch

**Files:**
- Modify: `nfupgrader/patches.py`
- Test: `tests/test_patches.py`

**Interfaces:**
- Consumes: `nf_webbuild <tar>` (Task 1); existing `parse_webinfo(out) -> (release, int build) | None`, `split_version(v) -> (generic, int load) | None`.
- Produces:
  - `rhel_major(host) -> str | None` — from `host.run(["cat", "/etc/os-release"])`, `VERSION_ID="8.10"` → `"8"`.
  - `web_tar_candidates(host, rpm_dir, major) -> [name]` — `host.run(["find", rpm_dir, "-maxdepth", "1", "-name", "LINUXWEB*.tar"])`, filtered (no `ATT`, contains `.rhel<major>.`), sorted.
  - `read_tar_build(host, path, webbuild) -> (release, int build) | None` — `host.run([webbuild, path], timeout=120)`, parsed with `parse_webinfo`; cached in a module dict keyed `(path, size, mtime)` from `host.run(["stat", "-c", "%s %Y", path])`.
  - `pick_web_tar(version, tars) -> (path | None, note | None)` — `tars` = `[(path, build_tuple_or_None)]`; applies match/prefer-numbered/notes per Global Constraints.
  - `gather(host, dirs, stage_root=..., incroot=..., webbuild=None)` — when `webbuild` is given, the **installable** row gains `web_tar` and `web_tar_note`; other rows unchanged; `webbuild=None` → keys absent (existing callers/tests unaffected).
- [ ] **Step 1: Write the failing tests** (FakeHost; `webbuild="/o/nf_webbuild"`):
  - `test_rhel_major`: `VERSION_ID="8.10"` → `"8"`; `VERSION_ID=9` → `"9"`; missing → `None`.
  - `test_candidates_filter`: dir holds `LINUXWEB64.rhel8.tar`, `LINUXWEB64.36.rhel8.tar`, `LINUXWEB64.rhel9.tar`, `LINUXWEB64ATT.rel8.tar`, `LINUXWEB64.tar` → major 8 gives exactly the first two.
  - `test_pick_prefers_numbered_match`: both match 5.4.0.36 → numbered path, note None.
  - `test_pick_mismatch_note`: only 5.4.0.37 → `(None, "no web GUI tar for 5.4.0.36 found (found: 5.4.0.37)")`.
  - `test_pick_none_found`: `[]` → `(None, "no web GUI tar for 5.4.0.36 found")`.
  - `test_pick_unreadable`: one tar, build None → `(None, "could not read the web GUI build from LINUXWEB64.rhel8.tar")`.
  - `test_read_tar_build_cached`: two calls with same stat → `nf_webbuild` run once; changed mtime → run again.
  - `test_gather_installable_row_gets_web_tar`: patch `/d/<N29>` installable, `/d/LINUXWEB64.29.rhel8.tar` builds `5.4.1.29` → row `web_tar == "/d/LINUXWEB64.29.rhel8.tar"`, `web_tar_note is None`; out-of-sequence rows have no `web_tar` key.
  - `test_gather_only_rpm_directory` (Review Focus 2's sibling): matching tar in another depot dir `/e` → not used, note "no web GUI tar … found".
- [ ] **Step 2: Run, verify they fail** — `python3 -m unittest tests.test_patches` → errors (`rhel_major` not defined …).
- [ ] **Step 3: Implement** the five functions above in `patches.py`; the installable row's directory is `os.path.dirname(row["path"])`.
- [ ] **Step 4: Run, verify pass** — `python3 -m unittest discover -s tests -p 'test_*.py'` → `OK`.
- [ ] **Step 5: Checkpoint** — leave changes uncommitted on the branch (repo workflow: commit only on the user's \"commit and merge\"); intended commit message for the squash: `feat(patches): find the web GUI tar matching the eligible patch`.

### Task 3: Service — accept the web tar on Install, pass `-w`, audit exit 3

**Files:**
- Modify: `nfupgrader/api.py` (`GET /api/patches`, `POST /api/patches/install`, `_patch_job_completion`), `nfupgrader/launcher.py`, `nfupgrader/httpd.py` (`perform_patch`, `patch_side_effect`, `handle` pass-through)
- Test: `tests/test_patches_api.py`, `tests/test_launcher.py`, `tests/test_httpd.py`

**Interfaces:**
- Consumes: `patches.gather(..., webbuild=...)` (Task 2).
- Produces:
  - `api.nf_webbuild_path(ctx) -> str` = `os.path.join(os.path.dirname(ctx.nf_patch_path), "nf_webbuild")` (no new Context field).
  - `POST /api/patches/install` body `{"path": <rpm>, "web": <tar path, optional>}`; 202 body adds `"web": <tar or null>`; `web` given but ≠ the fresh scan row's `web_tar` → 409 `{"error": "web GUI tar is not the matching one for <v>"}` + audit `patch_install_refused`.
  - `launcher.build_patch_argv(nf_patch_path, rpm_path, logdir, web_tar=None)` → appends `["-w", web_tar]` when given; `launch_patch(..., web_tar=None)`.
  - `httpd.patch_side_effect(ctx, ip, rpm_path, version=None, perform=None, web_tar=None)`; `perform_patch(ctx, rpm_path, web_tar=None)`; `patch_job` gains `"web"`.
  - `_patch_job_completion`: rc 3 → audit `patch_install_web_failed` (rc, trace, path, version, web, client); rc 0 / other unchanged.
- [ ] **Step 1: Write the failing tests**:
  - `test_build_patch_argv_with_web`: `[..., "-l", "/logs", "-w", "/d/LINUXWEB64.29.rhel8.tar"]`; without → unchanged.
  - `test_install_with_matching_web_accepted`: 202, body `web` == tar, audit `patch_install_started` has `web`.
  - `test_install_with_other_web_refused` (Review Focus 4): posted `/d/LINUXWEB64.rhel8.tar` while row's `web_tar` is the numbered one → 409, nf_patch not spawned.
  - `test_patch_side_effect_passes_web`: `perform` called with `web_tar`.
  - `test_completion_rc3_audited` (Review Focus 5): FakePopen(3) → one `patch_install_web_failed` record with `web`.
- [ ] **Step 2: Run, verify fail** — `python3 -m unittest tests.test_patches_api tests.test_launcher tests.test_httpd` → failures.
- [ ] **Step 3: Implement** the interfaces above; `GET /api/patches` calls `patches.gather(ctx.host, ctx.depot_dirs, webbuild=nf_webbuild_path(ctx))`, as does the install re-scan.
- [ ] **Step 4: Run, verify pass** — full Python suite `OK`, also with `LC_ALL=C`.
- [ ] **Step 5: Checkpoint** — leave changes uncommitted on the branch (repo workflow: commit only on the user's \"commit and merge\"); intended commit message for the squash: `feat(patches): install request carries the matching web GUI tar`.

### Task 4: `nf_patch -w <tar>` — check before rpm, install after, judge, exit 3

**Files:**
- Modify: `nf_patch`
- Test: `test/nf_patch_test.ksh`

**Interfaces:**
- Consumes: `nf_webbuild` (Task 1) at `$(dirname "$0")/nf_webbuild`; existing `web_check`, `run_logged`, `refuse`, `fail`, `PVER`, `INCROOT`, `DRYRUN`.
- Produces: option `-w <tar>` (usage text updated); env override `NFP_OS_RELEASE` (default `/etc/os-release`) for tests; functions `webtar_check` (pre-rpm, refuses) and `webgui_install` (post-rpm; prints the failure reason on stdout and returns 1). Exit 3 path via a `webfail <reason>` helper writing `logwarn "RESULT: installed ${PVER}; web GUI not updated: <reason>"` then `exit 3`.
- [ ] **Step 1: Write the failing tests** (copy `mkwebtar` from Task 1; stub `su` that runs its `-c` command; `NFP_OS_RELEASE` → sandbox file `VERSION_ID="8.10"`; real `nf_webbuild` used, located beside `nf_patch`). Tar `lwebsetup` stub bodies (called as `./lwebsetup -r <root>`): OK = writes `<root>/web/bin/webinfo` reporting the tar's build and prints `WEB GUI 5.4.1 Installation Complete!`; others as listed:
  - `web ok`: rc 0, last line `INFO  RESULT: installed 5.4.1.29 (web GUI 5.4.1.29)`, trace has `EXEC  [lwebsetup]`, `EXEC  [cmmperm]`, `${SB}/usr/cnc/webfloppy` absent.
  - `web mismatch`: tar builds 5.4.1.30 → rc 1, `refused: web GUI tar LINUXWEB64.rhel8.tar is 5.4.1.30, not 5.4.1.29`, rpm not run.
  - `web unreadable`: rc 1, `refused: cannot read the web GUI build from`.
  - `web not beside rpm`: tar in `${SB}/other/` → rc 1, `refused: web GUI tar must be in`.
  - `web other rhel` (Review Focus 2): `LINUXWEB64.rhel9.tar` → rc 1, `refused: web GUI tar is not for RHEL 8`.
  - `lwebsetup ERROR then exit 0` (Review Focus 3): stub prints `ERROR: lwebdata.Z missing` and exits 0 → rc 3, last line `WARN  RESULT: installed 5.4.1.29; web GUI not updated: lwebsetup: ERROR: lwebdata.Z missing`.
  - `lwebsetup incomplete`: stub prints nothing → rc 3, `web GUI not updated: lwebsetup did not complete`.
  - `post-check mismatch`: stub prints Complete but leaves webinfo at 5.4.1.28 → rc 3, `web GUI is 5.4.1.28 after lwebsetup`.
  - `dry run with -w`: rc 0, `INFO  RESULT: eligible 5.4.1.29`, trace has `web GUI tar LINUXWEB64.rhel8.tar is 5.4.1.29 (matches)`, rpm not run.
  - existing cases without `-w` unchanged (all 108 still pass).
- [ ] **Step 2: Run, verify fail** — `ksh test/nf_patch_test.ksh` → new cases fail (`-w` unknown option).
- [ ] **Step 3: Implement** — `webtar_check` runs among the existing checks (after the sequence check, before the dry-run exit): same-dir (`dirname` of `-f` file vs of `-w` file after `cd … && pwd`), `.rhel<M>.` in name, `nf_webbuild` output parsed with the same sed as `web_check` and compared numerically (`expr`). After rpm + verify: if `-w`, `webgui_install` in a subshell; scan the `[lwebsetup]` captured output (capture `run_logged` output to a temp file and `cat` it into the trace, then `grep` it: first `^ERROR:` line wins, else missing `Installation Complete!`); then `web_check`-style comparison must match; success → `loginfo "RESULT: installed ${PVER} (web GUI ${PVER})"`. Update the header comment's result list and the exit-code list (`3`).
- [ ] **Step 4: Run, verify pass** — `ksh -n nf_patch && ksh test/nf_patch_test.ksh` → `0 failed`; `sh test/nf_fork_verify.sh` → `VERIFY OK`.
- [ ] **Step 5: Checkpoint** — leave changes uncommitted on the branch (repo workflow: commit only on the user's \"commit and merge\"); intended commit message for the squash: `feat(nf_patch): -w installs the matching web GUI tar after the patch`.

### Task 5: UI and docs

**Files:**
- Modify: `nfupgrader/web/app.js` (`renderPatches`, `installPatch`, last-result display), `nfupgrader/web/style.css` (greyed note, warning result), `README.md` (Patches tab: Web GUI bullet rewritten; `nf_patch` bullet: `-w`, exit 3, results), `CLAUDE.md` (`nf_webbuild` test line)
- Test: `tests/test_web_assets.py`

**Interfaces:**
- Consumes: row `web_tar` / `web_tar_note` (Task 2); POST `web` (Task 3); results/exit 3 (Task 4).
- [ ] **Step 1: Write the failing tests**:
  - `test_patch_web_checkbox`: JS contains `id='patch-web-cb'`, `Also install the web GUI`, uses `p.web_tar` and `p.web_tar_note`, sets `disabled` when `!p.web_tar`, `checked` when `p.web_tar`.
  - `test_patch_install_posts_web`: `installPatch` posts `web:` only when the box is checked.
  - `test_patch_confirm_mentions_web_disconnect`: JS contains `Web users are disconnected while the web GUI is reinstalled` and `The web step can take several minutes`.
  - `test_patch_last_result_web_warning` (Review Focus 5): JS tests `/web GUI not updated/` and gives it class `warn` (not `bad`), still showing the trace with "send this file to support".
- [ ] **Step 2: Run, verify fail** — `python3 -m unittest tests.test_web_assets` → failures.
- [ ] **Step 3: Implement** — checkbox + note under the installable row (sketch in the spec's UI section); confirmation lists the tar name when ticked; README/CLAUDE.md as listed.
- [ ] **Step 4: Run all suites** — Python (default + `LC_ALL=C`) `OK`; `node --check nfupgrader/web/app.js`; `ksh test/nf_patch_test.ksh`, `ksh test/nf_webbuild_test.ksh`, `ksh test/nf_install_test.ksh`, `ksh test/nf_log_test.ksh` all `0 failed`; `sh test/nf_fork_verify.sh` → `VERIFY OK`.
- [ ] **Step 5: Checkpoint** — leave changes uncommitted on the branch (repo workflow: commit only on the user's \"commit and merge\"); intended commit message for the squash: `feat(ui): "Also install the web GUI" on the Patches tab`.

---

Branch: `feat/patch-webgui` (one branch for the feature). Per the repo workflow nothing is committed until the user says "commit and merge" after Task 5: then one commit (message summarising Tasks 1–5), ff-merge to `main`, re-run all suites on `main`, delete the branch, push. Release only when asked.
