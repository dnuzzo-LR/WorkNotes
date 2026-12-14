# #8926 — [QA Testing] LW ncland cli commands not being sent to ne from Equipment management or clanfe commands possibly Y-N confirmation issue

author: jsloop-LR · created: 2026-11-05T20:29:49Z · state: OPEN · milestone: 5.4.1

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

When adding xcvr or deleting xcvr the equipment requires confirmation....Sending a clanfe command to ne times out...since no logging cant confirm if thjis message is bieng processed.

     root@linc12vm3 ~]# clanfe -n 11735 -s 1 -c "xcvr set xcvr 1/10 mode 400GE"
     Request Timed Out

See in the tyrace file but no confirmation prompt

     [2026-11-05 15:26:04] [D2] [/inc/inc54.1/inc54.128/cnc/ncland/src/ncland_mq.cpp:123 ncland_mq_drain]    
     mq_drain: rx n=10272 neid=11735 tty=2011735 type=800 text="Z0P5H8:60:0:0:xcvr set xcvr 1/10 mode 400GE"


When provisioing from NE


     ANTRCO52CID40027# xcvr set xcvr 1/10 mode 400GE
     WARNING:
         This configuration change will be service impacting.

     Enter [Y/y] to continue or [N/n] to abort
     Proceeding
     ANTRCO52CID40027*# xcvr delete xcvr 1/10
     WARNING:
        This configuration change will be service impacting.

     Enter [Y/y] to continue or [N/n] to abort
     Proceeding


## Comments

<!-- rca-bot:v1 -->

> ⚠️ **DRAFT / UNVERIFIED** - automated RCA. Do not act on this without engineer review.

## Root cause analysis

**Summary:** ncland does not support the per-command interactive "Enter [Y/y] to continue or [N/n] to abort" confirmation that Ciena WaveServer NEs show for `xcvr set xcvr` / `xcvr delete`. Legacy `clan` detects that prompt and answers `y`. The ncland port only treats the CLI prompt regex as end-of-response. So the NE sits at the Y/N gate, ncland waits, and the request fails with a timeout.

**Issue facts:** NEID 11735, TID `ANTRCO52CID40027`. The CLI syntax (`xcvr set xcvr 1/10 mode 400GE`) and the `*#` dirty-prompt marker match a Ciena WaveServer, so `ciena_ws.yaml`, `ciena_ws_ai.yaml` or `ciena_ws_5.yaml` applies. The exact dtype is not stated (252/253/254); all three share the same defect. The trace shows ncland received the command (`mq_drain: rx ... type=800 text="Z0P5H8:60:0:0:xcvr set xcvr 1/10 mode 400GE"`) with a 60 s budget, and `clanfe` reported `Request Timed Out`.

### 1. Legacy clan answers this gate (working analogue)
`cnc/sdi/src/clan.c`, `clan_extra_yesno_prompt()` (~L9479; the same code is in `cnc/sdi/src/clan_libssh.c` ~L9731):
```c
if (IS_CIENA_WS(dtype)) {
    ...
    } else if (strstr(buf, "xcvr set xcvr")
        || strstr(buf, "xcvr delete")) {
        extra_prompt = "Enter [Y/y] to continue";
```
The command loop in `clan.c` (~L2627-L2692) scans for that string with `scanInput(..., promptbuf, extra_yesno_prompt, 0)`. On a match (`yesno_found`) it sends `y` with `ignore_command_match=1` for `IS_CIENA_WS`. It then waits for the real prompt and treats `"Proceeding"` as success (`if (strstr(buf, "Proceeding") && !strstr(buf,"ERROR")) buf[0] = 0;`). Even with no per-command match, the default scan list includes `"Enter [Y/y] to continue or [N/n] to abort"`.

### 2. The ncland port explicitly leaves it unimplemented
`cnc/ncland/src/ne/ciena_ws_5.yaml`, header comment:
```
# to which clan answers "y". The command stepper has no schema field for
# per-command yes/no gates yet, so this is documented, not wired. (The
# family-wide "ptp set ptp .../xcvr set|delete" gates in
# clan_extra_yesno_prompt L9401-L9412 apply to all three types.)
```
`cnc/ncland/src/ne/ciena_ws_base.yaml` also lists only `# command yes/no confirms clan.c clan_extra_yesno_prompt ...` as a source comment. It has no corresponding key, and `ciena_ws.lua` handles only `login` and `config_save`. A Grep of `cnc/ncland/src/*.{cpp,h}` for `yesno|yes/no|y/n|confirm` finds nothing. **No NE type in ncland can answer a mid-command confirmation.**

### 3. Why the command hangs until timeout
`cnc/ncland/src/ncland_worker.cpp`, `dispatch_cmd()` writes the command plus `\n`, arms `c->cmd_deadline = time(NULL) + tmout;` and moves to `CS_CMD_PENDING`.

`cnc/ncland/src/ncland_worker.cpp`, `handle_ne_data()` has only two ways to react to data in `CS_CMD_PENDING`:
- paging (`e->more_re`; for WaveServer `more_pattern: ""`, so this is disabled);
- prompt match:
  ```cpp
  if (c->prmpt1re_valid && regexec(&c->prmpt1re, c->rbuf, 1, &pmatch, 0) == 0) matched = 1;
  if (!matched && c->prmpt2re_valid && regexec(&c->prmpt2re, c->rbuf, 1, &pmatch, 0) == 0) matched = 1;
  if (!matched) return;
  ```

The NE output is `WARNING: ... service impacting.` followed by `Enter [Y/y] to continue or [N/n] to abort`. It never matches the WaveServer prompt regex (`'[-a-zA-Z0-9_/:*.!|^ #]+[-a-zA-Z0-9_:*^#$][#>$]'`, or the adapted `ANTRCO52CID40027[*^]*[#>]`): the text has no trailing `#`/`>`/`$`, and the WaveServer does not print a prompt again until the gate is answered. `handle_ne_data` therefore returns on every read. Eventually `check_expired_cmds()` fires and replies `"command timeout"` (`NCLAND_RESULT_FAILURE`), which `clanfe` shows as `Request Timed Out`. This explains:
- **"no logging, can't confirm it's processed":** ncland traces the NE text only when it delivers a response at prompt match. The buffered Y/N text is discarded when `check_expired_cmds` clears `c->rbuf`, so it never shows up in the trace.
- **Equipment Management fails the same way:** `cnc/userproc/src/portprov_ciena_ws_5.c` / `portprov_ciena_ws_ai.c` build exactly these commands, e.g. `"xcvr set xcvr %s mode %s"` and `ciena_ws_add_cli_cmd(r, cmd, &cnt, "xcvr delete xcvr %s", ...)`, and send them through the same ncland path.

### 4. Secondary effect: session left at the gate
After the timeout, `check_expired_cmds()` sets the conn back to `CS_READY`, but the NE session is still waiting for Y/N. The next bytes written decide the gate: the next command's text, or the keepalive (`"\n"` for WS_AI/WS_5, `ping %h\n` for WS). Most likely the gate aborts or rejects the input, the original change is never applied, and the next command's response may be corrupted.

The same gap affects the other entries in the legacy table: `ptp set ptp ... forward-error-correction|frequency|laser-shutdown-mode|laser-tuning-mode|tx-state` and WS_5 `module set slot` (all WaveServer), Infinera GX G40 `set ...` → `[y/n]`, and ALC_1830_PSS32 `config otdrscan resultstransfer ...`.

## Recommended fix
Add a data-driven "confirmation gate" to the ncland command path, ported from `clan_extra_yesno_prompt()` plus the per-type cases in `clan.c` (~L2209-L2219).

1. **Registry schema** (`cnc/ncland/src/ncland_registry.h` `ne_entry_t`, `ncland_registry.cpp` loader). Add an optional list:
   ```yaml
   # ciena_ws_base.yaml
   confirmations:
     - command_regex: '^(xcvr set xcvr|xcvr delete)'
       prompt_regex:  'Enter \[Y/y\] to continue'
       response:      "y"          # clan sends "y" without newline for WS (clan.c L2692)
     - command_regex: '^ptp set ptp .*(forward-error-correction|frequency|laser-shutdown-mode|laser-tuning-mode|tx-state)'
       prompt_regex:  'Enter \[Y/y\] to continue'
       response:      "y"
   # ciena_ws_5.yaml adds:
     - command_regex: 'module set slot'
       prompt_regex:  'Enter \[Y/y\] to continue or \[N/n\] to abort'
       response:      "y"
   ```
   Compile `command_regex` and `prompt_regex` with `REG_EXTENDED` next to `more_re`/`error_res`, and free them in the same teardown.
2. **Dispatch** (`dispatch_cmd()`): match `m->u.dm_text` against the entry's `confirmations[]` and store the selected index (e.g. `c->confirm_idx`, `c->confirm_sent = 0`).
3. **Read path** (`handle_ne_data()`): in `CS_CMD_PENDING`, after paging and before prompt matching, check whether a confirmation is armed and not yet sent and `prompt_regex` matches `c->rbuf`. If so, `ncland_ne_write(c, response)`, set `confirm_sent = 1`, strip or keep the gate text, and `return` to wait for the real prompt. Optionally extend `cmd_deadline` to allow for the work done after confirmation. The final response will contain `Proceeding`, which matches legacy behaviour.
4. **Safety net:** if a generic Y/N regex matches but no confirmation is armed, fail fast with a clear `NCLAND_RESULT_FAILURE` text, e.g. `"unanswered confirmation prompt: <line>"`, and send `n` to release the session. Do not wait the full timeout. This also addresses the "no logging" complaint and the stuck-session effect (lesson #4835: clear in-flight state on any terminal reply).
5. Update the comments in `ciena_ws_5.yaml` / `ciena_ws_base.yaml` ("documented, not wired") and add a note to `cnc/ncland/src/GAPS.md`.

## Patchbuild notes
- Rebuild `$(PBIN)/ncland` (`cnc/ncland/src/Makefile`, target `$(PBIN)/ncland`; objects `ncland_registry.o`, `ncland_worker.o`, and `ncland_conn.o` if the conn struct or reset changes). `clansimd` links separately; rebuild it too if the simulator should model the gate.
- Ship the updated NE descriptors `cnc/ncland/src/ne/ciena_ws_base.yaml` and `ciena_ws_5.yaml` (plus any other types that get gates) to wherever the installed ncland loads its registry from. Confirm the patch installer actually deploys the YAML files (lesson #7732).
- Restart the `ncland` process so it reloads the registry. No full INC application restart is expected (best-effort; confirm against the deployment's process supervisor).

## Validation plan
1. Unit: add a case to `ncland_unit_tests.cpp` in the style of the existing CS_CMD_PENDING tests. Register a dtype with a `confirmations[]` entry, dispatch `xcvr set xcvr 1/10 mode 400GE`, and feed `"WARNING:\r\n ...\r\nEnter [Y/y] to continue or [N/n] to abort"`. Assert that `y` was written, the state is still `CS_CMD_PENDING`, and the response is delivered with `NCLAND_RESULT_SUCCESS` after `Proceeding\r\nANTRCO52CID40027*#`. Add a negative case: an unarmed Y/N prompt fails fast instead of timing out. Run with `ncland_unit_tests` (`.TEST`).
2. Simulator: extend the WaveServer behaviour in `clansimd` (or a Lua sim) to emit the gate, then run `clanfe` against it.
3. Live (reporter's repro on linc12vm3): `clanfe -n 11735 -s 1 -c "xcvr set xcvr 1/10 mode 400GE"` and `clanfe -n 11735 -s 1 -c "xcvr delete xcvr 1/10"`. Each should return promptly with output containing `Proceeding`. On the NE, `xcvr show` should reflect the change. Then run a follow-up command to confirm the session is not left at the gate. Repeat from Equipment Management (add/delete XCVR) on WS, WS_AI and WS_5.

## Related issues
- Lesson **#5733** (unsupported-operation-block-not-fix) and **#8383** (diff ported tables against legacy source): the ncland YAML/Lua port omitted a legacy `clan.c` table (`clan_extra_yesno_prompt`). Other per-command interactive cases in `clan.c` (Infinera GX G40 `[y/n]`, ALC 1830 PSS32 otdrscan, and the generic "Are you sure" / "save them now? (y/n)" / "Destination filename [startup-config]?" list at ~L2646-L2650) are probably missing in ncland too and should be swept in the same change.
- Lesson **#4835** (clear in-flight state on any reply): it supports the fail-fast and release step in fix item 4.

## Confidence
HIGH. The ncland YAML says the WaveServer yes/no gate is "documented, not wired". `handle_ne_data()` provably finishes a command only on a prompt-regex match, which the reporter's NE output never produces. Legacy `clan_extra_yesno_prompt()` matches exactly `xcvr set xcvr` / `xcvr delete` for `IS_CIENA_WS`.

<!-- RCA-CATEGORY: rca-cause:requirements -->

