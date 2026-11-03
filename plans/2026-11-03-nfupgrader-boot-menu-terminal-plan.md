# nfupgrader Boot Menu Terminal Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A **Boot menu** tab in nfupgrader that runs netFLEX's full `new_boot_nms` menu as `cmm` in a real browser terminal (xterm.js over a WebSocket served by nfupgrader), with reattach, single-session rules, a targeted End session, and safe behaviour on tool stop.

**Architecture:** `websocket.py` is a stdlib RFC 6455 handshake + framing layer. `bootmenu.py` owns the PTY session (spawn as cmm, scrollback ring buffer, attach/detach, targeted kill, pidfile) plus `/proc` discovery of menus it didn't start. `bootmenu_ws.py` connects one WebSocket to the session. `api.py` adds status/end routes and guards, and `httpd.py` routes `/ws/bootmenu`, ignores SIGHUP and ends the session on a deliberate stop. The page gets a vendored xterm.js and ES5 glue in `app.js`.

**Tech Stack:** Python 3.6.8 stdlib (`pty`, `os`, `select`, `fcntl`, `termios`, `struct`, `hashlib`, `base64`, `threading`, `signal`); xterm.js 6.0.0 + addon-fit 0.11.0 (vendored, MIT); ES5 glue JS; `unittest`.

**Spec:** `~/WorkNotes/design/2026-11-03-nfupgrader-boot-menu-terminal-design.md`

Repo: `~/Git/nfupgrader`. Work on branch `boot-menu`, one commit per task. **Do not merge to `main` until Dan says "commit and merge".** Ignore BASE/VPATH warnings (not an nmake repo).
Python tests: `cd ~/Git/nfupgrader && timeout 180 python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3` — baseline **479 OK**; also with `LC_ALL=C`. Also `ksh test/nf_install_test.ksh` (202/0) and `sh test/nf_fork_verify.sh` → `VERIFY OK` stay green.

## Global Constraints

- Python 3.6.8 **stdlib only**; `.format()`, no f-strings; `subprocess.run(..., stdout=PIPE, stderr=PIPE, universal_newlines=True)`.
- `nf_upgrade` / `nf_upgrader` untouched (`VERIFY OK`).
- nfupgrader's own JS stays **ES5** (no arrow fns, `let`/`const`, template literals, `inset:`). **Exception:** the vendored `web/xterm/*.js`. Browser floor for the Boot menu tab: **Firefox 115**.
- No external resources; xterm.js files vendored under `nfupgrader/web/xterm/` from `~/Git/netflex/gui/web-terminal/web/xterm/` (`xterm.js`, `xterm.css`, `addon-fit.js`) plus a standard MIT `LICENSE` (xterm.js authors).
- Command runs as **cmm** on a real PTY; the browser must **never** reach a shell prompt: if the menu exits, the session ends.
- The tool **ignores SIGHUP**; on a deliberate stop (SIGTERM/SIGINT) it kills **only menu processes** (`su`, `new_boot_nms`, `boot_nms` of its own session), **never the process group / other descendants**.
- One session per tool process; **one attached browser** at a time (a new attach takes over).
- WebSocket auth = the existing `nfu_sid` cookie + client IP **and** `Origin` must match `Host`; refuse with 403 before upgrading.
- Message frames (JSON text): client→server `{"type":"start"}`, `{"type":"input","data":S}`, `{"type":"resize","cols":N,"rows":N}`; server→client `{"type":"output","data":S[,"replay":true]}`, `{"type":"status","state":"none"|"running"|"ended"[,"exit_code":N]}`, `{"type":"exit","code":N}`, `{"type":"detached","reason":S}`, `{"type":"error","message":S}`.
- Scrollback ring buffer **262144 bytes**; WebSocket max message **1 MiB**; initial PTY size **80x24**; `TERM=xterm-256color`.
- Keystrokes are **never** audited. Audit events: `bootmenu_start`, `bootmenu_attach`, `bootmenu_detach`, `bootmenu_end` (`exit_code`; `forced: true` from End session; `reason: "tool_stop"` on shutdown), `bootmenu_end_leftover`, `bootmenu_refused` (`reason`).

## Review Focus

1. **Input/resize sent before a session starts or after it ended** → an `error` frame, no exception, socket stays open. (Task 5 `test_input_without_session_is_error`.)
2. **Menu exits immediately** (e.g. its system_defines check fails) → session `ended` with the exit code, output kept in scrollback, nothing left running, no shell. (Task 3 `test_menu_exits_immediately`.)
3. **End session while the menu has started other work** → only the menu processes die; a background child it launched survives. (Task 3 `test_end_kills_only_menu_processes`.)
4. **A second tab attaches** → the first gets `detached` and stops receiving output; the new one gets the scrollback replay. (Task 3 `test_second_attach_takes_over`.)
5. **Cross-site page or no session cookie opens the WebSocket** → HTTP 403, never upgraded. (Task 5 `test_ws_refused_bad_origin_and_no_cookie`.)

---

### Task 1: `websocket.py` — RFC 6455 handshake and framing

**Files:**
- Create: `nfupgrader/websocket.py`
- Test: `tests/test_websocket.py`

**Interfaces:**
- Produces:
  - `GUID = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"`; opcodes `OP_CONT=0, OP_TEXT=1, OP_BINARY=2, OP_CLOSE=8, OP_PING=9, OP_PONG=10`; `MAX_MESSAGE = 1048576`.
  - `class ProtocolError(Exception)`.
  - `accept_key(key: str) -> str`.
  - `upgrade_error(headers) -> str | None` — `headers` is any mapping with case-insensitive `.get` (http.server's `HTTPMessage`); `None` if `Upgrade: websocket`, `Connection` contains `upgrade` (case-insensitive, comma list), `Sec-WebSocket-Version: 13` and a `Sec-WebSocket-Key` are present; else a short reason.
  - `origin_ok(headers) -> bool` — `Origin` present and its `host[:port]` equals the `Host` header.
  - `encode_frame(opcode: int, payload: bytes) -> bytes` — FIN set, unmasked, 7/16/64-bit length.
  - `class WebSocket(rfile, wfile)`: `recv() -> str | None` (next text message, reassembling continuations; answers ping with pong; returns `None` on close frame or EOF; raises `ProtocolError` on unmasked client frame, oversize message, or bad opcode); `send_text(text: str)`; `send_json(obj)`; `close(code=1000)`; sends are serialized by an internal lock (thread-safe); `closed` attribute.

- [ ] **Step 1: Write the failing tests** `tests/test_websocket.py`:

```python
import io, json, struct, unittest
from nfupgrader import websocket as ws

def client_frame(opcode, payload, fin=True, mask=b"\x01\x02\x03\x04"):
    b0 = (0x80 if fin else 0) | opcode
    n = len(payload)
    if n < 126: hdr = struct.pack("!BB", b0, 0x80 | n)
    elif n < 65536: hdr = struct.pack("!BBH", b0, 0x80 | 126, n)
    else: hdr = struct.pack("!BBQ", b0, 0x80 | 127, n)
    return hdr + mask + bytes(c ^ mask[i % 4] for i, c in enumerate(payload))

class TestHandshake(unittest.TestCase):
    def test_rfc_example(self):
        self.assertEqual(ws.accept_key("dGhlIHNhbXBsZSBub25jZQ=="), "s3pPLMBiTxaQ9kYGzzhZRbK+xOo=")
    def test_upgrade_error(self):
        good = {"Upgrade": "websocket", "Connection": "keep-alive, Upgrade",
                "Sec-WebSocket-Version": "13", "Sec-WebSocket-Key": "x"}
        self.assertIsNone(ws.upgrade_error(good))
        for k in ("Upgrade", "Sec-WebSocket-Key", "Sec-WebSocket-Version"):
            bad = dict(good); bad.pop(k)
            self.assertIsNotNone(ws.upgrade_error(bad), k)
    def test_origin(self):
        self.assertTrue(ws.origin_ok({"Origin": "http://h1:8099", "Host": "h1:8099"}))
        self.assertFalse(ws.origin_ok({"Origin": "http://evil:8099", "Host": "h1:8099"}))
        self.assertFalse(ws.origin_ok({"Host": "h1:8099"}))

class TestFrames(unittest.TestCase):
    def sock(self, data):
        out = io.BytesIO()
        return ws.WebSocket(io.BytesIO(data), out), out
    def test_text_and_lengths(self):
        for n in (5, 200, 70000):
            s, _ = self.sock(client_frame(ws.OP_TEXT, b"a" * n))
            self.assertEqual(s.recv(), "a" * n)
    def test_continuation(self):
        s, _ = self.sock(client_frame(ws.OP_TEXT, b"ab", fin=False) + client_frame(ws.OP_CONT, b"cd"))
        self.assertEqual(s.recv(), "abcd")
    def test_ping_answered_then_message(self):
        s, out = self.sock(client_frame(ws.OP_PING, b"p") + client_frame(ws.OP_TEXT, b"hi"))
        self.assertEqual(s.recv(), "hi")
        self.assertEqual(out.getvalue()[:3], bytes([0x80 | ws.OP_PONG, 1]) + b"p")
    def test_close_and_eof(self):
        s, _ = self.sock(client_frame(ws.OP_CLOSE, struct.pack("!H", 1000)))
        self.assertIsNone(s.recv())
        s, _ = self.sock(b"")
        self.assertIsNone(s.recv())
    def test_unmasked_and_oversize_rejected(self):
        s, _ = self.sock(ws.encode_frame(ws.OP_TEXT, b"x"))
        with self.assertRaises(ws.ProtocolError): s.recv()
        s, _ = self.sock(client_frame(ws.OP_TEXT, b"a" * (ws.MAX_MESSAGE + 1)))
        with self.assertRaises(ws.ProtocolError): s.recv()
    def test_encode_and_send_json(self):
        self.assertEqual(ws.encode_frame(ws.OP_TEXT, b"hi"), b"\x81\x02hi")
        self.assertEqual(ws.encode_frame(ws.OP_TEXT, b"a" * 300)[:4], b"\x81\x7e\x01\x2c")
        s, out = self.sock(b"")
        s.send_json({"type": "output", "data": "x"})
        self.assertEqual(json.loads(out.getvalue()[2:].decode()), {"type": "output", "data": "x"})
```

- [ ] **Step 2: Run** `python3 -m unittest tests.test_websocket -v` — Expected: ImportError.
- [ ] **Step 3: Implement `nfupgrader/websocket.py`** per Interfaces. Reads use `rfile.read(n)` in a loop until n bytes (short read = EOF → `None`). Text payloads decode UTF-8 with `"replace"`.
- [ ] **Step 4: Run** the module, then the full suite — Expected: all OK.
- [ ] **Step 5: Commit** — `git add nfupgrader/websocket.py tests/test_websocket.py && git commit -m "feat(bootmenu): stdlib RFC 6455 handshake and framing"`

---

### Task 2: `bootmenu.py` (part 1) — command, `/proc` discovery, pidfile

**Files:**
- Create: `nfupgrader/bootmenu.py`
- Test: `tests/test_bootmenu.py`

**Interfaces:**
- Consumes: `launcher.is_script_argv(argv, script)`.
- Produces (module-level):
  - `MENU_SCRIPTS = ("new_boot_nms", "boot_nms")`
  - `SESSION_SCRIPT = "export SHELL=/usr/bin/ksh EDITOR=vi PATH=/usr/cnc/scmds-bin:/usr/bin:$PATH; umask 000; stty erase '^?' echoe 2>/dev/null; exec /usr/cnc/bin/new_boot_nms"` (mirrors `cmm_.profile`; `exec` so the menu's exit ends the session — never a shell).
  - `default_argv() -> list` = `["su", "cmm", "-s", "/bin/sh", "-c", SESSION_SCRIPT]`.
  - `PIDFILE_NAME = "nfupgrader_bootmenu.pid"` (in nfupgrader's INCLOGDIR); content `"<tool_pid> <session_pid>\n"`.
  - `list_processes(proc_root="/proc") -> list of {"pid": int, "ppid": int, "argv": [str]}` (skips unreadable/vanished pids; ppid from `stat` field 4 after the `)`).
  - `is_menu_argv(argv) -> bool` — any of `MENU_SCRIPTS` via `is_script_argv`.
  - `descendants(procs, pid) -> set` (excluding pid itself).
  - `classify_others(procs, own_pids, pidfile_path, pid_alive=None) -> (kind, pids)`; `kind` is `"none"`, `"leftover"` or `"foreign"`; `pids` the sorted menu pids not in `own_pids`. **leftover** iff the pidfile exists, its tool pid is not alive (`pid_alive(pid) -> bool`, default `os.kill(pid, 0)`-based) and every such menu pid is the pidfile's session pid or a descendant of it; otherwise **foreign**.

- [ ] **Step 1: Write the failing tests** `tests/test_bootmenu.py` (a fake `/proc` built in a temp dir: `<root>/<pid>/stat` = `"<pid> (name) S <ppid> ..."` and `<root>/<pid>/cmdline` NUL-separated):

```python
class TestDiscovery(unittest.TestCase):
    # helper mkproc(root, pid, ppid, argv)
    def test_default_argv_never_a_shell(self):
        a = bootmenu.default_argv()
        self.assertEqual(a[:5], ["su", "cmm", "-s", "/bin/sh", "-c"])
        self.assertIn("exec /usr/cnc/bin/new_boot_nms", a[5])
        self.assertTrue(a[5].rstrip().endswith("exec /usr/cnc/bin/new_boot_nms"))
    def test_list_and_menu_detection(self):
        # 10: ksh .../boot_nms ; 11: vi boot_nms (not a menu) ; 12: /usr/cnc/bin/new_boot_nms
        procs = bootmenu.list_processes(self.root)
        menus = [p["pid"] for p in procs if bootmenu.is_menu_argv(p["argv"])]
        self.assertEqual(sorted(menus), [10, 12])
        self.assertEqual(bootmenu.descendants(procs, 12), {10})   # 10's ppid is 12
    def test_classify(self):
        # menus 12 (session) -> 10 child; pidfile "999 12"
        self.assertEqual(bootmenu.classify_others(procs, {10, 12}, pf, lambda p: True), ("none", []))
        self.assertEqual(bootmenu.classify_others(procs, set(), pf, lambda p: False), ("leftover", [10, 12]))
        self.assertEqual(bootmenu.classify_others(procs, set(), pf, lambda p: True), ("foreign", [10, 12]))
        self.assertEqual(bootmenu.classify_others(procs, set(), "/nonexistent", lambda p: False), ("foreign", [10, 12]))
```

- [ ] **Step 2: Run** `python3 -m unittest tests.test_bootmenu -v` — Expected: ImportError.
- [ ] **Step 3: Implement** per Interfaces.
- [ ] **Step 4: Run** the module and the full suite — Expected: OK.
- [ ] **Step 5: Commit** — `git commit -m "feat(bootmenu): session command and /proc discovery of other boot menus"`.

---

### Task 3: `bootmenu.py` (part 2) — `BootMenuSession`

**Files:**
- Modify: `nfupgrader/bootmenu.py`
- Test: `tests/test_bootmenu.py`

**Interfaces:**
- Consumes: Task 2 (`default_argv`, `list_processes`, `descendants`, `is_menu_argv`).
- Produces `class BootMenuSession(argv=None, env=None, scrollback=262144, pidfile=None, kill_names=None)`:
  - `argv` defaults to `default_argv()`; `env` defaults to `os.environ` + `TERM=xterm-256color`; `kill_names` defaults to `{"su"} | set(MENU_SCRIPTS)` — the process names (basename of argv[0], or of the script for a shell running one) `end()` may kill.
  - `start(cols=80, rows=24) -> int` — spawn on a new PTY with the child as session leader and the PTY as its controlling tty (`pty.fork()` then `os.execvpe`), set the size, start a reader thread, write the pidfile `"<os.getpid()> <pid>\n"`; raises `RuntimeError` if already running.
  - `state() -> {"state": "none"|"running"|"ended", "pid": int|None, "started_at": float|None, "exit_code": int|None}`.
  - `running() -> bool`; `own_pids() -> set` (child + its descendants, from `/proc`).
  - `attach(send) -> token` — `send(dict)` callable; first delivers `{"type":"output","data":<scrollback>,"replay":True}` (if any) then `{"type":"status",...}`; a previous attachment gets `{"type":"detached","reason":"opened elsewhere"}` and no further output. `detach(token)` (no-op if not current).
  - `write(data: str)` (UTF-8 to the PTY master; `RuntimeError` if not running); `resize(cols, rows)` (`TIOCSWINSZ`).
  - `scrollback() -> str` — last `scrollback` bytes of raw output, decoded `"replace"`.
  - `busy() -> bool` — some descendant of the session child is **not** a menu/`su`/shell process (i.e. the menu is running work).
  - `end() -> bool` — SIGKILL **only** session processes whose name is in `kill_names` (never the group, never other descendants); waits for the child; returns True if something was killed. On child exit (natural or killed): state `ended`, `exit_code` set, attached client gets `{"type":"exit","code":N}`, pidfile removed, master fd closed.

- [ ] **Step 1: Write the failing tests** (real PTY, stand-in commands via `argv=["/bin/sh", "-c", "..."]`, `kill_names={"sh"}` where needed; poll with a 5 s deadline helper `wait_for(cond)`):
  - `test_runs_on_a_tty` — `argv=["/bin/sh","-c","tty; read a; echo got:$a"]`; collect frames via `attach`; output contains `/dev/pts/`; `write("hello\r")` → output contains `got:hello`; then state `ended`, `exit_code` 0, an `exit` frame received.
  - `test_menu_exits_immediately` — `argv=["/bin/sh","-c","echo ERROR: PLEASE CHECK; exit 1"]` → `ended`, `exit_code` 1, `scrollback()` contains `ERROR: PLEASE CHECK`, `running()` False, pidfile gone.
  - `test_second_attach_takes_over` — running session (`cat`); attach A, attach B; A receives `detached`; after `write("x\r")` only B receives new output; B's first frame is the replay.
  - `test_scrollback_capped` — `scrollback=1000`, command prints 5000 bytes → `len(scrollback()) <= 1000` and it ends with the last bytes printed.
  - `test_end_kills_only_menu_processes` — a temp script `menu.sh`: `#!/bin/sh` / `sleep 300 &` / `echo $! > "$1"` / `while :; do sleep 1; done`; run `argv=["/bin/sh", menu_sh, pidf]` with `kill_names={"menu.sh"}`. Before ending, `busy()` is True. `end()` returns True, state becomes `ended`, and the background `sleep 300` (pid read from `pidf`) is **still alive**; the test then kills it.
  - `test_pidfile` — after `start()` the pidfile reads `"<os.getpid()> <child pid>"`; removed after exit.
  - `test_write_when_not_running_raises`.
- [ ] **Step 2: Run** — Expected: FAIL (no class).
- [ ] **Step 3: Implement** per Interfaces. The reader thread `select`s on the master fd, appends to a `bytearray` trimmed to `scrollback`, forwards `{"type":"output","data":…}` to the current attachment (send errors detach it), and on EOF/`EIO` reaps the child (`os.waitpid`) and finalises. All state behind one `threading.Lock`.
- [ ] **Step 4: Run** module + full suite — Expected: OK, no stray `sleep` processes left (`pgrep -f 'sleep 30[01]'` empty).
- [ ] **Step 5: Commit** — `git commit -m "feat(bootmenu): PTY session with scrollback, reattach and targeted end"`.

---

### Task 4: API — status, End session, End leftover, guards

**Files:**
- Modify: `nfupgrader/api.py`
- Test: `tests/test_bootmenu_api.py`

**Interfaces:**
- Consumes: Task 2/3; `host_mode(ctx)`, `preview_scenario(ctx)`, `launcher.anything_running(host)`, `fix_in_progress()`.
- The session lives in `ctx.state["bootmenu"]` (a `BootMenuSession`, created by httpd in Task 5; tests insert one with a stand-in argv). The pidfile path is `os.path.join(ctx.inclogdir, bootmenu.PIDFILE_NAME)`.
- Produces:
  - `bootmenu_availability(ctx) -> dict` `{"available": bool, "greyed": bool, "reason": str, "other": "none"|"foreign"|"leftover", "other_pids": [int]}` with these exact reasons, checked in this order:
    1. preview → `available False, greyed True, reason "preview mode"`;
    2. `host_mode(ctx) == "install"` → `greyed True, reason "netFLEX is not installed"`;
    3. `launcher.anything_running(ctx.host)` → `reason "an install or upgrade is running"`;
    4. our own session running → `available True, reason ""` (reattach);
    5. `classify_others(...)` is `foreign` → `reason "someone else is running the boot menu"`; `leftover` → `reason "a boot menu from an earlier run is still on this box"`;
    6. else `available True, reason ""`.
  - `GET /api/bootmenu/status` → `bootmenu_availability(ctx)` plus `"session": session.state()` (or `{"state":"none",...}` if no session object) and `"busy": session.busy()`.
  - `POST /api/bootmenu/end` → 409 `"no boot menu session is running"` if not running; else `session.end()`, audit `bootmenu_end` `forced=True client=...`, 200 `{"ended": true}`.
  - `POST /api/bootmenu/end-leftover` → 409 unless `other == "leftover"`; SIGKILL exactly `other_pids` (re-checked by name via `/proc` just before killing), remove the pidfile, audit `bootmenu_end_leftover pids=[...]`, 200 `{"ended": true}`.
  - Guards: `/api/launch`, `/api/install/reset`, `/api/checks/fix` return 409 `{"error": "the boot menu is open"}` while `ctx.state["bootmenu"].running()`.

- [ ] **Step 1: Write the failing tests** `tests/test_bootmenu_api.py` using `tests.test_api.make_ctx` (installed box) and a stub session object with `running()`, `state()`, `busy()`, `end()` (records calls); plus a fake proc root/pidfile via monkeypatching `bootmenu.list_processes`:
  - `test_status_installed_idle` → available True, greyed False, session state none.
  - `test_status_not_installed_greyed` (rpm -q rc 1) → greyed True, reason "netFLEX is not installed".
  - `test_status_preview_refused`.
  - `test_status_foreign_and_leftover` (patch `classify_others` results).
  - `test_status_install_running` (pgrep nf_install mocked as in `install_ctx(running=True)` but installed).
  - `test_end_session` (running stub → 200, `end` called, audit has `bootmenu_end` with `forced`); not running → 409.
  - `test_guards_refuse_while_open` — launch/reset/fix → 409 "the boot menu is open".
  - `test_end_leftover_only_when_leftover`.
- [ ] **Step 2: Run** — FAIL.
- [ ] **Step 3: Implement** per Interfaces (guards placed right after each route's JSON parse).
- [ ] **Step 4: Run** module + full suite — OK.
- [ ] **Step 5: Commit** — `git commit -m "feat(bootmenu): status/end API and guards while the boot menu is open"`.

---

### Task 5: WebSocket endpoint + httpd wiring + signals

**Files:**
- Create: `nfupgrader/bootmenu_ws.py`
- Modify: `nfupgrader/httpd.py`
- Test: `tests/test_bootmenu_ws.py`

**Interfaces:**
- Consumes: Task 1 (`WebSocket`, `upgrade_error`, `origin_ok`, `accept_key`), Task 3 session, Task 4 `bootmenu_availability`, `api._needs_session`.
- Produces:
  - `bootmenu_ws.refusal(headers, cookies, ip, ctx) -> int | None` — 403 if not authenticated (`api._needs_session`) or `not origin_ok(headers)`; 400 if `upgrade_error(headers)`; else `None`.
  - `bootmenu_ws.serve(sock: websocket.WebSocket, ctx, client_ip)` — loop: on connect, if a session object has state running/ended → `attach` (audit `bootmenu_attach`); else send `{"type":"status","state":"none"}`. Messages: `start` → if `bootmenu_availability(ctx)["available"]` and not running: `session.start()` (audit `bootmenu_start`), attach; else `{"type":"error","message":<reason>}` (audit `bootmenu_refused`). `input`/`resize` → forwarded if running, else `{"type":"error","message":"no boot menu session is running"}`. Bad JSON / unknown type → `error` frame, keep going. `None` from `recv()` or `ProtocolError` → detach (audit `bootmenu_detach`) and return.
  - httpd: in the handler, `GET /ws/bootmenu` is handled before static files: compute `refusal`; if not None → plain HTTP status, no upgrade; else send `101 Switching Protocols` with `Upgrade: websocket`, `Connection: Upgrade`, `Sec-WebSocket-Accept`, then `serve(WebSocket(self.rfile, self.wfile), ctx, ip)`, then set `self.close_connection = True`.
  - httpd `main()`: `ctx.state["bootmenu"] = bootmenu.BootMenuSession(pidfile=os.path.join(inclogdir, bootmenu.PIDFILE_NAME))`; `signal.signal(signal.SIGHUP, signal.SIG_IGN)`; SIGTERM handler raises `KeyboardInterrupt` in the main thread; on leaving `serve_forever` (KeyboardInterrupt) call `shutdown_bootmenu(ctx)` = if running: `end()` + audit `bootmenu_end reason="tool_stop"`.

- [ ] **Step 1: Write the failing tests** `tests/test_bootmenu_ws.py` — start a real `httpd.ThreadingHTTPServer(("127.0.0.1", 0), make_handler(ctx))` in a thread, `ctx` from `make_ctx` (installed) with `ctx.state["bootmenu"] = BootMenuSession(argv=["/bin/sh","-c","read a; echo got:$a; read b"])`, a redeemed `nfu_sid`; a raw-socket client helper that does the handshake and masked frames:
  - `test_ws_refused_bad_origin_and_no_cookie` — no cookie → `HTTP/1.0 403`; cookie + `Origin: http://evil` → 403; neither upgrades.
  - `test_start_input_output_exit` — 101 with correct `Sec-WebSocket-Accept`; first frame `status none`; send `start`, then `input "hi\r"` → an `output` frame containing `got:hi`; send `input "\r"` → `exit` frame with code 0.
  - `test_reattach_replays` — start, send input, close socket; reconnect → first frame is `output` with `replay: true` containing `got:`.
  - `test_input_without_session_is_error` — `input` before `start` → `error` frame "no boot menu session is running"; socket still usable (a following `start` works).
  - `test_start_refused_when_unavailable` — session stub + rpm says not installed → `start` → `error` "netFLEX is not installed".
  - `test_shutdown_bootmenu_ends_session` — `httpd.shutdown_bootmenu(ctx)` with a running session → ended, audit `reason tool_stop`.
- [ ] **Step 2: Run** — FAIL.
- [ ] **Step 3: Implement** per Interfaces.
- [ ] **Step 4: Run** module + full suite (default + `LC_ALL=C`) — OK, no leftover child processes.
- [ ] **Step 5: Commit** — `git commit -m "feat(bootmenu): /ws/bootmenu endpoint, SIGHUP ignored, menu ended on tool stop"`.

---

### Task 6: Web UI — Boot menu tab with xterm.js; docs

**Files:**
- Create: `nfupgrader/web/xterm/xterm.js`, `nfupgrader/web/xterm/xterm.css`, `nfupgrader/web/xterm/addon-fit.js` (copied byte-for-byte from `~/Git/netflex/gui/web-terminal/web/xterm/`), `nfupgrader/web/xterm/LICENSE` (standard MIT text, "Copyright (c) 2017-2019, The xterm.js authors" + "Copyright (c) 2014-2016, SourceLair Private Company" + "Copyright (c) 2012-2013, Christopher Jeffrey").
- Modify: `nfupgrader/web/index.html`, `nfupgrader/web/app.js`, `nfupgrader/web/style.css`, `README.md`
- Test: `tests/test_web_assets.py`

**Interfaces:**
- Consumes: `/api/bootmenu/status` (Task 4), `/ws/bootmenu` + frames (Task 5), `POST /api/bootmenu/end`, `POST /api/bootmenu/end-leftover`.
- Produces:
  - `index.html`: tab `<button class="tab" data-tab="bootmenu" id="tab-btn-bootmenu">Boot menu</button>` after Log; panel `id="tab-bootmenu"` containing `#bootmenu-status`, `#btn-bootmenu-open` ("Open boot menu"), `#btn-bootmenu-end` ("End session"), `#bootmenu-other` (+ `#btn-bootmenu-end-leftover` "End it"), `#bootmenu-term` (terminal host), `#bootmenu-note` ("Restarting this tool ends the boot menu session."), `#bootmenu-loaderr` (hidden; "The terminal could not load in this browser (Firefox 115 or newer is needed)."). `<link rel="stylesheet" href="/xterm/xterm.css">` and `<script src="/xterm/xterm.js"></script><script src="/xterm/addon-fit.js"></script>` before `/app.js`.
  - `app.js` (ES5): `refreshBootMenu()` polls `/api/bootmenu/status` every 3 s → greys the tab button (`disabled` + class `greyed`, title = reason) when `greyed`; shows reason/other/busy in `#bootmenu-status`; shows `#btn-bootmenu-end` only while running, `#bootmenu-other` + End it only for `leftover`. `openBootMenu()` lazily creates one `new Terminal({...theme from CSS vars...})` + `new FitAddon.FitAddon()` (guarded by `typeof Terminal === "undefined"` → show `#bootmenu-loaderr`), opens `ws://`/`wss://` + `location.host` + `/ws/bootmenu`, sends `{"type":"start"}` when the server reports state none and the user clicked Open, routes `term.onData` → `input`, fit/resize → `resize`, `output` → `term.write`, `exit` → status "Session ended (exit N)", `detached` → "Opened in another tab", `error` → status line. Showing the tab auto-reconnects (attach) if a session is running. `endBootMenu()` → `showConfirm` (stronger text when `busy`: "A boot or shutdown appears to be in progress. Ending it now can leave netFLEX half up or half down.") → `POST /api/bootmenu/end`.
  - `README.md`: a "Boot menu" section (what it is, availability, reattach, End session, tool-stop behaviour, Firefox 115 floor, xterm.js MIT vendored).
- [ ] **Step 1: Write failing asset tests** in `tests/test_web_assets.py`: add the new ids to `REQUIRED_IDS`; `test_bootmenu_tab_and_vendored_xterm` (tab button exists; `web/xterm/xterm.js`, `xterm.css`, `addon-fit.js`, `LICENSE` exist; xterm scripts appear before `/app.js`; `LICENSE` mentions "MIT" or "Permission is hereby granted"); `test_bootmenu_glue` (`function openBootMenu(`, `"/ws/bootmenu"`, `"/api/bootmenu/status"`, `typeof Terminal === "undefined"`, `"/api/bootmenu/end"` in app.js; `setInterval(refreshBootMenu`); keep `test_es5_only` scoped to `app.js` (it must still pass).
- [ ] **Step 2: Run** — FAIL.
- [ ] **Step 3: Implement** (ES5 glue; terminal colours from the tool's CSS variables; no iframe).
- [ ] **Step 4: Verify:** full Python suite (default + `LC_ALL=C`), `ksh test/nf_install_test.ksh`, `sh test/nf_fork_verify.sh` → `VERIFY OK`; `node -e` parse of `app.js` OK. Manual smoke on the build box (it has netFLEX installed, loopback, temp `INCLOGDIR`): `curl` `/api/bootmenu/status` → available; a scripted WebSocket client (reuse the Task 5 test helper) can `start` against a **stand-in argv** only — **never start the real boot menu on a shared box.**
- [ ] **Step 5: Commit** — `git commit -m "feat(ui): Boot menu tab with vendored xterm.js; docs"`.
- [ ] **Step 6: Hand to Dan** for the real test on linc13vm9 (netFLEX installed, app down): open the tab, boot, reconnect from another tab, End session, restart the tool and confirm the leftover/none state. Merge only on "commit and merge".
