# nfupgrader — Boot Menu Terminal — Design

**Date:** 2026-11-03
**Status:** Design agreed in conversation (incl. review questions answered 2026-11-03); awaiting Dan's approval of this doc. Not yet planned or implemented.
**Repository:** `nfupgrader`
**Author:** Dan Nuzzo, with Claude
**Supersedes:** the paused brainstorm `~/WorkNotes/brainstorms/2026-10-23-nfupgrader-boot-terminal.md`
(that one tried to reuse netFLEX's `gui/web-terminal`; this one builds the terminal into nfupgrader).

---

## Why

After a new install the operator has to start netFLEX, and the first boot is interactive
(Company Name, billing, autoboot, card/c-tree prompts). Today that means logging in as
`cmm` at a console. Dan wants the tool itself to host a real terminal running
`new_boot_nms`, so the whole job — install, then boot — happens in one page, and the same
terminal gives the operator netFLEX's normal boot menu afterwards.

## What it is (decided with Dan)

- A **Boot menu** tab in nfupgrader hosting an interactive terminal that runs
  `/usr/cnc/bin/new_boot_nms` with **no arguments** — the **full netFLEX boot menu**
  (boot/down, restart, powerdown, backup, restore, version, autoboot, Apache, password
  settings, message distribution, q), exactly as a `cmm` login gets it.
- **Available any time, app up or down.**
- **Greyed out when netFLEX is not installed** (and while an install is unfinished —
  Claude's reading: the menu lives under `/usr/cnc`).
- **Built into nfupgrader**, not netFLEX's `web-terminal`: no netFLEX release, no
  `inc-ts`, nfupgrader's own login and port.
- **Reattach:** closing the tab or losing the connection does **not** end the session;
  reopening the page reconnects to the same session with recent output redrawn.
- **Someone else running it:** show a "someone else is running the boot menu" message
  instead of a terminal.
- **Tool restart:** sessions do **not** need to survive an nfupgrader restart.
- **Approach (Dan picked option 3):** a real terminal — a WebSocket served by nfupgrader,
  rendered in the browser by xterm.js.

## Goals

- Operator runs the netFLEX boot menu interactively from the tool, with real terminal
  behaviour (keystrokes, echo off for passwords, ANSI output).
- Sessions survive browser disconnects and can be reattached with scrollback.
- Never two boot menus at once on the box.
- Looks like part of the tool (its tab, colours, header, status line), not a pasted-in app.

## Non-goals

- Running anything other than the boot menu (no general shell, no arbitrary commands).
- Surviving an nfupgrader restart.
- Multiple simultaneous controllers / shared or read-only viewing.
- Any change to netFLEX's `gui/web-terminal`, `new_boot_nms` or `boot_nms`.

## Anti-goals

- **Ever landing the browser at a `cmm` (or root) shell prompt.** If the menu exits or
  fails, the session ends; it never falls through to a shell. **Scope (decided with Dan):**
  this is about the session itself; whatever the menu's own sub-programs can reach (e.g.
  option 10's USER interface / `multi_db` honouring `$SHELL`/`$EDITOR`) is accepted —
  exactly what a `cmm` console login allows, and the tool's user is already root-equivalent.
  `SHELL`/`EDITOR` are set as in `cmm_.profile`; no input filtering.
- Booting/shutting down underneath a running `nf_install` / `nf_upgrader`.
- Two `boot_nms` copies fighting (tool session + console login / systemd autoboot).
- An unauthenticated or cross-site page reaching the terminal.

## Constraints

- **Python 3.6.8 stdlib only** (no `websockets`, no `asyncio` web frameworks); `.format()`.
  Server stays `http.server` + the existing `ThreadingHTTPServer`.
- nfupgrader runs as **root**; binds loopback by default (`NFU_BIND` may widen it); plain
  HTTP — so plain `ws://`. Over `ssh -L` tunnels WebSocket Upgrade passes through fine.
- **Front-end JS is ES5** (RHEL 7 Firefox). **Exception:** the vendored xterm.js library
  (ES6+) is allowed as a third-party file; nfupgrader's own glue code stays ES5.
  **Browser floor for the Boot menu tab: Firefox 115 (decided with Dan)** — xterm.js 6.0.0
  needs ~Firefox 65+, so the version shipped with netFLEX's web-terminal is fine. If the
  terminal fails to load, the tab says so instead of breaking the rest of the page.
- No external resources: xterm.js is vendored into `nfupgrader/web/`, with its MIT licence.
- The forks `nf_upgrade`/`nf_upgrader` are untouched (`VERIFY OK`).

## Facts this rests on (verified 2026-10-23)

- `new_boot_nms` (`netflex/cnc/tools/src/new_boot_nms.c`, `/usr/cnc/bin/new_boot_nms`) is a
  setuid-root wrapper around ksh `boot_nms`; no args → interactive menu loop until `q`.
- **`boot_nms` needs a real TTY**: it runs `tty`; without one it silently forces AUTOBOOT
  (skips every prompt). A PTY satisfies it; the C `boot` also calls `ttyname(0)` and
  `fgets`s y/n prompts — fine on a PTY.
- Plain `printf`/`read`, no curses/`tput`; ignores SIGHUP/SIGTERM (so a dropped browser
  never kills a boot; only SIGKILL does).
- The cmm login path: `cmm_.profile` traps 1 2 3 15, sets `stty erase`, then
  `exec /usr/cnc/bin/new_boot_nms`; `q` therefore logs the user out.
- netFLEX's `gui/web-terminal` uses JSON text frames `{type:"input"|"output"|"resize"}`
  over a WebSocket and vendors **xterm.js 6.0.0 + addon-fit 0.11.0** (MIT) in
  `gui/web-terminal/web/xterm/` (`xterm.js`, `xterm.css`, `addon-fit.js`).

## Approaches considered

1. **Line-at-a-time console + XHR long-poll** — stdlib/ES5, smallest; no keystroke-level
   terminal or full-screen apps. (Claude recommended.)
2. **Keystroke streaming over XHR + xterm.js** — real terminal without WebSocket; a request
   per keystroke; vendored ES6 lib.
3. **WebSocket served by nfupgrader + xterm.js** — **chosen by Dan.** Real terminal,
   snappiest; costs a hand-written RFC 6455 server (~200 lines) and the vendored ES6 lib.

## Decided design

### 1. Availability (`/api/bootmenu/status`)

Returns `{available, reason, session}`:
- `available=false` with a reason when: netFLEX not installed or an install unfinished
  (`installstate.host_mode == "install"`) → tab greyed out; an `nf_install`/`nf_upgrader`
  is running → "an install or upgrade is running"; a **foreign boot menu** is running
  (see §4) → "someone else is running the boot menu"; preview mode → refused.
- `session`: `null` or `{state: "running"|"ended", started_at, pid}`.
- The tab is greyed (not hidden) when unavailable for the "not installed" reason; for
  the others the tab opens and shows the reason in place of the terminal.
- Reverse guard: **Launch, Resume, Reset and check Fix are refused while a boot-menu
  session is running** (409 "the boot menu is open").

### 2. The session (one per tool process)

- A `BootMenuSession` singleton owns: a PTY (`pty.fork()` or `os.openpty()` + child with
  `setsid()` + `TIOCSCTTY`), the child process, a reader thread, and a **scrollback ring
  buffer** (Claude's call: last 256 KB of raw output).
- **Command:** run as `cmm` on the PTY such that the user only ever sees the boot menu:
  `su - cmm -c /usr/cnc/bin/new_boot_nms` (or equivalent), `TERM=xterm-256color`, initial
  size 80x24, resized by the client. If the menu exits for any reason (`q`, error,
  system_defines check failing), the session **ends** — never a shell (anti-goal).
- **Start:** explicit "Open boot menu" button (Claude's call), POST-free: the first
  WebSocket attach with `{"type":"start"}` starts it if none is running and the tab is
  available. Audited `bootmenu_start`.
- **End:** child exit → state `ended`, exit code recorded, attached client gets
  `{"type":"exit","code":N}`; the page shows "Session ended" and an "Open boot menu"
  button. Audited `bootmenu_end`. The ended session's scrollback stays viewable until
  the next start.
- **Tool shutdown (decided with Dan after review):**
  - The tool **ignores SIGHUP** (a dropped ssh session must not end a boot or restore).
    Only a deliberate stop (SIGTERM, SIGINT/Ctrl-C) ends the session.
  - On a deliberate stop it kills **only the menu processes** — the `su`, `new_boot_nms`
    and `boot_nms` of its own session (SIGKILL, since they ignore TERM/HUP) — **never the
    process group**, because netFLEX processes started by "boot" may share the menu's
    session/group and must keep running.
  - The tab shows a standing note: "Restarting this tool ends the boot menu session."
- **Leftover from an earlier run (decided):** on start, a `new_boot_nms`/`boot_nms` that
  this tool process didn't start but whose terminal is gone (orphaned on a dead PTY from a
  previous run) is reported as "a boot menu from an earlier run is still on this box" with
  an **End it** button (same targeted kill, audited `bootmenu_end_leftover`). Builder
  decides how to tell this apart from a live console login (e.g. the process's controlling
  tty no longer exists / is a pts no longer open); when unsure, treat it as "someone else"
  (no End button).
- **End session button (decided):** the tab has an **End session** button that kills the
  menu processes (same targeted kill), behind a confirm; the warning is stronger when a
  boot or shutdown looks in progress (e.g. `boot` or a shutdown process is running under
  the menu). No idle timeout. Audited `bootmenu_end` with `forced: true`.

### 3. Attach / reattach

- At most **one attached browser at a time** (Claude's call). A new attach from the same
  login (another tab, a reconnect) takes over; the previous socket gets
  `{"type":"detached","reason":"opened elsewhere"}` and closes.
- On attach the server first sends the scrollback (`{"type":"output","data":…,
  "replay":true}`), then live output.
- Disconnect: just detach. The PTY keeps running; output keeps filling the ring buffer.

### 4. "Someone else is running the boot menu"

- With only one login per tool start (single-use token), "someone else" means a
  `new_boot_nms`/`boot_nms` **not started by this tool**: a `cmm` console/ssh login,
  `cnc_admin`, or `netFLEX.service` autoboot/shutdown.
- Detection: any `new_boot_nms` or `boot_nms` process whose pid is not in our session's
  process tree (via `/proc/<pid>/cmdline`, the same way `launcher.is_script_argv` works).
- Shown as the reason; no terminal; re-checked on each status poll.

### 5. WebSocket server (stdlib, RFC 6455)

- Endpoint: `GET /ws/bootmenu` on the existing server/port, handled inside
  `BaseHTTPRequestHandler` by taking over `self.connection` after the 101 response
  (the request thread then serves this socket until it closes).
- **Auth:** the same `nfu_sid` cookie + client-IP check as every API route; **and an
  `Origin` check** (must match the `Host` the page was served from) to stop cross-site
  WebSocket hijacking. Reject with 403 before upgrading.
- Handshake: `Sec-WebSocket-Accept = base64(sha1(key + 258EAFA5-E914-47DA-95CA-C5AB0DC85B11))`;
  require `Sec-WebSocket-Version: 13`.
- Framing: text + close + ping/pong; client frames must be masked; 7/16/64-bit lengths;
  continuation frames supported; max message size cap (Claude's call: 1 MB); reply to
  ping; send close on shutdown.
- **Messages (same shapes as netFLEX's web-terminal):** client→server
  `{"type":"input","data":"…"}`, `{"type":"resize","cols":N,"rows":N}`,
  `{"type":"start"}`; server→client `{"type":"output","data":"…"}`, `{"type":"exit",
  "code":N}`, `{"type":"detached","reason":"…"}`, `{"type":"error","message":"…"}`.
- Resize → `TIOCSWINSZ` on the PTY master.

### 6. Front end

- New tab **Boot menu** (after Log). Greyed/disabled with a tooltip when netFLEX isn't
  installed.
- Contents: a status line (Not running / Running since hh:mm / Ended (exit N) / reason),
  "Open boot menu" / "Reconnect" button, the xterm.js terminal fitted to the panel
  (addon-fit), and the restart note.
- Styling: terminal colours/fonts follow the tool's theme; no separate page or iframe.
- Vendored files: `nfupgrader/web/xterm/xterm.js`, `xterm.css`, `addon-fit.js` copied
  from `netflex/gui/web-terminal/web/xterm/` (xterm.js 6.0.0, addon-fit 0.11.0), plus
  their MIT `LICENSE`. Static serving already covers `.js`/`.css`.
- Glue code in `app.js` stays ES5; it opens `ws://<page host>/ws/bootmenu` (or `wss:` if
  ever served over https) when the tab is shown, reconnects on demand.

### 7. Audit

`bootmenu_start`, `bootmenu_attach`, `bootmenu_detach`, `bootmenu_end` (exit code;
`forced: true` from End session), `bootmenu_end_leftover`, `bootmenu_refused` (reason). Keystrokes are **not** audited (passwords).

### 8. Small calls (Claude's)

- `gui/web-terminal/web/xterm/` ships no LICENSE file; the standard MIT text for
  xterm.js is written alongside the vendored files.
- `boot_nms` identifies the user with `logname`, which is empty on a tool-created PTY;
  the session's environment is set to match a cmm login (`LOGNAME`/`USER`=cmm, `HOME`,
  `SHELL` as in `cmm_.profile`) so its logging is the same as at the console.

## Left to the builder

- Exact module split (e.g. `websocket.py` framing, `bootmenu.py` session), API shapes beyond
  the above, exact PTY plumbing.
- How exactly to guarantee "never a shell" with `su` (e.g. `su cmm -s /bin/sh -c
  'exec /usr/cnc/bin/new_boot_nms'` vs `su - cmm -c …`), as long as the anti-goal holds and
  `boot_nms` sees a TTY.
- Test layout: unit tests for framing (incl. RFC 6455 handshake example key
  `dGhlIHNhbXBsZSBub25jZQ==` → `s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`), session tests with a stand-in
  command on a real PTY (e.g. a script that `read`s and echoes), auth/Origin refusal tests,
  foreign-boot-menu detection with `FakeHost`.

## Open

Nothing open. (Browser floor settled: Firefox 115.)
