# nfupgrader — Boot netFLEX from an in-page terminal (paused brainstorm)

**Date:** 2026-10-23
**Status:** Paused by Dan ("this complicated quick"). Nothing built. Not a design yet.
**Related:** `~/WorkNotes/design/2026-10-19-nfupgrader-new-install-design.md` (install never starts netFLEX — first start is interactive)

## Want

Let the operator boot netFLEX from nfupgrader with `new_boot_nms`, run in a terminal
hosted in the page so it stays interactive (they answer its prompts themselves).
Reuse netFLEX's `gui/web-terminal` if it can be made to look integrated into the tool.

## Settled with Dan

- **When:** offer Boot **any time the app is down** (no `/usr/cnc/.CNC_UP`) — after an
  install, after a shutdown, after an OS reboot. Not while the app is up.
- **netFLEX change is acceptable:** changing `gui/web-terminal` in netflex is OK, so
  the feature only works with a CORE release carrying the change. Caveat accepted:
  boxes that get there by upgrade won't have it for this release; the change is
  self-contained and can be cherry-picked to an increment branch (patchbuild: rebuild
  web-terminal, restart inc-ts — confirm names when writing the PR notes).
- **Disconnects:** closing the tab / dropped connection must **not** stop the boot;
  reopening the page reattaches to the same terminal session.

## Proposed (Claude's, not yet confirmed)

- nfupgrader starts **its own** web-terminal instance using nfupgrader's login, only
  while someone is booting — not the `inc-ts` service (see below).
- Page should say "Boot needs CORE ≥ <release>" rather than show a broken button on
  older releases.
- BEP without the web GUI has no web-terminal binary → no Boot there.

## Facts found (2026-10-23)

**new_boot_nms** (`netflex/cnc/tools/src/new_boot_nms.c`, installed `/usr/cnc/bin`)
- setuid-root C wrapper; real work is ksh `3b2/shell/boot_nms`. Normally started by
  the cmm login (`cmm_.profile` execs it), `cnc_admin` option 12, or
  `netFLEX.service` (`autoboot`/`shutdown`).
- No args → interactive **full menu**: boot/down, restart, powerdown, backup, restore,
  version, autoboot, Apache, password settings, message distribution, q. Stays in the
  menu loop after a boot until `q`.
- **Needs a real TTY:** `boot_nms` checks `tty`; without one it silently forces
  AUTOBOOT (skips all prompts). Plain printf/read — no curses — so a simple PTY works.
- First boot prompts: Company Name (`customer_info`), billing (boot from clear),
  autoboot on/off (installs/enables `netFLEX.service`), card/dno re-init, c-tree audit,
  GR checks, trace clear; `boot` binary may ask license-increase "convert db (y/n)".
  Takes minutes.
- Ignores SIGHUP/SIGTERM (boot survives disconnects).

**web-terminal** (`netflex/gui/web-terminal`, Rust axum, xterm.js 6)
- WebSocket `/ws/{service}` → PTY; JSON frames (output/input/resize).
- **Commands hardcoded** (`src/service.rs`): fixtoflex, cct, lrs_support, login.
- **Auth = netFLEX WEB session cookie** (`/usr/cnc/web/sessions`) — needs the app's web
  side up, so unusable while the app is down; doesn't know nfupgrader's token.
- Listens 0.0.0.0:3000, plain ws. **Kills the PTY on socket close** (TERM, HUP, KILL
  after 60 s) — would orphan boot_nms and breaks "reattach".
- Service `inc-ts` (runs as cmm): enabled+started by `lwebsetup` (so running right
  after an install with web GUI), stopped by boot_nms at shutdown, started at boot,
  restarted on OS reboot (enabled).
- xterm.js 6 is ES6+ (nfupgrader's own JS is ES5-only for RHEL 7 Firefox).

**nfupgrader today:** stdlib `http.server`, no WebSocket/PTY/streaming; XHR polling;
loopback bind; runs as root; one-time-token → IP-bound session cookie.

## Open — decide before resuming

1. **Full menu or boot-only?** Give the operator the whole `boot_nms` menu (incl.
   powerdown/backup/restore/password settings), or only boot and then end the session?
2. **What keeps the session alive for reattach?** web-terminal kills on disconnect, so
   either web-terminal gains persistent sessions + scrollback replay, or something else
   (e.g. nfupgrader itself owning the PTY) holds it.
3. **Approach** (not yet laid out with Dan): (a) extend web-terminal (boot service,
   nfupgrader-token auth, persistent sessions) and have nfupgrader proxy/iframe it;
   (b) nfupgrader owns the PTY in stdlib Python and serves it to an in-page terminal
   (WebSocket by hand, or polling — boot_nms is line-mode); (c) pre-seed answers and
   run `autoboot` non-interactively (different code path; skips first-boot steps).
4. Who may attach: one controller at a time? view-only for a second viewer?
