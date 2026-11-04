# nfupgrader — License tab — Design

**Date:** 2026-11-04
**Status:** Design agreed; builder check done; awaiting Dan's approval.
**Repository:** `nfupgrader` (no netflex change)
**Author:** Dan Nuzzo, with Claude
**Builds on:** `~/WorkNotes/design/2026-10-19-nfupgrader-new-install-design.md` (its
"License file — coming later" stub on the install form)

---

## Why

After a new install, a **field engineer** has to put the customer's license on the box.
There is no formal process: the engineer gets an **email of what the customer paid
for** and edits the license by hand with netFLEX's `lice` / `license` CLI tools. The
License tab gives them a GUI for that inside the install/upgrade tool, right after the
install, so typing the email's values in is hard to get wrong.

## Goals

- A new **License** tab in nfupgrader that shows the box's license and lets a field
  engineer **create** one (fresh box) and **update** an existing one.
- Front and centre, the four things the purchase emails carry (Dan): **NE count
  (`NumNE`), users (`NumUsers`), NE types, expiry date**. Everything else editable under a collapsed
  **Advanced** section.
- Plain-English labels, a **review step** (before → after) before saving, and a
  read-back after saving that shows what is actually on disk.
- Every save backed up and audited (who, which fields, before/after — never the
  password).

## Non-goals

- Generating or signing licenses at LightRiver, or any order/purchase-email parsing.
- Editing NE groups, group counts/weights, or watch (Scope) bits — `lice` can only do
  those interactively (fzf / licbox); out of scope.
- Changing the license password (`license -P`).
- Making a running app pick up changes (`license -L`) — see "app down only".
- Fixing netFLEX's license security (see Known issues) — reported, not addressed here.
- Changing `lice`, `license` or `license-migrate` in netflex.

## Anti-goals

- Storing, logging, or echoing the license password anywhere (audit log, trace, URL,
  process args, environment).
- Saving a half-applied license silently: if any requested change didn't land, the
  operator must be told exactly which.
- Overwriting a license without a backup.

---

## Constraints (repo)

- Python **3.6.8 stdlib only**, `.format()`, `subprocess.run(..., stdout=PIPE,
  stderr=PIPE, universal_newlines=True)`; ES5 JS (RHEL 7 Firefox); no external web
  resources. Service runs as root; one-time-token login, IP-bound session cookie;
  existing `audit.py` JSONL audit log.
- Tests: `python3 -m unittest discover -s tests -p 'test_*.py'` (default and
  `LC_ALL=C`); `tests/test_web_assets.py` checks the web assets textually. Use
  `FakeHost` for command calls — tests never run the real `lice`/`license`.
- Respect `NFU_PREVIEW_INSTALL`: in preview, the License tab must not change the box
  (read-only, or canned data — builder's call, consistent with the rest of preview).

---

## How netFLEX licensing works (facts, from netflex source)

- License file: **`/usr/cnc/data/lic.ucs`** (binary, format version 2, owner cmm).
  Template shipped as **`/usr/cnc/data/def.lic.ucs.linux64`** (32-bit boxes:
  `def.lic.ucs.linux`), installed by `install_cnc:1773-1786`. A fresh box has no
  `lic.ucs` (nf_install's `license-migrate` exits 2 for that reason).
- Tools, all in **`/usr/cnc/mbin/`**:
  - **`lice [FILE]`** — human dump; **`lice -j [FILE]`** — JSON, **no password**, works
    with the app down (pure file I/O). Keys: `DgAvail, NeAvail, NumUnits, NumLegs,
    NumTports, NumUsers, SvcMax, NumCusers, NumGusers, DefMax, AtMax, NumSubNetworks,
    NumNE, NumWeightedNE, NumShelves, NumFDP, NumCLAN`, booleans `Dna, PmExport,
    Tarentella, EthernetSupport, Physical, GroupNes, GR, MDH, Discover, ODC, WSO,
    Trial, Errigal`, `Version, Text, MaintExpireDate, Watch, EnabledWatchBits[]`, and
    `EnabledNeTypes[]` (`{type, name, group, count}`) — **enabled types only**.
  - **`lice -i [FILE]`** — password, then a line REPL on stdin (pipe-able, no TTY
    needed): `set <field> <value>`, `ne <num>` + `yes`/`no` line (**toggle**),
    `ne all` (list every type with its dtype name), `save`, `quit`.
    `set` field names (lowercase): `dgavail neavail numunits numlegs numtports
    numusers svcmax numcusers numgusers defmax atmax numsubnetworks numne numshelves
    numfdp numclan` (int), `numweightedne` (float), flags `dna pmexport tarentella
    ethernet physical groupnes gr mdh discover odc wso trial errigal`
    (yes/no), `version` (≤20 chars), `text` (≤127 bytes — 128-byte field needs a NUL).
    **Never call `set`, `ne` or `watch` with no argument** — they launch fzf on
    `/dev/tty`.
  - **`license -n <file> -M MM/DD/YYYY`** — sets `maint_expire_date` (also the trial end when
    `Trial` is set); reads the password on stdin; switches to cmm (`mm_cmm()`);
    reloads shared memory afterwards (harmless/absent with the app down — verify).
  - **`license-migrate`** — upgrades an older on-disk format to v2. Exit **6 =
    already current** (success), **2 = no file**. `lice` refuses non-v2 files.
- Quirks the tool must handle:
  - `lice -i` **always exits 0**; errors only on stderr. → verify every save by
    re-reading `lice -j` and comparing with what was requested.
  - `lice` opens the file `r+` even for `-j` (needs write access — fine as root).
  - **Pass the password on stdin, not `LICE_PASSWORD`**: `license -P` hashes it with
    the trailing newline; `lice`'s env path strips it, so the env path never matches.
    stdin as the first line matches.
  - Saving with `lice` rewrites in place (`r+`), keeping owner/perms.
  - Wrong password: 3 tries then exit 1, message on stderr.

## Decided design

### Who, when, what (Dan)

Field engineers, right after an install; values typed from the purchase email; the
main fields are NE count, users, NE types, expiry date. They keep the license password
themselves.

### Tab layout (agreed sketch)

```
License                                   [app DOWN — edits allowed]
 Expiry date      [12/31/2027]   Trial [ ]
 NE count         [  500 ]          (NumNE — the enforced NE limit)
 Users            [   25 ]          (NumUsers)
 NE types   [filter…]  [x] 1660SM  [ ] OME6500  [x] ...
 ▸ Advanced (NEs available, weighted NEs, client/GUI users, other counts,
             features, version, text)
 License password [••••••]      [Review changes]  →  [Save]
```

- **Main section (Dan):**
  - **Expiry date + Trial flag**
  - **NE count = `NumNE`** — the limit the runtime NE check enforces (`chk_license`, cnc/utility/src/license.c:29-35)
  - **Users = `NumUsers`**
  - **NE types:** a filterable checkbox list of every type
- **Advanced (collapsed):** all other `set` fields, including `NeAvail`, `NumWeightedNE`, `NumCusers` and `NumGusers` — counts, feature flags, `version`, `text`. Watch bits and NE groups are shown read-only (see Non-goals).
- **Password field:**
  - Used on Review and on Save.
  - Never kept in the page after the request.
  - Never stored server-side.

### States

| State | Behaviour |
|---|---|
| No `lic.ucs` | Tab says "No license on this box" with **Create from template**: copy `def.lic.ucs.linux64` (or `.linux`) to `lic.ucs`, `chown cmm` (match `/usr/cnc/data` group), mode as the template; then open it for editing. Refuse if the template is missing. |
| Older-format license (`lice -j` fails on version) | Run `license-migrate` first (exit 0 or 6 = OK), then re-read. |
| App **up** (`/usr/cnc/.CNC_UP` present) | License shown **read-only** with "Stop netFLEX to edit the license" — edits wouldn't be live until `license -L`, and `license -i` itself blocks several fields while up. |
| App down | Editable. |
| An install/upgrade/fix/snapshot running | Editing refused (same guards as launch: `launcher.anything_running`, fix lock, snapshot busy). |

### Save flow

1. **Review:** the server computes the changes from the current `lice -j` and the submitted values. It returns a before → after list per field, including each NE type turned on or off. Nothing is written.
2. **Save:**
   1. Re-read `lice -j`, so changes are computed against the file as it is now.
   2. Back up `lic.ucs` to `lic.ucs.nfupgrader.<YYYYmmddHHMMSS>` in `/usr/cnc/data`, keeping owner and mode.
   3. Run `lice -i` with stdin containing:
      1. the password line
      2. one `set <field> <value>` line per changed field
      3. for each NE type whose state should flip: `ne <num>` followed by a `yes` line (it's a toggle)
      4. `save`
      5. `quit`
   4. If the expiry changed, run `license -M MM/DD/YYYY`, with the password on stdin.
   5. Re-read `lice -j` and compare every requested field with what's now in the file.
3. **Result:**
   - Show the read-back.
   - Name any field that didn't take.
   - If authentication failed, show "wrong license password" and confirm nothing changed. Detect it from stderr, or from an unchanged file.
4. **Audit:**
   - Write `license_saved`, with the client, the backup path, and per-field before/after.
   - Write `license_created` for a create from template.
   - Write `license_save_failed` with the stderr summary, which must never contain the password.

### Builder-check calls (Claude's)

- **NE type list:** the full list (`ne all`) needs the password, so the tab asks for the
  password first ("Unlock") — the engineer has it anyway — and only then loads the type
  checklist alongside the values. Read-only view (`lice -j`) needs no password.
- **Newly enabled NE types:** `ne <n>` flips only the enable bit; group and per-type
  counts stay as the template has them. Runtime only applies a group limit when that
  group's `GroupCnts` is non-zero (license.c:94-115), so this is fine for template
  licenses. The review step **warns** when a newly enabled type sits in a group with a
  non-zero group limit (group editing stays out of scope).
- **App-up check:** same `/usr/cnc/.CNC_UP` the rest of the tool uses; while present,
  editing **and** Create-from-template are blocked; the message says the app appears to
  be up and to stop netFLEX (a stale marker is the same problem the Overview already has).
- **nf_install unchanged:** the install form's "License file — coming later" becomes a
  link to the tab; no change to nf_install. The `license-migrate` exit-6 WARN stays a
  known issue for a separate change.
- **Backups:** keep the newest 10 `lic.ucs.nfupgrader.*`, same owner/mode as `lic.ucs`.
- **Ambiguous result** (no recognised error, file unchanged): report "the changes did not
  apply" with stderr shown, not "wrong password".

### Where it lives (proposal; builder may adjust)

- `nfupgrader/license.py` — read (`lice -j` → dict), diff, build the `lice -i` script,
  run/verify, backup, create-from-template; all through `Host.run` (so `FakeHost`
  tests work). `Host.run` needs stdin support for this — today it has none; add an
  optional `input=` parameter.
- API: `GET /api/license` (current license + state: missing/old/app_up/editable +
  all NE types), `POST /api/license/review`, `POST /api/license/save`,
  `POST /api/license/create`.
- UI: new `License` tab (`data-tab="license"`, `id="tab-license"`), ES5, escaped
  output; the install form's greyed-out "License file — coming later" becomes a link
  to the tab.

## Known issues found (netFLEX, outside this change — for Dan)

- `lice`/`license` accept a hardcoded backdoor password (any password starting with
  `c@@l`, lice.cpp:307-348, license.c:434).
- `lic.ucs` is not signed (unkeyed hash; the app doesn't verify it) and not tied to
  the host.
- `install_cnc:2328-2334` makes every `/usr/cnc/mbin/*` setuid root **and mode 4777**
  (world-writable setuid binaries, incl. `lice`, `license`).
- nf_install treats `license-migrate` exit 6 (already current) as a failure WARN.

## Left to the builder

- **The full NE type list.** `lice -j` lists only *enabled* types. Use `lice -i` → `ne all`, which needs the password, or find a password-free source and say which.
- **Trial and expiry date handling:**
  - the format of `MaintExpireDate` from `lice -j`, and parsing it
  - the timezone; `license -M` sets 23:59:59 local time
  - whether toggling `Trial` needs anything else
- **Re-reading after save:** whether `license -M` behaves with the app down (shared-memory reload). Verify on a box.
- **Exact stderr text** for a wrong password, and for each `set` error.
- **The JSON shapes** of the API calls, and test layout.
