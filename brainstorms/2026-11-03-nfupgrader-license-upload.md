# nfupgrader — License file upload on new installs (paused brainstorm)

**Date:** 2026-11-03
**Status:** Paused by Dan before the approaches/design doc. Nothing built.
**Related:** `~/WorkNotes/design/2026-10-19-nfupgrader-new-install-design.md` (the greyed-out
"License file — coming later" stub on the Config tab; `islicense` stub step in `nf_install`).

## Want (Dan)

The Config tab's license item becomes a real upload: the operator picks the customer's
license file in the browser and, once netFLEX is installed, it is put at
`/usr/cnc/data/lic.ucs`.

## Decided with Dan

- **New installs only** — install form only; not on already-installed boxes (no
  renew/replace flow).
- **No upload → use netFLEX's default** `/usr/cnc/data/def.lic.ucs.linux` (as the manual
  procedure does).
- **Bad license (migrate or verify fails) → stop the install** so the operator can upload
  a correct file and **Resume**.

## Proposed (Claude's, last played back — Dan hadn't confirmed before pausing)

- Upload stored beside the saved install config, e.g. `logs/nfupgrader_lic.ucs`; the form
  shows name + size, lets you remove it, and says "default license will be used" when empty.
- One install step does **copy → license-migrate → verify** (so Resume always re-copies the
  current upload), placed where `islicmigrate` runs today (before post-install/database);
  the separate `islicmigrate` step goes away and the end-of-install `islicense` stub is
  replaced — still 13 steps.
- Copy as owner `cmm`, permissions matching `def.lic.ucs.linux`.
- `license-migrate` exit **0 or 6 (ME_ALREADY_CURRENT)** = OK (the default file is likely
  already current); anything else → FATAL. Verify with `/usr/cnc/mbin/license -d`
  (non-interactive; stdin from /dev/null, with a timeout) → FATAL on non-zero.
- Upload transport not chosen yet (stdlib only): raw-body POST of the file bytes
  (recommended), multipart, or base64-in-JSON. Size cap TBD (~1 MB).

## Facts found

- Manual procedure (`~/Git/nf-install/wiki/install.adoc` §10): `cp def.lic.ucs.linux lic.ucs`
  in `/usr/cnc/data` → `cmmperm` → `/usr/cnc/mbin/license-migrate` (byte-order/format
  conversion) → verify with `/usr/cnc/mbin/license`.
- Today `nf_install` runs `license-migrate` at step 8 **before** any `lic.ucs` exists — it
  exits 2 (`ME_CHECK_ERRNO`, "No such file or directory") on every install, logged as WARN.
- `license-migrate` exit codes (`netflex/cnc/license-migrate/src/license-migrate.h`):
  0 SUCCESS, 1 MISUSE, 2 CHECK_ERRNO, 3 SIZE_MISMATCH, 4 NON_NUMERIC, 5 DELOREAN,
  6 ALREADY_CURRENT, 7 SAME_VERSION, 8 UNKNOWN_VERSION, 9 ALREADY_ERRORED, 10 TOO_BIG,
  11 USAGE (returns 0), 12 WRONG_SIZE.
- `license` (`netflex/cnc/tools/src/license.c`): options `-ilmfLdrn:v:wO:tM:T:P`;
  `-d` displays the license file; `-n file` selects a file; bad magic → "Have you run
  license-migrate?".

## Next

Lay out the upload transport options, confirm the step placement, write the short design,
then plan.
