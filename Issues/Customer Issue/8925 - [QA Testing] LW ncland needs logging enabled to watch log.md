# #8925 [QA Testing] LW ncland needs logging enabled to watch log

https://github.com/lightriversoftware/netflex/issues/8925 · OPEN · Milestone 5.4.1 · Labels: bug, rca-cause:requirements, rca-complete · Created 2026-11-05 by jsloop-LR

### Priority

Important

### Customer Affected

LightRiver Internal

### Issue Type

QA Testing (bug)

### Product

netFLEX

### Process Group

Feature QA Testing

### Software Release Detected

5.4.1

### Build Number

33

### Issue Simulated

Yes

### Hostname

linc12vm3

### Is this related to an existing issue? Enter that ID

_No response_

### Description

While watch in on (watch -on 11735) commands sent to the NE from Equipment management or clanfe are not seen in the watch  log

This will need to implemented for support of the feature.
=====COMMENTS=====
--- netflex-workflow-bot @ 2026-11-05T20:17:26Z
---
### 💡 Create Sub-Issues
To convert checked tasks into separate sub-issues, check the boxes above and then comment the following on this issue after it is created:

> `/create-subissues`

To create a complete list of release specific documents that need to be updated, comment the following on this issue after it is created:

> `/documentation-subissues`

--- netflex-workflow-bot @ 2026-11-05T20:17:26Z
## ✅ Issue Added to Projects

**Projects:**
- netFLEX_Development

**Fields configured for each project:**
- Status: Customer Issue
- Priority: Important
- Category: Customer Issue
- For what?: netFLEX
- Process Group: Feature QA Testing

**Milestone:** 5.4.1

---

<details>(workflow log omitted)</details>

--- netflex-workflow-bot @ 2026-11-05T20:21:24Z
<!-- rca-bot:v1 -->

> ⚠️ **DRAFT / UNVERIFIED** - automated RCA. Do not act on this without engineer review.

## Root cause analysis

**Issue:** #8925, "[QA Testing] LW ncland needs logging enabled to watch log". Release 5.4.1 build 33, host `linc12vm3`, NEID 11735.
**Symptom:** With `watch -on 11735` active, commands sent to the NE from Equipment Management or `clanfe` (through **ncland**) never appear in the per-NE watch log.

### How the watch log is fed

`watch` does not capture traffic itself. `cnc/rcmd/src/watch.c` → `main()`, `-on` branch, sends a control message to the logger:

```c
sprintf( path, "Monitor NE %d ON", DacsId );
...
log_msg( path, CONF_CHG_MSG, "watch", PARTICULAR_DACS, DacsId );
```

After that, the logger copies every message that a daemon sends through `log_msg()` with that NEID into `/usr/cnc/logs/ne%06d` (built from `LOG_PATH`, `include/log.h`). `watch -l` then tails that file. So a CLAN-style daemon only shows up in the watch log if it calls `log_msg()` for each request and response. The legacy daemons all do this, under the `SDI_PROC` mask. `SDI_PROC` is in `DEF_PROC` (`include/md.h`: `#define DEF_PROC (WATCH_PROC|CONF_PROC|PARTICULAR_DACS|PARTICULAR_CGRP|SDI_PROC|NE_USER)`), so this traffic is watched by default:

- `cnc/sdi/src/clan.c` (legacy CLI clan): `log_msg(buf, TO_DCS_MSG, C.pname, SDI_PROC, neid);` for requests, and `if (!quiet) { log_msg((char *)im.u.dm_text, FROM_DCS_MSG, C.pname, SDI_PROC, C.si.neId);` for responses.
- `cnc/sdi/src/netclan.c` / `netclan_libssh.cpp` (NETCONF): `if (!quiet) { log_msg(bufp, TO_DCS_MSG, C.pname, SDI_PROC, neid);`
- `cnc/sdi/src/tl1land.cpp` (the closest modern C++ analogue): `log_msg(work.c_str(), TO_DCS_MSG, "tl1land", watchProc, tgt);` and `log_msg(msg, FROM_DCS_MSG, procName, SDI_PROC, dacsid);`

### What ncland does

ncland never calls `log_msg()`. A Grep for `log_msg` across `cnc/ncland/src/` finds nothing. ncland traces only to its own nflog files (`NFTRACE`, plus the `/usr/cnc/features/debug` bridge in `ncland_trace.hpp`), and the watch subsystem never reads those files.

These are the specific places where the legacy daemons log and ncland does not:

1. **Request:** `cnc/ncland/src/ncland_worker.cpp` → `dispatch_cmd()` writes the command to the NE and arms the deadline, with no watch log:
   ```c
   int len = (int)strlen(m->u.dm_text);
   if (ncland_ne_write(c, m->u.dm_text, len) < 0) {
   ...
   ncland_ne_write(c, "\n", 1);
   ```
2. **Response:** `cnc/ncland/src/ncland_worker.cpp` → `handle_ne_data()`, `CS_CMD_PENDING` branch, puts together the full response (`full` / `full_len`), works out `had_error`, and sends it with `worker_send_rsp(wh, &out, c->ctag);`, or holds it for `post_command`. The response is never passed to `log_msg(..., FROM_DCS_MSG, ...)`. Large responses are split into PARTL frames in `cmd_ship_leading_segments()` → `ncland_send_partl()`, which doesn't log either.
3. **`quiet` flag is thrown away:** `cnc/ncland/src/ncland_proto.cpp` → `ncland_parse_cmd_data()`:
   ```c
   /* quiet (fields[3]) is informational; no field in conn_t — ignored. */
   ```
   In clan, netclan and tl1land, `quiet` is exactly what suppresses watch logging for a command. ncland drops it, so even after logging is added it could not honour callers that ask for silence (for example, polling).

### Conclusion

This is not a broken watch mechanism. The ncland replacement for clan was built without the watch-log hook that every legacy CLAN daemon has. Because traffic for NE 11735 goes through ncland instead of clan, the logger never receives TO_DCS/FROM_DCS records for it, so `/usr/cnc/logs/ne011735` stays empty of command traffic. The reporter's own wording ("will need to be implemented for support of the feature") agrees: this is a requirements gap in the ncland port, not a regression in existing code.

## Recommended fix

Bring ncland in line with `clan.c` and `tl1land.cpp`. All changes are in `cnc/ncland/src/`.

1. **Keep `quiet`.** Add `int quiet;` to `conn_t` in `ncland.h` and set it in `ncland_parse_cmd_data()`:
   ```diff
   -    /* quiet (fields[3]) is informational; no field in conn_t — ignored. */
   +    c->quiet   = atoi(fields[3]);   /* suppresses watch-log (log_msg) like clan.c */
   ```
2. **Log the request** in `dispatch_cmd()`, after a successful `ncland_ne_write`:
   ```diff
        ncland_ne_write(c, "\n", 1);
   +    if (!c->quiet) {
   +        char pn[48];
   +        snprintf(pn, sizeof(pn), "ncland NE %d", c->neid);
   +        log_msg(m->u.dm_text, TO_DCS_MSG, pn, SDI_PROC, c->neid);
   +    }
   ```
   (Use `ctag:command` if you want the same text as `clan.c`, which logs `"%s:%s\n", ctag, cmd`.)
3. **Log the response** in `handle_ne_data()`, `CS_CMD_PENDING` branch, once `full` is assembled and before `ncland_cmd_accum_free(c)`:
   ```diff
        int had_error = cmd_response_has_error(wh, c, full);
   +    if (!c->quiet)
   +        log_msg(full, FROM_DCS_MSG, pn, SDI_PROC, c->neid);   /* whole reply, pre-segmentation */
   ```
   Log the whole reply once here, not each PARTL segment, so watch shows one complete reply per command. Check that `log_msg()`/logger accept the possible size (responses can be above 16 KB; legacy clan logs one `dm_text`-sized chunk at a time). If not, log the same chunks that go to `ncland_send_partl()`.
4. **Optional, for parity:** log connect, login-failure and auto-disable events (`STATUS_MSG` / `COMM_ERR`), as `netclan.c` (`"Successful Connection\n"`) and `tl1land.cpp` (`COMM_ERR`) do.
   - **Threading:** logins run on `ncland_connpool.cpp` → `connpool_thread()` (pthreads), and `log_msg()` is not thread-safe (see the comment in `netclanlib.cpp`: *"log_msg(), which is not thread-safe"*). So only log from the main epoll thread, i.e. in the connpool result handler, never inside `connect_fn`. Items 2–3 already run on the main thread.
5. Declare `log_msg` if no header in ncland's include set exposes it. `tl1land.cpp` declares it by hand: `void log_msg(const char *msg, int type, const char *proc, int proc_num, int ne);`. `$(UTILLIB)` is already in `INCLIBS`, so there is no link change.
6. **Passwords:** make sure login/password commands are masked. `tl1land.cpp` masks them, e.g. `"passwd=***"`.

## Patchbuild notes

- Rebuild `ncland` (`$(PBIN)/ncland` target in `cnc/ncland/src/Makefile`). No shared-library change: `log_msg` comes from the existing `$(UTILLIB)`.
- If `conn_t` changes in `ncland.h`, rebuild every object that includes it: all `NCLAND_OBJS` and the ncland unit-test binaries.
- Restart the ncland daemon (router and group children) on the BEP/single box. A full INC application restart should not be needed. The logger and `watch` are unchanged.

## Validation plan

1. On `linc12vm3` (or any lab with an ncland-managed NE), run `watch -on 11735`, then `watch -l 11735` in a second shell.
2. Send a command through `clanfe` and one through Equipment Management to NE 11735.
3. Expected: a TO_DCS line with the command and a FROM_DCS line with the full reply (no trailing prompt) appear in the watch output and in `/usr/cnc/logs/ne011735`.
4. Send a command with `quiet=1` in the `ctag:tmout:rtrv:quiet:command` body. It must not appear.
5. Send a large response (the >16 KB Ciena Z Series `show xcon optical ALL extensive` case mentioned in `handle_ne_data()`) and confirm one complete reply is logged with no truncation or crash.
6. Run `watch -off 11735` and confirm nothing more is written.
7. Add a unit test in `ncland_unit_tests.cpp` (near the existing `dispatch_cmd(c, &m)` test) with a `log_msg` stub, checking that the request is logged when `quiet=0` and suppressed when `quiet=1`.

## Related issues

- Knowledge lesson `issue-7564-verify-sibling-reference-implementation`: here the sibling implementations (`clan.c`, `netclan.c`, `tl1land.cpp`) all show the missing behaviour.
- Knowledge lesson `issue-8383-diff-ported-tables-against-legacy-source`: same pattern, where a ported daemon silently dropped behaviour the legacy source had. `ncland_proto.cpp` dropping `quiet` is a direct sign of this.
- No duplicate issue was checked (the `gh` search was unavailable in this run).

## Confidence

HIGH. There are no `log_msg` calls anywhere in `cnc/ncland/src`, while every legacy CLAN daemon logs TO_DCS/FROM_DCS under `SDI_PROC`, which is the only path into the per-NE watch log.

<!-- RCA-CATEGORY: rca-cause:requirements -->



=====ENGINEER RCA (verified 2026-11-10 against inc54.1 af4ce9061, worktree ~/Git/netflex-8925)=====

## Root cause
ncland never calls log_msg(). The watch log (/usr/cnc/logs/neNNNNNN) is written only by the logger, from
LOG_QUEUE messages that carry that NE id (logger.c:740 writes to NeFds[neid] for any message whose ne matches).
Legacy clan sends a TO_DCS_MSG for every request (clan.c:2164, 2526) and a FROM_DCS_MSG for every reply
(clan.c:2398-2400, gated by quiet). The ncland port has no equivalent at any of its send points:
- request:  ncland_worker.cpp:497 dispatch_cmd()
- reply:    ncland_worker.cpp:682-731 handle_ne_data() (CS_CMD_PENDING), including the post_command hold path
- timeout:  ncland_worker.cpp:842-856 (DENY "command timeout")
- quiet:    ncland_proto.cpp:63 discards fields[3]
This is a requirements gap in the port, not a regression.

## Bot RCA: confirmed, with corrections
1. Request logging in clan is NOT gated by quiet (clan.c:2164, 2526); only the reply is (2398). Match that.
2. No hand-written prototype is needed: log_msg is declared extern "C" in include/msgscreen.h:585, which ncland.h:30 already includes.
3. Password masking is not needed on the command path: logins are Lua-driven and never pass through dispatch_cmd.
4. The bot missed the timeout DENY path. clan logs DENY replies too (clan.c:2530), so log it.
5. Scope: ncland never attaches License, so Scope stays pointing at ScopeInit (-1). logProcMsg() is therefore always true
   and never NULL-derefs. Production ncland already links ddb_init.o (through setFrameLinkStatus).
6. Unit tests: ncland_test_qwrite.cpp stubs utillib symbols on purpose so that ddb_init.o is NOT pulled in.
   Calling log_msg would pull lmsg.o, then Scope, then ddb_init.o into ncland_unit_tests. Add a log_msg stub
   there; it doubles as the capture hook for the new tests.
7. Size: log_msg recurses once per 10240-byte chunk (lmsg.c:68-76; MAX_NE_MSG_SIZE=10240). A 1 MB reply
   (NCLAND_CMD_MAX_RESPONSE) means about 100 queue msgs and about 100 stack frames of 10 KB each. Cap the logged
   reply (for example 64 KB plus a "[N bytes not logged]" marker).

## Fix sketch
- ncland.h conn_t: add `int quiet;` (Doxygen /**< */)
- ncland_proto.cpp:63: `c->quiet = atoi(fields[3]);`
- dispatch_cmd(), after a successful write: `ncland_watch_log(c, TO_DCS_MSG, "%s:%s", c->ctag, cmd)`, always
- handle_ne_data(), after the had_error scan and before ncland_cmd_accum_free: log `full` (capped) as FROM_DCS if !quiet
- timeout handler: log "<ctag>:DENY:command timeout" as FROM_DCS if !quiet
- small helper ncland_watch_log() builds the proc name ("ncland" or c->pname-like "ncland NE <neid>") and calls
  log_msg(..., SDI_PROC, c->neid). All callers are on the main epoll thread (log_msg is not thread-safe).
- ncland_test_qwrite.cpp: stub log_msg that records the last (type, ne, msg); add tests: request logged with
  quiet=0 and quiet=1; reply logged only with quiet=0; timeout DENY logged.

## Patchbuild
To confirm with Dan: likely rebuild ncland, restart ncland, no INC restart.
