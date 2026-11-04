# nfupgrader License Tab Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A **License** tab in nfupgrader that lets a field engineer, right after an install, create the box's netFLEX license from the shipped template and set NE count, users, NE types and expiry (plus advanced fields), with review-before-save, backup, read-back verification and audit.

**Architecture:** A new `nfupgrader/license.py` drives the shipped netFLEX tools via `Host.run` (which gains stdin support): `lice -j` to read, `lice -i` with a piped script (password, `set`/`ne` lines, `save`, `quit`) to edit, `license -M` for the expiry, `license-migrate` for old formats. Pure helpers compute the diff and the script; `api.py` adds `/api/license*` endpoints with the existing root-change guards; the web UI adds an ES5 tab.

**Tech Stack:** Python 3.6.8 stdlib, ES5 JS, `unittest`.

**Spec:** `~/WorkNotes/design/2026-11-04-nfupgrader-license-tab-design.md`

Repo `~/Git/nfupgrader`, branch `license-tab` off `main` (8e82f7b or later). Tests: `timeout 180 python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3` (default and `LC_ALL=C`), plus `sh test/nf_fork_verify.sh` → `VERIFY OK`. Commit per task on the branch; **merge only on Dan's "commit and merge"**. Ignore BASE/VPATH warnings.

## Global Constraints

- Python 3.6.8 stdlib only; `.format()`; no f-strings; `subprocess` with `stdout=PIPE, stderr=PIPE, universal_newlines=True`.
- ES5 JS only (RHEL 7 Firefox), no external resources; every element `app.js` looks up at startup appears in `index.html` before the `<script>` tag; server text rendered via `esc()` or `textContent`.
- Tests never run the real `lice`/`license`/`license-migrate`; command calls go through `Host.run` and `FakeHost`; file operations take path parameters so tests use temp dirs.
- Paths (constants in `license.py`): `LICE = "/usr/cnc/mbin/lice"`, `LICENSE = "/usr/cnc/mbin/license"`, `MIGRATE = "/usr/cnc/mbin/license-migrate"`, `LIC_PATH = "/usr/cnc/data/lic.ucs"`, `TEMPLATES = ("/usr/cnc/data/def.lic.ucs.linux64", "/usr/cnc/data/def.lic.ucs.linux")`, `APP_UP = "/usr/cnc/.CNC_UP"`.
- **The license password is never** written to the audit log, a trace, an error message, a URL, process args or the environment; it reaches the tools only as the first stdin line. It is never returned by any endpoint.
- Never call `lice` `set`, `ne` or `watch` without an argument (they launch fzf on `/dev/tty`).
- Main fields (Dan): **NE count = `NumNE`**, **Users = `NumUsers`**, **NE types**, **Expiry date** (+ Trial flag). Everything else under Advanced.
- No changes to `nf_install`, `nf_upgrade`, `nf_upgrader`; no netflex changes.

## Deviation from the spec

- Group warning: the spec says warn when the newly enabled type's group has a non-zero `GroupCnts`. Neither `lice -j` nor `ne all` exposes `GroupCnts`, so the plan warns whenever the type's group (from `ne all`) is non-zero — a superset, never misses the case the spec cares about.

## Review Focus

1. **A value containing a newline or control character** (e.g. Text `"x\nsave"`) would inject REPL commands into the piped `lice` script — must be rejected by validation, never written. (Task 2 `test_validate_rejects_control_chars`.)
2. **Wrong password** — lice reads the following script lines as further password attempts and exits 1 with "Too many incorrect attempts." — must report "wrong license password", leave the file unchanged, and not write a backup-then-nothing audit "saved". (Task 3 `test_apply_wrong_password`.)
3. **A set value that lice silently rejects** (exit 0, error on stderr) — read-back must name that field as "did not apply". (Task 3 `test_apply_reports_field_not_applied`.)
4. **Save while the app comes up or another root action runs** (boot menu session, install/upgrade, a fix, a snapshot) — refused with 409, nothing written. (Task 4 `test_save_refused_when_busy`.)
5. **Expiry entered in a wrong format or an impossible date** (`2027-12-31`, `13/45/2027`) — rejected by validation before any command runs. (Task 2 `test_validate_expiry`.)

---

### Task 1: `Host.run` stdin support

**Files:**
- Modify: `nfupgrader/host.py` (`_exec`, `Host.run`, `SshHost.run`, `FakeHost.run`)
- Test: `tests/test_host.py`

**Interfaces:**
- Produces: `Host.run(argv, timeout=None, input=None) -> RunResult` — `input` (str) is written to the child's stdin then closed; when `None`, stdin is `/dev/null` (`subprocess.DEVNULL`) as before. `SshHost.run` accepts and forwards `input`. `FakeHost.run(argv, timeout=None, input=None)` records `self.inputs.append(input)` alongside `self.calls`, and a response value may be a **callable** `f(argv, input) -> RunResult` (for scripted fakes).

- [ ] **Step 1: Failing tests** — `test_run_passes_input` (`Host().run(["cat"], input="a\nb\n").out == "a\nb\n"`), `test_run_without_input_gets_eof` (`Host().run(["cat"]).out == ""`, returns promptly), `test_fakehost_records_input_and_callable` (callable response receives the input; `inputs` recorded).
- [ ] **Step 2: Run** `python3 -m unittest tests.test_host -v` — FAIL.
- [ ] **Step 3: Implement** (use `communicate(input=..., timeout=...)`; keep the existing process-group kill on timeout).
- [ ] **Step 4: Run full suite** — green.
- [ ] **Step 5: Commit** `feat(host): optional stdin for Host.run`

---

### Task 2: `license.py` — fields, read, validate, diff, script (pure + read-only)

**Files:**
- Create: `nfupgrader/license.py`
- Test: `tests/test_license.py`

**Interfaces:**
- Produces:
  - Path constants (Global Constraints).
  - `FIELDS` — ordered list of dicts `{"key": <lice -j key>, "set": <lice set name>, "kind": "int"|"float"|"bool"|"str", "label": str, "main": bool, "max_len": int (str only)}`. Exactly these, in this order:

    main: `NumNE/numne/int "NE count"`, `NumUsers/numusers/int "Users"`, `Trial/trial/bool "Trial license"`;
    advanced: `NeAvail/neavail/int "NEs available"`, `NumWeightedNE/numweightedne/float "Weighted NEs"`, `NumCusers/numcusers/int "Client users"`, `NumGusers/numgusers/int "GUI users"`, `DgAvail/dgavail/int`, `NumUnits/numunits/int`, `NumLegs/numlegs/int`, `NumTports/numtports/int`, `SvcMax/svcmax/int`, `DefMax/defmax/int`, `AtMax/atmax/int`, `NumSubNetworks/numsubnetworks/int`, `NumShelves/numshelves/int`, `NumFDP/numfdp/int`, `NumCLAN/numclan/int`, flags `Dna/dna`, `PmExport/pmexport`, `Tarentella/tarentella`, `EthernetSupport/ethernet`, `Physical/physical`, `GroupNes/groupnes`, `GR/gr`, `MDH/mdh`, `Discover/discover`, `ODC/odc`, `WSO/wso`, `Errigal/errigal` (bool), `Version/version/str max_len 20`, `Text/text/str max_len 128`. Labels for advanced fields: builder's call (plain English).
  - `read_license(host, lic_path=LIC_PATH) -> dict` — `{"state": "unavailable"|"missing"|"old_format"|"unreadable"|"ok", "license": dict|None, "error": str}`. `unavailable`: `test -x LICE` fails. `missing`: `test -f lic_path` fails. Otherwise run `[LICE, "-j", lic_path]`: rc 0 → parse JSON → `ok`; stderr containing `"earlier version of netFLEX"` → `old_format`; else `unreadable` with stderr text.
  - `expiry_of(lic) -> str` — `"MM/DD/YYYY"` from `MaintExpireDate` (`"%Y-%m-%d %H:%M:%S"`), `""` if unparsable.
  - `enabled_types(lic) -> set` of ints from `EnabledNeTypes[].type`.
  - `parse_ne_all(text) -> list` of `{"type": int, "name": str, "enabled": bool, "group": int, "count": int}` from the `ne all` table (rows `  <n> | <name> | ENABLED|DISABLED | <group> | <count>`; `(unnamed)` name kept).
  - `validate(values, expiry, ne_on) -> list` of `{"field", "message"}` errors: ints ≥ 0 decimal; float ≥ 0; bool strictly `true`/`false` JSON booleans; str within `max_len` and **no character < 0x20 or == 0x7f**; `expiry` either `""` (unchanged) or `MM/DD/YYYY` that `time.strptime` accepts with year ≥ 1970; `ne_on` ints in 1..255.
  - `diff(lic, values, expiry, ne_on, ne_table=None) -> dict` — `{"changes": [{"key","label","before","after"}], "set_lines": ["set numne 500", ...], "ne_toggle": [ints], "expiry": "MM/DD/YYYY"|None, "warnings": [str]}`. Only fields present in `values` and different from `lic` produce changes; bools render `yes`/`no` in `set` lines; float renders with `repr`-free `"{:g}"`. `ne_toggle` = symmetric difference of `enabled_types(lic)` and `ne_on`, sorted. `expiry` set only if it differs from `expiry_of(lic)`. **Warnings:** for each newly enabled type whose `ne_table` group is non-zero: `"NE type <n> (<name>) is in group <g>; that group's limit, if any, still applies"`.
  - `build_script(password, d) -> str` — `password + "\n"` + each `set_lines` line + for each toggle `"ne <n>\nyes\n"` + `"save\nquit\n"`. (`d` = a `diff()` result.)

- [ ] **Step 1: Failing tests** (fixtures: a sample `lice -j` JSON with `NumNE 100, NumUsers 10, Trial false, Text "x", MaintExpireDate "2026-12-31 23:59:59", EnabledNeTypes [{type 5,...}]`; a sample `ne all` table text):
  `test_read_states` (unavailable/missing/old_format/unreadable/ok via FakeHost), `test_parse_ne_all`, `test_expiry_of`, `test_validate_rejects_control_chars` (`Text "a\nsave"`, `Version "x\ty"` → errors), `test_validate_expiry` (`"2027-12-31"`, `"13/45/2027"`, `"02/30/2027"` → errors; `"12/31/2027"` ok), `test_validate_ranges` (`NumNE -1`, `NumNE "5x"`, `Version` 21 chars → errors), `test_diff_and_script` (NumNE 100→500, NumUsers unchanged, Trial false→true, ne_on {5,7} → `set_lines == ["set numne 500", "set trial yes"]`, `ne_toggle == [7]`; script `== "pw\nset numne 500\nset trial yes\nne 7\nyes\nsave\nquit\n"`), `test_diff_disable_type` (ne_on {} → toggle [5]), `test_diff_group_warning`, `test_diff_expiry_unchanged_is_none`.
- [ ] **Step 2: Run** `python3 -m unittest tests.test_license -v` — FAIL.
- [ ] **Step 3: Implement** per Interfaces.
- [ ] **Step 4: Full suite** — green.
- [ ] **Step 5: Commit** `feat(license): read, validate, diff and lice script`

---

### Task 3: `license.py` — unlock, apply, backup, create, migrate (host side)

**Files:**
- Modify: `nfupgrader/license.py`
- Test: `tests/test_license.py`

**Interfaces:**
- Consumes: Task 1 `Host.run(..., input=)`, Task 2 functions.
- Produces:
  - `unlock(host, password, lic_path=LIC_PATH) -> dict` — `{"ok": bool, "ne_types": list, "error": str}`; runs `[LICE, "-i", lic_path]` with input `password + "\nne all\nquit\n"`; `ok` iff `"Authentication successful."` in stdout; on failure `error = "wrong license password"` when stderr contains `"Invalid password."` or `"Too many incorrect attempts."`, else the stderr text. `ne_types = parse_ne_all(stdout)` when ok.
  - `backup(lic_path, now=None, keep=10) -> str` — copy to `<lic_path>.nfupgrader.<YYYYmmddHHMMSS>` with `shutil.copy2`, `os.chown` to the original's uid/gid; delete older `<lic_path>.nfupgrader.*` beyond the newest `keep`; return the backup path.
  - `apply(host, password, d, lic_path=LIC_PATH) -> dict` — given a `diff()` result: if `d` has no changes, toggles or expiry → `{"ok": True, "applied": [], "not_applied": [], "error": ""}` without running anything. Otherwise: if `set_lines` or `ne_toggle`, run `[LICE, "-i", lic_path]` with `build_script(...)`; if stdout lacks `"Authentication successful."` → return `{"ok": False, "error": "wrong license password" | stderr, ...}` and **do not** run `license -M`. If `d["expiry"]`, run `[LICENSE, "-M", d["expiry"]]` with input `password + "\n"`. Then `read_license` again and compare each change's `after` (and toggles, and expiry) with the read-back: matches → `applied` (keys), mismatches → `not_applied` (keys + `"NE type <n>"` + `"Expiry"`); `ok` iff `not_applied` empty; `error` carries the tools' stderr (never the input). Return also `"license": <read-back>`.
  - `create_from_template(lic_path=LIC_PATH, templates=TEMPLATES, owner="cmm") -> str` — copy the first existing template to `lic_path` (refuse `FileExistsError`-style `ValueError` if `lic_path` exists; `ValueError("no license template found")` if none); mode = template's mode; owner uid from `pwd.getpwnam(owner)`, gid = template's gid. Returns the template path used.
  - `migrate(host) -> dict` — run `["su", "cmm", "-c", MIGRATE]`; `{"ok": rc in (0, 6), "rc": rc, "error": stderr}`.

- [ ] **Step 1: Failing tests** (scripted FakeHost callables that emulate lice on a dict "file": parse the input script, check the first line against a known password, apply `set`/`ne` lines, emit `Authentication successful.` / `Invalid password.` + `Too many incorrect attempts.`; a `lice -j` response reading the dict):
  `test_unlock_ok_and_wrong`, `test_apply_happy_path` (NumNE and a toggle and expiry applied; `license -M` called with input `"pw\n"`; input of `lice -i` starts with `"pw\n"`), `test_apply_wrong_password` (`ok False`, error `"wrong license password"`, `license -M` not called, fake file unchanged), `test_apply_reports_field_not_applied` (fake lice ignores `set numusers` → `not_applied == ["NumUsers"]`, `ok False`), `test_apply_no_changes_runs_nothing`, `test_backup_keeps_ten` (12 existing backups → 10 remain incl. the new one; owner/mode preserved via os.stat in temp dir), `test_create_from_template` (temp dir; refuses existing; picks linux64 first; mode copied — owner mapping tested with a monkeypatched `pwd.getpwnam`/`os.chown`), `test_migrate_rc` (0 and 6 ok, 2 not ok), `test_password_never_in_result` (wrong-password and happy results serialized with `json.dumps` don't contain the password).
- [ ] **Step 2: Run** — FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Full suite** — green.
- [ ] **Step 5: Commit** `feat(license): unlock, apply with read-back, backup, create, migrate`

---

### Task 4: API endpoints

**Files:**
- Modify: `nfupgrader/api.py`
- Test: `tests/test_license_api.py`

**Interfaces:**
- Consumes: Tasks 2–3; existing `launcher.anything_running`, `_FIX_LOCK`/`fix_in_progress()`, `_snapshot_busy(ctx)`, `_bootmenu_session(ctx)`, `preview_scenario(ctx)`, `ctx.audit.record`.
- Produces (all session-gated like the rest; the existing httpd POST Origin check applies):
  - `license_editable(ctx) -> (bool, reason)` — in order: preview → `"preview mode"`; `test -f APP_UP` succeeds → `"netFLEX is running — stop it to edit the license"`; `launcher.anything_running` → `"an install or upgrade is running"`; boot menu session running → `"the boot menu is open"`; `fix_in_progress()` → `"a check fix is running"`; `_snapshot_busy` → `"a report snapshot is running"`; else `(True, "")`.
  - `GET /api/license` → `read_license` result + `"editable"`, `"reason"`, `"fields": FIELDS`, `"expiry": expiry_of(...)` (when ok).
  - `POST /api/license/unlock` `{password}` → `unlock(...)` result (200, or 403 with `error` when not ok). Allowed when not editable (read-only viewing of the type list); 409 unless state is `ok`.
  - `POST /api/license/review` `{password, values, expiry, ne_on}` → 400 `{errors}` on `validate`; 403 on failed unlock; else 200 `diff(...)` (using the unlocked `ne_types` as `ne_table`) — writes nothing.
  - `POST /api/license/save` `{password, values, expiry, ne_on}` → 409 `{error: reason}` unless editable; acquire `_FIX_LOCK` non-blocking (409 if held) for the whole save; validate (400); `read_license` must be `ok`; `diff`; no changes → 200 `{ok: True, applied: []}`; `backup()`; `apply()`; audit `license_saved` `{client, backup, changes: d["changes"], ne_toggle, expiry, applied, not_applied}` when ok, `license_save_failed` `{client, backup, error, not_applied}` otherwise; respond 200 with the apply result + `backup`.
  - `POST /api/license/create` → 409 unless editable and state `missing`; `create_from_template`; then `read_license`; if `old_format` → `migrate` and re-read; audit `license_created` `{client, template}`; 200 with the new `GET` body.
  - `POST /api/license/migrate` → 409 unless editable and state `old_format`; `migrate`; audit `license_migrated` `{client, rc}`; 200 `{ok, rc}`.
  - Preview: add `/api/license/save`, `/api/license/create`, `/api/license/migrate` to the existing preview-refusal path list.

- [ ] **Step 1: Failing tests** (ctx from `tests.test_api.make_ctx`; patch `nfupgrader.license` functions with simple stubs to keep these about routing/guards): `test_get_license_states`, `test_unlock_wrong_password_403`, `test_review_validation_400_and_ok`, `test_save_refused_when_busy` (each guard: APP_UP present, anything_running, boot menu running, fix lock held, snapshot busy, preview → 409, `apply` never called, no audit `license_saved`), `test_save_happy_audits_without_password` (audit line has `license_saved`, the changes, and not the password string), `test_save_failure_audited`, `test_create_only_when_missing`, `test_migrate_only_when_old`.
- [ ] **Step 2: Run** `python3 -m unittest tests.test_license_api -v` — FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Full suite** — green.
- [ ] **Step 5: Commit** `feat(api): license endpoints with guards and audit`

---

### Task 5: License tab UI, install-form link, docs

**Files:**
- Modify: `nfupgrader/web/index.html`, `nfupgrader/web/app.js`, `nfupgrader/web/style.css`, `README.md`
- Test: `tests/test_web_assets.py`

**Interfaces:**
- Consumes: Task 4 endpoints.
- Produces:
  - Tab button `data-tab="license"` "License"; panel `section#tab-license` containing: `#lic-status` (state/editable reason), `button#btn-lic-create` (shown for `missing`), `button#btn-lic-migrate` (shown for `old_format`), `#lic-main` (inputs `#lic-expiry` placeholder `MM/DD/YYYY`, `#lic-trial` checkbox, `#lic-numne`, `#lic-numusers`), `#lic-types` (filter `input#lic-type-filter` + checkbox list), `details#lic-advanced` (rendered from `FIELDS` where `main` false), `input#lic-password` (`type="password"`, `autocomplete="off"`), `button#btn-lic-unlock`, `button#btn-lic-review`, `button#btn-lic-save` (disabled until a review with no errors), `#lic-review` (before→after table + warnings), `#lic-result` (applied / not applied / backup path / error).
  - Flow in `app.js`: `refreshLicense()` on tab show (GET); read-only values shown before unlock; **Unlock** posts the password and renders the NE type checklist (checked = enabled); editing any input invalidates the last review; **Review** posts and renders; **Save** opens `showConfirm` summarising the change count, then posts; after save, re-`refreshLicense()`. The password input is cleared after Save completes and on tab leave; it is never put in a URL or `localStorage`. Inputs disabled when `!editable` (reason shown).
  - The install form's `#cfg-license` stub (index.html:118-119) becomes a link/button "Set up the license on the License tab" that switches tabs.
  - README: a "License tab" section — what it does, app-down requirement, password handling, backups `lic.ucs.nfupgrader.*` (newest 10), audit events.

- [ ] **Step 1: Failing tests** — add the new IDs to `REQUIRED_IDS`; `test_license_password_not_persisted` (js has no `localStorage` use with `lic-password`; the input has `type="password"` and `autocomplete="off"`); `test_license_flow_wiring` (`"/api/license/unlock"`, `"/api/license/review"`, `"/api/license/save"`, `showConfirm(` inside the save handler); `test_install_form_links_license_tab` (`coming later` no longer in html).
- [ ] **Step 2: Run** — FAIL.
- [ ] **Step 3: Implement** (ES5).
- [ ] **Step 4: Verify** full suite (default + `LC_ALL=C`), `sh test/nf_fork_verify.sh` → `VERIFY OK`, `ksh test/nf_install_test.ksh`.
- [ ] **Step 5: Commit** `feat(ui): License tab; docs`
- [ ] **Step 6: Hand to Dan** for a check on linc13vm9 (app down): create from template, unlock, set NE count/users/a type/expiry, review, save, confirm with `lice` on the box; wrong-password attempt. Merge only on "commit and merge".
