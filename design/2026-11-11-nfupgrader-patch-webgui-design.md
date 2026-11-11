# nfupgrader — install the web GUI with a patch (#1 part B) — design

Date: 2026-11-11. Repo: `~/Git/nfupgrader` (standalone; ksh88-safe scripts,
Python 3.6.8 stdlib only — see the repo's CLAUDE.md). Builds on the Patches tab
(`~/WorkNotes/design/2026-11-05-nfupgrader-patches-tab-design.md`) and on part A
(v1.1.12: `webinfo -j` vs CORE/PATCH mismatch warning, `patches.web_status`).

## Why

A `netFLEX-CORE-PATCH` RPM does not carry the web GUI. The web GUI is a separate
build product, `LINUXWEB64[.<patch>].rhel<N>.tar`. In the STIG test, after the
patch core was at 5.4.0.36 and the web GUI at .35, and Support's manual web steps
(`tar -xvf`, `cmmperm`, `./lwebsetup`, save WEB GUI DataBase `y`, SAML `n`) had to
be done by hand. Part A only warns. Part B lets one Install click do both.

## Goals

- On the Patches tab, the eligible patch row gets a checkbox **Also install the
  web GUI**. Ticked, Install runs: patch RPM, then the web GUI tar, then a build
  check. One `nf_patch` run, one trace (`patch_inc_<host>.<pid>`), one result.
- Only a web tar whose build **equals the patch's version** can be installed.
  With none in the depot, the checkbox is greyed out and says what was found.
- `nf_patch` can do the same by hand: `nf_patch -f <rpm> -w <web tar>`.

## Non-goals

- A web-GUI-only install (no patch) — not now (option "b" was considered and not
  chosen). Part A's warning remains for that situation.
- ATT web tars (`LINUXWEB64ATT…`), SAML install, web GUI rollback.
- Changing `inc_linux_web_install` (netFLEX) — its bugs are filed separately.

## Anti-goals (would be a failure even if it "works")

- The tool installs a web GUI whose build differs from the patch (user decision:
  **grey out, never allow a mismatched tar**, no override).
- A web-step failure is hidden, or reported as if the patch failed (the RPM *is*
  installed; saying "failed" would invite a re-install).
- `-w` works only through the UI: the hand-run CLI must refuse a mismatched tar too.

## Facts this rests on (netFLEX, `~/Git/netflex`)

- `depot/web_packager_patch` writes `LINUXWEB64.<PATCH_NUMBER>.rhel<M>.tar` and a
  copy `LINUXWEB64.rhel<M>.tar` (the copy is overwritten by every build). Exact
  form of `<PATCH_NUMBER>` (e.g. `36` vs `5.4.0.36`) is not certain, so **the
  file name is never trusted for the build** — see "Reading a tar's build".
- Tar layout (`tar cf … *` in `package/`): top-level `lwebsetup` and
  `lwebdata.Z` = `compress`ed cpio of the `web/` tree, which includes
  `web/bin/webinfo`. `webinfo -j` prints `{ "release" : "<generic>", "build" :
  "<load>"}` from the compiled `FVVER` ("Version LINUX <generic>.<load>").
- `lwebsetup [-r <root>]` asks two questions: save the current WEB GUI DataBase
  (`y`) and install SAML (`n`). It runs `cmmwebperm`, rebuilds the web Python
  venv from bundled wheels, `pkill load_pooled` (web processes restart — web users
  are disconnected), re-enables `inc-ts`. **Its exit code is NOT meaningful**
  (builder check): its error exits are a bare `exit` after a `printf` (status 0:
  "MUST be ROOT", "ERROR: lwebdata.Z missing", the HELP-tar conflict), later steps
  are unchecked, and it ends with `printf "\n\n$GUI_NAME GUI $REL Installation
  Complete!\n\n"`. Only `print_usage` exits 1. It also runs `yum -y install` for
  ~40 packages that `rpm -q` reports missing (e.g. `libans`, likely never present),
  which can wait on repo timeouts on a box without repo access.
- `nf_install` already installs the web GUI this way (`webgui_setup`: tar,
  `./lwebsetup`) and runs cmmperm as `su cmm -c ${INCROOT}/bin/cmmperm`.

## Approaches (decided: 1)

1. **`nf_patch -w <tar>` runs the web steps itself — CHOSEN.** After the RPM:
   unpack into `${INCROOT}/webfloppy`, `./lwebsetup -r ${INCROOT}` with `y`/`n`,
   `su cmm -c ${INCROOT}/bin/cmmperm`, verify with `webinfo -j`. Full control of
   how success is judged (see "Judging the web step"); no file-name juggling;
   one process, one trace; same pattern as `nf_install`. Cost: ~20 lines
   mirroring netFLEX's installer.
2. `nf_patch -w` calls netFLEX's `/usr/cnc/bin/inc_linux_web_install`. Reuses
   netFLEX's steps, but it only accepts the exact name `LINUXWEB64.rhel<N>.tar`
   (needs a renamed copy), exits 0 when `lwebsetup` fails (output scraping), and
   has the ATT-tar `$` bug. Rejected.
3. A separate `nf_webgui` job after `nf_patch`. Two jobs/traces/results for one
   click. Rejected.

Placement of the choice: UI option "a" (part of the patch Install, with a
checkbox), chosen by the user over "b" (separate web action).

## Design

### Reading a tar's build (shared rule, Python and ksh)

A web tar's build is what its own `webinfo -j` says:
`tar xf <tar> lwebdata.Z` into a fresh temp dir → `gzip -dc lwebdata.Z >
lwebdata` (gzip reads `compress` .Z) → `cpio -id web/bin/webinfo < lwebdata` →
run `web/bin/webinfo -j` → parse with `patches.parse_webinfo` (Python) / the same
sed as `nf_patch`'s `web_check` (ksh). Each step's exit status is checked
(temp files, no pipelines — ksh88). Any failure = "build unknown" (never a match).

### Which tars are candidates (user decision: beside the RPM)

**Only the directory the eligible patch RPM was found in** (`dirname` of its
path; user decision) — not the other depot dirs, not `GUI_REL`. In it:
`LINUXWEB*.tar` at the top level, excluding names containing `ATT`, and only for
the running RHEL major: the name must contain `.rhel<M>.` where `<M>` is
`VERSION_ID`'s major from `/etc/os-release` (nothing inside the tar records the
RHEL major, so the name is the only source; a tar without `.rhel<M>.` is never a
candidate — my call). Both the numbered (`LINUXWEB64.36.rhel8.tar`; build
packager's `PATCH_NUMBER` is digits only) and unnumbered (`LINUXWEB64.rhel8.tar`)
names qualify; the build always comes from inside the tar. A tar matches the
eligible patch when its build == `(generic, load)` of the patch version (numeric
load compare). Several matching tars (numbered + unnumbered copy of the same
build): prefer the numbered one, else the first by name (my call).

### Service (Python)

- `patches.py`: `find_web_tars(host, dirs)` → `[{path, name, web}]` (`web` =
  "5.4.0.36" or None), `read_tar_build(host, path)` (the steps above through
  `host.run`, temp dir via `mktemp -d ${INCROOT}/.nfweb.XXXXXX`, removed after —
  not `/tmp`, which STIG boxes mount `noexec` so the extracted `webinfo` could not
  run; my call). Results are
  cached per `(path, size, mtime)` in memory, so the Patches tab's 3 s polling does
  not re-extract (lwebdata.Z can be large).
- `gather()` adds to the **installable** row only: `web_tar` (path of the
  matching tar, or None) and `web_tar_note` (why none: "no web GUI tar for 5.4.0.36
  found (found: 5.4.0.37)" / "no web GUI tar in the depot" / "could not read …").
- `POST /api/patches/install` accepts optional `"web": "<tar path>"`. It must equal
  the row's `web_tar` from a fresh scan (same rule as `path`: only a path the scan
  produced, and only the matching one), else 409. Audit `patch_install_started`
  gains `web`.
- `launcher.build_patch_argv(..., web_tar=None)` adds `-w <tar>`.

### `nf_patch -w <tar>`

- **Before rpm** (part of the checks; refusal = exit 1, rpm untouched): tar
  exists, **is in the same directory as the `-f` RPM** (same rule as the tab; my
  call, so the CLI cannot do what the tab refuses), its name has `.rhel<M>.` for
  this RHEL major, and its build (read as above, temp dir under `${INCROOT}`)
  equals `PVER`.
  Messages: `refused: web GUI tar <name> is 5.4.0.37, not 5.4.0.36`,
  `refused: cannot read the web GUI build from <name>`. `-n` (dry run) checks
  this too and logs `web GUI tar <name> is 5.4.0.36 (matches)`.
- **After a successful rpm + verify:** `webgui_install`:
  `rm -rf ${INCROOT}/webfloppy; mkdir`, `cd`, `run_logged webtar tar xf <tar>`,
  `run_logged lwebsetup ./lwebsetup -r ${INCROOT}` with stdin `y\nn\n`,
  `run_logged cmmperm su cmm -c ${INCROOT}/bin/cmmperm`, `cd ${INCROOT}; rm -rf
  webfloppy`, then `web_check` (part A) must report a match. Runs in a subshell so
  `cd` does not leak; first failing step ends it with a reason.
- **Judging the web step** (my call, since `lwebsetup` exits 0 on failure): it
  failed (exit 3) if `tar` fails, or `lwebsetup`'s captured output **lacks** the
  `Installation Complete!` line, or **has** a line starting `ERROR:`, or `cmmperm`
  fails, or `webinfo -j` afterwards is not the patch's build. Reasons, e.g.
  `lwebsetup did not complete`, `lwebsetup: ERROR: lwebdata.Z missing`,
  `cmmperm failed`, `web GUI is 5.4.0.35 after lwebsetup`. (`run_logged` already
  writes the output to the trace as `EXEC [lwebsetup]` lines; scan those.)
  Service health (httpd/inc-ts) is not checked — out of scope.
- **No timeout** on the web step (my call): killing `lwebsetup` part-way would
  leave the web GUI half-installed; its yum calls can take minutes on a box
  without repo access. The confirmation says so; the trace shows progress.
- **Results / exit codes** (last trace line; README and the header updated):
  - `INFO  RESULT: installed <v> (web GUI <v>)` — exit 0, with `-w`, all good.
  - `INFO  RESULT: installed <v>` — exit 0, without `-w` (unchanged; part A's
    INFO/WARN `web_check` line still logged).
  - `WARN  RESULT: installed <v>; web GUI not updated: <reason>` — **exit 3**: RPM
    in, web step failed (reason = failing step, e.g. `lwebsetup exited 1`, or
    `web GUI is 5.4.0.35 after lwebsetup`).
  - refused (1) / failed (2) unchanged.
- **Service on exit 3:** audit `patch_install_web_failed` (rc, trace, path,
  version, web). The tab shows the last result as a **warning** (not "bad"), with
  the trace path "— send this file to support".

### UI (Patches tab)

```
5.4.0.36  installable  [Install]  ☑ Also install the web GUI
                                     LINUXWEB64.36.rhel8.tar (web GUI 5.4.0.36)
5.4.0.36  installable  [Install]  ☐ Also install the web GUI   (greyed)
                                     no web GUI tar for 5.4.0.36 found (found: 5.4.0.37)
```

- Checkbox **ticked by default when a matching tar exists** (my call: the point is
  that the web step is not forgotten; untick to skip).
- The Install confirmation lists both, and when ticked adds: "Web users are
  disconnected while the web GUI is reinstalled (lwebsetup restarts the web
  processes). The web step can take several minutes."

## Constraints

- ksh88-safe `nf_patch` (no pipefail/PIPESTATUS/arrays; `run_logged`); Python
  3.6.8 stdlib; netFLEX may be up during the whole run (as Support does it).
- Never run anything from the tar before the build check passes, except the
  extracted `webinfo` used for that check.

## Testing (builder fills in detail)

- Python: `find_web_tars`/`read_tar_build` with a FakeHost (match, mismatch,
  unreadable, other RHEL major, ATT excluded, cache hit); gather's row fields;
  API accepts only the matching scanned tar; argv gains `-w`; exit-3 audit; web
  assets (checkbox, greyed note, warning result).
- `nf_patch_test.ksh`: a real small test tar built in the sandbox (`lwebsetup`
  stub script, `lwebdata.Z` made with `gzip` of a cpio holding a fake
  `web/bin/webinfo`), stubs for `su`; cases: match → installed with web; mismatch
  → refused before rpm; unreadable → refused; tar not beside the RPM → refused;
  no/other `.rhel<M>.` → refused; lwebsetup stub without "Installation Complete!"
  → exit 3; lwebsetup stub printing `ERROR: …` then exiting 0 (as the real one
  does) → exit 3; post-check mismatch → exit 3; dry run with `-w`.

## Left to the builder

Function/variable names, temp-dir placement details, exact wording of hints,
CSS for the greyed note, the order of tests.
